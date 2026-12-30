# Electricity-saver
Electricity Saver is an automatic room lighting system using IR sensors, Arduino, and relay modules. It detects human presence and turns ON the lights automatically. When the room is empty, it turns OFF the lights after a delay, reducing unnecessary electricity consumption.
// Electricity Saver - Room Occupancy Automation

int irSensor1 = 2;
int irSensor2 = 3;

int relay1 = 8;
int relay2 = 9;

unsigned long lastDetectionTime = 0;
unsigned long delayTime = 10000; // 10 seconds

void setup()
{
  pinMode(irSensor1, INPUT);
  pinMode(irSensor2, INPUT);

  pinMode(relay1, OUTPUT);
  pinMode(relay2, OUTPUT);

  // Relay OFF (active LOW relay)
  digitalWrite(relay1, HIGH);
  digitalWrite(relay2, HIGH);

  Serial.begin(9600);
}

void loop()
{
  int sensor1 = digitalRead(irSensor1);
  int sensor2 = digitalRead(irSensor2);

  // LOW means detection for this sensor configuration
  if (sensor1 == LOW || sensor2 == LOW)
  {
    lastDetectionTime = millis();

    digitalWrite(relay1, LOW);
    digitalWrite(relay2, LOW);

    Serial.println("Person Detected - Light ON");
  }

  else if (millis() - lastDetectionTime >= delayTime)
  {
    digitalWrite(relay1, HIGH);
    digitalWrite(relay2, HIGH);

    Serial.println("No Person - Light OFF");
  }
}
