Remplacer le thermostat défaillant d'un seche-serviette par un contrôleur Arduino, et paramétrer le mode et les plages de chauffages à partir d'une application web.

+ Un Arduino Uno et son Ethernet shield.
+ Un capteur de température DHT11.
+ Un relais 5V.

L'Arduino hébergera un serveur web qui recevra les changements de mode et de plages chauffage depuis l'application. Il détermine la température de consigne et en fonction de la mesure du DHT11, ouvre ou ferme le relais.

> L'Arduino n'est pas vu sur le réseau (test avec le sketch WebServer) : Ethernet shield défaillante ? Problème de DHCP ?
