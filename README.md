# 🌊 Doppelspalt in 3D

Eine interaktive 3D-Simulation des Doppelspalt-Experiments im Browser, mit einer Einführung über Wasserwellen. Das Ganze ist eine einzige HTML-Datei und braucht weder Build noch Installation.

## Funktionen

### ⚛️ Doppelspalt
- **Teilchen wählen:** Elektronen oder Licht
- **Spalte:** 1 Spalt oder 2 Spalte
- **👁 Detektor:** Ein- und ausschaltbar. Ist er an, verschwindet das Interferenzmuster.
- **Steuerung:** Pause/Start, Schirm löschen, Teilchen pro Sekunde, Fluggeschwindigkeit
- **Ansichten:** schräg, von oben, auf den Schirm
- Auf dem Schirm sammeln sich nach und nach einzelne Treffer, bis das Interferenzmuster sichtbar wird.

### 🌊 Wasserwellen verstehen
Schritt-für-Schritt-Erklärung, wie ein Wellenmuster entsteht:
1. Eine einzelne Welle
2. Zwei Wellen treffen sich (Welle A, Welle B oder A + B)
3. Eine Wand mit zwei Spalten, wie beim Doppelspalt

Dazu gibt es Tempo-Regler, Korken auf dem Wasser und mehrere Kameraansichten.

### ❓ Geführte Tour
Eine Tour führt durch den Versuch, von der Vorhersage bis zum Interferenzmuster.

## Starten

`index.html` im Browser öffnen:

```bash
open index.html
```

Alternativ über einen lokalen Webserver:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

> Für die 3D-Bibliotheken braucht es eine Internetverbindung (sie werden über ein CDN geladen).

## Technik

- Reines HTML/CSS/JavaScript in einer einzigen Datei (`index.html`)
- [three.js](https://threejs.org/) r128 für die 3D-Darstellung, dazu `OrbitControls` für die Kamera
- Heller und dunkler Modus (folgt der Systemeinstellung)
- Responsive Layout: links das Steuerpult, in der Mitte das 3D-Labor, darunter Messkurve und Erklärung
