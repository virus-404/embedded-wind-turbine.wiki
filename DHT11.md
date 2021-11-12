In this sections it is going to be explained the insides of DHT11 sensor.

### Introduction to DHT11
The sensor specs are as follow: 


| **Spec**| **Values**|
| ------------- | ----------- |
| Power | 3.5V to 5V |
| Consumption | 2.5mA |
| Output signal | Digital |
| **TEMPERATURE**     |
| Range | 0º to 50ºC|
| Precision | at 25ºC ± 2ºC |
| Resolution | 1ºC (8-bit) |
| **HUMIDITY**     |
| Range | from 20% RH to 90% RH|
| Precision | between 0ºC and 50ºC ± 5% |
| Resolution | 1% RH (8-bit) |

Although the sensor is digital the accuracy is not its strength, it can do the job in a warm weather such as Spain. 
Once the specs are explained, it's time to understand how the sensor transmits its data. As mentioned in the previous specs' sheet the signal it digital. As a consequence there is an encoding for the information transmition. According to the schematics of the manufacturer. The transmition consist of 5 bytes in the following order: 
 1) 8 bits of integer (humidity side)
 2) 8 bits for the decimal (humidity side)
 3) 8 bits of integer (temperature side)
 4) 8 bits for the decimal (temperature side)
 5) 8 bits for party (to check that no data corruption occurred)

### How to connect the DHT11 to the Arduino 
The DHT11 model has 3 pins, GND grounding, for DATA data and for VCC power (from 3.5V to 5V). In the following image you can see the connection scheme with Arduino.

![image](https://github.com/virus-404/embedded-wind-turbine/blob/main/media/connectionDHT11.png)

### DHT11's libraries

```
// Incluimos librería
#include <DHT.h>
 
// Definimos el pin digital donde se conecta el sensor
#define DHTPIN 2
// Dependiendo del tipo de sensor
#define DHTTYPE DHT11
 
// Inicializamos el sensor DHT11
DHT dht(DHTPIN, DHTTYPE);
```


