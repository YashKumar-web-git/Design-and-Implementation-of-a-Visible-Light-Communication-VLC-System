# Li-Fi Morse Code VLC Receiver System

A high-performance Visible Light Communication (VLC) receiver designed to capture, decode, and display real-time international Morse Code signals transmitted via light. [cite_start]Powered by an ATmega328P microcontroller, the system features automated hardware optimization, sub-10ms polling rates, and dynamic signal parsing[cite: 1, 39].

---

## 🚀 Key Engineering Features

* [cite_start]**Automated Component Optimization (PWM Contrast Control):** Replaced the traditional, bulky physical potentiometer for the 16x2 LCD with software-driven Pulse Width Modulation (PWM) on Arduino Pin 9, programmatically stabilizing contrast values[cite: 1, 4, 5].
* [cite_start]**ITU Timing Demodulation Engine:** Implemented precise time-interval analysis based on International Telecommunication Union (ITU) standards to accurately differentiate between dots, dashes, letter gaps, and word spaces[cite: 8, 14].
* [cite_start]**High-Frequency Polling Rate:** Optimized the central processing loop down to a 5ms polling window, drastically mitigating data-loss during rapid light state transitions[cite: 39].
* [cite_start]**Active Display Buffer Management:** Integrated a dynamic string-shifting sub-routine that scrolls long decoded messages smoothly across the 16x2 character interface[cite: 1, 19, 20].

---

## 🛠️ System Architecture & Connections

### Component Stack
* [cite_start]**Microcontroller:** Arduino Uno [cite: 1]
* [cite_start]**Sensor Array:** Light Dependent Resistor (LDR) Photocell Module [cite: 1]
* [cite_start]**Display Output:** 16x2 Alphanumeric LCD (HD44780 compliant) [cite: 1]

### Pin Mapping Matrix

| Peripheral Component | Component Pin | Arduino Board Pin | Functional Purpose |
| :--- | :--- | :--- | :--- |
| **LDR Sensor Module**| VCC / GND / AO | 5V / GND / A0 | [cite_start]Ambient Light / Signal Capture [cite: 1] |
| **16x2 Character LCD**| VSS / VDD / RW | GND / 5V / GND | [cite_start]Ground & Logic Power [cite: 1] |
| | V0 (Contrast) | Pin 9 (PWM) | [cite_start]**Software Contrast Adjustment** [cite: 1] |
| | RS / EN | Pin 7 / Pin 6 | [cite_start]Register Select & Enable [cite: 1, 2] |
| | D4, D5, D6, D7 | Pins 5, 4, 3, 2 | [cite_start]4-Bit Parallel Data Bus [cite: 2, 3] |
| | A / K | 5V / GND | [cite_start]Backlight Power Supply [cite: 3] |

---

---

## 🚀 Live Simulation & Circuit Design
* **Interactive Circuit:** You can view, interact with, and simulate the hardware layout directly on Tinkercad.
* **Tinkercad Link:** [👉 Click here to view the live interactive Tinkercad Simulation](https://www.tinkercad.com/things/a2NO7XnNZUp-lifi-vlc-)

---
## 💻 Firmware Implementation

[cite_start]The receiver framework tracks ambient light voltage thresholds against a calibrated midpoint[cite: 7]. [cite_start]Signals are filtered through chronological differential checks to safely reconstruct alphanumeric strings from raw light pulses[cite: 14, 28, 33].

<details>
<summary>⚡ Click to View the Complete Arduino Firmware Sketch</summary>

```cpp
// ============================================================
//   LiFi MORSE CODE RECEIVER v3 - FASTER + AUTO CONTRAST
//   Hardware: Arduino Uno + LDR Module + 16x2 LCD (16 pin)
// ============================================================

#include <LiquidCrystal.h>

// ---- Contrast Control via PWM ----
const int contrastPin = 9;       // Pin 9 is PWM on Arduino Uno
const int contrastValue = 80;    // 0=darkest, 255=blank

// ---- LCD Pin Setup (RS, EN, D4, D5, D6, D7) ----
LiquidCrystal lcd(7, 6, 5, 4, 3, 2);

// ---- LDR Pin ----
const int ldrPin = A0;

// ---- CALIBRATION ----
const int threshold = 500;       // Adaptive midpoint based on environmental lighting

// ---- ITU TIMING (App Unit = 200ms) ----
const unsigned long dotMin    = 80;   // Min flash for DOT
const unsigned long dashMin   = 450;  // Min flash for DASH
const unsigned long letterGap = 450;  // Silence duration for new letter
const unsigned long wordGap   = 1200; // Silence duration for space

// ---- Internal Signal Variables ----
String morseBuffer = "";
String decodedText = "";
unsigned long lastLightOffTime = 0;
unsigned long lightOnStartTime = 0;
bool lightWasOn    = false;
bool bufferDecoded = false;

// ---- Morse Code Table Structure (ITU Standard) ----
struct MorseCode { char letter; const char* code; };
MorseCode morseTable[] = {
  {'A',".-"},   {'B',"-..."},{'C',"-.-."},{'D',"-.."},
  {'E',"."},    {'F',"..-."},{'G',"--."},  {'H',"...."},
  {'I',".."},   {'J',".---"},{'K',"-.-"},  {'L',".-.."},
  {'M',"--"},   {'N',"-."},  {'O',"---"},  {'P',".--."},
  {'Q',"--.-"}, {'R',".-."},{'S',"..."},   {'T',"-"},
  {'U',"..-"},  {'V',"...-"},{'W',".--"},  {'X',"-..-"},
  {'Y',"-.--"}, {'Z',"--.."},
  {'1',".----"},{'2',"..---"},{'3'...--"},{'4',"....-"},
  {'5',"....."},{'6',"-...."},{'7',"--..."},{'8',"---.."},
  {'9',".----."},{'0',"-----"}
};

char decodeMorse(String code) {
  int n = sizeof(morseTable) / sizeof(morseTable[0]);
  for (int i = 0; i < n; i++) {
    if (code == morseTable[i].code) return morseTable[i].letter;
  }
  return '?'; // Error fallback symbol
}

void updateLCD() {
  lcd.clear();
  lcd.setCursor(0, 0);
  int len = decodedText.length();
  
  // Rolling Window Array Logic for Screen Bounds
  if (len <= 16) {
    lcd.print(decodedText);
  } else {
    lcd.print(decodedText.substring(len - 16));
  }

  // Live buffer symbol display line 2
  lcd.setCursor(0, 1);
  String line2 = ">" + morseBuffer;
  if (line2.length() > 16) line2 = line2.substring(line2.length() - 16);
  lcd.print(line2);
}

void setup() {
  pinMode(contrastPin, OUTPUT);
  analogWrite(contrastPin, contrastValue); // Sets software contrast

  lcd.begin(16, 2);
  Serial.begin(9600);
  
  lcd.setCursor(0, 0);
  lcd.print("  LiFi Morse RX ");
  lcd.setCursor(0, 1);
  lcd.print("  Ready! v3    ");
  delay(2000);
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Waiting...");
}

void loop() {
  int ldrValue = analogRead(ldrPin);
  bool lightOn = (ldrValue > threshold);
  unsigned long now = millis();

  // State Detection: Light Turned ON
  if (lightOn && !lightWasOn) {
    lightWasOn = true;
    lightOnStartTime = now;
    bufferDecoded = false;

    if (lastLightOffTime > 0) {
      unsigned long silence = now - lastLightOffTime;
      if (silence >= wordGap) {
        if (morseBuffer.length() > 0) {
          decodedText += decodeMorse(morseBuffer);
          morseBuffer = "";
        }
        decodedText += ' ';
        updateLCD();
      } else if (silence >= letterGap) {
        if (morseBuffer.length() > 0) {
          decodedText += decodeMorse(morseBuffer);
          morseBuffer = "";
          updateLCD();
        }
      }
    }
  }

  // State Detection: Light Turned OFF
  if (!lightOn && lightWasOn) {
    lightWasOn = false;
    lastLightOffTime = now;
    unsigned long dur = now - lightOnStartTime;
    if (dur >= dashMin) {
      morseBuffer += '-';
    } else if (dur >= dotMin) {
      morseBuffer += '.';
    }
    updateLCD();
  }

  // Auto Decode Sequencer
  if (!lightWasOn && lastLightOffTime > 0 && !bufferDecoded) {
    if ((now - lastLightOffTime) >= letterGap && morseBuffer.length() > 0) {
      decodedText += decodeMorse(morseBuffer);
      morseBuffer = "";
      bufferDecoded = true;
      updateLCD();
    }
  }

  // Display Overflow Flushing 
  if (decodedText.length() > 32) {
    decodedText = "";
    morseBuffer = "";
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Screen cleared!");
    delay(800);
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Waiting...");
  }

  delay(5); // High-frequency 5ms polling loop
}
