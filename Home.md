**VIP logger is a device that reads the voltage and current of an electric vehicle (bicycle, scooter, skateboard) and sends it via Bluetooth LTE to an application on the phone that combines the incoming data with the current timestamp, GPS location, speed and acceleration data, and logs it to a file which can be then exported, plotted and analyzed.**

The project started with [an idea to use the existing APM power module](https://github.com/kasparsd/vip-logger/wiki/Initial-Idea) with additional hardware for data transfer over Bluetooth but the 30V limit of the device wouldn't be sufficient for 10S or 12S LiPo battery packs that are typically used for electric skateboards.


## Existing Solutions

- [Speedict](http://www.speedict.com/index.jsp)
- [Cycle Analyst](http://www.ebikes.ca/product-info/cycle-analyst-3.html)

## Links

- [APM power module review](https://dronespersonalizados.blogspot.com/2015/03/ardupilot-mega-apm-power-module-pm-10.html)