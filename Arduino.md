> Dès thermostat-ws, l'Arduino n'est pas vu sur le réseau (test avec libraries/Ethernet/examples/WebServer) : Ethernet shield défaillante ? Problème de DHCP ? Problème carte SD ?
> Dès qu'on plug l'Ethernet shield, même thermostat-temp renvoie nan. Pourtant, tous les voyants OK sur la shield. Passage à l'ESP8266 ?

### thermostat-temp

Permet de tester le fonctionnement du DHT11 avec le relais, à partir d'une température de consigne fixe.

Installer la librairie "DHT sensor library". Dans l'IDE Arduino, Croquis/Inclure une bibliothèque/Gérer les bibliothèques, filtrer la recherche avec "DHT" et choisir "DHT sensor library". Installer également les dépendances.

Ajout d'un pas de 0.5°C pour éviter que le relais ne swappe trop lorsque la température mesurée est proche de la valeur de consigne.

### thermostat-ws

Ajoute la partie serveur web.

> Plusieurs bibliothèque trouvées pour "Ethernet.h"
> Utilisé : /home/pi/.arduino15/packages/esp8266/hardware/esp8266/2.6.3/libraries/Ethernet
> Non utilisé : /home/pi/arduino-1.8.12/libraries/Ethernet

### thermostat

Version complète avec NTP pour être synchro vis à vis des plages de chauffage.

Installer la librairie "NTPClient". Dans l'IDE Arduino, Croquis/Inclure une bibliothèque/Gérer les bibliothèques, filtrer la recherche avec "NTP" et choisir "NTPClient".

