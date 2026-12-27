# Büro First Class in 3D
 
Interaktives 3D-Modell eines 12 m² großen Büros, eingerichtet wie die First Class eines Verkehrsflugzeugs. Ein Regler zieht den Raum in 14 Baugruppen auseinander, vom Komfortsessel über die Bahnsitze bis zur Fallblatt-Abflugtafel.
 
Das Projekt besteht aus einer einzigen HTML-Datei. Sie braucht keinen Server, keinen Build-Schritt und keine Internetverbindung.
 
![Das Büro in der Explosionsansicht: Wände, Decke und Möbel sind auseinandergezogen und nummeriert](vorschau.png)
 
## Ansehen
 
GitHub zeigt HTML-Dateien nur als Quelltext an. Zum Ansehen gibt es zwei Wege:
 
1. **Lokal:** `First-Class-Büro-3D.html` herunterladen und im Browser öffnen.
2. **Online:** die Datei über GitHub Pages ausliefern, siehe [Online stellen mit GitHub Pages](#online-stellen-mit-github-pages).
 
Voraussetzung ist ein aktueller Browser mit WebGL, auf dem Rechner oder auf dem Handy.
 
## Bedienung
 
| Aktion | Maus | Touch | Tastatur |
| --- | --- | --- | --- |
| Raum drehen | ziehen | mit einem Finger ziehen | Pfeiltasten |
| Zoomen | Mausrad | zwei Finger auf- und zuziehen | `+` und `-` |
| Teil auswählen | anklicken | antippen | Teileliste mit Tab und Enter |
| Auswahl aufheben | Teil erneut anklicken oder ins Leere klicken | Teil erneut antippen oder ins Leere tippen | `Esc` |
 
Pfeiltasten, `+`, `-` und `Esc` gelten, sobald das Modell den Fokus hat.
 
Die Bedienelemente:
 
- **Zerlegen / Zusammensetzen** fährt die Explosion auf 100 % oder zurück auf 0 %.
- **Regler** stellt jeden Zwischenstand ein. Bis etwa 70 % öffnet sich der Raum, ab etwa 18 % zerlegen sich zusätzlich die Möbel.
- **Von oben / Von vorn / Schräg** wechselt die Kameraansicht.
- **Nachtflug** schaltet zwischen Tageslicht und Kabinenlicht um. Beim Start folgt das Modell dem Farbschema des Systems.
- **Nummern** blendet die Positionsnummern ein und aus.
- **Drehung** lässt den Raum langsam rotieren. Sie stoppt, sobald man selbst dreht.
- **Teileliste** wählt eine Baugruppe aus. Die Kamera fährt auf das Teil, alle anderen dunkeln ab, und im Bedienfeld erscheint die Beschreibung mit Maßen.
 
Wände und Decke, die den Blick ins Innere verstellen, werden automatisch zu Drahtmodellen.
 
## Die 14 Baugruppen
 
| Nr. | Baugruppe | Beschreibung |
| --- | --- | --- |
| 1 | Raumhülle | Wände, Boden und Kabinentür mit Bullauge, Eichenparkett im Fischgrät, linke Wand nachtblau mit Nussbaumsockel |
| 2 | Kabinendecke | Gewölbtes Deckenpaneel mit zwei Lichtkanälen |
| 3 | Modellflieger | Verkehrsflugzeug als Deckenmobile an einem Messingarm |
| 4 | Kabinenwand | Rückwand als Rumpfverkleidung mit sechs hinterleuchteten Kabinenfenstern |
| 5 | Gepäckfächer | Drei Overhead-Bins als Hängeschränke, darunter eine Serviceleiste mit Leselicht |
| 6 | Abflugtafel | Fallblattanzeige, die den Arbeitstag als Abflugplan zeigt |
| 7 | Cockpit-Uhren | Drei Rundinstrumente als Weltzeituhren für Ortszeit, UTC und New York |
| 8 | First-Suite | Komfortsessel in Cremeleder mit Nussbaumschale, Konsole, Leselampe und Ottomane |
| 9 | Bahn-Doppelsitz | Zwei Sitze wie in der 1. Klasse im Zug, mit Abteiltisch |
| 10 | Tragflächentisch | Schreibtisch in Tragflächenform, im Entwurf per Handkurbel höhenverstellbar |
| 11 | Kapitänsstuhl | Drehstuhl nach Art eines Pilotensitzes mit Lammfellauflage und Gurtbändern |
| 12 | Bordtrolley | Halber Airline-Trolley als Rollcontainer mit drei Schüben |
| 13 | Triebwerkstisch | Beistelltisch aus einem Triebwerkseinlauf mit Fan und Glasplatte |
| 14 | Runway-Teppich | Läufer als Landebahn 07/25 mit LED-Bahnbefeuerung |
 
## Was sich im Modell bewegt
 
- Die Cockpit-Uhren laufen mit der echten Uhrzeit.
- Auf der Abflugtafel blättert alle paar Sekunden eine Zeile um.
- Der Modellflieger kreist unter der Decke, und der Fan im Triebwerkstisch dreht sich.
 
Ist im Betriebssystem „Bewegung reduzieren“ eingestellt, laufen nur noch die Uhren.
 
## Annahmen zum Raum
 
- Grundfläche 12 m², angelegt als 4,0 × 3,0 m, Raumhöhe 2,5 m
- Tür in der Vorderwand, Fenster in der rechten Wand, beide frei platziert
- Alle Maße in Metern
 
## Anpassen
 
Der Code des Modells steht im letzten `<script>`-Block der Datei und ist in kommentierte Abschnitte gegliedert. Der Block davor enthält die eingebettete 3D-Bibliothek.
 
| Was | Wo im Code |
| --- | --- |
| Raummaße | `const W = 4, D = 3, H = 2.5` |
| Explosionswege von Wänden und Decke | `WALL_EX`, `CEIL_EX` |
| Explosionsweg eines einzelnen Teils | Aufruf `ex(objekt, x, y, z, stufe)` |
| Zeilen der Abflugtafel | `ROWS` |
| Beschreibungen und Maße in der Teileliste | `INFO` |
| Materialfarben | `DEF` |
| Kameraansichten | `VIEWS` |
| Eine ganze Baugruppe | Block `/* ===== Nummer Name ===== */` |
 
Möbel, Tür und Fenster sind fest positioniert. Wer `W`, `D` oder `H` ändert, muss ihre Positionen in den Baugruppen-Blöcken von Hand nachziehen.
 
## Online stellen mit GitHub Pages
 
1. Die Datei als `index.html` ins Repository legen.
2. Im Repository **Settings** öffnen und in der Seitenleiste unter „Code and automation“ auf **Pages** gehen.
3. Unter „Build and deployment“ bei „Source“ **Deploy from a branch** wählen, dann den Branch (meist `main`) und den Ordner `/ (root)`, und speichern.
4. Kurz darauf ist das Modell unter `https://<benutzername>.github.io/<repository>/` erreichbar.
 
Mit GitHub Free steht Pages nur für öffentliche Repositories zur Verfügung. Behält die Datei einen anderen Namen als `index.html`, gehört dieser Name ans Ende der Adresse.
 
## Technik
 
- [three.js](https://threejs.org/) r128 für die Darstellung, in die Datei eingebettet
- Alle Formen entstehen im Code aus Grundkörpern, Extrusionen und Rotationskörpern, ohne externe 3D-Modelle
- Parkett, Landebahn, Abflugtafel und Zifferblätter sind auf Canvas gezeichnete Texturen
- Schriften Sofia Sans und Sofia Sans Condensed, als variable Schriften eingebettet
- Dateigröße rund 0,8 MB, keine Netzwerkanfragen
 
## Lizenzen der eingebetteten Bestandteile
 
- three.js: MIT-Lizenz, Copyright 2010–2021 Three.js Authors
- Sofia Sans und Sofia Sans Condensed: SIL Open Font License 1.1, Copyright 2019 The Sofia Sans Project Authors
