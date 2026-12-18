# Experiment-303 : Client Finding Server by Name and Delayed Reply in QNX

---

## Scenario-Based Question

**Scenario:** A bank has ATM machines connected to a central bank server. An ATM does not know the server's process ID or channel ID. It simply looks the server up by its service name, "DelayServer", and sends a request for the customer's data. The server needs about 5 seconds to process the request, and the ATM must wait until the server sends its reply.

**Question:** Write two C programs for QNX, a server (the bank server) and a client (the ATM), that communicate using message passing. The server should register itself under the name `DelayServer` using `name_attach()`, wait for a request, display it, take 5 seconds to process it, and then send the reply "Operation completed". The client should find the server by this name using `name_open()` instead of using a PID and CHID, send the request "Give me the data", wait for the reply, and display it.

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

### Server Program

1. Start the server program.
2. Register the server under the name **"DelayServer"** using `name_attach()`. This creates the channel and makes the name available so that clients can find the server by name. If it fails, print an error message and terminate.
3. Print **"Server waiting..."**.
4. Wait for a request from a client using `MsgReceive()` on the channel (`attach->chid`). The request is stored in `request` and the receive ID is stored in `rcvid`.
5. If a message is received (`rcvid > 0`):
   * Print **"Request received"** along with the request text.
   * Print **"Processing request..."**.
   * Delay for 5 seconds using `sleep(5)`. The receive ID (`rcvid`) is kept, and the client stays blocked because it has not yet received a reply.
   * Send the reply **"Operation completed"** using `MsgReply()` with the saved `rcvid`.
   * Print **"Reply sent!"**.
6. Remove the registered name and close the channel using `name_detach()`.
7. Return 0 and end the program.

### Client Program

1. Start the client program.
2. Find the server by its name **"DelayServer"** using `name_open()`. This returns the connection ID (`coid`), so the client does not need the server PID or CHID. If it fails (for example, the server is not running), print an error message and terminate.
3. Print **"Sending request..."**.
4. Send the request **"Give me the data"** using `MsgSend()`. The client stays blocked until the server replies, which takes about 5 seconds because of the server's delay.
5. Print **"Server replied"** along with the reply text.
6. Close the connection using `name_close()`.
7. Return 0 and end the program.

---

## Program

> **Note:** Run the server program first. Then run the client program in another terminal on the same QNX system. The client does not need the server PID or CHID as arguments, because it finds the server by the name `DelayServer`.

### Server Program

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/neutrino.h>
#include <sys/dispatch.h>

int main()
{
    name_attach_t *attach;

    int rcvid;

    char request[100];

    char reply[] = "Operation completed";

    attach = name_attach(NULL, "DelayServer", 0);

    if (attach == NULL) {
        perror("name_attach");
        return 1;
    }

    printf("Server waiting...\n");

    rcvid = MsgReceive(attach->chid, request,
                       sizeof(request), NULL);

    if (rcvid > 0) {

        printf("Request received: %s\n", request);

        /* Save RCVID and delay the reply */
        printf("Processing request...\n");

        sleep(5);

        /* Send reply after 5 seconds */
        MsgReply(rcvid, 0, reply, sizeof(reply));

        printf("Reply sent!\n");
    }

    name_detach(attach, 0);

    return 0;
}
```

### Client Program

```c
#include <stdio.h>
#include <sys/neutrino.h>
#include <sys/dispatch.h>

int main()
{
    int coid;
    char request[] = "Give me the data";
    char reply[100];

    coid = name_open("DelayServer", 0);

    if (coid == -1) {
        perror("name_open");
        return 1;
    }

    printf("Sending request...\n");

    MsgSend(coid, request, sizeof(request),
            reply, sizeof(reply));

    printf("Server replied: %s\n", reply);

    name_close(coid);
    return 0;
}
```

---

## Sample Output

### Server Terminal

```text
Server waiting...
Request received: Give me the data
Processing request...
Reply sent!
```

### Client Terminal

```text
Sending request...
Server replied: Operation completed
```

*(The server prints "Reply sent!" and the client prints "Server replied" about 5 seconds after "Processing request...", because the server delays its reply. The client stays blocked during this time.)*

---

## Output

<img width="800" height="192" alt="image" src="https://github.com/user-attachments/assets/8c8caf36-e346-4b92-9a5f-0a7697e8b676" />
<img width="658" height="205" alt="image" src="https://github.com/user-attachments/assets/cee8be5b-147f-4ebb-b6bb-6b0fe1d3ca6f" />
<img width="952" height="282" alt="image" src="https://github.com/user-attachments/assets/6a994c19-e918-4966-809e-b75cfc67b9b4" />


<br>
<br>
<br>
<br>

---

## Result
Thus, a client was successfully made to find a server by name using `name_open()`, without needing its PID or CHID, on the QNX operating system running in a VMware virtual machine. The server delayed its reply by 5 seconds before sending "Operation completed" using `MsgReply()`, and the client remained blocked until the reply arrived.

---
