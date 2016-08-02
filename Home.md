VIP logger is a device that reads the voltage and current of an electric vehicle (bicycle, scooter, skateboard) and sends it via Bluetooth LTE to an application on the phone that combines the incoming data with the current timestamp, GPS location, speed and acceleration data, and logs it to a file which can be then exported, plotted and analyzed.

The purpose of version 1 is to determine the market demand for such a product and therefore uses mostly existing electronic components and modules to reduce the time-to-market.

We use [APM power module](http://ardupilot.org/copter/docs/common-powermodule-landingpage.html) which provides voltage and current output as an analog signal with a regulated output.