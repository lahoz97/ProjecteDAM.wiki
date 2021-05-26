# Documentació tècnica del microprogramari
L’estructura bàsica del programa esta definida al apartat 3.4
SomSensors_S8_Lahoz
És el nom que rep  el fitxer principal i el programa pròpiament. El codi esta basat en el microprogramari SomSensors_S8_08 d’en Jordi Binefa.
Aquest arxiu conté les funcions i el desenvolupament del programa.
Abstract de funcions que s’utilitzen en el codi del microprogramari:
* void setupDisplay()		inicialitza la pantalla TFT en cada Reset.
* vPresentaPantalla (nCO2, lft, nIAQ)	escriu a la pantalla la informació del sensor de CO2, temperatura i IAQ a més d’establir el color de fons segons la qualitat de l’aire.
* vPresentaMacIP(sMAC,  sIP) 	Escriu a la pantalla la MAC i la IP de la placa. Servei per quan mantenim premut el botó I34
* vPantallaHiHaWifi()	Mostra per pantalla Hi Ha Wifi! Ens servirà per el tòpic HiHaWifi del Telecontrol de la placa.
* GetGasScore()	Calcula la puntuació segons la lectura del CO2 per  poder calcular la IAQ.
* CalculateIAQ()	Aquesta funció agafa el GasScore i la humitat per calcular com un percentatge la qualitat de l’aire.
* GetHumidityScore()	Calcula la contribució de la humitat al IAQ
* bSetuBME680()	Cerca un sensor BME680 als pins indicats i l’inicialitza
* bPressedButton() 	controla i el I34 esta premut per mostrar MAC i IP
Tenim tres tasques que s’executen simultàniament: principal, MQTT, ledRGB
La tasca MQTT consta de 6 mètodes:
* ip2STR() que converteix la IP en un String
* RecivedCallback() defineix un listener que escolta Tòpics MQTT que comencin amb la MAC de la placa i permet interactuar entre el telecontrol i la placa.
* mqttConnect() obre la connexió amb MQTT estableix el listener i subscriu a tòpics per poder publicar-hi.
* vSetupMQTT() obre la connexió per port segur amb el corresponent certificat.
* vReconnectWifiMQTT() aquest mètode connecta amb una xarxa wifi i agafa la direcció mac de la placa per als tòpics MQTT.
* vSetupOtaWebServer() aquest mètode conte el funcionament de el sistema OTA que a través d’un portal HTML i la direcció IP de la Placa podrem pujar binaris per programar-la sense fils.

vConnectingMqttsTask() és el nom del mètode principal que executa aquesta tasca.

La tasca LED RGB és una mica més simple TaskSw3LedW permet encendre un led en color Red, Green o Blue Segons l’estat de la qualitat de l’aire a joc amb el color del fons de la pantalla TFT per complementar el sistema.

Finalment la tasca principal, és la típica de tot programa Arduino; Setup que estableix la configuració i inicialitza les tasques addicionals i un loop que es reprodueix de manera infinita i conte el codi principal del programa. Que llegeix dels sensors i processa la informació per publicar-la i mostrar-la a la pantalla TFT.


El codi del microprogramari consta d’un fitxer .ino però també de uns fitxes .h que fan de llibreria i defineixen credencials i altres informacions vitals per al codi.

* Free_Fonts
Necessari per definir amb constants els paràmetres del text que es veurà a la pantalla TFT.
* MQTTcredentials
Conté les credencials i el certificat MQTT
* WifiCredentials
Conté les credencials i noms de SSID per la connexió Wifi
* WifiMng (.cpp i .h)
Contenen un segut de funcions addicionals per a l’ús de Wifi amb el xip ESP32, ja que cal fer resets, obtenir la direcció Mac, buscar SSID disponibles... i tot plegat requereix funcions addicionals.

El codi del microprogramari també fa us d’algunes llibreries que cal descarregar i tenir a la carpeta Arduino per tal de poder compilar:
 


* Fee_Fonts
* TFT_eSPI
* MHZ19
* SoftwareSerial
* Ardafruit_sensor
* Ardafruit_BME680
* Wifi
* WofoClient
* WebServer
* Update
* ESPmDNS
* SubSubClient
