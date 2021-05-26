# DESCCRIPCIÓ DEL PROJECTE
## Objectiu
Actualment, en el context de pandèmia en el que vivim actualment cal vigilar constantment la qualitat de l’aire i prendre consciència de l’estat dels espais tancats per afavorir una bona ventilació i la renovació de l’aire. Aquesta és l’única manera de garantir una respiració amb aire el més net possible.
Aquest projecte té com a objectiu un sistema que permeti fer un estudi en temps real de la qualitat de l’aire amb l’objectiu que establir una bona ventilació en espais tancats i evitar contagis per via aèria quan es comparteix una sala durant una estona prolongada de temps.
## Descripció
Air Quality Project és un sistema que per millorar el benestar de les persones. Permet controlar la qualitat de l’aire en espais interiors per garantir la correcte ventilació. A més disposa de un registre de dades ambientals per a poder-ne fer un anàlisi i tenir un control de cada espai.
És un sistema programat amb per a ESP32, ESP8266 amb Influx DB, Grafana i node-red. Fa us del protocol MQTT.
## Tecnologia emprada
_Esp32_  -> Sensors de captació de dades. HARDWARE del sistema

_Node-red_-> Rerefons del sistema

_InfluxDB_->  Base de dades. BACK END del sistema

_Grafana_ ->   Panell de visualització de dades

_Mosquitto_ ->   Configuració del meu propi broker MQTTS

_Android_ ->  WebApp per visualitzar dades des de dispositiius Mòbils

----------------------
[PROVA el projecte!](https://github.com/lahoz97/ProjecteDAM/wiki/Test-AirQuality)

