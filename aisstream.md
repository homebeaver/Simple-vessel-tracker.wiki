<!--- ## aisstream --->

## aisstream.io
**aisstream.io** ist ein frei verfügbarer Dienst, der AIS-Daten  aufbereitet und via websocket api anbietet.

_aistream.io is a websocket api that allows a user to stream maritime data such as a ship's positions, direction of travel, ..._

Andere bekannte Anbieter sind [MarineTraffic](https://de.wikipedia.org/wiki/MarineTraffic) und [Vesseltracker](https://de.wikipedia.org/wiki/Vesseltracker) sowie VesselFinder.

### AIS Nachrichten
Im AIS Funksystem sind die Nachrichten durch die ITU standardisiert. Die Dokumente kann man unter [e-navigation.nl](https://www.e-navigation.nl/content/itu-documents) einsehen. In [ITU-R M.1371-1](https://www.e-navigation.nl/sites/default/files/R-REC-M.1371-1-200108-S%21%21PDF-E.pdf) von 2001 sind 22 MessageIDs definiert. In der neueren Version ITU-R M.1371-5 von 2014 sind es 27. Die ersten drei sind [[PositionReport]]s. Auch von Interesse ist MessageID 5 [[Static and voyage related data|ShipStaticData]]. Für die Berufsschiffahrt sind [Transceiver der Klasse-A](https://de.wikipedia.org/wiki/Automatic_Identification_System#Anlagen) verpflichtend. Kleinere Schiffe mit Klasse-B-Transceivern senden weniger Daten (MessageID 18, 19 und 24).

### aisstream Nachrichten
aistream bereitet die AIS Nachrichten auf und liefert sie im JSON-Format. Jede aisstream Nachricht besteht aus drei Teilen
- MetaData
- MessageType
- Message

#### MetaData
Metadaten beinhalten von aisstream.io aufbereitete Informationen mit
- Zeitstempel 
- MMSI und `shipName`, siehe [[Schiffskennung]] und
- `position`

#### Visualisierung 
Aus den Informationen der aisstream Nachrichten 1, 2, 3 und 5 kann ein Schiff auf einer Karte visualisiert werden. Je mehr Nachrichten empfangen werden, desto besser ist die [[Visualisierung|Visualisieren]].

Beispiel 

[[images/Schiffsspur.png]]

Wir bekommen drei Nachrichten von einem Schiff mit der eindeutigen MMSI-[[Schiffskennung]]
- PositionReport
- ShipStaticData
- PositionReport

Jede Nachricht enthält die Position (Wegpunkte), die eine verbundene Spur ergeben. Die letzte Nachricht wird als Schiff visualisiert. Der Pfeil zeigt den Kurs `PositionReport.cog`, aus `ShipStaticData.type` ergibt sich die Farbe. Die Schiffsgröße bestimmt die Größe des Icons.