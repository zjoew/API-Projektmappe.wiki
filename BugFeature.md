# Bug 1

***
## Autor
Zhou Wang
## Modul
LED Beleuchtung
## Beschreibung des Fehlers
Die gelbe LED leuchtet nicht.
## Wie ist der Fehler zu reproduzieren
Revision: 8a494f2c3258ced526ba709f38fb42cb92f55688

Es fehlt einen Befehl "digitalWrite(13,HIGH);".

***
# Bug 2

***
## Autor
Zhou Wang
## Modul
Delay time
## Beschreibung des Fehlers
Delay time ist zu kurz.
## Wie ist der Fehler zu reproduzieren
Revision: 8470fe268508861b640facf2f10dff102165683b

Delay time war zu kurz gerechnet.

***
