# Arduino Uno Firmware

## Purpose

The firmware reads the analog signal from an LM393 sound sensor module and detects loud sound events, such as hand claps. When the signal exceeds the detection threshold and at least 300 ms have elapsed since the previous trigger, the Arduino toggles its built-in LED and sends a `CLAP` command to the computer via USB serial communication.

## Pin Configuration

| Sound sensor | Arduino Uno | Function |
| --- | --- | --- |
| VCC | 5V | Power supply |
| GND | GND | Common ground |
| A0 | A0 | Analog signal input |
| D0 | D2 | Digital signal input for monitoring |

## Firmware Logic

### `setup()`

1. Initializes serial communication at 115200 baud.
2. Configures pin D2 as an input for the digital signal from the sensor.
3. Configures the built-in LED pin (`LED_BUILTIN`) as an output.

### `loop()`

1. Reads the analog signal from A0 using `analogRead()` and stores it in `analogValue`.
2. Checks whether `analogValue` exceeds `threshold` and at least 300 ms have elapsed since the previous trigger.
3. If both conditions are met, toggles the LED state and updates the built-in LED.
4. Stores the current time in `lastClapTime` and sends the `CLAP` command via the serial port.
5. Reads the digital signal from D2 and transmits both analog and digital values for monitoring.

## Configuration and Variables

| Parameter | Initial value | Description |
| --- | --- | --- |
| `threshold` | 535 | Experimentally selected analog detection threshold (ADC range: 0–1023). |
| `ledState` | `false` | Stores the current LED state. |
| `lastClapTime` | 0 | Stores the time of the last detected sound event in milliseconds. |
| Minimum trigger interval | 300 ms | Limits repeated triggers. |
| Serial baud rate | 115200 | Communication speed between the Arduino and the computer. |

## Upload Instructions

1. Connect the Arduino Uno to the computer using a USB cable.
2. Open `sound_sensor.ino` in Arduino IDE. If needed, place it in a folder named `sound_sensor`.
3. Select Arduino Uno and the corresponding serial port.
4. Click **Upload** and wait for the upload to finish.
5. Close the Serial Monitor and Serial Plotter before running the Python application.

## Limitations

The current algorithm detects sound levels above a threshold rather than identifying claps specifically. Other loud sounds may also trigger the firmware, and sustained loud sounds can trigger it again after the 300 ms interval.
