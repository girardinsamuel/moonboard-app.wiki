A program control the electronics start at system boot.
Option A: A web interface linked with moonboard database is started at system boot. The two communicates through web sockets.

Option B: The moonboard app working with Bluetooth (BLE) can be used to control the program : through BLE and D-BUS system.


The program can light a given set of leds (with different colors according to type of holds).
The web interface can  ... 

The system is accessible through wifi independently. It does not need to be connected to a router.


# Option A

## Web interface

* Flask or Django based with a BDD to store/fetch problems, preferences, history.
* Vue.js frontend
* WebSocket + Python for communication with hardware and real-time.

Draw moonboard layout in the interface with canvas 
https://developer.mozilla.org/fr/docs/Tutoriel_canvas/Formes_g%C3%A9om%C3%A9triques

## Configuration of RPI access point
http://raspberrypihq.com/how-to-turn-a-raspberry-pi-into-a-wifi-router/
