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


se divide  en los sketch que prueban cada componente en arduino , implementacion en esp01, integracion , construccion para prueba de producto final

# ESP01-HTML

# module DHT11
[HDT11](https://programarfacil.com/blog/arduino-blog/sensor-dht11-temperatura-humedad-arduino/)

## On arduino
## On ESP01
## Implementando usando ESP01-HTML

# LCD Screen
[lcd Biblioteca](https://www.arduino.cc/reference/en/libraries/sparkfun-graphic-lcd-serial-backpack/)

[lcd page](https://blog.bricogeek.com/noticias/tutoriales/tutorial-arduino-pantalla-serial-lcd-128x64/)