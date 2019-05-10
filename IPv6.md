# IPv6

The IPv6 Branch.

For WIZnet Ethernet Library - [IPv6 Branch](https://github.com/Wiznet/Ethernet/tree/IPv6).

## WIZnet Ethernet Library

The IPv6 Branch require WIZnet Ethernet Library IPv6 branch.

* [How to use Arduino Ethernet Library IPv6 (WIZnet Ethernet Library)](https://github.com/Wiznet/Ethernet/wiki/Howtouse)

## Download

Go to the WIZnet arduino-mqtt Github and choose the IPv6 branch.

[WIZnet arduino-mqtt IPv6](https://github.com/WIZnet-ArduinoEthernet/arduino-mqtt/tree/IPv6)

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Download/1.jpg)

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Download/2.jpg)

If you don't want to use any git client, you can choose Download ZIP.

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Download/3.jpg)

No sign-in required and no sign-up required.

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Download/4-download.jpg)

## Extract

Copy arduino-mqtt-IPv6.zip downloaded and paste to Arduino User Library directory.

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Download/5-copy-paste.jpg)

Extract arduino-mqtt-IPv6.zip and rename to arduino-mqtt. The directory name must be arduino-mqtt.

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Download/6-extract.jpg)

The following is tree view after extracted and renamed.

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Download/6-extract-2.jpg)

## Run

Now you can run the Arduino IDE and just Choose File -> Examples -> MQTT -> W6100EthernetShield.

You can see the W6100EthernetShield of WIZnet arduino-mqtt.

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Run/1.jpg)

After Upload, you can see the network information messages via Serial Monitor.

This W6100EthernetShield example connects to test.mosquitto.org via IPv6. And it publishes to topic of W6100. It also subscribes topic of W6100.

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Run/2.jpg)

## HIVEMQ Web Socket Client

Run web browser and access [HIVEMQ Web Socket Client](http://www.hivemq.com/demos/websocket-client/).

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Run/3.jpg)

Set Connection Host, Port

* Host : test.mosquitto.org
* Port : 8080

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Run/4.jpg)

And Connect

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Run/5.jpg)

Finally, you can subscribe W6100 topic.

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Run/7.jpg)

And you can see the message from test.mosquitto.org which W6100EthernetShield published.

![](https://raw.githubusercontent.com/wiki/WIZnet-ArduinoEthernet/arduino-mqtt/jpg/Run/8.jpg)
