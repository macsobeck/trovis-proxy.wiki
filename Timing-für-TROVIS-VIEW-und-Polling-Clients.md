[English](https://github.com/macsobeck/trovis-proxy/wiki/Home) | **Deutsch**

## Wenn du TROVIS-VIEW verwendest

Wähle **Mehrere Clients mit TROVIS-VIEW**. Beim Auslesen der Konfiguration sendet TROVIS-VIEW mehrere zusammengehörige Anfragen. Dazwischen kann das Programm kurz pausieren, obwohl der Auslesevorgang noch läuft. Das **Client-Sequenzfenster von 0,80 s** gibt TROVIS-VIEW Zeit für die nächste Anfrage, bevor der Proxy einen wartenden Client bedient. Geplante TCP-Neuverbindungen können dadurch bis zum Ende der Abfragefolge warten.

Verwende diese Einstellung auch, wenn **Node-RED oder Home Assistant während des Auslesens im Hintergrund weiter abfragt**. Einzelne Hintergrundabfragen können in dieser Zeit länger dauern.

## Wenn du nur zyklisch abfragende Clients verwendest

Wähle **Mehrere Clients ohne TROVIS-VIEW**. Typische Node-RED- oder Home-Assistant-Anwendungen lesen regelmäßig Werte wie die Vorlauftemperatur oder den Pumpenstatus. Solche Abfragen können sich in der Regel mit Anfragen anderer Clients abwechseln. Mit dem **Client-Sequenzfenster von 0,20 s** kommt ein wartender Client früher an die Reihe. Dieser Wert eignet sich auch als Ausgangspunkt für einen einzelnen Polling-Client.

## Wann ist Benutzerdefiniert sinnvoll?

Wenn du TROVIS-VIEW nur für Wartungsarbeiten verwendest, kannst du vor dem Auslesen zur TROVIS-VIEW-Voreinstellung wechseln und danach wieder zurückschalten. Wähle **Benutzerdefiniert**, wenn sich für deinen Aufbau ein anderes Sequenzfenster als sinnvoll erweist.

Führe zur Prüfung zwei Auslesevorgänge mit TROVIS-VIEW hintereinander aus, während die Hintergrundabfragen weiterlaufen. Prüfe, ob beide Auslesevorgänge abgeschlossen werden und ob die Polling-Clients Zeitüberschreitungen melden. Die Voreinstellungen regeln, wann wartende Clients an die Reihe kommen. Antwort-Timeout und Mindestabstand zwischen Anfragen stellst du separat unter **Erweiterte Kommunikationseinstellungen** ein.
