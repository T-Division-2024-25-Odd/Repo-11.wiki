CODE
---

// Define motor driver pins

const int irSensorPin = 12;

const int trigPin = 13;

const int echoPin = 14;


// Motor definitions

const int motorPinSmall1 = 3;  // Motor 1 IN1


const int motorPinSmall2 = 4;  // Motor 1 IN2

const int enablePinSmall = 5;  // Motor 1 ENA



const int motorPinLarge1 = 6;  // Motor 2 IN1

const int motorPinLarge2 = 7;  // Motor 2 IN2

const int enablePinLarge = 8;  // Motor 2 ENA


const int motorPinThird1 = 9;  // Motor 3 IN1

const int motorPinThird2 = 10; // Motor 3 IN2

const int enablePinThird = 11; // Motor 3 ENA


// Distance thresholds for detection in cm

const int smallObjectThreshold = 10;

const int largeObjectThreshold = 20;


void setup() {

  // Setup motor control pins

  pinMode(motorPinSmall1, OUTPUT);

  pinMode(motorPinSmall2, OUTPUT);

  pinMode(enablePinSmall, OUTPUT);


  pinMode(motorPinLarge1, OUTPUT);

  pinMode(motorPinLarge2, OUTPUT);

  pinMode(enablePinLarge, OUTPUT);


  pinMode(motorPinThird1, OUTPUT);

  pinMode(motorPinThird2, OUTPUT);

  pinMode(enablePinThird, OUTPUT);


  // Setup sensor pins

  pinMode(trigPin, OUTPUT);

  pinMode(echoPin, INPUT);

  pinMode(irSensorPin, INPUT);


  // Initialize serial communication

  Serial.begin(9600);

}


void loop() {

  // Check the ultrasonic sensor distance

  controlMotorsBasedOnDistance();

  
  // Check the IR sensor value

  int irValue = digitalRead(irSensorPin);

  if (irValue == HIGH) {

    // IR sensor detects a ball, activate Motor 3

    moveMotorThird(255);

    Serial.println("Ball detected by IR sensor! Activating Motor 3.");

  } else {

    // Stop Motor 3 if the IR sensor doesn't detect

    stopMotorThird();

  }

  
  // Small delay for stability

  delay(100);

}


void controlMotorsBasedOnDistance() {

  // Measure the distance through the ultrasonic sensor

  long duration = getUltrasonicReading();

  long distance = duration * 0.034 / 2;

  
  Serial.print("Distance: ");

  Serial.print(distance);

  Serial.println(" cm");


  if (distance < smallObjectThreshold) {

    moveMotorSmall(255); // Activate Motor 1 for small ball

    stopMotorLarge();

    Serial.println("Small object detected! Activating Motor 1.");

  } else if (distance < largeObjectThreshold) {

    moveMotorLarge(255); // Activate Motor 2 for large ball

    stopMotorSmall();

    Serial.println("Large object detected! Activating Motor 2.");

  } else {

    stopMotorSmall();

    stopMotorLarge();

    Serial.println("No object detected. Motors stopped.");

  }

}


long getUltrasonicReading() {

  // Clear the trigPin

  digitalWrite(trigPin, LOW);

  delayMicroseconds(2);

  
  // Trigger the sensor

  digitalWrite(trigPin, HIGH);

  delayMicroseconds(10);

  digitalWrite(trigPin, LOW);


  // Read the echo pin

  return pulseIn(echoPin, HIGH);

}


void moveMotorSmall(int speed) {

  digitalWrite(motorPinSmall1, HIGH);

  digitalWrite(motorPinSmall2, LOW);

  analogWrite(enablePinSmall, speed);

}


void stopMotorSmall() {

  digitalWrite(motorPinSmall1, LOW);

  digitalWrite(motorPinSmall2, LOW);

  analogWrite(enablePinSmall, 0);

}


void moveMotorLarge(int speed) {

  digitalWrite(motorPinLarge1, HIGH);

  digitalWrite(motorPinLarge2, LOW);

  analogWrite(enablePinLarge, speed);

}


void stopMotorLarge() {

  digitalWrite(motorPinLarge1, LOW);

  digitalWrite(motorPinLarge2, LOW);

  analogWrite(enablePinLarge, 0);

}


void moveMotorThird(int speed) {

  digitalWrite(motorPinThird1, HIGH);

  digitalWrite(motorPinThird2, LOW);

  analogWrite(enablePinThird, speed);

}


void stopMotorThird() {

  digitalWrite(motorPinThird1, LOW);

  digitalWrite(motorPinThird2, LOW);

  analogWrite(enablePinThird, 0);

}