[/Users/mfoulouyvesmarcel/Desktop/Accespoint.png](accessPoint)
Welcome to the embedded-wind-turbine wiki!

![image](https://user-images.githubusercontent.com/47976279/141505523-e5c082bb-fa66-4e23-b7ff-ed576185e96e.png)
# About



#Serial comunication

# WIFI implementación

 * *  As part of our project, we will need the implementation of a WiFi access point promoting the connection between the different components.to do this, we will particularly need an esp (ESP8266wifi).ESP have become popular in recent years due to their cheap price and the ability to connect to the internet.The ESP8266Wifi are programmable by the Arduino IDE which gives it instructions facilitating the connection to a Wifi network to be able to execute the tasks that we need.L'ESP8266Wifi is a system on chip, specially designed to connect to the internet.
  
## Programming steps for an ESP8266

*  In this part, we will show how we can program our ESP to be able to connect to a Wifi network or serve as an access point.
* 1 - Have the Arduino IDE installed on your computer: You have the possibility to find the runner in the official arduino website(https://www.arduino.cc/en/software)
* 2 - in second step, you need the connection download the library which will allow you to use the ESP in Arduino: to do this you must go to the Arduino tab, then on Preferences and finally add the following url:http://arduino.esp8266.com/stable/package_esp8266com_index.json
* 3 - in the third part you need to enter your card manager and install ESP8266, without forgetting to choose the version which seems best to you.for this you should enter the tab Arduino, Tools, Boards, Board Manager
* 4 - Then you must select the board and the execution port which will allow you to transfer the code to your ESP. for this you need to go to the Tools, Board, ESP8266 and chose Generic 8266 Module tab.

*  At the end of these installations, you will have the possibility you should write from then on the code that you want for the use of your ESP
![]([[/Users/mfoulouyvesmarcel/Desktop/Accespoint.png]])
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