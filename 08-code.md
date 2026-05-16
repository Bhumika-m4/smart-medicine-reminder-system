# Code

```cpp
#include <Wire.h>
#include <RTClib.h>

RTC_DS3231 rtc;

void setup() {
  Serial.begin(9600);
  rtc.begin();
}

void loop() {
  DateTime now = rtc.now();

  if(now.hour() == 8 && now.minute() == 0){
    Serial.println("Take Medicine");
  }
}
```
