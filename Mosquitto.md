Installer Mosquitto.
```
[pi@raspberry]$ sudo apt-get update
[pi@raspberry]$ sudo apt-get install mosquitto mosquitto-clients
```

Pour démarrer le serveur Mosquitto automatiquement.
```
[pi@raspberry]$ sudo systemctl enable mosquitto.service
```

Publier un state de test sur le topic thermostat du broker MQTT.
```
[pi@raspberry]$ mosquitto_pub -t thermostat -m "{mode:'forced', forced:30, normal:20, ranges:[]}"
```
