# SmartGlove Project - Week 1: Microcontroller and Machine Learning Model Research

In the first week of the SmartGlove project, I focused on researching the appropriate microcontroller and machine learning (ML) model. The goal was to select a microcontroller that could efficiently handle gesture recognition while being cost-effective and powerful enough for the required computations.

## Microcontroller Selection: **ESP32**
After evaluating several options, I decided to use the **ESP32** microcontroller. The ESP32 is known for its **dual-core processing**, built-in **Wi-Fi and Bluetooth capabilities**, and its ability to run machine learning models on edge devices. The ESP32’s compact size and low power consumption make it ideal for wearable devices like the SmartGlove, where real-time processing and energy efficiency are crucial.

Another key factor for selecting the ESP32 was its affordability, priced at **LKR 1,500**, making it an excellent option for this project without compromising on performance.

![ESP32](https://github.com/user-attachments/assets/5f861c8b-3c01-4997-b798-b858e388d406)
<img src="https://github.com/user-attachments/assets/5f861c8b-3c01-4997-b798-b858e388d406" alt="ESP32" width="300"/>

## Machine Learning Model Selection: **TensorFlow Lite**
For the machine learning component of the project, I explored several options and ultimately selected **TensorFlow Lite**. TensorFlow Lite is a lightweight version of TensorFlow, designed specifically for running on resource-constrained devices like microcontrollers. Its ability to provide **low-latency** and **efficient inference** makes it perfect for real-time gesture recognition.

By using TensorFlow Lite, the gesture recognition model can be trained and deployed directly on the ESP32, ensuring smooth and accurate real-time hand gesture detection.

![TensorflowLite](https://github.com/user-attachments/assets/d36e9aaf-4f86-4fc8-a849-c051938288af)

## Flex Sensors
The core input mechanism for the SmartGlove is a set of **flex sensors**. These sensors vary their resistance based on how much they are bent, making them ideal for detecting finger movements. Each finger will have one flex sensor attached, allowing the glove to capture and process hand gestures accurately.

For the SmartGlove, **5 flex sensors** will be used to cover all five fingers. Each flex sensor costs **LKR 2,750**, bringing the total cost for the sensors to **LKR 13,750**.

![flexSensor](https://github.com/user-attachments/assets/3f3636d5-9738-4edd-9c76-0499cd342aef)
![SmartGlove](https://github.com/user-attachments/assets/bd44e7c4-2649-41a8-a0f1-8988e2108d79)

## Summary
During Week 1, I successfully identified the following key components for the SmartGlove:
- **ESP32 microcontroller** for processing the gesture recognition, priced at **LKR 1,500**.
- **TensorFlow Lite** for training and deploying the gesture recognition model.
- **5 flex sensors** for capturing finger movements, with a total cost of **LKR 13,750**.

These components were chosen for their suitability in real-time processing, energy efficiency, and cost-effectiveness for the SmartGlove project.
