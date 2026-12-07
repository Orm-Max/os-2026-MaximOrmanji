# Lab 17: Threads Share Memory, and Race

**MINISTRY OF EDUCATION, CULTURE AND RESEARCH**  
**OF THE REPUBLIC OF MOLDOVA**

**Technical University of Moldova**  
**Faculty of Computers, Informatics and Microelectronics**  
**Department of Software Engineering and Automation**

**MAXIM ORMANJI FAF-242**

Checked by: Reițman Petricia

Chișinău, 2026

## Purpose of the work

Threads of one process share the same memory. This is their power (they see each other's changes at once) and their danger (two threads that change the same variable without protection lose updates). In this work I saw both with a counter that two threads increase a million times each, and then I made the problem bigger with four threads.

## Before you start

I work on the same laptop as in the previous labs (Ubuntu, 2 CPU cores, checked with `nproc`). The program is compiled with `-pthread`.

```
vboxuser@Ubuntu:~$ mkdir -p ~/os-lab17 && cd ~/os-lab17
```

## Part 1. Shared and racing

Two threads of one process each add 1 to the same variable `counter`, one million times, without a lock.

```c
/* fire.c - two threads of one process share the same memory.
 * Both add to the same counter, a million times each, WITHOUT a lock.
 * Build: gcc -Wall -Wextra -pthread -o fire fire.c   Run: ./fire
 */
#include <stdio.h>
#include <pthread.h>
#define N 1000000
long counter = 0; /* one variable, shared by both threads */
void *work(void *arg) {
  long id = (long)arg;
  printf("thread %ld sees counter = %ld\n", id, counter);
  for (int i = 0; i < N; i++)
    counter++; /* NOT atomic: read, add, write */
  return NULL;
}
int main(void) {
  pthread_t a, b;
  pthread_create(&a, NULL, work, (void *)1);
  pthread_create(&b, NULL, work, (void *)2);
  pthread_join(a, NULL);
  pthread_join(b, NULL);
  printf("expected: %d\n", 2 * N);
  printf("counter: %ld (lost updates: the race)\n", counter);
  return 0;
}
```

I compiled it and ran it three times:

```
vboxuser@Ubuntu:~/os-lab17$ gcc -Wall -Wextra -pthread -o fire fire.c; echo "cores: $(nproc)"; ./fire; ./fire; ./fire
cores: 2
thread 1 sees counter = 0
thread 2 sees counter = 0
expected: 2000000
counter: 1043894 (lost updates: the race)
thread 1 sees counter = 0
thread 2 sees counter = 15583
expected: 2000000
counter: 1015205 (lost updates: the race)
thread 2 sees counter = 0
thread 1 sees counter = 6671
expected: 2000000
counter: 1199914 (lost updates: the race)
```

<p align="center"><em>Figure 1.1 – fire, three runs</em></p>

The output is like the expected one: in every run the final counter is less than 2000000 and it is different each time (1043894, 1015205, 1199914). In the first run both threads printed 0 because the second one printed its line before the first one had added anything. In the second run thread 2 saw 15583, and in the third run thread 1 saw 6671.

### Observe

**1. Thread 2 prints a non-zero counter at the start. What does that prove about the memory of the two threads?**
It proves that the two threads use the same memory. In the second run thread 2 started when the counter was already 15583, and nobody gave it this number: thread 1 had changed the variable `counter`, and thread 2 saw the change at once. In the third run it was the other way, thread 1 saw 6671 after thread 2 had started. If the threads had their own copies (like two processes after `fork`, where each one has its own copy of the variable), both would always see 0. Here there is only one variable, in one address space, and the threads see each other's changes without any copy or message.

**2. Why is the final counter less than 2000000, and different each run? Explain with the three steps of `counter++`.**
`counter++` is not one step, it is three: (1) read `counter` from memory into a register, (2) add 1 in the register, (3) write the register back to memory. With 2 CPU cores the two threads really run at the same time, so they can mix these steps. For example, `counter` is 100. Thread 1 reads 100, thread 2 also reads 100, both add 1 and get 101, both write 101. Two increments were made but the counter grew only by 1: one update is lost. This happens many times in two million increments, so the result was only about 1.0-1.2 million (about half of the increments were lost). The result is different in each run because it depends on the exact moments when the two threads meet, and these moments are different every time (they depend on the scheduler and on the cores).

## Part 2. Make it worse, then think

I made a copy `fire4.c` with four threads (`a`, `b`, `c`, `d`, each adds a million times, expected 4000000), and ran it five times:

```
vboxuser@Ubuntu:~/os-lab17$ grep -n 'pthread_t\|pthread_create\|pthread_join\|4 \* N' fire4.c
17:  pthread_t a, b, c, d;
18:  pthread_create(&a, NULL, work, (void *)1);
19:  pthread_create(&b, NULL, work, (void *)2);
20:  pthread_create(&c, NULL, work, (void *)3);
21:  pthread_create(&d, NULL, work, (void *)4);
22:  pthread_join(a, NULL);
23:  pthread_join(b, NULL);
24:  pthread_join(c, NULL);
25:  pthread_join(d, NULL);
26:  printf("expected: %d\n", 4 * N);

vboxuser@Ubuntu:~/os-lab17$ gcc -Wall -Wextra -pthread -o fire4 fire4.c; for i in 1 2 3 4 5; do ./fire4 | tail -2; done
expected: 4000000
counter: 2465327 (lost updates: the race)
expected: 4000000
counter: 2470488 (lost updates: the race)
expected: 4000000
counter: 2410066 (lost updates: the race)
expected: 4000000
counter: 3280059 (lost updates: the race)
expected: 4000000
counter: 2441804 (lost updates: the race)
```

<p align="center"><em>Figure 2.1 – fire4, five runs</em></p>

Comparison of the lost updates:

| Threads | Expected | Result | Lost | Share lost |
|---|---|---|---|---|
| 2 | 2000000 | 1043894 | 956106 | 48% |
| 2 | 2000000 | 1015205 | 984795 | 49% |
| 2 | 2000000 | 1199914 | 800086 | 40% |
| 4 | 4000000 | 2465327 | 1534673 | 38% |
| 4 | 4000000 | 2470488 | 1529512 | 38% |
| 4 | 4000000 | 2410066 | 1589934 | 40% |
| 4 | 4000000 | 3280059 | 719941 | 18% |
| 4 | 4000000 | 2441804 | 1558196 | 39% |

The number of lost updates became bigger: about 0.8-1.0 million with two threads and about 1.5 million in most runs with four threads (there are more increments, so there are more chances to lose one). But the share of lost updates did not grow, it stayed at about 40% (it was even a little smaller than with two threads). The reason is that my machine has only 2 cores: only two threads can really run at the same time, and the other two wait for their turn, so the number of real collisions per increment does not grow much. The fourth run (3280059, only 18% lost) is an exception: the threads probably did not meet so often, which shows again that the result depends on chance. In all runs the result is wrong.

### Observe

**In one sentence: what single idea would stop the lost updates?**
Make `counter++` indivisible, so that only one thread at a time can be inside the three steps (read, add, write): a thread must get exclusive access to `counter` before it changes it and give it back after, so the other threads wait and never read an old value.

## Conclusion

In this work I saw that threads share one memory: thread 2 saw the counter that thread 1 had already changed (15583 and 6671 in my runs), without any copy or message. I also saw the danger: `counter++` is three steps (read, add, write), and when two threads mix them on two cores, updates are lost. Two threads gave only 1.0-1.2 million instead of 2 million, and the result was different in every run. With four threads the number of lost updates was bigger (about 1.5 million), but the share stayed near 40%, because the machine has only 2 cores. The solution is to make the change of the counter indivisible, so that one thread at a time works with it.
