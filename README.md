# Matheapps

Kleine Web-Apps für den Mathematikunterricht in der Grundschule (NRW, Klasse 1–4).
Jede App ist eine eigenständige HTML-Seite ohne Build-Schritt und ohne Server.
Gedacht für iPad, Handy und Digiboard (iPad gespiegelt).

| Ordner | App | Inhalt |
|---|---|---|
| `blitzrechnen/` | Blitzrechnen | Zehner-/Zwanzigerfeld kurz zeigen, Würfel, Vorlesefunktion |
| `schuettelbox/` | Schüttelbox und Zahlenhaus | Zahlzerlegung mit Schüttelbox, Wendeplättchen oder Würfeln, Zahlenhaus, Partnermodus |
| `zahlenstrahl/` | Zahlenstrahl | Zahl zeigen, Welche Zahl?, Nachbarzahlen, Schätzen, Lücken füllen, Zahlen verbinden (Ballons); Länge 10/20/100, Anfang frei oder zufällig, Beschriftung einstellbar, Lupe ab 100 |
| `zehnerbus/` | Zehnerbus | Zehnerübergang: Einsteigen (plus), Aussteigen (minus), gemischt; zwei Teilschritt-Fragen; Busbahnhof mit vollen Bussen; Ziel 20/50/100 |
| `zahlenmauern/` | Zahlenmauern | Zahlenmauer (3 oder 4 Stufen) und Rechendreieck (mit Plättchen oder Zahlen); Ausrechnen, Lücken, Deckstein; Zahlenraum 10/20; gestufte Hilfe mit rot/blau |

Startseite: `index.html` im Hauptordner – dort wählt man die App. Jede App lässt sich auch direkt über `index.html` im jeweiligen Ordner öffnen.

Gemeinsam für alle Apps im Hauptordner: `impressum.html`, `datenschutz.html`, `recht.css`, `icon.svg`, `apple-touch-icon.png` und die Schrift Andika in `fonts/` (SIL Open Font License, lokal ausgeliefert, kein Google-Server). Die Schüttelbox hat eine eigene Kopie der Schrift in `schuettelbox/fonts/`.

Neue App hinzufügen: Ordner mit `index.html` und `icon.svg` anlegen, in der Fußzeile auf `../`, `../impressum.html` und `../datenschutz.html` verlinken, eine Karte in die Startseite eintragen und die Datenschutzerklärung ergänzen, falls die App etwas Neues speichert oder nutzt (z. B. Mikrofon).

## Einstellungen per Link

In beiden Apps gibt es in den Einstellungen „Link kopieren“. Ein solcher Link öffnet die App genau so eingestellt – praktisch, um Kindern oder Gruppen einen fertigen Link zu geben. Link-Einstellungen gelten nur für diese Sitzung und werden auf dem Gerät nicht gespeichert. Namen und Lehrkraft-Code kommen nie in den Link.

- **Blitzrechnen** (`blitzrechnen/?…`): `spiel` (blitz, dazuweg, vergleichen, rueckwaerts, wuerfel), `feld` (10, 20), `anordnung` (links, oben, untereinander), `bild` (fuchs, eule, mix, punkte, punkte5), `fragen` (wieviele, frei, obenunten, mehr, bis, nachbarn, doppelt, haelfte, wie – mit Komma), `fragemodus` (alle, eine), `richtung` (dazu, weg, beides), `schritt` (1–3), `neu` (farbe, rahmen, beides), `blitz` (1, 2, 3, 5, lehrkraft), `nochmal` (1, 3, unbegrenzt), `wuerfel` (1–3), `reihen` (1, 2), `farbe`/`farbe2` (rot, blau, gruen, gelb, weiss), `summe` (10, 20, alle), `vorlesen` (aus, fragen, alle), `tempo` (langsam, normal), `zahlen` (z. B. `5-8,12`).
  Beispiel: `blitzrechnen/?spiel=blitz&feld=20&blitz=2&fragen=wieviele`
- **Schüttelbox** (`schuettelbox/?…`): `zahl` (oder `n`), `zr` (10, 20, 100), `ansicht` (beide, box, haus), `null` (1 = mit 0, 0 = ohne 0), `material` (oder `mat`: box, plaettchen, wuerfel), `kammern` (offen, links, rechts, beide, zufall), `eintragen` (auto, kinder), `plus` (knopf, immer, aus), `wuerfel` (dach, kammer), `kugeln` (echt, gleich), an/aus mit 1/0: `boxzahl`, `ordnen`, `leer`, `muster`, `anzahl`, `linien`, `ton`, `vorlesen`, `partner`, `kinder` (Kinder-Ansicht; beenden über „🔒 Lehrkraft“ mit Rechenfrage).
  Beispiel: `schuettelbox/?zahl=7&ansicht=haus&null=0`
- **Zahlenstrahl** (`zahlenstrahl/?…`): `spiel` (zeigen, welche, nachbarn, schaetzen, luecken, verbinden), `zr` (5–10, 20, 100 = Länge), `anfang` (Zahl oder zufall), `raum` (10, 20, 50, 100 – Zahlenraum bei zufälligem Anfang), `beschriftung` (alle, fuenfer, zehner, ende, einige), `vorgegeben` (1, 2, 3 – Anzahl der Zahlen bei „einige“), `luecken` (2, 3, 4, 5, alle – Kästchen beim Spiel „Lücken füllen“), `vorlesen` (aus, aufgaben, alles).
  Beispiel: `zahlenstrahl/?spiel=zeigen&zr=10&anfang=10`
- **Zehnerbus** (`zehnerbus/?…`): `art` (plus, minus, gemischt), `ziel` (20, 50, 100), `wuerfel` (10, 2, 3), `einfach` (auto, fragen = auch ohne Zehnerübergang rechnen), `fahrten` (10, 20, endlos – nur bei gemischt), `start` (auto, kinder = Kinder tippen die Anfangszahl ein), `vorlesen` (aus, aufgaben, alles). Beispiel: `zehnerbus/?art=gemischt&ziel=50&fahrten=10&einfach=fragen`
- **Zahlenmauern** (`zahlenmauern/?…`): `format` (mauer, dreieck), `stufen` (3, 4), `innen` (plaettchen, zahlen – nur Dreieck, ab `zr` 50 immer Zahlen), `zr` (10, 20, 50, 100), `art` (ausrechnen, luecken, deckstein – beim Dreieck gilt deckstein als luecken), `null` (1 = Steine mit 0, 0 = ohne), `vorlesen` (aus, an)
  Beispiel: `zahlenmauern/?format=mauer&stufen=4&zr=20&art=luecken`

## Arbeitsblätter (Schüttelbox)

In den Einstellungen der Schüttelbox: „🖨 Arbeitsblätter öffnen“. Sechs Blätter, passend zu den Ansichten:

- **Nur Haus:** ① Haus mit Lücken, ② Ganzes Zahlenhaus, ③ Geordnetes Haus (mit +1/−1)
- **Nur Box:** ④ Box-Bilder, ⑤ Box mit Deckel
- **Box + Haus:** ⑥ Schüttel-Protokoll (Kugeln einmalen, Zerlegung ins Haus)

Zahlen 2–10 frei wählbar (eine Zahl oder mehrere = gemischt), mit oder ohne 0, Lösungsblatt, „Neue Zahlen“. Mini-Übungsheft (Deckblatt + 3, 5, 7, 9, 11 oder 15 Seiten): mehrere Blatt-Arten anklickbar (Häuser und Boxen gemischt), die Seiten wechseln sich ab. Zahlen kommen wie von einem Kartenstapel – erst wenn alle dran waren, kommt eine wieder; pro Zahl werden andere Zeilen, Lücken und Box-Bilder gewählt. Die erste Aufgabe ist immer ein gelöstes Beispiel (★). Für Schwarz-Weiß-Druck ist die linke (rote) Seite zusätzlich schraffiert. Gedruckt wird über den Browser (A4 hoch, Ränder: keine). Option „Als Broschüre (A5, gefaltet)“: je zwei A5-Seiten auf A4 quer in Falzreihenfolge (Deckblatt außen, auf Vielfaches von 4 aufgefüllt) – Drucker: Querformat, beidseitig, „oben nach unten“ wenden (kurze Kante), in der Mitte falten. Jede Druckseite hat etwas Luft, damit Safari/iPad beim Drucken oder Speichern als PDF keine leeren Zwischenseiten erzeugt. Lösungen kommen danach als eigene Druckseiten (nicht ins Kinderheft). „Lösungen kompakt“ (Standard beim Heft): alle Lösungen als Übersicht mit Mini-Häusern und Gleichungen, je Heftseite ein Block – meist 1–2 Seiten statt einer Seite pro Blatt.

**Hefte speichern:** „⭐ Merken“ speichert das aktuelle Heft mit Namen auf diesem Gerät (localStorage, Liste „📂 Gemerkte Hefte“: öffnen, Link, löschen). „🔗 Link“ erzeugt `schuettelbox/?heft=…` – der Link enthält Einstellungen und einen Würfel-Code (seed) und erzeugt auf jedem Gerät genau dasselbe Heft samt Lösungen. Format: `1~Blattarten~Zahlen~Optionen~Seiten~Code` (Blattarten l g o b d p, Optionen z = mit 0, l = Lösung, h = Heft, b = Broschüre). Wird die Aufgaben-Erzeugung später grundlegend geändert, Versionsnummer (erste Stelle) erhöhen, damit alte Links nicht stillschweigend andere Hefte ergeben.

## Arbeitsblätter (Zahlenstrahl)

In den Einstellungen des Zahlenstrahls: „🖨 Arbeitsblätter öffnen“. Sieben Blätter: **Zahlen eintragen**, **Pfeile zeichnen**, **Schätzen** (leerer Strahl, Lösung mit Toleranzbereich), **Nachbarzahlen**, **Weiterzählen** (vorwärts/rückwärts), **Hüpfen am Strahl** (plus/minus, oft über den Zehner), **Zahlen verbinden** (Luftballons durcheinander über dem Strahl, mit Linien verbinden). Länge 5–10/20/100, Anfang frei oder zufällig je Strahl (Zahlenraum bis 10/20/50/100), Beschriftung einstellbar, bei „Zahlen eintragen“ auch „Nur einige Zahlen“ (1–3 vorgegeben, Anfang selbst finden). Gleiches Gerüst wie bei der Schüttelbox: Beispiel ★, Lösung, Übungsheft mit gemischten Blatt-Arten, Broschüre mit Heftrand, kompakte Lösungen, Merken und Heft-Link (`zahlenstrahl/?heft=1~Blattarten~Länge.Anfang~Beschriftung~Optionen~Seiten~Code`, Blattarten e p s n w h v, Anfang r, r10, r20, r50 = zufällig im Zahlenraum; Beschriftung g1–g3 = einige; optionales 8. Feld = Lücken pro Strahl bei „Zahlen eintragen“: 2–6 oder a = alle, fehlt es, gilt der Standard).

## Arbeitsblätter (Zehnerbus)

In den Einstellungen des Zehnerbusses: „🖨 Arbeitsblätter öffnen“. Drei Blätter, immer mit Zehnerübergang: **Einsteigen** und **Aussteigen** (Bus mit 10 Plätzen, erster Teil rot schraffiert, zweiter Teil blau, dazu die Plus- bzw. Minusaufgabe) und **Rechenweg** (z. B. 26 + 7 = 33 über 30). Zahlenraum bis 20/50/100. Gleiches Gerüst wie Schüttelbox und Zahlenstrahl: Beispiel ★, Lösung, Übungsheft, Broschüre, kompakte Lösungen, Merken und Heft-Link (`zehnerbus/?heft=1~Blattarten~Zahlenraum~Optionen~Seiten~Code`, Blattarten e a r).

Stufen bei Einsteigen/Aussteigen: **1** Zahl der Fahrgäste steht da · **2** Kinder zählen die Fahrgäste selbst (volle Busse im Busbahnhof als kleine Busse mit 10) · **3** zusätzlich die Ein-/Aussteigenden nur als Punktebild, Aufgabe „☐ + ☐ = ☐“. Heft-Code mit Stufe als 7. Feld (alte Codes → Stufe 1).

## Arbeitsblätter (Zahlenmauern)

In den Einstellungen der Zahlenmauern: „🖨 Arbeitsblätter öffnen“ (übernimmt die aktuellen App-Einstellungen). Sechs Blätter: **Mauern ausrechnen** (untere Reihe gegeben; 3 Stufen 8 Mauern pro Seite, 4 Stufen 6), **Mauern mit Lücken** (gemischt gegeben, eindeutig und schrittweise lösbar), **Deckstein-Mauern** (Deckstein und ein Teil der unteren Reihe), **Dreiecke ausrechnen** und **Dreiecke mit Lücken** (4 pro Seite, innen Plättchen oder Zahlen) sowie **Entdecker-Päckchen** (3 Mauern mit 3 Stufen nebeneinander, die untere Reihe ändert sich Schritt für Schritt, „Was fällt dir auf?“ mit 2 Schreiblinien). Einstellbar: Stufen 3/4, Zahlenraum 10/20/50/100 (ab 50 immer Zahlen statt Plättchen; Deckstein bzw. Außensummen meist in der oberen Hälfte; Entdecker-Päckchen dann in Zehnerschritten), Steine mit 0 ja/nein, Innen Plättchen/Zahlen. Die Aufgaben kommen aus demselben Generator wie in der App. Gleiches Gerüst wie Schüttelbox, Zahlenstrahl und Zehnerbus: Beispiel ★, Lösung (grau kursiv), Übungsheft mit gemischten Blatt-Arten, Broschüre mit Heftrand, kompakte Lösungen, Merken und Heft-Link (`zahlenmauern/?heft=1~Blattarten~Stufen~Zahlenraum~Optionen~Seiten~Code`, Zahlenraum 10, 20, 50 oder 100, Blattarten a l d r u e = Mauern ausrechnen, Mauern mit Lücken, Deckstein, Dreiecke ausrechnen, Dreiecke mit Lücken, Entdecker; Optionen z = mit 0, n = Innen Zahlen, l = Lösung, h = Heft, b = Broschüre).
