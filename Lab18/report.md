# Lab 18: Build a User-Level Thread Switch (xv6)

**MINISTRY OF EDUCATION, CULTURE AND RESEARCH**  
**OF THE REPUBLIC OF MOLDOVA**

**Technical University of Moldova**  
**Faculty of Computers, Informatics and Microelectronics**  
**Department of Software Engineering and Automation**

**MAXIM ORMANJI FAF-242**

Checked by: Reițman Petricia

Chișinău, 2026

## Purpose of the work

In this work I built a tiny thread library in user space of xv6: it creates threads and switches between them by saving and restoring registers, exactly like the kernel function `swtch`, but entirely in my own code. The kernel is not changed. I wrote the switch in assembly (`thread_switch`), the scheduler and the creation of threads in C, and then I ran three threads that take turns.

## Before you start

I work in my tree `~/xv6-riscv` (with the changes of Labs 10 and 13 in it). The Makefile already has a generic rule `_%: %.o $(ULIB) $U/user.ld`, but `uthread` needs two object files, so it gets its own rule at the end of the file.

## Part 1. The switch

### The assembly: `user/uthread_switch.S`

`thread_switch(old, new)` saves the callee-saved registers of the running thread into the memory pointed to by `a0` (the first argument) and loads the same registers from the memory pointed to by `a1` (the second argument). There are 14 registers, 8 bytes each: `ra`, `sp`, `s0`..`s11`, at the offsets 0, 8, ..., 104. The last instruction `ret` jumps to the address that is now in `ra`, so it goes into the new thread. I generated the file with a loop, so that I make no mistake in the offsets:

```
vboxuser@Ubuntu:~/xv6-riscv$ R="ra sp s0 s1 s2 s3 s4 s5 s6 s7 s8 s9 s10 s11"; { echo '# uthread_switch.S: save the callee-saved registers of the old thread, load the new ones'; echo '.globl thread_switch'; echo 'thread_switch:'; i=0; for r in $R; do echo "    sd $r, $((i*8))(a0)"; i=$((i+1)); done; i=0; for r in $R; do echo "    ld $r, $((i*8))(a1)"; i=$((i+1)); done; echo '    ret'; } > user/uthread_switch.S && wc -l user/uthread_switch.S && sed -n '3,4p;16,17p;29,31p' user/uthread_switch.S
32 user/uthread_switch.S
thread_switch:
    sd ra, 0(a0)
    sd s10, 96(a0)
    sd s11, 104(a0)
    ld s9, 88(a1)
    ld s10, 96(a1)
    ld s11, 104(a1)
```

<p align="center"><em>Figure 1.1 – uthread_switch.S</em></p>

The file has 32 lines: a comment, `.globl`, the label, 14 `sd`, 14 `ld` and `ret`. The offsets go with the step 8 up to 104 (`s11`), as it must be for 14 registers.

### The C code: `user/uthread.c`

I filled the three TODO places of the skeleton.

1. The structure `struct context` has the 14 fields, one `uint64` for each saved register:

```c
struct context {
  uint64 ra, sp, s0, s1, s2, s3, s4, s5, s6, s7, s8, s9, s10, s11;
};
```

2. In `thread_schedule` the switch itself: the next thread becomes `RUNNING`, I remember the old thread, the next one becomes the current one, and then I call `thread_switch`:

```c
  if (current_thread != next_thread) {
    struct thread *old = current_thread;
    next_thread->state = RUNNING;
    current_thread = next_thread;
    thread_switch(&old->ctx, &next_thread->ctx);
  }
```

3. In `thread_create` the first switch into the new thread must start the function on the stack of the thread, so `ra` is the function and `sp` is the top of the stack (the stack grows down, so the top is the end of the array):

```c
  t->state = RUNNABLE;
  t->ctx.ra = (uint64)func;
  t->ctx.sp = (uint64)t->stack + STACK_SIZE;
```

The three threads `thread_a`, `thread_b`, `thread_c` have the same text. Each one prints that it started, sets its flag, and waits (with `thread_yield`) until the other two have started. Then it counts 100 turns: it prints its number, adds 1 and yields. At the end it prints how many turns it made, marks itself `FREE` and calls the scheduler. For example, `thread_a`:

```c
void
thread_a(void)
{
  int i;
  printf("thread_a started\n");
  a_started = 1;
  while(b_started == 0 || c_started == 0)
    thread_yield();
  for (i = 0; i < 100; i++) {
    printf("thread_a %d\n", i);
    a_n += 1;
    thread_yield();
  }
  printf("thread_a: exit after %d\n", a_n);
  current_thread->state = FREE;
  thread_schedule();
}
```

I made `thread_b` and `thread_c` with a script from one template, so that only the letters change: `thread_b` waits for `a` and `c`, `thread_c` waits for `a` and `b`. `main` creates the three threads, marks itself (thread 0) as `FREE` and calls the scheduler, so only `a`, `b` and `c` remain.

```
vboxuser@Ubuntu:~/xv6-riscv$ wc -l user/uthread.c && grep -n 'thread_switch\|ctx.ra\|ctx.sp' user/uthread.c
79 user/uthread.c
22:extern void thread_switch(struct context *old, struct context *new);
54:    thread_switch(&old->ctx, &next_thread->ctx);
66:  t->ctx.ra = (uint64)func;
67:  t->ctx.sp = (uint64)t->stack + STACK_SIZE;

vboxuser@Ubuntu:~/xv6-riscv$ wc -l user/uthread.c && grep -n 'while(\|_started = 1\|started\\n' user/uthread.c
146 user/uthread.c
84:  printf("thread_a started\n");
85:  a_started = 1;
86:  while(b_started == 0 || c_started == 0)
102:  printf("thread_b started\n");
103:  b_started = 1;
104:  while(a_started == 0 || c_started == 0)
120:  printf("thread_c started\n");
121:  c_started = 1;
122:  while(a_started == 0 || b_started == 0)
```

<p align="center"><em>Figure 1.2 – uthread.c: the switch, thread_create and the three threads</em></p>

After the first part (79 lines) all four key lines were in place. After I added the three threads and `main` the file has 146 lines, and each thread waits for the other two flags.

### The Makefile

I added `_uthread` to `UPROGS` after `_mix` and put the rule for the program with two object files at the end of the file (the lines with `$(LD)` and `$(OBJDUMP)` start with a TAB):

```
vboxuser@Ubuntu:~/xv6-riscv$ grep -n -P '^\t\$U/_(mix|uthread)\\$' Makefile; tail -5 Makefile | cat -A | cut -c1-110
157:	$U/_mix\
158:	$U/_uthread\
^Iclang-format -i $(wildcard kernel/*.[ch] user/*.[ch] mkfs/*.c)$
$
$U/_uthread: $U/uthread.o $U/uthread_switch.o $(ULIB) $U/user.ld$
^I$(LD) $(LDFLAGS) -T $U/user.ld -o $U/_uthread $U/uthread.o $U/uthread_switch.o $(ULIB)$
^I$(OBJDUMP) -S $U/_uthread > $U/uthread.asm$
```

<p align="center"><em>Figure 1.3 – Makefile: _uthread in UPROGS and the rule at the end</em></p>

## Part 2. Run it

I rebuilt the kernel and the disk image and ran `uthread`. The first time I closed QEMU too early with my script (after 8 seconds), so the output stopped at `thread_c 34` (105 lines with a number instead of 300). This was not an error of the program: 300 lines are printed slowly on the console, and it only needs more time. I ran it again with a longer wait:

```
vboxuser@Ubuntu:~/xv6-riscv$ (sleep 10; echo uthread; sleep 40; printf '\001x') | timeout -k 5 90 make qemu > /tmp/u18.txt 2>&1; sed -n '/init: starting sh/,$p' /tmp/u18.txt | head -8; echo ...; tail -9 /tmp/u18.txt; echo "turn lines: $(grep -c '^thread_[abc] [0-9]' /tmp/u18.txt)"
init: starting sh
$ uthread
thread_a started
thread_b started
thread_c started
thread_c 0
thread_a 0
thread_b 0
...
thread_c 99
thread_a 99
thread_b 99
thread_c: exit after 100
thread_a: exit after 100
thread_b: exit after 100
thread_schedule: no runnable threads
$ QEMU: Terminated
turn lines: 300
```

<p align="center"><em>Figure 2.1 – uthread: three threads take turns</em></p>

The output is the same as the expected one in the lab. The three threads print that they started, and then they take turns in the order `c`, `a`, `b`, each one counts from 0 to 99, then every thread prints `exit after 100`. The program ends with `thread_schedule: no runnable threads`: all threads are `FREE`, and the scheduler has nothing to run. The counter `turn lines: 300` is 3 threads × 100 turns. `QEMU: Terminated` at the end is the `timeout` that closed QEMU, not an error.

The order `c`, `a`, `b` comes from the round robin in `thread_schedule`: main (thread 0) marks itself `FREE` and calls the scheduler, which looks from the next slot. Thread `a` starts first and yields until the flags of `b` and `c` are set; when all started, the order of the turns continues in a circle through the slots of the threads.

### Observe

**What exactly does `thread_switch` save and load? Why is `ra` the register that makes execution continue in the other thread?**
`thread_switch(old, new)` saves the callee-saved registers of the running thread into `old->ctx` and loads the same registers from `new->ctx`. These are 14 registers of 8 bytes: `ra`, `sp` and `s0`..`s11` (offsets 0, 8, ..., 104). The caller-saved registers (`a0`-`a7`, `t0`-`t6`) are not saved, because `thread_switch` is called like a normal C function, and the compiler has already saved in the caller what it needs after the call. The saved `sp` is the stack pointer of the thread, so every thread goes on with its own stack.

`ra` is the return address. The last instruction of `thread_switch` is `ret`, which jumps to the address in `ra`. Before `ret` the code has loaded `ra` from the new thread, so `ret` does not go back to the caller of the old thread: it goes to the place where the new thread stopped (inside its own call to `thread_switch`), and the new thread returns from `thread_switch` and goes on. For a new thread `thread_create` sets `ra` to the thread function and `sp` to the top of its stack, so the very first `ret` jumps to the start of the function, on its own stack. Without the right `ra` the thread would jump nowhere, and without the right `sp` it would run on a wrong stack.

## Conclusion

In this work I built a user-level thread switch without any change in the kernel. `thread_switch` (14 `sd` and 14 `ld`, then `ret`) saves and restores the callee-saved registers `ra`, `sp` and `s0`..`s11`, and this is enough to leave one thread and to continue in another, because `ret` jumps to the loaded `ra` and the loaded `sp` gives the thread its own stack. A new thread starts by the same way: `thread_create` puts the function into `ra` and the top of the stack into `sp`. The three threads took turns (`c`, `a`, `b`) 100 times each, 300 turns in total, and the program ended with `thread_schedule: no runnable threads`, as in the lab.
