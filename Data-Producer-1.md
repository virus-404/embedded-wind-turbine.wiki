In this wiki we will explain in depth the implementation process of the data producer 1 module that is part of the schematic seen in [HOME](https://github.com/virus-404/embedded-wind-turbine/wiki).

To fully understand the information that will be shown below, it is recommended to have read the following pages of this wiki:
* [ESP_01 component](https://github.com/virus-404/embedded-wind-turbine/wiki/esp01)
* [DHT Component]()
* [LCD Screen Component]()
* [Wifi configuration]()


Taking into account the diagram below, the module program: Data Producer 1 (DP1) will be housed in the ESP8266 microcontroller.

![Data_Producer1_implementation idea](https://user-images.githubusercontent.com/47976279/141302136-ef197bcf-ab4a-49e0-95d3-97ea35894378.png)

 The peripherals are made up of the DHT11 module and the lcd screen. for the DHT11 the GPIO02 pin will be used, while for the screen the TX and RX pins will be used (These pins are specified in the [Esp 01 wiki](https://github.com/virus-404/embedded-wind-turbine/wiki/esp01)).

We implement this module on a breadboard adjusting the cables so that the ESP01 can connect to all the peripherals in an optimal way as shown in the following image

<img src="https://user-images.githubusercontent.com/47976279/141376018-9d311071-380d-46e0-8ed1-9654cdcd06a0.jpeg" width="500" height="400" />

The process for the construction of the data producer 1 module will be the following:


<img src="https://user-images.githubusercontent.com/47976279/141380260-93ddd67a-0198-4a88-a852-43685ebb69f8.png" width="500" height="400" />

* Separate the module into three stages

> 1.  DHT11 1. 
> 2.  Wifi
> 3.  LCD Screen
* Do tests on arduino
* Change to ESP01
* Create a DP1_test.ino
* Make DP1_final.ino


# ESP01-HTML

```C
#include <DHT.h>
#include <DHT_U.h>
#include <ESP8266WiFi.h>
```
# module DHT11
[HDT11](https://programarfacil.com/blog/arduino-blog/sensor-dht11-temperatura-humedad-arduino/)

## On arduino
## On ESP01
## Implementando usando ESP01-HTML

# LCD Screen
[lcd Biblioteca](https://www.arduino.cc/reference/en/libraries/sparkfun-graphic-lcd-serial-backpack/)

[lcd page](https://blog.bricogeek.com/noticias/tutoriales/tutorial-arduino-pantalla-serial-lcd-128x64/)