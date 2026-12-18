
# Experiment-501 : Mini Project using QNX

---

## Student Details

| **Item** | **Details** |
|---|---|
| Name | Esther Jeba J |
| Register Number | 212224060076 |
| Project Title | Temperature Monitoring and Multi-Level Alert System Using QNX |
| Target Platform | Raspberry Pi 4 |

---

## Scenario-Based Question

**Scenario:**

Temperature monitoring is important in industries, laboratories and server rooms to prevent overheating of equipment. High temperatures can affect the performance and safety of electronic devices. A system is required to continuously monitor temperature and provide different alerts based on the detected temperature level. This project uses a DHT11 sensor and LEDs to indicate the temperature condition.

**Question:**

Develop a QNX-based Embedded C application that reads temperature and humidity values from a DHT11 sensor using Raspberry Pi 4 GPIO pins. The program must process the temperature value and activate the appropriate LED based on predefined temperature thresholds: green for normal temperature, yellow for moderate temperature and red for extreme heat. QNX message passing must be used for GPIO communication.

---

## Hardware Requirements

| **S.No** | **Component** | **Quantity** | **Purpose** |
|---|---|---|---|
| 1 | Raspberry Pi 4 | 1 | Main processing unit to execute the QNX application |
| 2 | DHT11 Temperature and Humidity Sensor | 1 | Measures temperature and humidity |
| 3 | Green LED | 1 | Indicates normal temperature |
| 4 | Yellow LED | 1 | Indicates moderate temperature |
| 5 | Red LED | 1 | Indicates extreme temperature |
| 6 | Resistors | 3 | Limits current flowing through the LEDs |
| 7 | Breadboard | 1 | Provides connections for the components |
| 8 | Jumper Wires | As required | Connects the sensor and LEDs to Raspberry Pi GPIO pins |

---

## Software / Tools Required

- QNX Neutrino RTOS running on Raspberry Pi 4.
- QNX Momentics IDE for developing and building the Embedded C application.
- `qcc` cross-compiler toolchain for compiling the QNX application.
- Embedded C programming language.
- QNX GPIO Resource Manager available through `/dev/gpio/msg`.
- QNX system libraries for message passing and timing operations.

---

## QNX Concepts Used

| **QNX Concept / Function** | **Where and why it is used in your project** |
|---|---|
| QNX Neutrino RTOS | Provides the real-time operating system environment for executing the temperature monitoring application. |
| Microkernel Architecture | Provides a modular operating system architecture in which services communicate through message passing. |
| Inter-Process Communication (IPC) | Allows the application to communicate with the GPIO Resource Manager. |
| `MsgSend()` | Sends GPIO commands to the Resource Manager and waits for its response. |
| Resource Manager | Provides access to GPIO operations through the device path `/dev/gpio/msg`. |
| `open()` | Opens the GPIO Resource Manager so that the application can communicate with it. |
| Custom Message Structure | Stores the GPIO pin number and operation value in a message sent to the Resource Manager. |
| `GPIO_SET_MODE` | Configures GPIO pins as input or output. |
| `GPIO_WRITE` | Controls the green, yellow and red LEDs. |
| `GPIO_READ` | Reads the signal from the DHT11 sensor data pin. |
| `clock_gettime()` | Obtains timing information for measuring DHT11 signal pulses. |
| `CLOCK_MONOTONIC` | Measures elapsed time while reading the DHT11 sensor data. |

---

## Block Diagram / Circuit Connections

**Block Diagram:**

```text
       +----------------------+
       |    DHT11 Sensor      |
       | Temperature &        |
       | Humidity Measurement |
       +----------+-----------+
                  |
                  v
       +----------------------+
       |   Raspberry Pi 4     |
       |    GPIO Interface    |
       +----------+-----------+
                  |
                  v
       +----------------------+
       | QNX Neutrino RTOS    |
       | Embedded C           |
       | Application          |
       +----------+-----------+
                  |
                  v
       +----------------------+
       | GPIO Resource        |
       | Manager              |
       | MsgSend()            |
       +----------+-----------+
                  |
          +-------+-------+
          |       |       |
          v       v       v
       +------+ +------+ +------+
       |Green | |Yellow| | Red  |
       | LED  | | LED  | | LED  |
       +------+ +------+ +------+
        Normal  Moderate Extreme
```

**Working Flow:**

1. DHT11 measures temperature and humidity.
2. Raspberry Pi reads the sensor signal through GPIO.
3. The QNX application processes the sensor data.
4. Temperature is compared with predefined threshold values.
5. The corresponding LED is activated.

**Circuit Connections:**

| **Component Pin** | **Connected To** |
|---|---|
| DHT11 DATA | Raspberry Pi BCM GPIO 4 |
| Green LED | Raspberry Pi BCM GPIO 17 |
| Yellow LED | Raspberry Pi BCM GPIO 27 |
| Red LED | Raspberry Pi BCM GPIO 22 |
| DHT11 VCC | Raspberry Pi 3.3V |
| DHT11 GND | Raspberry Pi GND |
| LED Cathodes | Raspberry Pi GND through the circuit connections |

---

## Algorithm

1. Start the program.
2. Open the GPIO Resource Manager using `/dev/gpio/msg`.
3. Configure the DHT11 data pin as input.
4. Configure the three LED pins as output.
5. Turn OFF all LEDs initially.
6. Send the start signal to the DHT11 sensor.
7. Read the 40-bit sensor data using GPIO operations.
8. Measure signal pulse durations using `CLOCK_MONOTONIC`.
9. Verify the received data using checksum validation.
10. Extract temperature and humidity values.
11. Compare the temperature with the predefined thresholds.
12. If temperature is below 30°C, turn ON the green LED.
13. If temperature is between 30°C and below 40°C, turn ON the yellow LED.
14. If temperature is 40°C or above, turn ON the red LED.
15. Display the temperature, humidity and corresponding status.
16. Wait for 2 seconds and repeat the monitoring process.
17. Turn OFF all LEDs and close the GPIO Resource Manager when exiting.
18. End the program.

---

## Program

### main.c

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <unistd.h>
#include <fcntl.h>
#include <time.h>
#include <sys/neutrino.h>
#include <sys/iomsg.h>
#include <sys/iomgr.h>

/* GPIO pins */
#define DHT11_PIN   4
#define GREEN_LED   17
#define YELLOW_LED  27
#define RED_LED     22

/* Temperature thresholds */
#define NORMAL_TEMP 30.0f
#define HIGH_TEMP   40.0f

#define INPUT       0
#define OUTPUT      1
#define LOW         0
#define HIGH        1

/* QNX GPIO commands */
#define GPIO_MANAGER (_IOMGR_PRIVATE_BASE + 35)

#define GPIO_SET_MODE 0
#define GPIO_WRITE    2
#define GPIO_READ     3

static int gpio_fd = -1;

typedef struct
{
    struct _io_msg hdr;
    unsigned gpio;
    unsigned value;
} gpio_message_t;


/* Configure GPIO direction */
int gpio_mode(unsigned pin, unsigned mode)
{
    gpio_message_t msg = {0};

    msg.hdr.type = _IO_MSG;
    msg.hdr.mgrid = GPIO_MANAGER;
    msg.hdr.subtype = GPIO_SET_MODE;

    msg.gpio = pin;
    msg.value = mode;

    return MsgSend(gpio_fd, &msg,
                   sizeof(msg), NULL, 0);
}


/* Write GPIO output */
int gpio_write(unsigned pin, unsigned value)
{
    gpio_message_t msg = {0};

    msg.hdr.type = _IO_MSG;
    msg.hdr.mgrid = GPIO_MANAGER;
    msg.hdr.subtype = GPIO_WRITE;

    msg.gpio = pin;
    msg.value = value;

    return MsgSend(gpio_fd, &msg,
                   sizeof(msg), NULL, 0);
}


/* Read GPIO input */
int gpio_read(unsigned pin)
{
    gpio_message_t msg = {0};

    msg.hdr.type = _IO_MSG;
    msg.hdr.mgrid = GPIO_MANAGER;
    msg.hdr.subtype = GPIO_READ;

    msg.gpio = pin;
    msg.value = 1;

    if (MsgSend(gpio_fd, &msg, sizeof(msg),
                &msg, sizeof(msg)) != 0)
    {
        return -1;
    }

    return (int)msg.value;
}


/* Time in microseconds */
uint64_t micros(void)
{
    struct timespec ts;

    clock_gettime(CLOCK_MONOTONIC, &ts);

    return (uint64_t)ts.tv_sec * 1000000ULL
           + ts.tv_nsec / 1000ULL;
}


/* Wait for GPIO signal */
int wait_level(int level, unsigned timeout_us)
{
    uint64_t start = micros();

    while (1)
    {
        int state = gpio_read(DHT11_PIN);

        if (state < 0)
            return -1;

        if (state == level)
            return 0;

        if (micros() - start >= timeout_us)
            return -1;
    }
}


/* Read DHT11 temperature and humidity */
int dht11_read(float *temperature,
               float *humidity)
{
    uint8_t data[5] = {0};
    uint64_t start;
    uint64_t duration;

    /* Send start signal */
    if (gpio_mode(DHT11_PIN, OUTPUT) != 0)
        return -1;

    if (gpio_write(DHT11_PIN, LOW) != 0)
        return -1;

    usleep(20000);

    /* Release DATA pin */
    if (gpio_mode(DHT11_PIN, INPUT) != 0)
        return -1;

    /* Wait for DHT11 response */
    if (wait_level(LOW, 200) != 0)
        return -1;

    if (wait_level(HIGH, 200) != 0)
        return -1;

    if (wait_level(LOW, 200) != 0)
        return -1;

    /* Receive 40 bits */
    for (int i = 0; i < 40; i++)
    {
        if (wait_level(HIGH, 150) != 0)
            return -1;

        start = micros();

        if (wait_level(LOW, 150) != 0)
            return -1;

        duration = micros() - start;

        data[i / 8] <<= 1;

        if (duration > 45)
        {
            data[i / 8] |= 1;
        }
    }

    /* Check sensor data */
    uint8_t checksum =
        (uint8_t)(data[0] + data[1] +
                  data[2] + data[3]);

    if (checksum != data[4])
        return -2;

    *humidity = data[0] + data[1] / 10.0f;

    *temperature =
        (data[2] & 0x7F) + data[3] / 10.0f;

    if (data[2] & 0x80)
        *temperature = -*temperature;

    return 0;
}


/* Control the three LEDs */
int set_leds(int green, int yellow, int red)
{
    int error = 0;

    error |= gpio_write(GREEN_LED, green);
    error |= gpio_write(YELLOW_LED, yellow);
    error |= gpio_write(RED_LED, red);

    return error;
}


/* Main program */
int main(void)
{
    float temperature = 0.0f;
    float humidity = 0.0f;
    int status;

    setvbuf(stdout, NULL, _IONBF, 0);

    printf("================================\n");
    printf(" TEMPERATURE MONITORING SYSTEM\n");
    printf(" Raspberry Pi - QNX RTOS\n");
    printf("================================\n");

    /* Open GPIO resource manager */
    gpio_fd = open("/dev/gpio/msg", O_RDWR);

    if (gpio_fd < 0)
    {
        perror("GPIO open failed");
        return EXIT_FAILURE;
    }

    /* Initialize GPIO pins */
    if (gpio_mode(GREEN_LED, OUTPUT) != 0 ||
        gpio_mode(YELLOW_LED, OUTPUT) != 0 ||
        gpio_mode(RED_LED, OUTPUT) != 0 ||
        gpio_mode(DHT11_PIN, INPUT) != 0)
    {
        printf("GPIO initialization failed\n");

        close(gpio_fd);
        return EXIT_FAILURE;
    }

    /* Initially all LEDs OFF */
    if (set_leds(LOW, LOW, LOW) != 0)
    {
        printf("GPIO output failed\n");
        close(gpio_fd);
        return EXIT_FAILURE;
    }

    sleep(2);

    while (1)
    {
        status = dht11_read(&temperature,
                            &humidity);

        if (status != 0)
        {
            printf("DHT11 reading failed: %d\n",
                   status);

            /* Switch off LEDs on sensor failure */
            if (set_leds(LOW, LOW, LOW) != 0)
                break;

            sleep(2);
            continue;
        }

        printf("\nTemperature : %.1f C\n",
               temperature);

        printf("Humidity    : %.1f %%\n",
               humidity);

        if (temperature < NORMAL_TEMP)
        {
            status = set_leds(HIGH, LOW, LOW);

            printf("Status: NORMAL\n");
            printf("GREEN LED ON\n");
        }
        else if (temperature < HIGH_TEMP)
        {
            status = set_leds(LOW, HIGH, LOW);

            printf("Status: MODERATE\n");
            printf("YELLOW LED ON\n");
        }
        else
        {
            status = set_leds(LOW, LOW, HIGH);

            printf("Status: EXTREME HEAT\n");
            printf("RED LED ON\n");
        }

        if (status != 0)
        {
            printf("GPIO output failed\n");
            break;
        }

        sleep(2);
    }

    /* Turn OFF all LEDs before exit */
    set_leds(LOW, LOW, LOW);

    close(gpio_fd);

    return EXIT_SUCCESS;
}
```

---


## Project Source Code Access

| **Item** | **Details** |
|---|---|
| GitHub Repository Link | [QNX-Temperature-Monitoring-System](https://github.com/EstherJ07/QNX-Temperature-Monitoring-System) |
| Branch | main |
| Folder with the source code | Root directory (`/`) |
| QR Code of the Repository | <img src=<img width="387" height="392" alt="image" src="https://github.com/user-attachments/assets/26e2087a-9617-4d12-9ca7-d346a890b153" /> width="120"> |

**Files in the repository**

| **File / Folder** | **Description** |
|---|---|
| main.c | Contains the Embedded C source code for temperature monitoring and LED control. |
| README.md | Contains the project description, requirements, architecture and implementation details. |
| qr_code.png | <img src=<img width="387" height="392" alt="image" src="https://github.com/user-attachments/assets/26e2087a-9617-4d12-9ca7-d346a890b153" /> width="120"> |

**Get the code**

```bash
git clone https://github.com/EstherJ07/QNX-Temperature-Monitoring-System.git
cd QNX-Temperature-Monitoring-System
```

**Build and run on QNX**

```bash
qcc -o temperature_monitor main.c
./temperature_monitor
```


## Sample Output

```text
Temperature Monitoring and Multi-Level Alert System

GPIO Resource Manager opened successfully.

Temperature: 28.0 C
Humidity: 65.0 %
Status: NORMAL
GREEN LED ON

Temperature: 35.0 C
Humidity: 68.0 %
Status: MODERATE
YELLOW LED ON

Temperature: 42.0 C
Humidity: 70.0 %
Status: EXTREME HEAT
RED LED ON
```

---

## Output

**Paste your project output below:**

1. Screenshot of the program execution in the QNX terminal.
2. Photograph of the Raspberry Pi 4 connected to the DHT11 sensor and three LEDs.
3. Photographs showing the green, yellow and red LED conditions, if available.

---

## Result

Thus, a QNX-based Temperature Monitoring and Multi-Level Alert System was developed using Embedded C on Raspberry Pi 4. The system reads temperature and humidity using the DHT11 sensor and controls three LEDs based on predefined temperature thresholds. QNX message passing and timing services are used for GPIO communication and sensor signal measurement.
