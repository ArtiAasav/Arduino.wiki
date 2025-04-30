```cpp
const int sensorPin = A0;  // Fototakisti ühendatud A0 piniga
const int ledPin = 9;      // LED ühendatud number 9 piniga

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(sensorPin);  // Loe fototakisti väärtus
  Serial.print("Sensor Value: ");
  Serial.println(sensorValue);

  if (sensorValue < 500) {  // Kui pime (väike väärtus)
    digitalWrite(ledPin, HIGH);
    Serial.println("Pime!");
  } else {  // Kui valge (suur väärtus)
    digitalWrite(ledPin, LOW);
    Serial.println("Valge!");
  }

  delay(1000);
}
```
Link ühendusskeemile: https://www.instructables.com/Light-Sensor-Photoresistor-Arduino-Tinkercad/

Link Fototakisti ja Serial Monitori suhtlemise koodiks: https://www.instructables.com/Arduino-Tutorial-4-Photoresistance-and-Serial-Moni/

Ülejäänud kood võetud ChatGPT-st ja natuke muudetud kommentaare ja mida Serial Monitor ütleb. Võin vajadusel seletada mida kood teeb.

Töö Thinkercadis: https://www.tinkercad.com/things/4EFn9RvXmt0-e-oppe-too/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2Fcircuits