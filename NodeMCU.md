
## Utilisation de l'IDE Arduino pour les ESP8266

Voir https://github.com/j-fremont/weather-station/wiki/ESP8266.

## NodeMCU

![pictures/NodeMCU.png](https://github.com/j-fremont/thermostat/blob/master/pictures/NodeMCU.png)

### thermostat-ws

NodeMCU en mode server HTTP. Fonctionne mais non utilisé (utilisation du mode socket, plus simple).

### thermostat-mqtt

NodeMCU en subscriber MQTT. Fonctionne mais non utilisé (utilisation du mode socket, plus simple).

### thermostat-socket

Solution retenue.

Sketch complet :
+ mesure de température et d'humidité,
+ envoi des mesures sur un broker MQTT,
+ connexion serveur NTP,
+ réception des plages de chauffage depuis thermostat-app via socket,
+ activation du relais si nécessaire.

Pas de mode deep-sleep.

> :warning: Pour flasher le script sur le NodeMCU depuis l'IDE Arduino, prendre un cable qui transfert des données (exemple, cable des chargeur Wiko).

