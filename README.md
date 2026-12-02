# DESIGN-AND-IMPLEMENTALION-OF-AN-ESP32-BASED-SMART-DUSTBIN
This project presents the design and implementation of an ESP32-based smart dustbin developed to provide automatic lid operation, waste-level monitoring, local information display, audible user indication, and IoT cloud monitoring.
#include <WiFi.h>
#include <Wire.h>
#include <Vwire.h>
#include <ESP32Servo.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// WiFi Configuration
const char* WIFI_SSID = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";

// VWire Configuration
const char* VWIRE_AUTH_TOKEN = "YOUR_VWIRE_AUTH_TOKEN";
const char* VWIRE_DEVICE_ID = "YOUR_VWIRE_DEVICE_ID";

// Pin Configuration
#define PERSON_TRIG_PIN 5
#define PERSON_ECHO_PIN 18

#define WASTE_TRIG_PIN 19
#define WASTE_ECHO_PIN 23

#define SERVO_PIN 13
#define BUZZER_PIN 25
#define LED_PIN 2
#define BATTERY_PIN 34

// OLED Configuration
#define OLED_SDA 21
#define OLED_SCL 22
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_ADDRESS 0x3C

Adafruit_SSD1306 display(
  SCREEN_WIDTH,
  SCREEN_HEIGHT,
  &Wire,
  -1
);

Servo lidServo;

// System Configuration
#define DETECTION_DISTANCE 30
#define BIN_EMPTY_DISTANCE 30.0
#define BIN_FULL_DISTANCE 5.0
#define FULL_THRESHOLD 90

#define LID_OPEN_ANGLE 90
#define LID_CLOSED_ANGLE 0

bool lidOpen = false;
bool personNearby = false;
bool binFull = false;

unsigned long lidTimer = 0;

int fillLevel = 0;
int batteryLevel = 0;

// Read ultrasonic sensor
float readDistance(int trigPin, int echoPin) {

  digitalWrite(trigPin, LOW);
  delayMicroseconds(3);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);

  digitalWrite(trigPin, LOW);

  unsigned long duration =
    pulseIn(echoPin, HIGH, 30000);

  if (duration == 0)
    return -1;

  return duration * 0.0343 / 2;
}

// Calculate waste level
int calculateFillLevel(float distance) {

  float percentage =
    ((BIN_EMPTY_DISTANCE - distance) /
    (BIN_EMPTY_DISTANCE - BIN_FULL_DISTANCE)) * 100;

  percentage = constrain(percentage, 0, 100);

  return round(percentage);
}

// Battery monitoring
int readBatteryLevel() {

  int sensorValue = analogRead(BATTERY_PIN);

  float voltage =
    (sensorValue / 4095.0) * 3.3 * 2.0;

  float percentage =
    ((voltage - 3.3) / (4.2 - 3.3)) * 100;

  return constrain(round(percentage), 0, 100);
}

// Buzzer indication
void beepTwice() {

  for (int i = 0; i < 2; i++) {

    tone(BUZZER_PIN, 2000, 120);
    delay(170);

    noTone(BUZZER_PIN);
    delay(100);
  }
}

// Open dustbin lid
void openLid() {

  if (binFull || lidOpen)
    return;

  lidServo.write(LID_OPEN_ANGLE);

  lidOpen = true;
  lidTimer = millis();
}

// Close dustbin lid
void closeLid() {

  if (lidOpen &&
      millis() - lidTimer >= 3000) {

    lidServo.write(LID_CLOSED_ANGLE);

    lidOpen = false;
  }
}

// OLED Display
void updateDisplay() {

  display.clearDisplay();

  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  display.setCursor(0, 0);
  display.println("ESP32 SMART DUSTBIN");

  display.setCursor(0, 14);
  display.print("Waste Level: ");
  display.print(fillLevel);
  display.println("%");

  display.setCursor(0, 27);
  display.print("Battery: ");
  display.print(batteryLevel);
  display.println("%");

  display.setCursor(0, 40);

  if (binFull)
    display.println("WARNING: BIN FULL");

  else if (personNearby)
    display.println("Person Nearby");

  else
    display.println("No Person Detected");

  display.setCursor(0, 53);
  display.print("Lid: ");
  display.println(lidOpen ? "OPEN" : "CLOSED");

  display.display();
}

// Send information to VWire
void sendCloudData() {

  if (!Vwire.connected())
    return;

  Vwire.virtualSend(V0, fillLevel);
  Vwire.virtualSend(V1, batteryLevel);
  Vwire.virtualSend(V2, personNearby);
  Vwire.virtualSend(V3, binFull);
  Vwire.virtualSend(V4, lidOpen);
}

// Setup
void setup() {

  Serial.begin(115200);

  pinMode(PERSON_TRIG_PIN, OUTPUT);
  pinMode(PERSON_ECHO_PIN, INPUT);

  pinMode(WASTE_TRIG_PIN, OUTPUT);
  pinMode(WASTE_ECHO_PIN, INPUT);

  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(LED_PIN, OUTPUT);

  digitalWrite(LED_PIN, LOW);

  analogReadResolution(12);
  analogSetPinAttenuation(BATTERY_PIN, ADC_11db);

  // Initialize OLED
  Wire.begin(OLED_SDA, OLED_SCL);

  display.begin(
    SSD1306_SWITCHCAPVCC,
    OLED_ADDRESS
  );

  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  display.setCursor(0, 0);
  display.println("SMART DUSTBIN");
  display.println("Initializing...");

  display.display();

  // Initialize servo
  lidServo.setPeriodHertz(50);

  lidServo.attach(SERVO_PIN, 500, 2400);

  lidServo.write(LID_CLOSED_ANGLE);

  // Connect WiFi
  WiFi.mode(WIFI_STA);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  unsigned long startTime = millis();

  while (
    WiFi.status() != WL_CONNECTED &&
    millis() - startTime < 20000
  ) {

    delay(300);
    Serial.print(".");
  }

  if (WiFi.status() == WL_CONNECTED) {

    digitalWrite(LED_PIN, HIGH);

    Serial.println("WiFi Connected");
  }

  // Initialize VWire
  Vwire.config(VWIRE_AUTH_TOKEN);

  Vwire.setDeviceId(VWIRE_DEVICE_ID);

  if (WiFi.status() == WL_CONNECTED) {
    Vwire.begin(WIFI_SSID, WIFI_PASSWORD);
  }
}

// Main Loop
void loop() {

  Vwire.run();

  closeLid();

  float personDistance =
    readDistance(
      PERSON_TRIG_PIN,
      PERSON_ECHO_PIN
    );

  float wasteDistance =
    readDistance(
      WASTE_TRIG_PIN,
      WASTE_ECHO_PIN
    );

  bool detected =
    personDistance > 0 &&
    personDistance <= DETECTION_DISTANCE;

  // Detect approaching person
  if (detected && !personNearby) {

    beepTwice();

    if (!binFull)
      openLid();
  }

  personNearby = detected;

  // Calculate waste level
  if (wasteDistance > 0) {

    fillLevel =
      calculateFillLevel(wasteDistance);
  }

  // Check bin capacity
  binFull = fillLevel >= FULL_THRESHOLD;

  // Read battery
  batteryLevel = readBatteryLevel();

  // Close lid if bin becomes full
  if (binFull && lidOpen) {

    lidServo.write(LID_CLOSED_ANGLE);

    lidOpen = false;
  }

  // Update OLED
  updateDisplay();

  // Update VWire dashboard
  sendCloudData();

  delay(500);
}
