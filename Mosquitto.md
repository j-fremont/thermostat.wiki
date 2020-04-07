Installer Mosquitto.
```
[pi@raspberry]$ sudo apt-get update
[pi@raspberry]$ sudo apt-get install mosquitto mosquitto-clients
```

Pour démarrer le serveur Mosquitto automatiquement.
```
[pi@raspberry]$ service --status-all
[pi@raspberry]$ sudo systemctl stop mosquitto
[pi@raspberry]$ sudo systemctl start mosquitto
[pi@raspberry]$ sudo systemctl restart mosquitto
[pi@raspberry]$ sudo systemctl enable mosquitto.service
```

Publier un state de test sur le topic thermostat du broker MQTT.
```
[pi@raspberry]$ mosquitto_pub -t thermostat -m "{mode:'off', forced:30, normal:20, ranges:[]}"
[pi@raspberry]$ mosquitto_pub -t thermostat -m "{mode:'forced', forced:30, normal:20, ranges:[]}"
[pi@raspberry]$ mosquitto_pub -t thermostat -m "{mode:'auto', forced:30, normal:20, ranges:[{value:30, start:'18:00', end:'20:00', days:[true, true, true, true, true, false, false]}]}"
```
