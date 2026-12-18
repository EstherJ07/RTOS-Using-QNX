# Experiment-403 : High-Resolution Timer using Timer Tolerance in QNX

---

## Scenario-Based Question

**Scenario:** In a factory, a controller must switch on a machine part exactly 4.5 milliseconds after a start signal. The normal system clock tick is too coarse for this, so the engineer requests a high-resolution timer by setting a very small timer tolerance. To check the result, the engineer measures how long the timer really took and compares it with the requested 4.5 ms.

**Question:** Write a C program for QNX that creates a timer, sets a very small tolerance on it using `TimerSettime()` with `TIMER_TOLERANCE` to make it a high-resolution timer, and then starts it for 4.5 ms. When the timer expires, it should send a pulse to a channel. The program should record the time before starting the timer and after receiving the pulse using `clock_gettime()`, and display the requested time and the actual elapsed time in milliseconds.

---

## Hardware Requirements

### For VMware Setup
- Host PC / Laptop (Intel/AMD processor)
- Minimum 8 GB RAM recommended
- Ethernet or Wi-Fi network interface
- VMware Workstation / VMware Player
- QNX Neutrino image configured for x86_64 virtual machine

---

## Software / Tools Required  

- QNX Momentics IDE (installed on host machine)
- QNX Neutrino RTOS image for the VMware VM
- QNX cross-compiler toolchain (`qcc`)
- Target connection through:
  - Network (preferred) **or**
  - Serial console

---

## Algorithm

1. Start the program.
2. Create a channel using `ChannelCreate()` and connect to it using `ConnectAttach()`. The connection ID is stored in `coid`.
3. Initialize the timer event as a pulse using `SIGEV_PULSE_INIT()` (pulse code 1), so that a pulse is sent to the channel when the timer expires.
4. Create the timer using `timer_create()` with the clock `CLOCK_MONOTONIC`.
5. Set the timer tolerance:
   * Set `tolerance.nsec` to 10000 ns (10 microseconds) and `tolerance.interval_nsec` to 0.
   * Call `TimerSettime()` with the flag `TIMER_TOLERANCE`. A tolerance smaller than the system clock tick makes the timer a high-resolution timer.
6. Set the timer expiry time to 4.5 ms (4500000 ns) with no repeat interval, so that the timer fires only once.
7. Record the start time using `clock_gettime()`.
8. Start the timer using `timer_settime()`.
9. Wait for the timer pulse using `MsgReceive()`.
10. Record the end time using `clock_gettime()`.
11. Calculate the elapsed time in nanoseconds: (end seconds - start seconds) x 1000000000 + (end nanoseconds - start nanoseconds).
12. Print the heading line, the requested time (4.5 ms), and the actual elapsed time in milliseconds.
13. Delete the timer using `timer_delete()`, disconnect using `ConnectDetach()`, and destroy the channel using `ChannelDestroy()`.
14. Return 0 and end the program.

---

## Program

```c
#include <stdio.h>
#include <time.h>
#include <sys/neutrino.h>

int main()
{
    timer_t tid;
    struct sigevent event;
    struct itimerspec itime;
    struct _itimer tolerance;
    struct _pulse pulse;
    struct timespec start, end;
    int chid, coid;
    long long elapsed;

    chid = ChannelCreate(0);
    coid = ConnectAttach(0, 0, chid, _NTO_SIDE_CHANNEL, 0);

    SIGEV_PULSE_INIT(&event, coid, SIGEV_PULSE_PRIO_INHERIT, 1, 0);

    timer_create(CLOCK_MONOTONIC, &event, &tid);

    tolerance.nsec = 10000;
    tolerance.interval_nsec = 0;
    TimerSettime(tid, TIMER_TOLERANCE, &tolerance, NULL);

    itime.it_value.tv_sec = 0;
    itime.it_value.tv_nsec = 4500000;
    itime.it_interval.tv_sec = 0;
    itime.it_interval.tv_nsec = 0;

    clock_gettime(CLOCK_MONOTONIC, &start);
    timer_settime(tid, 0, &itime, NULL);

    MsgReceive(chid, &pulse, sizeof(pulse), NULL);

    clock_gettime(CLOCK_MONOTONIC, &end);

    elapsed = (end.tv_sec - start.tv_sec) * 1000000000LL
            + end.tv_nsec - start.tv_nsec;

    printf("Timer with 5 ns tolerance\n");
    printf("Requested: 4.5 ms\n");
    printf("Actual: %.6f ms\n", elapsed / 1000000.0);

    timer_delete(tid);
    ConnectDetach(coid);
    ChannelDestroy(chid);

    return 0;
}
```

---

## Sample Output

```text
Timer with 5 ns tolerance
Requested: 4.5 ms
Actual: 4.512345 ms
```

*(The actual time differs from run to run, but it is close to the requested 4.5 ms.)*

---

## Output

<img width="491" height="265" alt="image" src="https://github.com/user-attachments/assets/92cdb841-93cc-4081-a3cd-c63739ea447b" />

<br>
<br>
<br>
<br>

---

## Result
Thus, a high-resolution timer was successfully created on the QNX operating system running in a VMware virtual machine by setting a small timer tolerance using `TimerSettime()` with `TIMER_TOLERANCE`. The timer was set for 4.5 ms and sent a pulse when it expired, and the actual elapsed time measured using `clock_gettime()` was displayed and compared with the requested time.

---
