> thermostat-temp ok, mais dès thermostat-ws, l'Arduino n'est pas vu sur le réseau (test avec libraries/Ethernet/examples/WebServer) : Ethernet shield défaillante ? Problème de DHCP ? Problème carte SD ?

> Dès qu'on plug l'Ethernet shield, même thermostat-temp renvoie nan. Pourtant, tous les voyants OK sur la shield.

### thermostat-temp

Permet de tester le fonctionnement du DHT11 avec le relais, à partir d'une température de consigne fixe.

Installer la librairie "DHT sensor library". Dans l'IDE Arduino, Croquis/Inclure une bibliothèque/Gérer les bibliothèques, filtrer la recherche avec "DHT" et choisir "DHT sensor library". Installer également les dépendances.

Ajout d'un pas de 0.5°C pour éviter que le relais ne swappe trop lorsque la température mesurée est proche de la valeur de consigne.

![pictures/DSCN7085.JPG](https://github.com/j-fremont/thermostat/blob/master/pictures/DSCN7085.JPG)

### thermostat-ws

Ajoute la partie serveur web.

![pictures/DSCN70856.JPG](https://github.com/j-fremont/thermostat/blob/master/pictures/DSCN7086.JPG)

### mqtt-sub-test

Test du broker MQTT en souscription.

> Non testé, l'Arduino n'est pas vu sur le réseau

### arduino-json-test

Test de la librairie ArduinoJson.

Installer la librairie "ArduinoJson". Dans l'IDE Arduino, Croquis/Inclure une bibliothèque/Gérer les bibliothèques, filtrer la recherche avec "ArduinoJson" et choisir "ArduinoJson".

### thermostat

Version complète avec NTP pour être synchro vis à vis des plages de chauffage.

> Non réalisée. Passage à l'ESP8266 avec MQTT pour l'envoie des consignes.

Installer la librairie "NTPClient". Dans l'IDE Arduino, Croquis/Inclure une bibliothèque/Gérer les bibliothèques, filtrer la recherche avec "NTP" et choisir "NTPClient".

