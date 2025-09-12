<!--- ## aistream --->

## aistream.io
**aistream.io** ist ein frei verfügbarer Dienst, der AIS-Daten  aufbereitet und via websocket api anbietet.

_aistream.io is a websocket api that allows a user to stream maritime data such as a ship's positions, direction of travel, ..._

### AIS Nachrichten
Im AIS Funksystem sind die Nachrichten standardisiert.

### aistream Nachrichten
aistream liefert AIS Nachrichten im JSON-Format. Jede Nachricht besteht aus drei Teilen
- MetaData
- MessageType
- Message