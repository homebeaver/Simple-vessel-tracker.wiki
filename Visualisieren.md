## Visualisieren

Zuerst wird eine Karte benötigt. Diese liefert OSM via [swingx-mapviewer, aka SwingSet3](https://github.com/homebeaver/SwingSet3/). OpenSeaMap erweitert die OpenStreet-Karten um Wasserstrassen und Seezeichen. In den Häfen werden Hafenanlagen dargestellt (Pier, Stege, Anlegestellen, ... ).

[[images/Genova.PNG]]

Hier ein Vergleich der OSM-Karte ohne und mit OpenSeaMap Overlay.

[[images/OpenSeaMap.PNG]]

Wir wählen die gewünschte [[Region]] und gehen auf Empfang. Nach und nach erscheinen die Schiffe, von denen wir [[Nachrichten|aisstream#ais-nachrichten]] empfangen.

### Icons
- aus [[feather Icons|_sidebar#f]] generiert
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

Die swing Schnittstelle `javax.swing.Painter<T>` dient zum Zeichnen (Painting) von visuellen Elementen, beispielsweise Schiffsicons. Für die Schnittstelle ist eine Methode zu implementieren. Im JXMapViewer wird zum Zeichnen von verschiedenen Elementen auf der Karte ein `overlay Painter` benutzt. Mit einem `CompoundPainter` können Schiffe und andere Icons, die Schiffsspur, eine kleine Karte und ein Auswahlbereich gezeichnet werden. Für jeden Zweck wird ein separater Painter implementiert.

```java
public interface Painter<T> {
    /**
     * @param g The Graphics2D to render to. This must not be null.
     * @param object an optional configuration parameter. This may be null.
     * @param width width of the area to paint.
     * @param height height of the area to paint.
     */
    public void paint(Graphics2D g, T object, int width, int height);
...
public class JXMapViewer ...
    /**
     * The overlay to delegate to for painting the "foreground" of the map component. This would include painting
     * waypoints, day/night, etc. Also receives mouse events.
     */
    private Painter<? super JXMapViewer> overlay;
...
    /**
     * Sets the map overlay. This is a {@code Painter<JXMapViewer>} which will paint on top of the map. 
     * It can be used to draw waypoints, lines, or static overlays like text messages.
     * @param overlay the map overlay to use
     */
    public void setOverlayPainter(Painter<? super JXMapViewer> overlay) ...

// in Vessel tracker:
    CompoundPainter<JXMapViewer> overlayPainter = new CompoundPainter<JXMapViewer>();
    mapKit.setOverlayPainter(overlayPainter);

```

[[images/Painter.png]]

1. ein `addressLocationPainter` markiert eine Position an Land z.B. die Stadt København.
2. ein Schiffspainter visualisiert ein Schiff wie oben beschrieben 
3. ein `selectionPainter` markiert einen Bereich auf der Karte
4. ein miniMap Painter zeichnet eine kleine Übersichtskarte
5. nicht abgebildet: Painter für Schiffsspur und Crosshair 

Auch der UI-Zoomregeler wird durch einen Painter gezeichnet.

```java
private WaypointPainter<Waypoint> addressLocationPainter = new WaypointPainter<Waypoint>() { ...

/**
 * Paints a selection rectangle
 */
public class SelectionPainter<T> implements Painter<T> { ...
```
