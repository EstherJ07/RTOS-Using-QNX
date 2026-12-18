# Experiment-401 : Inter-Process Communication using Shared Memory in QNX

---

## Scenario-Based Question

**Scenario:** In an office, two employees share a common notice board. The first employee (Process A) writes a message on the notice board. The second employee (Process B) reads the same message from the board, instead of receiving it directly, and then takes the board down when finished.

**Question:** Write two C programs for QNX that communicate using POSIX shared memory. The writer program (Process A) should create a shared memory object named `/demo_shm` of 1024 bytes, write the message "Hello from QNX Process A!" into it, and display a confirmation message. The reader program (Process B) should open the existing shared memory object, display the message read from it, and then remove the shared memory object.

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

### Writer Program (Process A)

1. Start the writer program.
2. Create the shared memory object **"/demo_shm"** using `shm_open()` with the flags `O_CREAT | O_RDWR`. If it fails, print an error message and terminate.
3. Set the size of the shared memory object to 1024 bytes using `ftruncate()`. If it fails, print an error message and terminate.
4. Map the shared memory into the address space of the process using `mmap()` with `PROT_READ | PROT_WRITE` and `MAP_SHARED`. If it fails, print an error message and terminate.
5. Copy the message **"Hello from QNX Process A!"** into the shared memory using `strcpy()`.
6. Print **"Writer: Message written to shared memory"**.
7. Remove the mapping using `munmap()` and close the file descriptor using `close()`. The shared memory object, with its message, stays in the system.
8. Return 0 and end the program.

### Reader Program (Process B)

1. Start the reader program.
2. Open the existing shared memory object **"/demo_shm"** using `shm_open()` with the flag `O_RDWR`.
3. Map the shared memory into the address space of the process using `mmap()` with `PROT_READ | PROT_WRITE` and `MAP_SHARED`.
4. Read the message from the shared memory and print it as **"Process B: Received message"** followed by the message.
5. Remove the mapping using `munmap()` and close the file descriptor using `close()`.
6. Remove the shared memory object from the system using `shm_unlink()`.
7. Return 0 and end the program.

---

## Program

> **Note:** Run the writer program first, and then run the reader program on the same QNX system. The reader needs the shared memory object created by the writer. The reader program does not check for errors, so running it before the writer will make it crash.

### Writer Program (Process A)

```c
//writer

#include <stdio.h>
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>
#include <string.h>

int main()
{
    int fd;
    char *ptr;

    fd = shm_open("/demo_shm", O_CREAT | O_RDWR, 0666);

    if (fd == -1)
    {
        perror("shm_open");
        return 1;
    }

    if (ftruncate(fd, 1024) == -1)
    {
        perror("ftruncate");
        return 1;
    }

    ptr = mmap(NULL, 1024,
               PROT_READ | PROT_WRITE,
               MAP_SHARED, fd, 0);

    if (ptr == MAP_FAILED)
    {
        perror("mmap");
        return 1;
    }

    strcpy(ptr, "Hello from QNX Process A!");

    printf("Writer: Message written to shared memory\n");

    munmap(ptr, 1024);
    close(fd);

    return 0;
}
```

### Reader Program (Process B)

```c
#include <stdio.h>
#include <stdlib.h>
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>

int main()
{
    int fd;
    char *ptr;

    /* Open existing shared memory */
    fd = shm_open("/demo_shm", O_RDWR, 0666);

    /* Map shared memory */
    ptr = mmap(NULL, 1024,
               PROT_READ | PROT_WRITE,
               MAP_SHARED, fd, 0);

    /* Read data */
    printf("Process B: Received message: %s\n", ptr);

    /* Cleanup */
    munmap(ptr, 1024);
    close(fd);

    /* Remove shared memory object */
    shm_unlink("/demo_shm");

    return 0;
}
```

---

## Sample Output

### Writer Terminal

```text
Writer: Message written to shared memory
```

### Reader Terminal

```text
Process B: Received message: Hello from QNX Process A!
```

*(The reader removes the shared memory object after reading, so the message can be read only once. To read it again, run the writer again.)*

---

## Output

<img width="892" height="210" alt="image" src="https://github.com/user-attachments/assets/44c2c1b6-f799-44ca-b29b-d04797f8107e" />
<img width="1052" height="273" alt="image" src="https://github.com/user-attachments/assets/98bf70bb-5d47-45bc-85d7-79f494bf2eaf" />


<br>
<br>
<br>
<br>

---

## Result
Thus, two processes were successfully made to communicate using POSIX shared memory on the QNX operating system running in a VMware virtual machine. The writer created the shared memory object and wrote a message into it, and the reader read the message from the same shared memory and then removed the object.

---
