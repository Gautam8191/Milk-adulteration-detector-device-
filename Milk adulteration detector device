#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include "Adafruit_TCS34725.h"

// 0.91" OLED Display Settings (128x32)
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32
#define OLED_RESET -1
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

// ESP32-C3 I2C & Analog Sensor Pins
#define I2C_SDA 8
#define I2C_SCL 9
#define PH_PIN 2        // PH4502C Analog Output (ADC)
#define TDS_PIN 3       // TDS Conductivity Sensor Analog Output (ADC)
#define TURBIDITY_PIN 4 // TSW-30 Turbidity Sensor Analog Output (ADC)

// TCS34725 Color Sensor Object
Adafruit_TCS34725 tcs = Adafruit_TCS34725(TCS34725_INTEGRATIONTIME_50MS, TCS34725_GAIN_4X);

// Calibration Offset (असली टेस्टिंग के हिसाब से एडजस्ट करें)
float phOffset = 0.00;

void setup() {
  Serial.begin(115200);
  
  // ESP32-C3 के लिए I2C शुरू करें
  Wire.begin(I2C_SDA, I2C_SCL);

  // OLED डिस्प्ले इनिशियलाइज़ करें
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("OLED allocation failed"));
    for (;;);
  }
  
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 5);
  display.println(F("SAFE MILK DETECTOR"));
  display.setCursor(0, 18);
  display.println(F("Initializing..."));
  display.display();

  // TCS34725 Color Sensor चेक करें
  if (!tcs.begin()) {
    Serial.println("TCS34725 sensor not found!");
    display.clearDisplay();
    display.setCursor(0, 10);
    display.println(F("Color Sensor Error!"));
    display.display();
    delay(2000);
  }

  delay(1500);
}

void loop() {
  // 1. pH Sensor (PH4502C) रीडिंग
  int phRaw = analogRead(PH_PIN);
  float phVoltage = phRaw * (3.3 / 4095.0);
  float phValue = 3.5 * phVoltage + phOffset;

  // 2. TDS Conductivity Sensor रीडिंग (ppm)
  int tdsRaw = analogRead(TDS_PIN);
  float tdsVoltage = tdsRaw * (3.3 / 4095.0);
  float tdsValue = (133.42 * pow(tdsVoltage, 3) - 255.86 * pow(tdsVoltage, 2) + 857.39 * tdsVoltage) * 0.5;

  // 3. Turbidity Sensor (TSW-30) रीडिंग
  int turbRaw = analogRead(TURBIDITY_PIN);
  float turbVoltage = turbRaw * (3.3 / 4095.0);

  // 4. Color Sensor (TCS34725) रीडिंग
  uint16_t r, g, b, c;
  tcs.getRawData(&r, &g, &b, &c);

  // Adulteration Check Logic (शुद्ध दूध के मानक: pH ~6.5-6.8)
  String status = "PURE MILK";
  if (phValue < 6.4 || phValue > 6.9) {
    status = "ADULTERATED (pH)";
  } else if (tdsValue > 700 || tdsValue < 250) {
    status = "WATER/CHEM MIX";
  } else if (turbVoltage > 2.8) {
    status = "DILUTED MILK";
  } else if (c < 100) {
    status = "COLOR MISMATCH";
  }

  // Serial Monitor आउटपुट
  Serial.print("pH: "); Serial.print(phValue, 2);
  Serial.print(" | TDS: "); Serial.print(tdsValue, 0);
  Serial.print(" ppm | Turb: "); Serial.print(turbVoltage, 2);
  Serial.print("V | Clear: "); Serial.print(c);
  Serial.print(" -> "); Serial.println(status);

  // 0.91" OLED डिस्प्ले अपडेट करें
  display.clearDisplay();
  display.setTextSize(1);
  
  display.setCursor(0, 0);
  display.print("pH:"); display.print(phValue, 1);
  display.print(" TDS:"); display.print((int)tdsValue);

  display.setCursor(0, 11);
  display.print("Trb:"); display.print(turbVoltage, 1);
  display.print("V Col:"); display.print(c);

  display.setCursor(0, 23);
  display.print("Res: "); display.print(status);
  
  display.display();

  delay(1500);
}
