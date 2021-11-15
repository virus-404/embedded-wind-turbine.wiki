[/Users/mfoulouyvesmarcel/Desktop/Accespoint.png](accessPoint)
Welcome to the embedded-wind-turbine wiki!

![image](https://user-images.githubusercontent.com/47976279/141505523-e5c082bb-fa66-4e23-b7ff-ed576185e96e.png)
# About



#Serial comunication

# WIFI implementación

 * *  As part of our project, we will need the implementation of a WiFi access point promoting the connection between the different components.to do this, we will particularly need an esp (ESP8266wifi).ESP have become popular in recent years due to their cheap price and the ability to connect to the internet.The ESP8266Wifi are programmable by the Arduino IDE which gives it instructions facilitating the connection to a Wifi network to be able to execute the tasks that we need.L'ESP8266Wifi is a system on chip, specially designed to connect to the internet.
  

## As Acess Point (Wifi_AP)
   In this part, we will present the code for implementing an access point on arduino
```
#include <ESP8266WiFi.h>
#include <Ticker.h>

Ticker tickerFunction;


void clientsConnected(){
  Serial.printf("Stations connected = %d\n", WiFi.softAPgetStationNum());
}


IPAddress local_ip(192,168,100,1);
IPAddress gateway(192,168,100,255);
IPAddress subnet(255,255,255,0);

void setup() {
  // put your setup code here, to run once:
   Serial.begin(115200);
   Serial.println();

   Serial.printf("setting soft-ap configuration .... ");
   Serial.println(WiFi.softAPConfig(local_ip, gateway, subnet) ? "ready" : "failed");

   Serial.print("setting soft-Ap.... ");
   Serial.println(WiFi.softAP("ESPsoftAP_01") ? "ready" : "failed");

   Serial.print("soft-ap ip address = .... ");
   Serial.println(WiFi.softAPIP());
   
   tickerFunction.attach(3, clientsConnected);
}

void loop() {
  // put your main code here, to run repeatedly:
}

```
## As Station (Wifi_STA)
   In this part, we will present the code for implementing It as a station
   
```
   #include <ESP8266WiFi.h>
#include <Ticker.h>

const char* ssid = "******"; 
const password* ssid = "******"; 

IPAddress static_ip(192,168,1,22);
IPAddress gateway(192,168,1,9);
IPAddress subnet(255,255,255,0);

void setup() {
  // put your setup code here, to run once:
   Serial.begin(115200);
   Serial.println();

   Serial.printf("connecting to %S\n", ssid);
   WiFi.config(local_ip, gateway, subnet);
   WiFi.begin(ssid,password);

  while(WiFi.status() != WL_Connected){
    delay(500);
    Serial.print(".");
    } 
   
   Serial.println();
   Serial.print("connected, ip address");
   Serial.println(WiFi.localIP());
}

void loop() {
  // put your main code here, to run repeatedly:
}
```

## Fixed IP

# I2C comunication