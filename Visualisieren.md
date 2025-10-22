## Visualisieren
Zuerst wird eine Karte benötigt. Diese liefert [swingx-mapviewer, aka SwingSet3](https://github.com/homebeaver/SwingSet3/).

### Icons
- aus feather Icons generiert
- die Icons lassen sich drehen und einfärben
- ![Schiff](https://github.com/homebeaver/Simple-vessel-tracker/blob/main/src/main/resources/svg/navigation-2.svg) : Schiff mit Kurs nach Norden 
- ![moored](https://github.com/homebeaver/Simple-vessel-tracker/blob/main/src/main/resources/svg/circle-blue.svg) : Passagierschiff ohne bekannten Kurs

### Schiffe

Beim Visualisieren wird das Schiffsicon je nach `ShipStaticData.type` gefärbt. Die Farbe ist nicht normiert. Die DMA liefert einen Vorschlag, den ich übernehme:

```java
public enum ShipTypeColor {
    /**
     * Blue ship type color.
     */
    BLUE(ShipType.PASSENGER),
    RED(ShipType.TANKER), 
...
```

### Position auf Karte

Beispiel 
<!--
[[images/Schiffsspur.png]]
-->
Wir bekommen drei Nachrichten von einem Schiff mit der eindeutigen MMSI-[[Schiffskennung]]
- PositionReport
- [[ShipStaticData]] : Tanker
- [[PositionReport]] : Kurs N

Die letzte Nachricht enthält die aktuelle Position.

- Ergebnis : ![Tanker](https://github.com/homebeaver/Simple-vessel-tracker/blob/main/src/main/resources/svg/navigation-red.svg)

Beispiel mit Karte:

- im Øresund fährt ein Schiff nach Süden, vom Tanker (rot) haben wir noch keinen PositionReport empfangen. 
Im  Hafen von Landskrona liegen mehrere Schiffe:

[[images/Bsp-Landskrona.PNG]]

### Painter

Die Schnittstelle `javax.swing.Painter<T>` dient zum Zeichnen (Painting) von visuellen Elementen, beispielsweise Schiffsicons.