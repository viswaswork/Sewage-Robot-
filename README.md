# 🚀 Sewage Blockage Remover Robot (Arduino + Bluetooth Controlled)

## 🔧 Project Overview
A small working prototype of a **Sewage Blockage Remover Robot** that helps clear blockages inside pipelines using a mechanical brush.  
It’s controlled via **Bluetooth** using your smartphone and built with simple Arduino components.

---

## ⚙️ Components Used
| Component | Quantity | Description |
|------------|-----------|-------------|
| Arduino UNO | 1 | Main microcontroller |
| L298N Motor Driver | 1 | Controls 2 DC motors + brush |
| HC-05 Bluetooth Module | 1 | Wireless communication |
| DC Motors | 3 | 2 for wheels, 1 for brush |
| 9V Battery | 1 | Power source |
| Switch | 1 | Power on/off |
| Jumper Wires | – | For connections |

---

## 🔌 Circuit Connections

### L298N to Arduino
| L298N Pin | Arduino Pin | Description |
|------------|--------------|-------------|
| ENA | D5 | Left motor speed control |
| IN1 | D8 | Left motor direction |
| IN2 | D9 | Left motor direction |
| IN3 | D10 | Right motor direction |
| IN4 | D11 | Right motor direction |
| ENB | D6 | Right motor speed control |

### Bluetooth (HC-05) to Arduino
| HC-05 Pin | Arduino Pin | Description |
|------------|--------------|-------------|
| TX | D2 | Arduino RX |
| RX | D3 | Arduino TX |
| VCC | 5V | Power |
| GND | GND | Ground |

### Power Connections
| Connection | Details |
|-------------|----------|
| 9V Battery + | L298N +12V input |
| 9V Battery – | Common ground with Arduino and L298N |

---

## 🧠 Arduino Code

```cpp
#include <Arduino.h>

#define ENA 5
#define IN1 8
#define IN2 9
#define ENB 6
#define IN3 10
#define IN4 11
#define BRUSH 7

char cmd;

void setup() {
  pinMode(ENA, OUTPUT); pinMode(ENB, OUTPUT);
  pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT); pinMode(IN4, OUTPUT);
  pinMode(BRUSH, OUTPUT);
  Serial.begin(9600);
}

void forward()  { digitalWrite(IN1,HIGH); digitalWrite(IN2,LOW);  digitalWrite(IN3,HIGH); digitalWrite(IN4,LOW); }
void backward() { digitalWrite(IN1,LOW);  digitalWrite(IN2,HIGH); digitalWrite(IN3,LOW);  digitalWrite(IN4,HIGH); }
void left()     { digitalWrite(IN1,LOW);  digitalWrite(IN2,HIGH); digitalWrite(IN3,HIGH); digitalWrite(IN4,LOW); }
void right()    { digitalWrite(IN1,HIGH); digitalWrite(IN2,LOW);  digitalWrite(IN3,LOW);  digitalWrite(IN4,HIGH); }
void stopMotors(){digitalWrite(IN1,LOW);  digitalWrite(IN2,LOW);  digitalWrite(IN3,LOW);  digitalWrite(IN4,LOW); }

void loop() {
  if (Serial.available()) {
    cmd = Serial.read();
    switch (cmd) {
      case 'F': forward(); break;
      case 'B': backward(); break;
      case 'L': left(); break;
      case 'R': right(); break;
      case 'S': stopMotors(); break;
      case 'C':
        digitalWrite(BRUSH, HIGH);
        delay(4000);
        digitalWrite(BRUSH, LOW);
        break;
    }
  }
}
