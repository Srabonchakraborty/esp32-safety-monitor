# ESP32 safety monitor

ESP32 firmware that watches a room. It reads RFID cards, temperature, humidity and a flame sensor, and reports everything over the serial port. Written for Level 1 of FastRobox 1.0 at BUBT.

## How it works

Four FreeRTOS tasks share the two cores of the ESP32, so a slow sensor does not hold up the rest.

| Task | Core | What it does |
| --- | --- | --- |
| Heartbeat | 0 | Blinks the light twice a second: green when all is well, magenta when a sensor is missing |
| Serial commands | 0 | Prints a status line every second and answers commands |
| Sensors | 1 | Checks the flame sensor every 100 ms and the DHT11 every 5 seconds |
| RFID | 1 | Checks for a card every 200 ms and prints its number |

## Safety features

- **Watchdog.** If the command task stops responding for 8 seconds, the board restarts and prints the reason.
- **Unplugged sensors.** A disconnected DHT11 or RFID reader is reported, and so is its return.
- **Flame at start-up.** If there is a flame when the board starts, the door relay is unlocked.

## Commands

Open the Serial Monitor at 115200 baud.

| Command | What it does |
| --- | --- |
| `health` | Shows uptime, free memory, sensors and the door |
| `tasks` | Shows each task, its core and its free stack |
| `hang` | Freezes the command task on purpose, to test the watchdog |

## Pins

| Part | Pins |
| --- | --- |
| RGB light, common cathode | Red 25, green 26, blue 27 |
| Door relay | 32 |
| DHT11 | 4 |
| Flame sensor, LOW when it sees a flame | 34 |
| RC522 RFID reader | SDA 5, RST 22, SCK 18, MISO 19, MOSI 23 |

## How to build it

1. In the Arduino IDE, install the **esp32** boards package, version 2.x. Version 3 changed `esp_task_wdt_init()`, so this code does not build there yet.
2. Install the libraries **MFRC522**, **DHT sensor library** and **Adafruit Unified Sensor**.
3. Open [`fastrobox.ino`](fastrobox.ino), choose your ESP32 board and upload.

## Still to do

- Open the door when a flame appears later. The relay is now set only at start-up.
- Tell a held card from a tap. The code halts the card after each read, so a card left on the reader counts as a tap.
