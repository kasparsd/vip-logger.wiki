**VIP logger is a device that reads the voltage and current of an electric vehicle (bicycle, scooter, skateboard) and sends it via Bluetooth LTE to an application on the phone that combines the incoming data with the current timestamp, GPS location, speed and acceleration data, and logs it to a file which can be then exported, plotted and analyzed.**

The purpose of version 1 is to determine the market demand for such a product and therefore uses mostly existing electronic components and modules to reduce the time-to-market.

## Parts

- We use [APM (ArduPilot) power module](http://ardupilot.org/copter/docs/common-powermodule-landingpage.html) (or one of its clones) which provide voltage and current output as analog signal (0-5V) in addition to stable 5V/3A supply voltage. Uses a MP1593DN step-down power regulator which supports up to 28V (30V max) input voltage (7S is 29.4V fully charged).

- We use [HM-10 CC2541](https://github.com/nickswalker/ble-dev-kit/wiki/HM-10-Pinout) Bluetooth LE transceiver with UART input to send the voltage and current readings to the application running on the phone which is logging the data. The CC2541 microcontroller is capable of doing all the ADC but we prefer to use tools that are available, popular and cheap (Atmel, USBAsp, Avrdude).

- We build on the [HM10-BluetoothSerial-iOS](https://github.com/hoiberg/HM10-BluetoothSerial-iOS) iOS application to display and log the incoming data stream.

We need to build a simple device that reads the two input voltages and sends them via UART (hardware or using bit banging) to the HM-10 BLE module. Here is a sample Arduino code for ATTINY84:

```
/*
 * PB2 / D8 - UART TX
 * PB1 / D9 - UART RX (not used)
 * PA4 / D4 - Sensor ADC input
 * PA6 / D6 - Sensor ADC input
 */

#include <SoftwareSerial.h>

SoftwareSerial Serial =  SoftwareSerial(9, 8); // RX, TX

int v1;
int v2;
byte buff[4];

long timeread;
const int interval = 100; // interval between sensor reads in ms

void setup() {
  Serial.begin(9600);
}

void loop() {
  if ( millis() - timeread > 100 ) {
    timeread = millis();

    v1 = analogRead(4);
    v2 = analogRead(6);
    
    buff[0] = lowByte(v1);
    buff[1] = highByte(v1);
    
    buff[2] = lowByte(v2);
    buff[3] = highByte(v2);

    Serial.write(buff, sizeof(buff));
  }
}
```

## Specification

- Max current 100A (limited by the INA169 and the 0.0005 ohm current shunt)
- Max voltage 30V (limited by the MP1593DN step-down voltage regulator)


## BOM

- EUR 7.00 - APM power module
- EUR 9.00 - HM-10 BLE module


## Existing Solutions

- [Speedict](http://www.speedict.com/index.jsp)
- [Cycle Analyst](http://www.ebikes.ca/product-info/cycle-analyst-3.html)

## Links

- [APM power module review](https://dronespersonalizados.blogspot.com/2015/03/ardupilot-mega-apm-power-module-pm-10.html)