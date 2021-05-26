# Anàlisi del sistema
## Definició del sistema.
El sistema consta de 3 parts:

Primera una placa amb ESP32 i sensors ambientals que captarà la informació de la sala

Segona part consistirà en un rerefons que llegirà la informació dels sensors, guardarà les dades en una Base de dades influx DB i finalment el rerefons tindrà el contenidor docker amb els panells.

La tercera part consistirà en la interfície d’usuari. Tindrem dues versions de dashboard una més completa amb gràfiques i un històric de temps. 

La segona interfície consistirà en un Node-Red que permetrà tele controlar la placa. Veure si hi ha connexió amb Wifi i l’estar actual de la sala amb ginys.

## Establiment de requisits
* Hardware

Placa amb XIP ESP32 i una pantalla TFT 240x320 a color per interactuar. 

Sensors ambientals de Temperatura i humitat i un LDR per la llum ambient
Sensor MHZ19 per mesurar el CO2 en l’Ambient.

Led: RGB de control

Polsador: Reset, i dos addicionals per al control de la placa.

Array de 6 pins per a connexió del xip FTDI

* VPN i Domini

El software, els serveis i el servidor es troben a un VPN, un ordinador virtual al Núvol. Aquest ordinador disposa de: 1 Vnucli, 2Gb de Ram, 40Gb de disc SSD

El sistema operatiu és Debian 10. Per treballar es fa amb una línia de comandes i una connexió SSH.

La VPN està disponible amb una direcció IPv4 però per facilitar l’accés des de fora s’aplicarà un DNS sota el domini iot.airqualityproject.com
* Rerefons i Software

El rerefons del sistema serà una instància node-red que s’executa en local a la VPN. Aquesta instancia requerirà usuari i contrasenya per accedir.
Les dades s’emmagatzemaran a una BD local 
El panell principal de l’aplicació funcionarà amb un Grafana que estarà en un contenidor Docker.


