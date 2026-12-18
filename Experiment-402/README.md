# Experiment-402 : Interrupt Handling using an Interrupt Service Thread (IST) in QNX

---

## Scenario-Based Question

**Scenario:** A smart home controller has a doorbell button connected to it. Instead of checking the button again and again, which wastes processor time, the controller should wait quietly until the button is pressed. The button press wakes it up through a hardware interrupt. Every time the bell is pressed, the controller must display a message that the interrupt was received, and then be ready for the next press.

**Question:** Write a C program for QNX that handles a hardware interrupt using an Interrupt Service Thread (IST). The program should attach the calling thread to interrupt number 5 using `InterruptAttachThread()`, display "Waiting for interrupt...", and then wait using `InterruptWait()`. Each time an interrupt occurs, it should display "Interrupt received!" and re-enable the interrupt using `InterruptUnmask()` so that the next interrupt can be received.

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
2. Define the interrupt number `INTNUM` as 5.
3. Attach the calling thread to the interrupt using `InterruptAttachThread(INTNUM, 0)`. The thread becomes the Interrupt Service Thread (IST), and the returned interrupt ID is stored in `id`. If it returns -1, print an error message and terminate.
4. Print **"Waiting for interrupt..."**.
5. Repeat the following steps continuously:
   1. Wait for the interrupt using `InterruptWait()`. The thread stays blocked until the interrupt occurs.
   2. Print **"Interrupt received!"**.
   3. Re-enable (unmask) the interrupt using `InterruptUnmask()` with the saved `id`. The kernel masks the interrupt automatically when it occurs, so it must be unmasked to receive the next interrupt.
6. The program keeps running until it is stopped by the user.

---

## Program

> **Note:** The program must run with permission to attach to interrupts (the interrupt ability). `INTNUM` (5) must be an interrupt that your hardware or virtual machine actually generates; otherwise the program keeps waiting. The program runs in an infinite loop, so stop it with `Ctrl+C`.

```c
#include <stdio.h>
#include <sys/neutrino.h>

#define INTNUM 5

int main()
{
    int id;

    // Attach the thread to the interrupt
    id = InterruptAttachThread(INTNUM, 0);

    if (id == -1) {
        perror("InterruptAttachThread");
        return -1;
    }

    printf("Waiting for interrupt...\n");

    while (1) {

        // Wait for an interrupt
        InterruptWait(0, NULL);

        printf("Interrupt received!\n");

        // Re-enable the interrupt
        InterruptUnmask(0, id);
    }

    return 0;
}
```

---

## Sample Output

```text
Waiting for interrupt...
Interrupt received!
Interrupt received!
Interrupt received!
```

*(One "Interrupt received!" line appears each time an interrupt occurs. The program keeps running and waiting until it is stopped.)*

---

## Output

<img width="1065" height="497" alt="image" src="https://github.com/user-attachments/assets/debf6764-218a-4a8f-bae2-695990de114b" />

<br>
<br>
<br>
<br>

---

## Result
Thus, a hardware interrupt was successfully handled on the QNX operating system running in a VMware virtual machine using an Interrupt Service Thread. The thread was attached to the interrupt using `InterruptAttachThread()`, waited for it using `InterruptWait()`, displayed "Interrupt received!" for each interrupt, and re-enabled the interrupt using `InterruptUnmask()`.

---
