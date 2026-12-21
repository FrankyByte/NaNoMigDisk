# NaNoMigDisk

Ein echtes Amiga-Diskettenlaufwerk am NanoMig (Amiga auf dem Tang Nano 20K), angeschlossen über einen Greaseweazle V4.1. Von FrankyByte.

**Version vB8 · BETA** · [Download im Release](https://github.com/FrankyByte/NaNoMigDisk/releases) · YouTube: FrankyByte · [www.franky-net.de](https://franky-net.de)

*English summary below.*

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

1. `NaNoMigDisk_vB8_PICO2W.uf2` aus dem Release herunterladen.
2. Pico 2 W vom Tang abziehen, BOOTSEL gedrückt halten, per USB an den PC stecken, loslassen. Es erscheint das Laufwerk RP2350.
3. Die .uf2-Datei auf das Laufwerk kopieren. Der Pico startet neu.

Mit [EasyTang Flash](https://github.com/FrankyByte/EasyTangFlash) geht das im Tab "Pico: Firmware" über "eigene .uf2 ...".

Zurück zur normalen Companion kommst du genauso, mit der `fpga_companion_PICO2.uf2` von [MiSTle-Dev/FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion/releases).

## Einstellungen

Im Menü der Companion (OSD) gibt es den Eintrag **Floppy Drive (Greaseweazle)**:

- **Laufwerk**: als welches Laufwerk der Amiga die echte Diskette sieht, normalerweise DF0:.
- **Diskwechsel**: "Motor" prüft über die Indeximpulse, ob eine Diskette drin ist. Vorher liest die Firmware ohne Motor den Schreibschutz-Sensor und startet den Motor nur, wenn sich dort etwas ändert, sonst alle 10 bis 20 Sekunden. "Pin 34" nutzt die Diskwechsel-Leitung und ist leiser. Bei Amiga-Laufwerken braucht das einen Kabelumbau (Pin 2 auf Pin 34).
- **Floppy Boot ON/OFF**: Bei OFF bootet der Amiga nicht von der echten Diskette, sondern zum Beispiel von der HDF. Dafür wird nur die Prüfsumme des Bootblocks in der Zwischendatei verändert, die echte Diskette bleibt unberührt.
- **Laufwerkstyp**: Amiga, PC (gedrehtes Kabel) oder PC (gerades Kabel).
- **Vorauslesen**: Nach dem Einlegen liest die Companion die ganze Diskette in die Zwischendatei, sobald der Amiga eine Sekunde nichts anfragt. Danach kommt jeder Zugriff sofort, ohne Warten auf den Motor. Anfragen des Amiga gehen immer vor.

Die Einstellungen stehen in `greaseweazle.cfg` auf der SD-Karte.

Den Kopf bewegt die Firmware mit 4 ms pro Spur, der Greaseweazle selbst ist ab Werk auf 10 ms eingestellt. Verliert ein Laufwerk dabei Schritte, schaltet sie von selbst auf 10 ms zurück.

## Weboberfläche

Auf dem Pico 2 W läuft die Weboberfläche von Jens aus OWL (aus seinem Projekt [tastatur-amiga](https://github.com/Jensausowl/tastatur-amiga)). Dazu kommen die Greaseweazle-Einstellungen von oben. In der Kopfzeile steht "Greaseweazle Version by FrankyByte vB8". Die WLAN-Daten kommen wie bei Jens' Firmware aus der `config.ini` auf der SD-Karte.

## Grenzen

- Nur normale AmigaDOS-Disketten (DD, 880 KB). Kopiergeschützte Spiele gehen nicht, weil der Core mit Sektoren arbeitet, nicht mit dem rohen Magnetsignal.
- Die aktuelle Fassung gibt es nur für den Pico 2 W. Für BL616 und Pico W gibt es ältere Testfassungen ohne die Fehlerbehebungen ab vB4. Die sind hier nicht dabei.
- Der Quellcode (Patch gegen FPGA-Companion) kommt in dieses Repository nach.

## Versionen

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

Settings are in the OSD entry "Floppy Drive (Greaseweazle)" and in the web interface (based on the one by Jens aus OWL): target drive, disk change detection (motor or pin 34), floppy boot on/off, drive type (Amiga, PC twisted, PC straight) and read-ahead. They are stored in `greaseweazle.cfg`.

Install: hold BOOTSEL, plug the Pico 2 W into the PC, copy the .uf2 to the RP2350 drive. Power the floppy drive separately with 5 V. No copy-protected disks. Beta, use at your own risk. Apache-2.0.
