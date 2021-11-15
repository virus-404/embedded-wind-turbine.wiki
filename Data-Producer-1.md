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


***
# ESP01-HTML

As explained more widely on the [home page](https://github.com/virus-404/embedded-wind-turbine/wiki), each module of the project must be connect to a Wi-Fi network generated from the [NodeMCU-8266](https://github.com/virus-404/embedded-wind-turbine/wiki/NodeMCU) card; The data producing modules will only function as stations that send to the access point.

``If you still do not have the mqqt server, you can implement a Wifi connection that sends the information through an HTLM file to a local server on the computer. (This is one of the easiest ways to ensure that the DT1 connects to a Wi-Fi network and sends information through it.

```C
#include <ESP8266WiFi.h>


const char* ssid = "SSID";
const char* password = "PASSWORD";

IPAddress ip(192,168,0,32);  
IPAddress gateway(192,168,1,1);   
IPAddress subnet(255,255,255,0); 

WiFiServer server(80);
```

We started including the library for ESP 01 and the initial parameters that were explained [wifi implementation](https://github.com/virus-404/embedded-wind-turbine/wiki#WIFI-implementación) and [fixed ip](https://github.com/virus-404/embedded-wind-turbine/wiki#WIFI-implementación##Fixed-IP)

In our setup function we initialize the serial communication and we will connect to the Wifi network that we added previously. This procedure is the same as shown in [Serial communication](https://github.com/virus-404/embedded-wind-turbine/wiki#Serial-comunication) and in [wifi implementation](https://github.com/virus-404/embedded-wind-turbine/wiki#WIFI-implementación) (respectively).
Finally we start our server with the command `server.begin ()`

```C
  Serial.begin(115200);
  delay(10);

  Serial.println();
  Serial.print("Intentando conectar a ");
  Serial.println(ssid);
  
  WiFi.mode(WIFI_STA);
  WiFi.config(ip, gateway, subnet);
  WiFi.begin(ssid, password);
 
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  server.begin();
```

In the loop function we will create a client that connects to the server with the  command `WiFiClient client = server.available();`, also as long as the client can and if is connected to the server, it will send an HTML file through the `client.println()` function. below are the client attributes that will be used in the code:

```C
  client.connected()
  client.available()
  client.read()
  client.println()
  client.stop()
```

The code is shown below

```C
  WiFiClient client = server.available();
  
  if (client) {
    Serial.println("Nuevo cliente");
    boolean blank_line = true;
    while (client.connected()) {
      if (client.available()) {
        char c = client.read();
        if (c == '\n' && blank_line) {
            client.println("HTTP/1.1 200 OK");
            client.println("Content-Type: text/html");
            client.println("Connection: close");
            client.println();
            // Creamos el html para enviar
            client.println("<!DOCTYPE HTML>");
            client.println("<html>");
            client.println("<head></head><body bgcolor='#3523E0'><h1>Edferoca</h1><h2>ESP8266 </h2><h4>Data"  "</h4>");
            client.println("</body></html>");     
            break;
        }
        if (c == '\n') {
          // when starts reading a new line
          blank_line = true;
        }
        else if (c != '\r') {
          // when finds a character on the current line
          blank_line = false;
        }
      }
    }  
    delay(1);
    client.stop();
    Serial.println("Cliente desconectado.");
  }
```

the complete code is in [this link](https://github.com/virus-404/embedded-wind-turbine/tree/main/Data_Producer_1/test/Esp01_HTML/esp01_WifiAsClient_1.0)

***

# module DHT11

Taking into account what we learned about the [DHT11](https://github.com/virus-404/embedded-wind-turbine/wiki/DHT11) sensor, we started by implementing a test on the Aduino microcontroller; Based on [this page](https://programarfacil.com/blog/arduino-blog/sensor-dht11-temperatura-humedad-arduino/) we will use the `#include <DHT.h>` library and implement a code that allows reading the information from the sensor.

In this Wiki we will focus on explaining the implementation of the library in the code, the complete code can be found in [this link](https://programarfacil.com/blog/arduino-blog/sensor-dht11-temperatura-humedad-arduino/) or in [this same git](https://github.com/virus-404/embedded-wind-turbine/tree/main/Data_Producer_1/test/DHT11_Arduino)

## On arduino
We begin by adding the `DHT.h` library, creating the pin to which the `DHTPIN 2` sensor will be connected _(pin2)_ and defining the type of sensor to use `DHTTYPE DHT11` since this library allows the use of another type of sensor

finally we will start a dht sensor `DHT dht(DHTPIN, DHTTYPE)` that our program recognizes as being connected to the **2** pin and being of the **DHT11** type

```C
#include <DHT.h>
 
#define DHTPIN 2
#define DHTTYPE DHT11
 
DHT dht(DHTPIN, DHTTYPE);
```

in the setup function we start the **dht** object

```C
void setup() {
  dht.begin();
}
```

and in the Loop function:

```C
void loop() {

  delay(5000);
 
  float h = dht.readHumidity();
  // celsius by defoult
  float t = dht.readTemperature();
  // Fahrenheit
  float f = dht.readTemperature(true);
 
  if (isnan(h) || isnan(t) || isnan(f)) {
    Serial.println("Error obteniendo los datos del sensor DHT11");
    return;
  }

  // Fahrenheit by defoult
  float hif = dht.computeHeatIndex(f, h);
  //celsius
  float hic = dht.computeHeatIndex(t, h, false);
 
}
```

first we make a delay of five second (recommended by the library), after we read the data of sensor with `dht.readHumidity()`  and `dht.readTemperature()` for the function **`dht.readTemperature()`** the value by default(**false**) send the data in celsius and (**true**) in Fahrenheit. After, we make a data confirmation to be secure tu recive the correcet data.

We implemented the full [code](https://github.com/virus-404/embedded-wind-turbine/wiki/esp01)  on arduino like we  show below

<img src="https://user-images.githubusercontent.com/47976279/141440460-b913c69e-4f89-484e-882e-2d1258ecf290.jpeg" width="500" height="300" />

you should see  something like this on serial monitor:

<img src="https://user-images.githubusercontent.com/47976279/141441037-63af4836-9f1c-4f7b-9f48-ba8bf611c1a8.png
" width="800" height="350" />

## On ESP01
To implement the previous code in Esp01 you only need to add the following library: `#include <ESP8266WiFi.h>`; The pin should not be changed since for Esp01 the **gpio02** is also identified with the **pin 2**.

We can load the code to Esp 01 as taught in the microcontroller [wiki](https://github.com/virus-404/embedded-wind-turbine/wiki/esp01);  we use the arduino as a serial connector and see the same result on the screen


<img src="https://user-images.githubusercontent.com/47976279/141450676-0578c568-523e-4c76-be77-0eb8d445cca8.jpeg
" width="600" height="400" />


## Implementation using ESP01-HTML
Now we join the code implemented in [ESP01-HTML](https://github.com/virus-404/embedded-wind-turbine/wiki/Data-Producer-1#ESP01-HTML) with the DHT11 code in Esp01. The code is in this link

```C
void loop() {
  // Esperamos nuevo cliente
  WiFiClient client = server.available();
  
  if (client) {
    Serial.println("Nuevo cliente");
    boolean blank_line = true;
    while (client.connected()) {
      if (client.available()) {
        char c = client.read();
        if (c == '\n' && blank_line) {
            // Sensor readings may also be up to 2 seconds 'old' (its a very slow sensor)
            float h = dht.readHumidity();
            // Read temperature as Celsius (the default)
            float t = dht.readTemperature();
            // Check if any reads failed and exit early (to try again).
            if (isnan(h) || isnan(t)) {
              Serial.println("Error al leer del sensor DHT!");
              strcpy(celsiusTemp,"Failed");
              strcpy(humidityTemp, "Failed");         
            }
            else{
                  // Computes temperature values in Celsius + Fahrenheit and Humidity
                  float hic = dht.computeHeatIndex(t, h, false);       
                  dtostrf(hic, 6, 2, celsiusTemp);             
                  dtostrf(h, 6, 2, humidityTemp);
                }
            client.println("HTTP/1.1 200 OK");
            client.println("Content-Type: text/html");
            client.println("Connection: close");
            client.println();
            // Creamos el html para enviar
            client.println("<!DOCTYPE HTML>");
            client.println("<html>");
            client.println("<head></head><body bgcolor='#3523E0'><h1>Edferoca</h1><h2>ESP8266 - Humedad y temperatura</h2><h4>Temperature in Celsius: ");
            client.println(celsiusTemp);
            client.println("*C</h4><h4>Humidity: ");
            client.println(humidityTemp);
            client.println("%</h4><h4>");
            client.println("</body></html>");     
            break;
        }
        if (c == '\n') {
          // when starts reading a new line
          blank_line = true;
        }
        else if (c != '\r') {
          // when finds a character on the current line
          blank_line = false;
        }
      }
    }  
    // Cerrando conexión con el cliente
    delay(1);
    client.stop();
    Serial.println("Cliente desconectado.");
  }
}   
```

the code only combines both arts of the code allowing to write in the html the values ​​that arrive at the GPIO02 port



***

# LCD Screen
In addition to its use with `serial.print ()` commands to provide information on the connection process, the screen will be used to show the sensor information in a more understandable way; two functions were used for this:
 
* Place at a strategic point on the screen and write the data obtained from the measurement:
> ```C
 >  void LCDShow(){
 >  LCD.setY(47);
 >  LCD.setX(40);
 >  Serial.print(celsiusTemp);
 >  Serial.print("C");
 >  LCD.setY(14);
 >  LCD.setX(40);
 >  Serial.print(humidityTemp);
 >  LCD.printStr("%");
 >  }
> ```

* Another function to draw the temperature and humidity symbols:
since the code is very long, it is only explained that the following drawings were designed to accompany the data of the sample

![temperatura_LCd](https://github.com/virus-404/embedded-wind-turbine/blob/main/media/temperatura_LCD.png)
![humedad](https://github.com/virus-404/embedded-wind-turbine/blob/main/media/humedad_LCD.png)



[lcd Biblioteca](https://www.arduino.cc/reference/en/libraries/sparkfun-graphic-lcd-serial-backpack/)


[lcd page](https://blog.bricogeek.com/noticias/tutoriales/tutorial-arduino-pantalla-serial-lcd-128x64/)

***

# MQTT publisher


***


***

# Data_Producer_1