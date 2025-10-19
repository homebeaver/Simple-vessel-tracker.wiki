## ShipStaticData

AIS Message 5 "Ship static and voyage related data" beinhaltet unter anderem 

- `imoNumber` und andere [[Schiffskennung]]en
- `type` : [[Type of ship|ShipStaticData#schiffstypen]] and cargo 
- Daten zur Schiffsgröße ShipStaticDataDimension `dimension`
- Zieldaten `destination` und `eta` (ETA: Estimated time of arrival)

### Schiffsgröße
Die Schiffsgröße beinhaltet nicht nur  die Länge und Breite. Bei großen Schiffen beeinflussen die Abmessungen die Positionsangabe. 

### GPS-Referenzpunkt
Daher hat jedes Schiff einen GPS-Referenzpunkt und die Dimension wird mit vier Größen zum Referenzpunkt angegebenen 
- A: Distance from bow (Bug)
- B: Distance from stern (Heck) 
- C: Distance from port (Backbord)
- D: Distance from starboard (Steuerbord)

[[images/DimensionsOfShip.PNG]]

Damit kann man die Ausmaße bis 1022m (Länge) mal 126m (Breite) positionsgetreu darstellen. Das weltweit größte Schiff derzeit, die [Prelude](https://de.wikipedia.org/wiki/Prelude_%28Schiff%29), hat die Ausmaße 449x74.

### Schiffstypen

Es gibt viele Typen, Tanker, Fischkutter, Kreuzfahrtschiffe, ... `type` 31 steht für Schlepper, 51 für SAR (Search And Rescue) Schiffe.

[[images/KreuzfahrtSpur.jpg]]

Beim [[Visualisieren]] wird das Schiffsicon je nach `type` gefärbt.

