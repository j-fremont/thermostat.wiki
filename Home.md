Remplacer le thermostat défaillant d'un seche-serviette par un contrôleur Arduino, et paramétrer le mode et les plages de chauffages à partir d'une application web.

+ Un Arduino Uno et son Ethernet shield.
+ Un capteur de température DHT11.
+ Un relais 5V.

L'Arduino hébergera un serveur web qui recevra les changements de mode et de plages chauffage depuis l'application. Il détermine la température de consigne et en fonction de la mesure du DHT11, ouvre ou ferme le relais.

Plusieurs tentatives :
1. Avec un Arduino Uno et son Ethernet shield. Abandonnée pour cause d'Ethernet shield invisible sur le réseau.
2. Avec un ESP8266-01. Fonctionne mais ce modèle d'ESP ne peut pas se mettre en Deep-sleep. De plus, il aurait fallu 2 sources en 3.3V (ESP) et 5V (relais).
3. Avec un NodeMCU.
