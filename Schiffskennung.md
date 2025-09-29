<!--- ## Schiffskennung --->

## Schiffskennung

Jedes Schiff hat mehrere Kennungen
- IMO-Nummer : `imoNumber` (eindeutig über die gesmte Lebensdauer des Schiffes)
- ENI-Nummer (wie IMO-Nummer für Binnenschiffe in Europa)
- MMSI : die [Maritime Mobile Service Identity](https://de.wikipedia.org/wiki/Maritime_Mobile_Service_Identity) ist die Rufnummer einer Seefunkstelle im [GMDSS](https://de.wikipedia.org/wiki/GMDSS). Wenn ein Schiff mehrere GMDSS-fähige Funkgeräte an Bord hat, so haben diese dieselbe MMSI-Nummer. In [[aisstream]] `mmsi` und `userID`.
- Funkrufzeichen `callSign`

Der Name des Schiffes ist keine eindeutige Kennung.
