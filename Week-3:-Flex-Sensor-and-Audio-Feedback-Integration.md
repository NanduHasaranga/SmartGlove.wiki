# Week 3: Flex Sensor and Audio Feedback Integration

## Hardware Setup

In Week 3, I focused on setting up the actual hardware for the SmartGlove project. The hardware setup involved the following components:

- **Breadboard**: Used for prototyping and connecting the components.
- **Flex Sensor**: Measures finger flexion by changing resistance.
- **33kΩ Resistor**: Used in a voltage divider circuit with the flex sensor to scale its resistance to an appropriate voltage range for the ESP32 analog input.
- **ESP32 Board**: The microcontroller used to read the sensor data and communicate with the Python script.

### Resistor Calculation

The flex sensor's resistance varies between approximately 20kΩ and 54kΩ. To determine the optimal resistor for the voltage divider circuit, I calculated that a 33kΩ resistor would provide suitable voltage levels for accurate sensor readings. 

### Circuit Diagram

![Demo1](https://github.com/user-attachments/assets/d285d975-33f3-4b08-91d2-e72efba462ae)

![Circuit Diagram](path/to/circuit_diagram.png) 

### Connections

- **Flex Sensor**: Connected to the analog pin (34) of the ESP32.
- **33kΩ Resistor**: Connected in series with the flex sensor to form a voltage divider circuit.
- **Breadboard**: Used for connecting the ESP32, resistor, and flex sensor.

## Software Development

### Arduino Code

The Arduino code runs on the ESP32 and reads the analog value from the flex sensor. The code is designed to output the sensor values to the Serial Monitor for debugging and testing.

```cpp
#include <Arduino.h>

int flexPin = 34;  // Analog pin where the sensor is connected
int flexValue;

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
}

void loop() {
  flexValue = analogRead(flexPin);
  Serial.println(flexValue);  // Print the sensor value to the Serial Monitor
  delay(100);
}

```

**Code Explanation:**
- `flexPin` is set to the analog pin where the flex sensor is connected.
- `Serial.begin(115200);` initializes serial communication at 115200 baud rate.
- `analogReadResolution(12);` sets the ADC resolution to 12 bits.
- In the `loop()`, the sensor value is read and printed to the Serial Monitor every 100 milliseconds.

### Python Code

The Python code communicates with the ESP32 over a serial connection to read the analog values and play an audio file when the value is below a certain threshold.

```python
import serial
import pygame
import time

# Initialize pygame mixer for MP3 playback
pygame.mixer.init()

# Load the MP3 file
pygame.mixer.music.load('src/SoundTrack/hello.mp3')

# Open serial connection with ESP32 (Adjust 'COM3' to your serial port)
ser = serial.Serial('COM3', 115200, timeout=1)

# Variable to track whether the sound is playing
is_playing = False

while True:
    try:
        # Read serial data from ESP32
        if ser.in_waiting > 0:
            analog_value = ser.readline().decode('utf-8').strip()
            if analog_value.isdigit():
                analog_value = int(analog_value)

                print(f"Analog Value: {analog_value}")

                # Check if the analog value is smaller than 1000 and the track is not already playing
                if analog_value < 1000 and not pygame.mixer.music.get_busy():
                    # Play the sound if it's not already playing
                    pygame.mixer.music.play()
                    is_playing = True  # Mark as playing

        # Check if the music finished playing
        if is_playing and not pygame.mixer.music.get_busy():
            # Sound finished, mark it as stopped
            is_playing = False

        time.sleep(0.1)  # Add a short delay for stability
    except KeyboardInterrupt:
        break

# Stop the music and close the serial connection
pygame.mixer.music.stop()
ser.close()

```

**Code Explanation:**
- Initializes the pygame mixer for audio playback.
- Opens a serial connection to the ESP32 (adjust 'COM3' to your serial port).
- Continuously reads analog values from the ESP32.
- Plays an audio file when the analog value is below 1000 and no other audio is currently playing.
- Includes a delay to ensure stability.

## Test Circuit

The primary goal of this test circuit was to validate the basic functionality of the SmartGlove. The circuit was assembled to understand how the flex sensor data translates into audio feedback.

### Results

The test circuit successfully demonstrated the following:
- Accurate reading of the flex sensor values by the ESP32.
- Correct triggering of audio playback based on the sensor values.

**Next Steps:**
- Refine the gesture recognition algorithm.
- Enhance the hardware setup for better accuracy and robustness.
- Integrate additional features and sensors as planned.

