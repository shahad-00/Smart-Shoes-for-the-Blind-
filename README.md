![Smart Shoes for the Blind](assets/banner.svg)

![Arduino Uno](https://img.shields.io/badge/Arduino_Uno-2f7a4f?style=for-the-badge&logo=arduino&logoColor=white) ![C/C++](https://img.shields.io/badge/C/C++-2f7a4f?style=for-the-badge&logo=cplusplus&logoColor=white) ![HC-SR04](https://img.shields.io/badge/HC--SR04-2f7a4f?style=for-the-badge) ![Assistive Tech](https://img.shields.io/badge/Assistive_Tech-2f7a4f?style=for-the-badge)

**Contents:** [Overview](#overview) · [Objectives](#objectives) · [Hardware Components](#hardware-components) · [Software and Tools](#software-and-tools) · [How It Works](#how-it-works) · [Arduino Code](#arduino-code) · [Prototype Demonstration](#prototype-demonstration) · [Conclusion](#conclusion) · [Reference](#reference)

<a name="overview"></a>

![Overview](assets/header-overview.svg)

An Arduino-based smart shoe prototype designed to detect nearby obstacles and provide audible alerts for blind and visually impaired users.

An ultrasonic sensor measures the distance to nearby objects, while a buzzer warns the user when an obstacle is within the detection range.

<a name="objectives"></a>

![Objectives](assets/header-objectives.svg)

- Build a wearable obstacle-detection prototype.
- Measure the distance to nearby objects using an ultrasonic sensor.
- Provide audible warnings that become more frequent as obstacles get closer.
- Explore embedded systems in assistive technology.

<a name="hardware-components"></a>

![Hardware Components](assets/header-hardware-components.svg)

### Arduino Uno

Processes sensor readings and controls the audible alerts.

<img width="637" height="356" alt="Screenshot 2026-10-20 183711" src="https://github.com/user-attachments/assets/93684759-7e58-41fb-9cab-96bf9f4c700d" />


### Battery

Provides power to the prototype.

<img width="638" height="365" alt="Screenshot 2026-10-20 183722" src="https://github.com/user-attachments/assets/feec94ed-ad81-433a-ba80-edd3b92052ff" />


### HC-SR04 Ultrasonic Sensor

Measures distance using ultrasonic pulses and their returning echoes.

<img width="772" height="433" alt="Screenshot 2026-10-20 183740" src="https://github.com/user-attachments/assets/8ca3f08b-f817-4669-a8fb-32c2a87541e6" />


### Buzzer

Produces audible warnings when nearby obstacles are detected.

<img width="518" height="297" alt="Screenshot 2026-10-20 183803" src="https://github.com/user-attachments/assets/283c3b8c-440c-4445-a072-62699ee71d3d" />


### Power Switch

A power switch was included but did not function in the assembled prototype. The prototype remained active while connected to power.

<img width="595" height="331" alt="Screenshot 2026-10-20 183753" src="https://github.com/user-attachments/assets/8e02173d-46b0-439f-bdb1-36e2aa915544" />


<a name="software-and-tools"></a>

![Software and Tools](assets/header-software-and-tools.svg)

- Arduino IDE
- Arduino programming language (C/C++)
- Serial Monitor

<a name="how-it-works"></a>

![How It Works](assets/header-how-it-works.svg)

1. The Arduino sends a trigger pulse to the ultrasonic sensor.
2. The sensor returns an echo signal.
3. The program converts the echo duration into a distance in centimeters.
4. If the distance is greater than 0 cm and no more than 100 cm, the alert outputs are activated.
5. The pause between alerts becomes shorter as the obstacle gets closer.
6. Distance readings are displayed in the Serial Monitor.

<a name="arduino-code"></a>

![Arduino Code](assets/header-arduino-code.svg)

The full sketch is also saved as [`src/smart_shoes.ino`](src/smart_shoes.ino). The following sketch reads one ultrasonic sensor and controls two alert outputs. It is the available project sketch; it has not been confirmed as the exact version used in the prototype demonstration.

### Pin Assignments

| Connection | Arduino Pin |
| --- | --- |
| Ultrasonic Trigger | A4 |
| Ultrasonic Echo | A5 |
| Alert Output 1 | 13 |
| Alert Output 2 | 9 |

```cpp
const int pingTrigPin = A4;
const int pingEchoPin = A5;

int buz = 13;
int buz1 = 9;

void setup() {
  Serial.begin(9600);

  pinMode(buz, OUTPUT);
  pinMode(buz1, OUTPUT);
}

void loop() {
  long duration, cm;

  pinMode(pingTrigPin, OUTPUT);
  digitalWrite(pingTrigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(pingTrigPin, HIGH);
  delayMicroseconds(5);
  digitalWrite(pingTrigPin, LOW);

  pinMode(pingEchoPin, INPUT);
  duration = pulseIn(pingEchoPin, HIGH);

  cm = microsecondsToCentimeters(duration);

  if (cm <= 100 && cm > 0) {
    int d = map(cm, 1, 100, 20, 2000);

    digitalWrite(buz, HIGH);
    digitalWrite(buz1, HIGH);
    delay(50);

    digitalWrite(buz, LOW);
    digitalWrite(buz1, LOW);
    delay(d);
  }

  Serial.print(cm);
  Serial.print("cm");
  Serial.println();

  delay(40);
}

long microsecondsToCentimeters(long microseconds) {
  return microseconds / 29 / 2;
}
```

### Code Explanation

- The trigger pin sends a short pulse to start a distance measurement.
- pulseIn measures the duration of the returning echo.
- microsecondsToCentimeters converts the measured duration into centimeters.
- The alert threshold is 100 cm.
- map adjusts the pause between alerts according to distance.
- The Serial Monitor displays distance readings at 9600 baud.

<a name="prototype-demonstration"></a>

![Prototype Demonstration](assets/header-prototype-demonstration.svg)


https://github.com/user-attachments/assets/636531bc-b5ef-40e0-af2a-e8acaee52924



<a name="conclusion"></a>

![Conclusion](assets/header-conclusion.svg)

The goal of this project was to build a smart shoe prototype that combines distance sensing and audible alerts, demonstrating a practical application of Arduino in assistive technology.

<a name="reference"></a>

![Reference](assets/header-reference.svg)

[Smart Shoes Tutorial](https://youtu.be/qIQvXeuyjlo?si=hLHQ3iM1qagm8LYr)

![footer](assets/footer.svg)
