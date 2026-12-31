# Chris GPS Logger
**Kostenlose Android-App für GPS-Aufzeichnungen, Hotspots und direkte Zielpeilung.**

Kein Konto, kein Abo, keine PRO-Version. Alle Funktionen sind kostenlos. Wer die Entwicklung unterstützen möchte, findet in den Einstellungen einen freiwilligen Spendenknopf. Ein freundlicher Hinweis erscheint beim Öffnen der Logger-Ansicht höchstens einmal in sieben Tagen, nicht während einer Aufnahme. „Bereits gespendet“ pausiert die Erinnerung 30 Tage. Der Hinweis beruht auf einer freiwilligen Selbstauskunft.

## Download

[**GPS Logger 0.35 – Android APK herunterladen**](https://github.com/ChristianJulius/Chris-GPS-Logger/releases/latest/download/GPS_Logger_0.35.apk)

[Alle Releases, Prüfsummen und Bibliotheksquellen](https://github.com/ChristianJulius/Chris-GPS-Logger/releases)

Android 10 (API 29) oder neuer. APK herunterladen und installieren. Android kann zur Freigabe der Installation aus dieser Quelle auffordern. Updates bitte ausschließlich aus diesem GitHub-Repository installieren.

## Funktionen

- GPS-Geschwindigkeit, Strecke, Laufzeit, Fahr- und Pausenzeit, Distanz zum Homepunkt.
- GPS-Aufzeichnung auch bei ausgeschaltetem Display, Start/Pause/Stop; KML- und CSV-Dateien, optional ASCII-Log.
- Hotspots per Tastendruck speichern, benennen, auf Karte ansehen oder als KML teilen.
- Ziel auswählen aus Hotspots, anhand von Koordinaten oder per Karten-Fadenkreuz.
- Peilkarte mit großem grünem Zielpfeil, blauer Richtungslinie, Winkelabweichung und Kompassrose. Nord- oder Kursausrichtung.
- Offline-OpenStreetMap für ganz Deutschland oder einzelne Bundesländer auf wechselbarer SD-Karte, kompakte Bootsdarstellung oder volle Kartendetails.
- Karten-Zoom mit stabilisierten Stufen; keine fortlaufenden Zoomwechsel bei kleinen Richtungsänderungen.

## Offline-Karte installieren

1. Einstellungen öffnen und **Offline-Karte (OSM auf SD)** einschalten.
2. **Offline-Karten installieren** wählen.
3. Deutschland oder gewünschte Bundesländer anhaken. **Installieren** antippen; WLAN empfohlen.
4. Die Karte wird separat heruntergeladen und auf der SD-Karte gespeichert. Deutschland benötigt rund 3 GB zusätzlichen Speicher.

Ohne wechselbare SD-Karte kann die Online-Karte verwendet werden (Offline-Option ausschalten). Offline-Downloads beziehen vorgefertigte Mapsforge-Vektordateien und keine massenhaft heruntergeladenen Online-Kacheln.

## Wichtige Hinweise

Die Peilung zeigt die **Luftlinie** an, keine berechnete Route. Die blaue Linie ist bei zuverlässigem GPS-Kurs durchgezogen; im Stand bzw. bei fehlendem Kurs ist die gestrichelte Linie die Geräteausrichtung des Kompasses. GPS- und Kompasswerte können ungenau sein. Die Feinkorrektur des Kompasses ist an stabile Bewegung gebunden.

Die App ersetzt keine Seekarte, keine Tiefen- oder Gefahreninformationen und kein zugelassenes Navigationssystem. Sie dient der zusätzlichen Orientierung.

Logfiles und Hotspots werden gemäß der eingestellten Aufbewahrungsfrist automatisch gelöscht (Standard: 30 Tage). Wichtige Aufzeichnungen bitte rechtzeitig exportieren.

## Datenschutz und Lizenzen

GPS-Aufzeichnungen bleiben lokal auf dem Gerät. Online-Karte und Ortsnamensuche nutzen externe Karten-/Geocoding-Dienste. Siehe [Datenschutzhinweise](PRIVACY.md).
Karten: © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), Offline-Karten [Mapsforge](https://download.mapsforge.org/). Online-Topokarte: [OpenTopoMap-R](https://github.com/sletuffe/OpenTopoMap).

Mapsforge 0.25.0 (LGPL v3 oder später), AndroidSVG 1.4 (Apache 2.0). Die Lizenztexte, Bibliotheksquellen und das Relink-Paket stehen in jedem zugehörigen Release. Siehe [Lizenzhinweise](LICENSE.txt).

© Christian Julius 2026.
