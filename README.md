# SIESTA — Zeitstrahl Ixchapa

**S**istema de **I**ndices, **E**femérides y **S**ucesos **T**emporalmente **A**notados
*System aus Verzeichnissen, Kalenderdaten und zeitlich verzeichneten Ereignissen*

Interaktiver Zeitstrahl über die gesamte Chronologie Ixchapas — 1490 bis 2027,
861 Einträge, hierarchisiert in vier Stufen.

**Starten:** Doppelklick auf `SIESTA starten.html`. Kein Server, kein Build.

Der Name folgt dem Muster von P-I-P-I: Die Auflösung ist todernst, das Kürzel heißt
„Nickerchen". Fünfhundert Jahre Geschichte, gelesen im Liegen.

---

## 1. Was die App zeigt

Die Rohdaten sind kein Ereigniskatalog, sondern ein **Zitatspiegel**: 967 Zeilen aus
349 Entitäten. „Landung der Spanier" steht viermal darin, „Aufstand von Yarico" fünfmal —
einmal aus Sicht der Person, einmal aus Sicht des Ortes, einmal aus Sicht des Dokuments.
Eine reine Zeitsortierung würde also 967 Punkte zeigen, von denen rund 300 eigentliche
Ereignisse sind.

Deshalb hat der Zeitstrahl **zwei Achsen**: Zeit *und* Rang.

### Zeitebenen

| Ebene | Einheit | Anzahl | Wo in der App |
|---|---|---|---|
| 1 | Epoche | 7 | Übersicht, farbige Karten |
| 2 | Jahrzehnt | 32 | Klappen im Strahl |
| 3 | Jahr | 157 | Jahrblock mit Jahreszahl links |
| 3b | Monat | 12 (nur 2026) | erscheint nur, wo Daten es hergeben |
| 4 | Eintrag | 861 | klickbare Zeile |

Tage und Monate stehen im Text des Eintrags („Verhaftung der sieben Lehrer (12. Juni)").
Sortiert wird nach Tag nur dort, wo ein Monat erkannt wurde.

### Die sieben Epochen

| # | Epoche | Überschrift | Zeitraum | Einträge |
|---|---|---|---|---|
| 0 | Präkolonial | Bevor die Eile begann | bis 1519 | 2 |
| 1 | Kolonialzeit | Ordnung für die anderen | 1519–1803 | 20 |
| 2 | Unabhängigkeit & Zuckeraristokratie | Zucker verkauft sich besser | 1804–1897 | 86 |
| 3 | Zuckerrepublik | Die Firma und der Vertrag | 1898–1953 | 100 |
| 4 | Diktatur | Der General und der Vogel | 1954–1983 | 132 |
| 5 | Demokratisierung | Ein Konsens, der selten hält | 1984–1999 | 123 |
| 6 | Gegenwart | Wer eigentlich woher kommt | ab 2000 | 391 |

Die Schnitte 1519 / 1804 / 1898 / 1997 / 2003 stammen aus den Kapitelgrenzen der
`geschichte_ixchapas_kapitel_01–05`. Die Schnitte **1954** (Putsch des General Ferrán)
und **1984** (Ende der Diktatur) sind Neuschnitte: Die Kapitel kennen sie nicht, aber
die Diktatur ist mit 132 Einträgen der dichteste Block vor 2000, und 1984 ist die
härteste Zäsur der Datei.

### Orthogonale Achsen

**Umfang** — der Umschalter oben links. Jeder Knopf zeigt zwei Zeilen: den Namen mit der
Zahl der sichtbaren **Zeilen** (nicht Einträge — eine Fassungsgruppe zählt einmal) und
darunter, was dazukommt:

| Stufe | Zeilen | was dazukommt |
|---|---|---|
| **Meilensteine** | 87 | Marker, Kriege, Verfassungen |
| **Chronik** | 406 | + Gründungen, Ämter, Gesetze |
| **Archiv** | 768 | + Biografika, Alltag, Story-Details |

Die drei Wörter steigern sich: Ein Meilenstein ist ein Marker, eine Chronik notiert das
Bemerkenswerte, ein Archiv hebt alles auf. Die Erklärung steht auf **jedem** Knopf, nicht
nur auf dem aktiven.

**Themenstrang** — die Chips unter der Filterleiste, zentriert. Jeder zeigt Piktogramm,
Name und Zahl. Aus der Ausgangslage „alle" heraus wählt ein Klick **nur diesen Strang**
an; weitere Klicks fügen hinzu oder nehmen heraus.

**Quellentyp** — die Chips darunter, gleicher Stil, zentriert, eigene Farben. Gleiche
Logik.

Darunter zwei Knöpfe: **Alle anwählen** und **Auswahl aufheben**. „Auswahl aufheben"
leert die Auswahl — dann bleibt kein Eintrag übrig, bis wieder etwas angewählt wird.

> **Abweichung vom vereinbarten Entwurf:** Geplant waren sieben Stränge. Beim Auszählen
> zeigte sich, dass 14 Einträge (Hurrikane, Vulkanausbruch, Busunglück) sonst unter
> „Gewalt & Konflikt" gelandet wären. Sie haben deshalb einen eigenen achten Strang
> bekommen. Wer das nicht will, setzt in `daten.js` bei diesen Einträgen `strang` auf 2.

### Der Eintrag

```
[Urne] ◆ 1984  Ende der Diktatur [Stern]        3 Belege   [2 Fassungen]
```

| Schicht | Bedeutung |
|---|---|
| **Strang-Pikto** | vorne, in der Strangfarbe — ersetzt den farbigen Punkt |
| **◆** | Rang-Marke — nur bei Meilensteinen |
| **Akteur** | aus der Quelle vorangestellt, wenn der Text ihn nicht selbst nennt — **anklickbar**, springt in die Suche nach dieser Entität |
| **Hauptsatz** | alles vor `;` oder `–`; der Zusatz danach tritt gedämpft zurück |
| **Typ-Pikto** | direkt hinter dem Text, in Textfarbe, 55 % Deckkraft |
| **Meta** | nur noch die Belegzahl |

### Piktogramme

Alle Zeichen sind Inline-SVG (24 × 24, Strichzeichnung) und stehen im `PIKTO`-Objekt
oben im Script. Keine Bilddateien, funktioniert offline, nimmt über `currentColor` jede
Farbe an.

**Die acht Stränge** — Farbe aus `straenge[].farbe`, erscheinen vor jedem Eintrag und in
den Filter-Chips:

| Strang | Zeichen |
|---|---|
| Politik & Staat | Urne mit Stimmzettel |
| Wirtschaft & Arbeit | Fabrik mit Sägezahndach |
| Gewalt & Konflikt | Achtzackiger Aufprall |
| Gesellschaft, Religion & Bildung | Zwei Figuren |
| Kultur, Medien & Sport | Theatermaske |
| Mythos & Erzählung | Sternenfunke |
| Weltgeschichte | Globus mit Meridian |
| Natur & Unglück | Wolke mit Blitz |

**Die sieben Typen** — in Textfarbe, erscheinen hinter dem Text jedes Eintrags:

| Typ | Zeichen |
|---|---|
| Person | Kopf und Schultern |
| Ort | Kartenmarke |
| Institution | Säulenbau |
| Dokument | Blatt mit Zeilen |
| Story | Sprechblase |
| Ereignis | Fünfzackiger Stern |
| Konzept | Glühbirne |

Die Filter-Chips zeigen nur noch Pikto und Zahl; der Name steht im Tooltip. Die Legende
unter dem Übersichtsdiagramm ist entfallen — die Strangfarben erklären sich jetzt über
die Chips selbst.

Der **Akteur-Präfix** repariert 245 Einträge, die sonst nur „Geburt", „Tod" oder
„Amtsantritt als Präsident" heißen. Er greift nur, wenn vier Bedingungen gelten: genau
eine Quelle, ein echter Akteur (Person, Institution, Ort, Konzept — nicht Dokument oder
Story), höchstens sechs Wörter, und der Name kommt im Text nicht schon vor.

### Verlinkung in die Suche

Jeder Akteur auf einer Zeile und jeder Beleg im Detail ist eine **Sprungmarke**. Ein
Klick setzt die Entität in den Filter der erweiterten Suche, klappt das Panel auf und
zeigt die Treffer:

```
Zeile:   Schwester Beatriz de la Cruz · Geburt (ca.)
         └─ Klick → 7 Einträge dieser Person, 1815 bis 1926

Detail:  Belege
         PERSON   Schwester Beatriz de la Cruz
         └─ Klick → dasselbe
```

So hangelt man sich durch den Korpus, ohne einen Namen zu tippen. Mehrere Klicks
sammeln Entitäten (ODER-verknüpft); „Zurücksetzen" im Panel räumt sie wieder ab.

### Fassungen

Dasselbe Ereignis steht oft mehrfach im Korpus — einmal als kanonisches Ereignis, einmal
aus Sicht einer Person, einmal aus Sicht eines Dokuments:

```
1984  ereignis  "Ende der Diktatur"
1984  dokument  "Ende der Diktatur; Beginn des Hotelprojekts"
1984  person    "Ende der Diktatur; Rückkehr nach Ixchapa nach 30 Jahren Exil"
```

Solche Fälle werden zu **einer Zeile** gebündelt. Die Überschrift trägt die kanonische
Fassung (Ereignis vor den anderen, dann die meisten Belege, dann der kürzeste Text), die
Varianten klappen über den Knopf „2 Fassungen" darunter auf und stehen im Detail unter
„Fassungen". **Nichts wird gelöscht.**

Die Regel: gleiches Jahr, und der Kern (alles vor `;` oder `–`, ohne Klammern) ist
gleich, enthält den anderen oder deckt sich zu mindestens 50 % (Jaccard über die
Inhaltswörter). Das ergibt **70 Gruppen mit 163 Einträgen** — der Strahl zeigt 768 statt
861 Zeilen.

**Die Überschrift einer Gruppe** wird bestimmt nach: Ereignis-Quelle → niedrigster Rang →
meiste Belege → kürzester Text. Der Rang steht bewusst vor der Belegzahl, sonst gewinnt
ein gut belegter, aber nebensächlicher Satz gegen den Hauptsatz.

**Sechs Grenzfälle** sind von Hand ausgenommen, weil die weiche Regel dort zu weit greift:
Tod und Gründung (1892), Verhaftung und Verschwinden (1981), Skandal und Verhaftung
(2025), Debatte und Einbringung (2026) — jeweils zwei Schritte eines Vorgangs —, zwei
verschiedene Personen, die im selben Jahr in Ixchapa ankommen (2026), und „Überredet
Marek Balcázar beizutreten" (2024), das eine andere Handlung mit anderem Subjekt ist.
Bei den beiden Dreier-Gruppen sind nur die zusammengehörigen Zeilen gebündelt.

**Filter greifen auf die ganze Gruppe.** Eine Fassungsgruppe ist ein Ereignis, deshalb
zählt für Rang und Strang ihr bestes Mitglied: Die Gruppe erscheint auf der Stufe ihres
niedrigsten Rangs und in jedem Strang, in dem eine ihrer Fassungen steht. Die Stränge der
einzelnen Fassungen bleiben dabei unangetastet — sie zu vereinheitlichen würde
Fehlklassifikationen der Überschrift auf alle Fassungen übertragen (ein Vulkanausbruch
würde zur Politik, weil seine kürzeste Fassung so einsortiert ist).

### Ähnliche Einträge

Was die Regel nicht bündelt, bleibt getrennt — aber nicht unkommentiert. Das
Detail-Overlay zeigt unten eine Liste **„Ähnliche Einträge"**: Einträge aus demselben
Jahr, deren Kernwörter sich zu mindestens 50 % decken (Jaccard, ohne Füllwörter).

Das fängt die Fälle, die bewusst getrennt bleiben:

```
2026  Ankunft in Ixchapa (Austauschprogramm)
      → Ankunft in Ixchapa als Gastwissenschaftlerin

2026  Debatte um die 'Ley de la balanza'
      → Einbringung der Ley de la balanza
      → Ley de la balanza eingebracht
```

Ein Klick öffnet den ähnlichen Eintrag. Es wird nichts zusammengeführt — der Hinweis
sagt nur: „schau auch hier".

---

## 2. Dateien

```
SIESTA/
├─ SIESTA starten.html       ← App: Markup, CSS, Logik
├─ daten.js                  ← Inhalte (window.ZEITSTRAHL_DATA)
└─ README.md                 ← diese Datei
```

`daten.js` liegt bewusst **neben** der App und nicht in
`Dokumentenlager/Infrastruktur/daten.js`: Dort stehen die Live-Werte des Parlaments
(Sitze, Werte, Gesetze). Die Zeittafel ist dagegen ein statischer Korpus aus 861 Zeilen —
sie würde die Parlamentsdatei auf das Vierfache aufblähen. Eine `daten.json`-Kopie gibt
es aus demselben Grund nicht: Sie wäre 200 KB totes Gewicht, das auseinanderläuft.

---

## 3. Woher die Daten kommen

`daten.js` wird **einmalig** aus `Kompendium/08_zeittafel/zeittafel.json` erzeugt und
trägt die Hierarchie bereits mit sich. Die App rechnet nichts nach — sie liest nur
`epoche`, `strang`, `rang`, `person`, `von`, `bis`, `monat`, `tag`.

Feldaufbau eines Eintrags:

```js
{"i":6,"jahr":"1541","von":1541,"bis":null,"ca":false,"monat":null,"tag":null,
 "text":"Gründung als Kolonialhauptstadt; erste Kathedrale","typ":"ort",
 "quellen":["ort.puerto_almirante"],"epoche":1,"strang":3,"rang":2,"person":false}
```

| Feld | Bedeutung |
|---|---|
| `i` | Originalindex in der Zeittafel — letzter Sortierschlüssel, hält die Dateireihenfolge stabil |
| `jahr` | Originalangabe der Quelle, unverändert („1875–1885", „ca. 1490", „17. Jh.") |
| `von` / `bis` | aufgelöste Jahreszahlen; bei Spannen beide gesetzt |
| `ca` | ungefähre Datierung |
| `monat` / `tag` | nur wo die Quelle ein Datum nennt |
| `typ` | `person`, `ort`, `institution`, `dokument`, `story`, `konzept`, `ereignis` |
| `quellen` | alle Entitäten, die dieses Ereignis erwähnen (nach dem Zusammenführen der Doppel) |
| `epoche` | 0–6, `-1` = ohne Jahr |
| `strang` | 0–7 |
| `rang` | 1 Meilensteine · 2 Chronik · 3 Archiv |
| `person` | Biografikum |
| `gruppe` | Nummer einer Fassungsgruppe (gleiches Jahr, gleicher Kern), sonst `null` |
| `kanon` | `true` = diese Fassung trägt die Überschrift ihrer Gruppe |

Dazu ein zweiter Block `namen{}`: die Anzeigenamen aller 349 Entitäten, aus den
`name`-Feldern des Kompendiums gelesen. Die Quellen in `quellen[]` sind IDs
(`person.candelaria_uxul`); `namen` sagt, wie sie heißen („Candelaria Uxul").
Die App liest nur — sie leitet nichts aus den IDs ab.

### Bereinigung

- **967 → 861:** 106 zeichengleiche Doppel (gleiches Jahr, gleicher Text, andere Quelle)
  sind zu einer Zeile zusammengeführt; alle Quellen stehen in `quellen[]`.
- **163 → 70:** Fassungen desselben Ereignisses sind zu Gruppen zusammengefasst
  (siehe „Fassungen" unten).
- **7 Einträge ohne Jahr** („Heute", „täglich", „Ursprünglich", „17. Dezember") stehen
  hinter dem Link „Einträge ohne Jahr" unter dem Kartenraster — nicht einsortiert,
  nicht gelöscht.
- **38 Spannen** („1521–1538") sind als `von`/`bis` aufgelöst und erscheinen als eigener
  Jahrblock mit der Originalangabe als Beschriftung.

### Die Zuordnung ist eine Heuristik

`epoche`, `strang` und `rang` sind über Schlüsselwörter vergeben, nicht von Hand geprüft.
Das Ergebnis liegt in `daten.js` und **darf dort korrigiert werden** — die App liest nur
die Werte. Zwei bekannte Unschärfen:

- „Entstehung des Tayano-Kriollo (Beginn der Sklaverei)" steht auf Rang 1, weil der
  Klammerzusatz ein Meilenstein-Stichwort enthält.
- Das Feld `kategorie` des Kompendiums wurde **nicht** verwendet: 165 geprüfte Entitäten
  liefern über 120 verschiedene Werte, die meisten davon Einzelstücke („Symbol / Hund",
  „Brauchtum / Statistik"). Als Filter wäre das unbrauchbar.

---

## 4. Bedienung

| Element | Wirkung |
|---|---|
| Epochen-Karte | öffnet den Strahl dieser Epoche |
| Balken im Übersichtsdiagramm | öffnet die Epoche und springt zum Jahrzehnt |
| Jahr im Epochen-Diagramm | springt zum Jahrblock |
| Jahrzehnt-Klappe | öffnet/schließt die Jahre |
| Eintrag | öffnet das Detail mit Jahr, Strang und allen Belegen |
| Akteur auf einer Zeile | springt in die Suche nach dieser Entität |
| Beleg im Detail | dasselbe — Entität in den Filter, Treffer anzeigen |
| Suchfeld | Volltextsuche ab zwei Zeichen, höchstens 200 Treffer |
| Knopf „Erweitert" | öffnet die erweiterte Suche (siehe unten) |
| Haus-Knopf | zurück zur Übersicht |
| `Esc` | schließt das Detail und die Entitätsliste |

### Erweiterte Suche

Sechs Facetten, die sich beliebig kombinieren lassen. Die Trefferzahl steht neben dem
Knopf „Erweitert", sobald eine Facette greift.

| Facette | Wirkung |
|---|---|
| **Zeitraum** | Jahr von–bis. Prüft **Überlappung**, nicht Einschluss: Wer 1880–1882 sucht, findet „1875–1885". Einträge ohne Startjahr fallen heraus. „Spannen mitzählen" abwählen = nur genaue Jahre |
| **Entität** | Tippbares Feld über alle 349 Entitäten. Der Fächer im Kopf grenzt nach Typ ein (Personen 118, Orte 20, Institutionen 56, Dokumente 46, Stories 50, Ereignisse 47, Konzepte 12), die Liste ist nach Typ gruppiert und zeigt je Entität die Zahl der Einträge. Mehrere Entitäten sind **ODER**-verknüpft |
| **Volltext** | „alle Wörter" (UND) oder „irgendein Wort" (ODER) — plus ein Feld für Ausschlüsse |
| **Datierung** | genaues Jahr (807) · Zeitspanne (47) · circa (4) · ohne Jahr (7) |
| **Belege** | nur Einträge mit mindestens zwei Quellen (83) — „was ist verbürgt?" |

Die Entitätssuche ist der eigentliche Grund für das Panel: 323 der 861 Einträge stammen
aus Person-Entitäten, und viele heißen nur „Geburt", „Tod" oder „Amtsantritt". Wer nach
einem Namen sucht, findet sie im Text nicht — über die Quelle schon.

Gespeichert wird in `localStorage` unter `ixchapa_zeitstrahl_v1`: Umfang, aktive Stränge,
aktive Typen, die zuletzt geöffnete Epoche und alle Facetten der erweiterten Suche.
**Keine Stammdaten** — die stehen ausschließlich in `daten.js`.

---

## 5. Gestaltung

Farben stehen ausschließlich im `THEME`-Objekt oben im Script und werden beim Start in
CSS-Variablen geschrieben; im CSS steht nur `var(--…)`. Schrift ist Cormorant Garamond
mit Georgia-Fallback, Hintergrund Creme mit radialem Verlauf, Rahmen in Gold.

Über den Baukasten hinaus wurden drei zusätzliche Farbvariablen eingeführt, weil die
vorgegebene Trennlinie `rgba(242,232,212,.12)` auf Creme unsichtbar ist:
`--line-soft` (Rahmen), `--line-strong` (betonte Rahmen) und `--panel-fest`
(lesbare Kartenfläche). Sie stehen ebenfalls im `THEME`-Objekt.

Die Epochen- und Strangfarben sind Teil der Daten (`daten.js`) und werden als
`--ec` bzw. `--sc` an die jeweilige Karte gesetzt.

### Der Kopf

Die Überschrift schreibt die spanische Auflösung aus; die sechs Anfangsbuchstaben stehen
in Goldkästchen. Darüber spannen sich **Bögen von Kästchen zu Kästchen** — gezeichnet aus
den echten Positionen im Layout (`drawTitleArcs()`), nach jedem Umbruch und nach dem
Laden der Schrift neu.

Darunter eine Pille mit der deutschen Auflösung in Gold:

> System aus Verzeichnissen, Kalenderdaten und zeitlich verzeichneten Ereignissen

Das Kürzel selbst steht nur noch in den Kästchen — als Wort wäre es doppelt.

### Der Kondor

Über dem Übersichtsdiagramm fliegt ein Kondor von links nach rechts: 30 Sekunden pro
Durchlauf, mit leichtem Auf und Ab und einem ruhigen Flügelschlag alle 3,6 Sekunden.

Reines CSS (`@keyframes`), kein JavaScript, ein einziger SVG-Pfad. Bei
`prefers-reduced-motion: reduce` bleibt er weg — wer Bewegung im System abgeschaltet hat,
bekommt sie auch hier nicht.

### Die sieben Karten der Übersicht

Die sieben Epochen stehen ab 1240 px Breite in **einer Reihe** und laufen nach unten:
**Überschrift → Bild → Zeitraum, Zahl, Text**. Darunter bricht das Raster auf vier, zwei
und eine Spalte um. Die Einträge ohne Jahr haben keinen eigenen Kasten mehr — unter dem
Raster steht ein Link „N Einträge ohne Jahr".

### Der Zeitstrahl einer Epoche

Unter dem Kopf stehen drei Blöcke, darunter eine Leiste:

```
┌──────────────────────┬──────────┬──────────────────────┐
│  Meilensteine 2/5    │ Text 1/5 │  Bild            2/5 │
│  ┌────┬────┐         │ fünf bis │  4:3, bleibt beim    │
│  │ M1 │ M2 │         │ sechs    │  Scrollen stehen     │
│  ├────┼────┤         │ Sätze,   │                      │
│  │ M3 │ M4 │         │ Block-   │                      │
│  ├────┼────┤         │ satz,    │                      │
│  │ M5 │ M6 │         │ goldener │                      │
│  └────┴────┘         │ Grund    │                      │
└──────────────────────┴──────────┴──────────────────────┘
[← Unabhängigkeit]  [1890er 12] [1900er 17] …  [Diktatur →]
                    [Alle Jahrzehnte öffnen] [Alle schließen]
▸ 1890er  12
▸ 1900er  17
```

- **Meilensteine** — links im Raster 2 × 3, **so hoch wie das Bild**: beide sind 2/5
  breit und 4:3, dadurch gleich hoch. Jede Kachel: Miniatur, Jahr, Titel und ein Satz im
  Ixchapa-Ton. Ein Klick öffnet das Detail.
- **Text** — in der Mitte, mit Überschrift (`epochen[].titel`) und fünf bis sechs Sätzen
  (`epochen[].lang`), Blocksatz mit Silbentrennung, auf leicht goldenem Grund.
- **Bild** — rechts, 2/5 breit, bleibt beim Scrollen stehen (`position: sticky`).
- **Jahrzehnt-Leiste** — mittig, ein Knopf pro Jahrzehnt mit der Zahl seiner Einträge,
  darunter „Alle Jahrzehnte öffnen" und „Alle schließen". Ein Klick springt zum Jahrzehnt.
- **Nachbar-Epochen** — links die vorherige, rechts die nächste, jeweils im Farbton ihrer
  Epoche, halbfett und mit umbrechendem Namen (lange Epochen werden zweizeilig). Ein Klick
  wechselt direkt. Am Anfang und Ende fehlt der Knopf.

**Die Meilensteine sind unabhängig von Suche und Filtern.** Sie werden immer aus der
ganzen Epoche gezogen — sonst würden sie beim Tippen im Suchfeld verschwinden.

Darunter folgen die Jahrzehnte mit den Einträgen. Unter 900 px Breite stapeln sich die
drei Blöcke übereinander.

Jede Epoche hat in `daten.js` drei Textfelder: `text` (ein Halbsatz, steht auf der Karte),
`titel` (die Überschrift hier) und `lang` (fünf bis sechs Sätze). Alle drei lassen sich
frei ändern.

### Bilder für die Meilensteine

Die Bilder liegen in zwei Unterordnern:

```
SIESTA/
├─ SIESTA starten.html
├─ daten.js
├─ README.md
└─ bilder/
   ├─ epochen/
   │  ├─ praekolonial.png
   │  ├─ kolonial.png
   │  ├─ unabhaengigkeit.png
   │  ├─ zuckerrepublik.png
   │  ├─ diktatur.png
   │  ├─ demokratisierung.png
   │  └─ gegenwart.png
   └─ meilensteine/
      ├─ ms_1490.jpg
      └─ …
```

| | Epochenbilder | Meilenstein-Bilder |
|---|---|---|
| **Maße** | 800 × 600 px (4:3) | ab 168 × 168, empfohlen 400 × 400 |
| **Angezeigt** | 2/5 der Breite, rechts neben dem Text | 84 × 84 px in der Kachel |
| **Format** | JPG oder PNG | JPG oder PNG |
| **Größe** | unter 200 KB | unter 80 KB |
| **Anzahl** | 7 | 36 |

Die Meilenstein-Bilder sind **quadratisch beschnitten**, die Maße sind aber frei: Alles ab
168 × 168 px ist scharf, 400 × 400 deckt auch große Bildschirme ab, mehr als 800 × 800
bringt nichts. Wer schon 4:3-Bilder hat, kann sie verwenden — sie werden mittig auf 1:1
beschnitten (`object-fit: cover`), das Motiv sollte also in der Mitte sitzen.

Die Pfade stehen in `daten.js` — `epochen[].bild` und `milestoneBilder`. Fehlt eine
Datei, steht „Bild" im Kästchen. Beide werden auf 4:3 beschnitten (`object-fit: cover`),
das Motiv sollte mittig sitzen.

### Die Meilensteine

Pro Epoche werden bis zu sechs Meilensteine gezeigt: höchstens einer pro Jahr, keine
Legenden, pro Jahr die kanonische Fassung. Reicht das nicht für sechs, wird mit weiteren
Rang-1-Einträgen aufgefüllt. Präkolonial hat nur einen — die Epoche besteht aus zwei
Einträgen.

Zu jedem Meilenstein steht ein Satz im Ixchapa-Ton, in `daten.js` unter
`milestoneSaetze`, Schlüssel ist das Jahr:

```js
milestoneSaetze: {
  "1958": "Eine Währung, benannt nach einem Vogel, der bekanntlich fliegt.",
  "1981": "Sieben Lehrer, ein Flugblatt und eine Nacht, über die niemand Auskunft gibt."
}
```

Die Dateinamen folgen dem Startjahr: `ms_<jahr>.jpg`. Bei einer Zeitspanne zählt das
erste Jahr — „1521–1538" wird zu `ms_1521.jpg`.

**Präkolonial** — 1 Meilenstein

| Jahr | Titel | Datei |
|---|---|---|
| ca. 1490 | Der Kondor und der spanische König | `ms_1490.jpg` |

**Kolonialzeit** — 6 Meilensteine

| Jahr | Titel | Datei |
|---|---|---|
| 1519 | Landung der Spanier | `ms_1519.jpg` |
| 1521–1538 | Krieg von Yarico | `ms_1521.jpg` |
| 1541 | Gründung von Puerto Almirante | `ms_1541.jpg` |
| 1573 | Real Cédula de Ixchapa (Encomienda-System) | `ms_1573.jpg` |
| 1650 | Beginn der Sklaverei | `ms_1650.jpg` |
| 1712 | Aufstand von Yarico | `ms_1712.jpg` |

**Unabhängigkeit & Zuckeraristokratie** — 6 Meilensteine

| Jahr | Titel | Datei |
|---|---|---|
| 1804 | Einfluss der Haitianischen Revolution | `ms_1804.jpg` |
| 1811 | Aufstand von San Ildefonso | `ms_1811.jpg` |
| 1819 | Landung von Ibarra | `ms_1819.jpg` |
| 1821 | Unabhängigkeitserklärung | `ms_1821.jpg` |
| 1838 | Abschaffung der Sklaverei | `ms_1838.jpg` |
| 1845 | La Traición de los Cañaverales | `ms_1845.jpg` |

**Zuckerrepublik** — 6 Meilensteine

| Jahr | Titel | Datei |
|---|---|---|
| 1898 | Wachsender US-amerikanischer Einfluss | `ms_1898.jpg` |
| 1903 | Vertrag von San Ildefonso | `ms_1903.jpg` |
| 1912 | Massaker von Cañaveral | `ms_1912.jpg` |
| 1914 | Ausbruch des Ersten Weltkriegs – Beginn der Zucker-Krise | `ms_1914.jpg` |
| 1917 | Erster Generalstreik in der Geschichte Ixchapas – brutal niedergeschlagen | `ms_1917.jpg` |
| 1918 | Ende des Ersten Weltkriegs – ISC kontrolliert über 70% der Zuckerproduktion | `ms_1918.jpg` |

**Diktatur** — 6 Meilensteine

| Jahr | Titel | Datei |
|---|---|---|
| 1954 | Militärputsch | `ms_1954.jpg` |
| 1958 | Einführung der Cóndor | `ms_1958.jpg` |
| 1968 | Beginn der Junta Nacional | `ms_1968.jpg` |
| 1972 | Ende der Cóndor | `ms_1972.jpg` |
| 1978 | Beginn der heimlichen Alphabetisierungskampagne | `ms_1978.jpg` |
| 1981 | Verschwinden der sieben Lehrer | `ms_1981.jpg` |

**Demokratisierung** — 6 Meilensteine

| Jahr | Titel | Datei |
|---|---|---|
| 1984 | Ende der Diktatur | `ms_1984.jpg` |
| 1985 | Übergangsverfassung | `ms_1985.jpg` |
| 1986 | Comisión de la Verdad | `ms_1986.jpg` |
| 1990 | Pakt von Puerto Almirante | `ms_1990.jpg` |
| 1994 | Abkommen von Washington | `ms_1994.jpg` |
| 1995 | Der letzte Versuch für Wenike | `ms_1995.jpg` |

**Gegenwart** — 6 Meilensteine

| Jahr | Titel | Datei |
|---|---|---|
| 2011 | Tourismusboom | `ms_2011.jpg` |
| 2019 | Erste Instanz gewonnen (März) | `ms_2019.jpg` |
| 2019 | Berufung vollständig verloren (14. Oktober) | `ms_2019.jpg` |
| 2023 | Fondo-Wenike-Skandal wird öffentlich | `ms_2023.jpg` |
| 2024 | Kompromiss von San Ildefonso | `ms_2024.jpg` |
| 2026 | Parlamentarische Anhörung zur Sprachenfrage | `ms_2026.jpg` |

### Die Lightbox

Ein Klick auf eine **Meilenstein-Miniatur** öffnet das Bild groß über der Seite: Der
Hintergrund dunkelt ab, das Bild schwebt darüber, darunter stehen Jahr, Titel und der
kurze Satz aus der Kachel. Ein Klick irgendwo oder `Esc` schließt wieder.

Unten rechts in jeder Miniatur sitzt ein kleines **Lupensymbol** — es zeigt, dass das
Bild anklickbar ist, und färbt sich beim Überfahren gold.

Ein Klick auf den **Rest der Kachel** öffnet weiterhin das Detail mit allen Belegen. Die
beiden Ziele liegen nebeneinander: Bild = ansehen, Text = nachlesen.

### Verweise im Epochentext

Im Text können Verweise auf Entitäten stehen. Sie werden in `daten.js` mit
Markdown-Syntax notiert:

```js
"[Ein Priester](person.donato_chumacero) wurde für seine Grammatik exkommuniziert …"
```

Der Anzeigetext darf beschreiben statt benennen — „Ein Priester" verweist auf Donato
Chumacero, ohne ihn zu nennen. Beim Überfahren zeigt der Browser den echten Namen, ein
Klick springt in die Suche nach dieser Entität. Insgesamt 30 Verweise in den sieben
Texten.

### Bilder einfügen

**Ablage.** Die Bilder liegen **neben** `SIESTA starten.html` — kein Unterordner, kein
Pfad mit Schrägstrich:

```
SIESTA/
├─ SIESTA starten.html
├─ daten.js
├─ README.md
├─ praekolonial.png
├─ kolonial.png
├─ unabhaengigkeit.png
├─ zuckerrepublik.png
├─ diktatur.png
├─ demokratisierung.png
└─ gegenwart.png
```

**Dateinamen.** Jedes Bild heißt wie die `id` seiner Epoche:

| Epoche | Datei |
|---|---|
| Präkolonial | `praekolonial.png` |
| Kolonialzeit | `kolonial.png` |
| Unabhängigkeit & Zuckeraristokratie | `unabhaengigkeit.png` |
| Zuckerrepublik | `zuckerrepublik.png` |
| Diktatur | `diktatur.png` |
| Demokratisierung | `demokratisierung.png` |
| Gegenwart | `gegenwart.png` |

Alles klein, ohne Umlaute, ohne Leerzeichen: `unabhaengigkeit`, nicht `Unabhängigkeit`.

**Pixelmaße.** Die Karte ist rund 210 px breit, der Bildplatz hat 4:3.

| | Breite × Höhe | reicht für |
|---|---|---|
| Minimum | 600 × 450 | einfache Bildschirme |
| **Empfohlen** | **800 × 600** | zweifach scharfe Darstellung auf allen Größen |
| Maximum | 1200 × 900 | große Monitore — mehr wird nur größer, nicht besser |

Andere Seitenverhältnisse sind erlaubt: Das Bild wird mittig auf 4:3 beschnitten
(`object-fit: cover`). Wichtig ist, dass das Motiv in der Mitte sitzt — oben und unten
kann etwas wegfallen.

**Dateiformat.** PNG und JPG funktionieren beide. Die App probiert bei einem fehlenden
Bild automatisch die andere Endung, bevor sie den Platzhalter zeigt — du kannst also
mischen. PNG ist verlustfrei und bei Grafiken mit Text die richtige Wahl, JPG ist bei
Fotos deutlich kleiner.

| Format | 800 × 600 | wofür |
|---|---|---|
| **PNG** | 700 KB – 1,2 MB | Grafiken, Text, flache Farben, Transparenz |
| **JPG** (Qualität 80) | ~100 KB | Fotos, Bildschirmfotos |
| **WebP** (Qualität 80) | ~70 KB | beides, am kleinsten |

**Dateigröße.** Unter 300 KB pro Bild, alle sieben zusammen unter 2 MB — damit die App
per Doppelklick schnell startet. Ein 2-MB-PNG für eine 210-px-Karte ist Verschwendung:
Es wird ohnehin auf Kartengröße herunterskaliert.

**Eintragen.** Die sieben Pfade stehen bereits in `daten.js`:

```js
"bild": "praekolonial.png"
"bild": "kolonial.png"
"bild": "unabhaengigkeit.png"
"bild": "zuckerrepublik.png"
"bild": "diktatur.png"
"bild": "demokratisierung.png"
"bild": "gegenwart.png"
```

Wer die Dateien anders nennt, ändert nur diese Zeilen. Fehlt eine Datei, zeigt die Karte
den gestrichelten Platzhalter statt eines kaputten Bildes.
