# NaNoMigDisk

Ein echtes Amiga-Diskettenlaufwerk am NanoMig (Amiga auf dem Tang Nano 20K), angeschlossen über einen Greaseweazle V4.1. Von FrankyByte.

**Version vB9 · BETA** · [Download im Release](https://github.com/FrankyByte/NaNoMigDisk/releases) · YouTube: FrankyByte · [www.franky-net.de](https://franky-net.de)

*English summary below.*

> **Ins Menü kommst du mit Shift + F12.** Dort steht der Eintrag "Floppy Drive (Greaseweazle)". Das normale Kern-Menü mit F12 allein ist ein anderes Menü, dort tauchen die Laufwerks-Einstellungen nicht auf.

## Was ist neu in vB9

- Die NaNoMigDisk-Version steht jetzt auch auf dem Bildschirm: im Companion-Menü unter "About" als "FrankyByte GW vB9" und in der Kopfzeile der Seite "Floppy Drive vB9". Vorher sah man sie nur in der Weboberfläche.
- Neuer Eintrag "IP: ..." im Companion-Menü. Er zeigt die IP-Adresse der Companion im WLAN, die man für die Weboberfläche braucht. Enter zeigt sie noch einmal groß an. Die Adresse steht auch unter "About".
- Am Laufwerkstreiber selbst hat sich nichts geändert, er ist auf dem Stand von vB8.

Die ausführliche Anleitung zu allen Menüs, der Statuszeile und der Weboberfläche steht in **[ANLEITUNG.md](ANLEITUNG.md)**.

> BETA: Die Firmware läuft bei mir am Tang mit einem Pico 2 W auf der MiSTeryShield20k. Disketten erscheinen auf der Workbench, eine HDF bootet weiter. Getestet ist sie bisher nur in diesem Aufbau. Benutzung auf eigene Gefahr, und am besten erst mit einer Diskette ausprobieren, die nicht wichtig ist.

## Was es macht

NaNoMigDisk ist eine angepasste FPGA-Companion-Firmware für den Pico 2 W. Mit ihr wird ein Amiga-Laufwerk am Greaseweazle zu einem normalen Laufwerk des NanoMig, standardmäßig DF0:. Legst du eine Diskette ein, merkt der Amiga das wie bei einem echten Laufwerk, und das Symbol erscheint auf der Workbench. Lesen und Schreiben gehen beide.

Den NanoMig-Core musst du nicht ändern. Alles steckt in der Companion: Sie liest die Spuren über den Greaseweazle in eine Zwischendatei `greaseweazle.adf` auf der SD-Karte, und der Core greift darauf zu wie auf eine normale ADF. Geänderte Spuren schreibt die Companion nach etwa einer Sekunde Ruhe zurück auf die Diskette und liest sie zur Kontrolle noch einmal.

## Was du brauchst

- Tang Nano 20K mit NanoMig
- Pico 2 W als Companion, mit USB-Hub (zum Beispiel auf der MiSTeryShield20k)
- Greaseweazle V4.1 mit aktueller Firmware (1.x), gesteckt an den USB-Hub der Companion wie Tastatur und Maus
- ein Amiga-Laufwerk an einem geraden 34-poligen Kabel. Die Firmware stellt den Greaseweazle dafür selbst auf Shugart-Bus und Laufwerk 0 ein. PC-Laufwerke gehen auch, siehe "Laufwerkstyp".
- eine eigene 5-V-Versorgung für das Laufwerk. Ein USB-Hub ohne Netzteil reicht für Greaseweazle und Motor nicht.

## Aufspielen

1. `NaNoMigDisk_vB9_PICO2W.uf2` aus dem Release herunterladen.
2. Pico 2 W vom Tang abziehen, BOOTSEL gedrückt halten, per USB an den PC stecken, loslassen. Es erscheint das Laufwerk RP2350.
3. Die .uf2-Datei auf das Laufwerk kopieren. Der Pico startet neu.

Ob es geklappt hat, siehst du mit Shift + F12 unter "About": Dort steht "FrankyByte GW vB9".

Mit [EasyTang Flash](https://github.com/FrankyByte/EasyTangFlash) geht das im Tab "Pico: Firmware" über "eigene .uf2 ...".

Zurück zur normalen Companion kommst du genauso, mit der `fpga_companion_PICO2.uf2` von [MiSTle-Dev/FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion/releases).

## Einstellungen

**Shift + F12** öffnet das Companion-Menü, dort **Floppy Drive (Greaseweazle)** wählen. Pfeil hoch und runter wählen eine Zeile, Enter oder Leertaste schalten den Wert weiter, Esc geht zurück.

- **Drive**: als welches Laufwerk der Amiga das echte Laufwerk sieht, DF0 bis DF3 oder Off. DF1 bis DF3 gehen nur, wenn im Kern-Menü (F12) so viele Laufwerke eingeschaltet sind. Eine ADF im selben Laufwerk schaltet das echte Laufwerk ab.
- **Disk change**: "Motor" geht mit jedem Laufwerk ohne Umbau. Die Firmware schaut zuerst auf den Schreibschutz-Sensor und lässt den Motor nur bei Bedarf kurz laufen. "Pin 34" arbeitet ohne Motor im Leerlauf. PC-Laufwerke haben die Diskwechsel-Meldung dort schon, Amiga-Laufwerke brauchen einen Kabelumbau (Ader 2 vom Laufwerk auf Pin 34 am Greaseweazle).
- **Floppy Boot**: ON oder OFF. Bei OFF startet der Amiga von der Festplatte (HDF), auch wenn eine bootfähige Diskette drin ist. Dafür wird nur die Prüfsumme des Bootblocks in der Kopie auf der SD-Karte umgedreht, die echte Diskette bleibt unberührt. Danach einmal Reset.
- **Drive type**: Amiga (gerades Kabel), PC (twist) oder PC (straight).
- Unten steht eine Statuszeile, zum Beispiel "DF0: ready" oder "DF0: caching 45%".

**Vorauslesen** gibt es nur in der Weboberfläche, ab Werk steht es auf ON. Nach dem Einlegen liest die Companion die ganze Diskette in die Zwischendatei, sobald der Amiga eine Sekunde nichts anfragt. Danach kommt jeder Zugriff sofort, ohne Motor.

Alle Einstellungen stehen in `greaseweazle.cfg` auf der SD-Karte.

Den Kopf bewegt die Firmware mit 4 ms pro Spur, der Greaseweazle selbst ist ab Werk auf 10 ms eingestellt. Verliert ein Laufwerk dabei Schritte, schaltet sie von selbst auf 10 ms zurück.

## Weboberfläche

Auf dem Pico 2 W läuft die Weboberfläche von Jens aus OWL (aus seinem Projekt [tastatur-amiga](https://github.com/Jensausowl/tastatur-amiga)). Sobald die Companion im WLAN ist, zeigt sie ihre IP-Adresse kurz auf dem Bildschirm. Danach findest du sie jederzeit im Companion-Menü (Shift + F12) im Eintrag "IP: ...". Diese Adresse gibst du im Browser ein. In der Kopfzeile steht "Greaseweazle Version by FrankyByte vB9". Im Kasten "Echtes Diskettenlaufwerk (Greaseweazle)" stellst du dieselben Werte ein wie im Menü, dazu das Vorauslesen. Über "Laden" bei `greaseweazle.adf` bekommst du nebenbei eine ADF-Kopie der Diskette.

## Grenzen

- Geschriebene Spuren gehen etwa eine Sekunde nach dem letzten Zugriff auf die Diskette. Herausnehmen erst, wenn die LED am Laufwerk aus ist.
- Nur normale AmigaDOS-Disketten (DD, 880 KB). Kopiergeschützte Spiele gehen nicht, weil der Core mit Sektoren arbeitet, nicht mit dem rohen Magnetsignal.
- Die aktuelle Fassung gibt es nur für den Pico 2 W. Für BL616 und Pico W gibt es ältere Testfassungen ohne die Fehlerbehebungen ab vB4. Die sind hier nicht dabei.
- Der Quellcode (Patch gegen FPGA-Companion) kommt in dieses Repository nach.

## Versionen

- vB9: Versionsanzeige im Menü (About und Floppy Drive), Eintrag mit der IP-Adresse im Companion-Menü
- vB8: Vorauslesen, schnellere Kopfbewegung mit automatischem Rückfall, leiser Diskwechsel-Check im Pin-34-Modus
- vB7: Diskwechsel im Motor-Modus zuerst über den Schreibschutz-Sensor, Motor seltener an
- vB6: Weboberfläche, Floppy Boot ON/OFF, Laufwerkstyp. Behoben: "Out of memory", HDF bootete nicht, Spurdaten konnten in eine eingelegte ADF geschrieben werden

## Dank und Lizenz

- [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion) und [NanoMig](https://github.com/MiSTle-Dev/NanoMig) von Till Harbaum, Apache-2.0
- [Greaseweazle](https://github.com/keirf/greaseweazle) von Keir Fraser, gemeinfrei (Unlicense)
- Weboberfläche von Jens aus OWL ([tastatur-amiga](https://github.com/Jensausowl/tastatur-amiga)), Apache-2.0

NaNoMigDisk steht wie die FPGA-Companion unter der Apache-2.0-Lizenz, siehe `LICENSE`.

---

## English summary

NaNoMigDisk is a modified FPGA Companion firmware for the Pico 2 W. It turns a real Amiga floppy drive, connected through a Greaseweazle V4.1 on the companion's USB hub, into a normal NanoMig drive (DF0: by default). Disk insertion and removal are detected, reading and writing work for standard AmigaDOS disks. The NanoMig core is not changed: the companion caches the tracks in `greaseweazle.adf` on the SD card and writes changed tracks back to the disk after about one second of idle time, with a verify read.

Open the companion menu with **Shift + F12** (F12 alone opens the core menu, which doesn't have these settings). Settings are in the entry "Floppy Drive (Greaseweazle)" and in the web interface (based on the one by Jens aus OWL): target drive, disk change detection (motor or pin 34), floppy boot on/off, drive type (Amiga, PC twisted, PC straight) and read-ahead. They are stored in `greaseweazle.cfg`.

What's new in vB9: the NaNoMigDisk version is now shown on screen (About page: "FrankyByte GW vB9", page title "Floppy Drive vB9"), and the companion menu has a new entry "IP: ..." with the companion's Wi-Fi address for the web interface (Enter shows it again as a message). The drive code itself is unchanged from vB8.

Install: hold BOOTSEL, plug the Pico 2 W into the PC, copy the .uf2 to the RP2350 drive. Power the floppy drive separately with 5 V. No copy-protected disks. Beta, use at your own risk. Apache-2.0.
