# DESCCRIPCIÓ DEL PROJECTE
## Objectiu
Controlar un seguit de sensors IoT amb una placa ESP32 o similar i aconseguir enviar notificacions i lectures a Terminal Android.
## Descripció
El sistema controlaria la qualitat de l’Aire i la temperatura d’un espai tancat amb l’objectiu de saber quan i on és necessari ventilar i controlar que la ventilació de l’espai és òptima.
Per fer-ho es necessitarien un conjunt de plaques amb sensors de qualitat de l’aire i temperatura que a través de una xarxa Wifi i el protocol MQTT publiquen les dades a Firebase.
El terminal Android esta connectat al rerefons de Firebase i d’aquesta manera es pot controlar amb el telèfon la informació dels sensors i es reben notificacions quan calgui ventilar un espai.
## Tecnologia emprada
_Esp32 _-> Sensors de captació de dades. HARDWARE del sistema
_Node-red_ -> Captació de dades pseudoaleatòries per simulacions.
_Firebase _-> Rerefons i Base de dades. BACK END del sistema
_Android _-> Recepció de dades i alertes per ventilar la sala. DASHBOARD del sistema
### Placa de Sensors
![Placa de Sensors](https://drive.google.com/file/d/1fVOW-38hCRsvDE7OjIRUpHAE4K0-wM54/view?usp=sharing)
![Placa- Posterior](https://drive.google.com/file/d/1J6-dh31YNpCkhV9Sr9Zpr1IPzIwsCcPv/view?usp=sharing)


