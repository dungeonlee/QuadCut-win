<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md"><b>Deutsch</b></a>
</p>

<p align="center">
  <img src="docs/docs-hero.png" width="176" alt="QuadCut" />
</p>

<p align="center"><img src="docs/gold-qdir-de.svg" width="437" height="51" alt="In Anerkennung von Q-Dir" /></p>

<h1 align="center"><img src="docs/title-de.svg" width="217" height="64" alt="QuadCut" /></h1>

<p align="center"><strong>Dateimanager mit vier Bereichen · Windows</strong></p>

Wer schon einmal Fotos mit dem Windows-Explorer sortiert hat, kennt das Hin und Her: im einen Fenster kopieren, im anderen einfügen, und nach ein paar Minuten weiß man nicht mehr, welches welches war. Aus Dutzenden Serienbildern das eine scharfe herauszusuchen heißt, jedes einzelne doppelzuklicken, zu vergrößern und wieder zu schließen.

QuadCut legt das alles auf einen Bildschirm: vier Bereiche gleichzeitig offen, links auswählen, rechts ablegen; bis zu 6 Tabs pro Bereich; und eine gehaltene Taste zeigt jedes Detail in 100 %. Es ist auch ein Dateimanager, der mit Fotos und KI-Bildern umgehen kann – eine Datei auswählen und schon stehen Verschlusszeit, ISO und Blende da, samt Modell und Prompt bei KI-Bildern.

---

## Vier Bereiche, ein Bildschirm

Vier, drei oder zwei Bereiche, jederzeit umschaltbar, und jeder Bereich kann mehrere Tabs halten. Links auswählen, rechts ablegen: `Ctrl+X` / `Ctrl+V` zwischen den Bereichen verschiebt die Dateien, ohne dass man zwischen zwei Explorer-Fenstern hin und her springt. Tabs lassen sich per Ziehen umsortieren, in einen anderen Bereich ziehen oder in die Seitenleiste ziehen, wo sie zu Lesezeichen werden.

![Die Vier-Fenster-Übersicht: Seitenleiste links, eigene Tabs je Fenster, Vorschau unten rechts](docs/four-panes.jpg)

## Den ganzen PC mit einem Tastendruck durchsuchen

![Die globale Suche in der Mitte der Titelleiste, Treffer im Bereich der Fenster](docs/search-en.png)

Das Suchfeld sitzt in der Mitte der Titelleiste; `Strg+F` setzt den Fokus von überall. Drei Bereiche — **aktueller Ordner**, **Unterordner einbeziehen**, **gesamter PC**. Die ersten beiden lesen das Verzeichnis live und sind damit immer aktuell; „gesamter PC" nutzt einen Index, den QuadCut selbst aufbaut, **ohne jede Fremd-Engine** — kein Everything, keine Windows-Suche.

Dieser Index wird direkt aus NTFS gelesen: einmal durch die `$MFT` (Master File Table des Dateisystems), 1,7 Millionen Pfade samt Größe und Änderungszeit, dann als Cache gespeichert. Das Laden dauert beim Start rund 2 Sekunden, eine Suche antwortet in 100–200 ms. Kein Dienst, kein Hintergrundprozess — QuadCut schließen, und nichts bleibt zurück.

Treffer sind nach Relevanz sortiert, nicht alphabetisch: ein Treffer am Namensanfang steht vorn; `AppData`, `Windows`, `$Recycle.Bin` und `node_modules` — die Nester gleichnamiger Kopien — werden abgewertet, Office-Sperrdateien mit `~$` rutschen nach unten. Suche nach „MAC地址", und das gesuchte Dokument steht in den ersten drei Zeilen, nicht in der dreißigsten.

Die Treffer füllen nur den Bereich der Fenster — die Seitenleiste bleibt sichtbar und bedienbar — mit echten Systemsymbolen, sortierbaren Spaltenköpfen und ziehbaren Spaltenbreiten. Doppelklick auf einen Treffer: **das aktive Fenster springt dorthin und hat die Datei bereits ausgewählt**.

> Die erste Suche über den „gesamten PC" baut den Index einmal auf: als Administrator etwa eine Minute; ohne Rechte wird auf Verzeichnisdurchlauf zurückgefallen — langsamer, gleiche Ergebnisse. Danach geht es sofort.


## Farbvarianten gegen müde Augen

![Das hellgrüne Augenschon-Design](docs/1.png)

Den ganzen Tag auf dasselbe blasse Grau zu starren, ermüdet am meisten. Fünf Paletten – hell, dunkel, augenschonendes Grün, Warmweizen und Kirschblüte – lassen sich dem Licht des Tages und der Stimmung anpassen, sodass stundenlanges Aussortieren und Aufräumen weniger anstrengt. Der Wechsel wirkt sofort und bleibt nach einem Neustart erhalten.

## Fotowand: einen Ordner auf einen Blick

Die Vorschauansicht ist jetzt eine Fotowand. Jedes Bild steht im eigenen Seitenverhältnis, jede Zeile wird randvoll gefüllt, die Fuge ist einen Pixel breit — kein Zuschnitt, keine Lücken, Dutzende Bilder pro Bildschirm. Ordner und Dokumente behalten ihr Symbol und eine Zeile Namen; Fotos bleiben unbeschriftet — für Dateinamen gibt es die Großsymbolansicht.

Während ein Vorschaubild noch dekodiert wird, steht dort ein blasses Berg-und-Sonne-Platzhalterbild statt des blauen Dokumentsymbols; ein Ordner voller RAW-Dateien wird so keine blaue Wand.

![Die Fotowand: ein Spalten-Masonry, jedes Foto so hoch wie sein Seitenverhältnis, 2-Pixel-Fugen](docs/photowall.jpg)

## Schärfe prüfen: Strg für 100 %

![Strg gedrückt halten für 100 %, rechts daneben die Aufnahmedaten](docs/2.png)

Die Schärfe von 30 Serienbildern prüfen? Kein Grund zum Verzweifeln. `Ctrl` über der Vorschau halten und das Bild erscheint sofort in 100 % der echten Pixel; ein Klick mit der mittleren Taste heftet es fest, sodass es nach dem Loslassen bleibt. Direkter lässt sich kaum beurteilen, ob ein Bild scharf ist.

Ohne einen Viewer zu öffnen: Eine Foto auswählen, rechts stehen Abmessungen, Kameragehäuse und Objektiv, und die Statusleiste nennt Verschlusszeit, ISO und Blende. RAW wird unterstützt; Sortieren nach Aufnahmezeit, nur Bilder anzeigen und JPEGs direkt drehen (nur Markierungen, keine Neukomprimierung) finden sich im Menü.

## KI-Daten auf einen Blick

![Modell, Sampler, Schritte und Prompt eines KI-Bildes](docs/ai.png)

Für die Parameter eines KI-Bildes muss die KI-Software nicht starten: Modell, Sampler, Schritte, CFG und positiver Prompt, die ComfyUI und A1111 / SD.Next in die PNG-Datei schreiben, erscheinen beim Auswählen, daneben eine Schaltfläche zum Kopieren des Ganzen. „Wie war dieses Bild noch mal entstanden?“ ist in einer Sekunde beantwortet; selbst ein reiner Upscale-Workflow verrät, welches Upscaler-Modell zum Einsatz kam.

---

## Stapelweises Umbenennen

![Dialog zum stapelweisen Umbenennen](docs/4.png)

Ein paar Dateien auswählen und `F2` drücken, `werk###` als Vorlage eintragen und man erhält `werk001`, `werk002`… Das Ergebnis wird vorher angezeigt, geändert wird erst nach dem Bestätigen. Entweder gelingt alles, oder nichts wird angefasst.

## Mit einem Klick vergrößern

![Der kleine Punkt oben rechts vergrößert einen Bereich](docs/6.png)

Plötzlich volle Konzentration auf einen einzigen Ordner nötig? Ein Klick auf Vergrößern und der Platz ist da. Jeder Bereich trägt einen sehr dezenten kleinen Punkt in der oberen rechten Ecke: ein Klick und dieser Bereich füllt die gesamte Arbeitsfläche, die anderen schrumpfen zu schmalen Streifen, in denen nur ein Symbol bleibt; erneut auf den Punkt oder auf einen beliebigen Streifen klicken und alles kehrt genau in den Zustand von vorher zurück. Wenn man sich durch einen Ordner unter vielen gräbt, ohne das Layout zu ändern und ohne sich zu merken, wohin man zuletzt gezogen hat.

## Lesezeichen nach Bedarf

![Das Kachelraster der Seitenleiste mit meinen Lesezeichen](docs/sidebar-tiles.png)

Häufig genutzte Orte in der Seitenleiste anheften und mit einem Klick erreichen; unnötige (Musik, Videos, ein bestimmtes Laufwerk) per Rechtsklick ausblenden und mit einem einzigen „Alle anzeigen“ zurückholen – ausgeblendet wird nur in der Seitenleiste, nie ein Ordner auf der Festplatte. Die ganze Leiste lässt sich zudem an die rechte Fensterseite verschieben, samt Breite, Lesezeichen und ausgeblendeten Einträgen.

Die Leiste selbst ist ein Kachelraster: Symbol oben, Name darunter, die Spaltenzahl folgt der Breite – zwei in der schmalsten, vier in der breitesten Einstellung.

## UI-Skalierung passend zum Monitor

![Automatisch (4K bei 120 %) sowie 100/120/150 %](docs/5.png)

Neuer Monitor, geänderte Skalierung, Beamer angeschlossen – kein Suchen in den Einstellungen: Das standardmäßige „Automatisch“ berechnet das passende Verhältnis für den aktuellen Bildschirm, und feste Stufen von 100 % / 120 % / 150 % stehen bereit, wenn man das lieber mag. Text und Symbole bleiben scharf und werden nie so klein, dass man die Augen zusammenkneifen muss.

---

## Logo nach Lust und Laune

![Acht Symbol-Farbschemata](docs/31.png)

Das gleiche Logo leid? Wechseln Sie es nach Stimmung – vom frischen Guanlan-Blau und reinem Schwarzweiß bis zu Rot-Blau, Schwarz-Gold, Violett-Gold und Rosé. Acht Farbschemata, und geändert wird das Programmsymbol, zusammen mit Titelleiste und Taskleiste.

## Sieben Sprachen

![Sprachmenü](docs/7.png)

简体中文, 繁體中文, English, 日本語, 한국어, Français, Deutsch. Beim ersten Start wird die Systemsprache übernommen, danach lässt sich jederzeit im Menü wechseln.

## Und sonst noch praktisch

- **Lesezeichen und Rechtsklick-Zustellung**: Rechtsklick auf einen Ort oder ein Lesezeichen → „Im Bereich öffnen“ und oben links / unten rechts wählen, ohne Ziehen
- **Suche** (`Ctrl+F`): der aktuelle Ordner samt Unterordnern, mit den Platzhaltern `*` `?`
- **Direktsprung per Buchstabe**: die ersten Buchstaben tippen und die Liste springt zur Datei
- **Die Adressleiste ist auch eine Ausführen-Zeile**: `cmd` oder `notepad` eintippen und es startet; eine Verknüpfung auf einen Ordner öffnet sich per Doppelklick im Bereich
- **Ein Blick in Dokumente**: TXT (auch GBK), die erste PDF-Seite, eingebettete Vorschauen von PPTX / Word – ohne Office zu starten
- **Aktualisierung bei Rückkehr**: anderswo kopierte Dateien sind beim Zurückkommen schon da, ein `F5` gespart; nach dem Löschen setzen die Pfeiltasten dort fort, statt nach oben zu springen
- **Wechselmedien auswerfen**: eine Auswerfen-Schaltfläche direkt neben USB-Sticks und externen Festplatten, kein Suchen im Infobereich
- **Nur eine Instanz**: erneutes Starten holt das offene Fenster nach vorn, statt ein weiteres zu öffnen

---

## Download (1.9.2)

| Variante | Größe | Empfohlenes System |
| --- | --- | --- |
| `QuadCut-1.9.2-win-x64.exe` (vollständig) | ca. 70 MB | Windows 10 2004 (19041) oder neuer (64-Bit), keine Runtime nötig |
| `QuadCut-1.9.2-win-x64-portable.zip` (vollständig) | ca. 68 MB | Ebenso, einfach entpacken und starten |
| `QuadCut-1.9.2-win-x64-lite.zip` (schlank) | ca. 7,1 MB | Windows 10 2004 (19041) oder neuer (64-Bit), .NET 6+ Desktop-Runtime erforderlich |

Direkter Download: [vollständige](https://github.com/dungeonlee/QuadCut-win/releases/latest/download/QuadCut-1.9.2-win-x64.exe) · [Portable-ZIP](https://github.com/dungeonlee/QuadCut-win/releases/latest/download/QuadCut-1.9.2-win-x64-portable.zip) · [schlanke ZIP](https://github.com/dungeonlee/QuadCut-win/releases/latest/download/QuadCut-1.9.2-win-x64-lite.zip)
Zeigt Windows beim ersten Start „Windows hat Ihren PC geschützt“, auf „Weitere Informationen → Trotzdem ausführen“ klicken.

---

## Lizenz

Copyright © 2026 Michael. Alle Rechte vorbehalten.

Kostenlose Nutzung, einschließlich Demonstrationen und alltäglicher Nutzung in kommerziellen Projekten.

Kostenlose Weitergabe unverändert erlaubt, jedoch nicht gegen Entgelt und nicht als verkaufsfähiges Produkt.

Veränderung, Dekompilierung und Reverse Engineering sind untersagt, ebenso die Weitergabe veränderter Versionen.

Bereitgestellt „wie besehen“, ohne Gewähr; für Schäden aus der Nutzung haftet der Autor nicht.

Vollständiger Text in der LICENSE der Anwendung (`LICENSE` / `LICENSE.txt` im Veröffentlichungspaket).

---

## Andere Plattform

**macOS-Version** → https://github.com/dungeonlee/QuadCut

Windows-Projektseite → https://github.com/dungeonlee/QuadCut-win
