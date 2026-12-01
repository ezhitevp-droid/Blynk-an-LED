# 💡 LED Blinking Using Arduino

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Arduino-00979D?style=for-the-badge&logo=arduino" />
  <img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Beginner-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

## 📌 Project Description

**LED Blinking Using Arduino** is a basic electronics project that demonstrates how to control an LED using a microcontroller and simple programming instructions.

In this project, an LED is programmed to turn ON and OFF continuously at a predefined time interval using Arduino digital output pins.

This project is one of the fundamental experiments in electronics and embedded systems, helping beginners understand the interaction between hardware and software.

## 🎯 Objectives

- Understand the fundamentals of Arduino programming.
- Learn digital output control.
- Understand GPIO pin functionality.
- Interface an LED with a microcontroller.
- Learn the use of `pinMode()`, `digitalWrite()`, and `delay()`.
- Develop practical hardware and programming skills.

## 🛠️ Components Required

| Component | Quantity | Description |
|---|---:|---|
| Arduino UNO | 1 | Microcontroller board |
| LED | 1 | Light-emitting diode |
| 220Ω Resistor | 1 | Limits LED current |
| Breadboard | 1 | Circuit assembly |
| Jumper Wires | Several | Electrical connections |
| USB Cable | 1 | Programming and power supply |

## 💻 Technologies Used

- **Arduino UNO**
- **Arduino IDE**
- **Embedded C/C++**
- **Basic Electronics**
- **Digital Output Control**

## 🔌 Circuit Connections

| LED Terminal | Connection |
|---|---|
| Anode (+) | Arduino Digital Pin 13 |
| Cathode (-) | GND |

> 💡 If you use an external LED, connect a 220Ω resistor in series to limit the current and protect the LED.

### Circuit Connection

```text
Arduino UNO

Digital Pin 13 ─── 220Ω Resistor ─── LED Anode (+)
                                       LED Cathode (-)
                                              │
                                              GND
```

## ⚙️ Working Principle

1. The Arduino initializes Digital Pin 13 as an output.
2. The Arduino sends a HIGH signal to the pin, turning the LED ON.
3. The program waits for 1 second using the `delay()` function.
4. The Arduino sends a LOW signal, turning the LED OFF.
5. The program waits for another 1 second.
6. The process repeats continuously inside the `loop()` function.

This creates a continuous blinking effect.

## 🧑‍💻 Arduino Code

```cpp
// LED Blinking Using Arduino

int ledPin = 13;

void setup() {
  // Configure LED pin as output
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // Turn LED ON
  digitalWrite(ledPin, HIGH);
  delay(1000);

  // Turn LED OFF
  digitalWrite(ledPin, LOW);
  delay(1000);
}
```

### 📝 Code Explanation

| Function | Purpose |
|---|---|
| `pinMode()` | Configures the pin as input or output |
| `digitalWrite()` | Sets the output pin HIGH or LOW |
| `delay(1000)` | Pauses the program for 1 second |
| `setup()` | Executes once when the Arduino starts |
| `loop()` | Repeats continuously |

## 📷 Circuit Diagram

Upload your circuit diagram or hardware project photograph to the repository.

```md
![LED Blinking Circuit](images/led-blinking-circuit.jpg)
```

*Replace the image path above with the actual image uploaded to your repository.*

## 📊 Output

The LED continuously blinks with a 1-second ON time and a 1-second OFF time.

| LED State | Duration |
|---|---|
| ON 💡 | 1 Second |
| OFF | 1 Second |

**Expected Result:** The LED blinks continuously at equal intervals as long as the Arduino is powered.

## 🌍 Applications

- Electronic indicator lights
- Device status indicators
- Digital output testing
- Embedded systems experiments
- Basic automation systems
- Signaling systems
- Hardware troubleshooting

## 📚 Learning Outcomes

Through this project, I learned:

- Basics of Arduino programming.
- Digital output control.
- GPIO pin configuration.
- LED interfacing techniques.
- Current limiting resistor usage.
- Timing control using `delay()`.
- Basic Embedded C/C++ programming.
- Hardware-software interaction.
- Circuit assembly and troubleshooting.

## 🚀 Future Improvements

- Change the LED blinking speed.
- Control multiple LEDs.
- Create different blinking patterns.
- Implement traffic light simulation.
- Control LED blinking using a push button.
- Integrate sensors for automatic LED control.
- Implement non-blocking timing using `millis()`.

## 📁 Project Structure

```text
LED-Blinking-Using-Arduino/
│
├── README.md
├── LED_Blinking.ino
│
└── images/
    └── led-blinking-circuit.jpg
```

## 👨‍💻 Author

**Your Name**

🎓 Electronics / Embedded Systems Enthusiast

- GitHub: [Your GitHub Profile](https://github.com/your-username)
- LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/in/your-profile/)

## 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and personal purposes.

---

## ⭐ Conclusion

This LED blinking project represents my first step in understanding microcontroller programming and electronics interfacing. Through this hands-on experiment, I gained practical knowledge of digital output control and basic Arduino programming.

**Small projects build the foundation for bigger innovations! 🚀**

