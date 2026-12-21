# NaNoMigDisk

Ein echtes Amiga-Diskettenlaufwerk am NanoMig (Amiga auf dem Tang Nano 20K), angeschlossen über einen Greaseweazle V4.1. Von FrankyByte.

**Version vB15 · BETA** · [Download im Release](https://github.com/FrankyByte/NaNoMigDisk/releases) · YouTube: FrankyByte · [www.franky-net.de](https://franky-net.de)

*English summary below.*

> **Ins Menü kommst du mit Shift + F12.** Dort steht der Eintrag "Floppy Drive (Greaseweazle)". Das normale Kern-Menü mit F12 allein ist ein anderes Menü, dort tauchen die Laufwerks-Einstellungen nicht auf.

![Companion-Menü nach Shift + F12](bilder/menue_companion.png) ![Seite Floppy Drive](bilder/menue_floppy_drive.png)

Die ausführliche Anleitung zu allen Menüs, der Statuszeile und der Weboberfläche steht in **[ANLEITUNG.md](ANLEITUNG.md)**.

> BETA: Lesen läuft bei mir am Tang mit einem Pico 2 W auf der MiSTeryShield20k. Disketten erscheinen auf der Workbench, eine HDF bootet weiter. Schreiben und Formatieren sind gerade in Arbeit: Mit vB14 gingen die ersten Spuren beim Formatieren sauber auf die Diskette, danach blieb der Amiga noch stehen. vB15 soll das beheben, ist aber auf echter Hardware noch nicht getestet. Die Varianten für den Micro-USB des Pico und für den BL616 sind ebenfalls noch ungetestet. Benutzung auf eigene Gefahr, und zum Schreiben erst eine Diskette nehmen, die nicht wichtig ist.

## Was ist neu in vB15

Seit vB9 ging es fast nur um das Schreiben. Die wichtigsten Punkte:

- **Schreiben über USB war zu langsam.** Der USB der Companion läuft auf dem Pico in Software (PIO-USB) und schickte nur ein Paket mit 64 Byte pro Millisekunde. Eine Spur braucht aber rund 80 KB in 200 ms. Jeder Schreibvorgang brach deshalb mit "Flux Underflow" ab. Jetzt schickt der Pico mehrere Pakete pro Millisekunde und versucht es sofort erneut, wenn der Greaseweazle kurz "noch nicht bereit" meldet. Die Daten einer Spur werden vorher komplett im Speicher vorbereitet.
- **Der Amiga blieb beim Formatieren stehen.** Der NanoMig meldet eine SD-Anfrage nur, wenn vorher keine offen war. Kam eine Disketten-Anfrage, während die Festplatte (HDF) gerade las, ging sie verloren. Die Companion schaut jetzt nach jeder Antwort und zusätzlich alle 20 ms selbst nach.
- **Formatieren geht schneller.** Schreibt der Amiga auf eine Spur, die noch nicht gelesen wurde, landet das direkt im Zwischenspeicher. Ganz beschriebene Spuren gehen ohne vorheriges Lesen auf die Diskette.
- **Zurückschreiben Spur für Spur.** Will der Amiga zwischendurch etwas, kommt er sofort dran.
- **Bei einem Schreibfehler bleiben die Daten im Zwischenspeicher**, damit der Amiga keinen Mischmasch aus alten und neuen Blöcken sieht. Die Statuszeile sagt, woran es lag, zum Beispiel "wr err trk 40 (verify)" oder "wr err 40 usb 180k/s".
- **Anzeige für hängende Anfragen:** Wartet der Kern länger als 2 Sekunden, steht in der Statuszeile "wait …". Das hilft bei der Fehlersuche.
- **Drei Varianten:** für die USB-Buchsen der Platine, für den eigenen Micro-USB des Pico 2 W und für den BL616 im Tang (ohne Pico). Siehe "Aufspielen".
- Basis ist jetzt FPGA-Companion v1.4.38. "About" zeigt "v1.4.38-dirty" und darunter "FrankyByte GW vB15".

## Was es macht

NaNoMigDisk ist eine angepasste FPGA-Companion-Firmware für den Pico 2 W. Mit ihr wird ein Amiga-Laufwerk am Greaseweazle zu einem normalen Laufwerk des NanoMig, standardmäßig DF0:. Legst du eine Diskette ein, merkt der Amiga das wie bei einem echten Laufwerk, und das Symbol erscheint auf der Workbench. Lesen und Schreiben gehen beide.

Den NanoMig-Core musst du nicht ändern. Alles steckt in der Companion: Sie liest die Spuren über den Greaseweazle in eine Zwischendatei `greaseweazle.adf` auf der SD-Karte, und der Core greift darauf zu wie auf eine normale ADF. Geänderte Spuren schreibt die Companion nach etwa einer Sekunde Ruhe zurück auf die Diskette und liest sie zur Kontrolle noch einmal.

## Was du brauchst

- Tang Nano 20K mit NanoMig
- Pico 2 W als Companion, mit USB-Hub (zum Beispiel auf der MiSTeryShield20k). Alternativ der BL616 im Tang, dann mit Hub am USB-C des Tang.
- Greaseweazle V4.1 mit aktueller Firmware (1.x), gesteckt an den USB-Hub der Companion wie Tastatur und Maus
- ein Amiga-Laufwerk an einem geraden 34-poligen Kabel. Die Firmware stellt den Greaseweazle dafür selbst auf Shugart-Bus und Laufwerk 0 ein. PC-Laufwerke gehen auch, siehe "Laufwerkstyp".
- eine eigene 5-V-Versorgung für das Laufwerk. Ein USB-Hub ohne Netzteil reicht für Greaseweazle und Motor nicht.

## Aufspielen

Im [neuesten Release](https://github.com/FrankyByte/NaNoMigDisk/releases) gibt es drei Varianten:

| Datei | Für | Greaseweazle, Tastatur, Maus |
|---|---|---|
| `NaNoMigDisk_vB15_PICO2W.uf2` | Pico 2 W, der normale Fall | an den USB-Buchsen der Platine (MiSTeryShield20k) |
| `NaNoMigDisk_vB15_PICO2W_USB.uf2` | Pico 2 W | an einem Hub am Micro-USB des Pico (OTG-Adapter). Die Buchsen der Platine sind dann aus. |
| `NaNoMigDisk_vB15_BL616_nano20k.bin`, `..._v3923.bin` | BL616 im Tang, ohne Pico | an einem Hub mit Netzteil am USB-C des Tang, Tang mit Strom über den 5-V-Pin. Ohne Weboberfläche. |

Pico 2 W:

1. Die passende .uf2 herunterladen.
2. Pico 2 W vom Tang abziehen, BOOTSEL gedrückt halten, per USB an den PC stecken, loslassen. Es erscheint das Laufwerk RP2350.
3. Die .uf2-Datei auf das Laufwerk kopieren. Der Pico startet neu.
4. Mit Shift + F12 und "About" prüfen: Dort muss "FrankyByte GW vB15" stehen, bei der Micro-USB-Variante "FrankyByte GW vB15 USB".

Mit [EasyTang Flash](https://github.com/FrankyByte/EasyTangFlash) ab Version 2.1 BETA geht es noch einfacher: Im Tab "Pico: Firmware" den Eintrag "Pico 2 W mit NaNoMigDisk" wählen. Das Programm holt die neueste Version von hier und spielt sie auf.

BL616: Ab FPGA-Companion v1.4.38 gehört an 0x0 die Datei `tang_debugger_nano20k_tangdbg-v1.0_full.bin` aus dem [Companion-Release v1.4.38](https://github.com/MiSTle-Dev/FPGA-Companion/releases/tag/v1.4.38) und die Companion an **0x130000** (bis v1.4.37 war es 0x40000). Zum Flashen den Tang mit gedrückter UPDATE-Taste einstecken. Im Geräte-Manager erscheint dann ein neuer COM-Port. Geschrieben wird zum Beispiel mit BLFlashCommand aus dem [Bouffalo SDK](https://github.com/bouffalolab/bouffalo_sdk) und einer `flash.ini` mit diesen beiden Einträgen. EasyTang Flash bekommt dafür in der nächsten Version einen eigenen Knopf "NaNoMigDisk".

Zurück zur normalen Companion kommst du genauso, mit der `fpga_companion_PICO2.uf2` von [MiSTle-Dev/FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion/releases).

## Einstellungen

**Shift + F12** öffnet das Companion-Menü, dort **Floppy Drive (Greaseweazle)** wählen. Pfeil hoch und runter wählen eine Zeile, Enter oder Leertaste schalten den Wert weiter, Esc geht zurück.

- **Drive**: als welches Laufwerk der Amiga das echte Laufwerk sieht, DF0 bis DF3 oder Off. DF1 bis DF3 gehen nur, wenn im Kern-Menü (F12) so viele Laufwerke eingeschaltet sind. Eine ADF im selben Laufwerk schaltet das echte Laufwerk ab.
- **Disk change**: "Motor" geht mit jedem Laufwerk ohne Umbau. Die Firmware schaut zuerst auf den Schreibschutz-Sensor und lässt den Motor nur bei Bedarf kurz laufen. "Pin 34" arbeitet ohne Motor im Leerlauf. PC-Laufwerke haben die Diskwechsel-Meldung dort schon, Amiga-Laufwerke brauchen einen Kabelumbau (Ader 2 vom Laufwerk auf Pin 34 am Greaseweazle).
- **Floppy Boot**: ON oder OFF. Bei OFF startet der Amiga von der Festplatte (HDF), auch wenn eine bootfähige Diskette drin ist. Dafür wird nur die Prüfsumme des Bootblocks in der Kopie auf der SD-Karte umgedreht, die echte Diskette bleibt unberührt. Danach einmal Reset.
- **Drive type**: Amiga (gerades Kabel), PC (twist) oder PC (straight).
- Unten steht eine Statuszeile, zum Beispiel "DF0: ready" oder "DF0: caching 45%".

![Greaseweazle-Kasten in der Weboberfläche](bilder/web_greaseweazle.jpg)

**Vorauslesen** gibt es nur in der Weboberfläche, ab Werk steht es auf ON. Nach dem Einlegen liest die Companion die ganze Diskette in die Zwischendatei, sobald der Amiga eine Sekunde nichts anfragt. Danach kommt jeder Zugriff sofort, ohne Motor.

Alle Einstellungen stehen in `greaseweazle.cfg` auf der SD-Karte.

Den Kopf bewegt die Firmware mit 4 ms pro Spur, der Greaseweazle selbst ist ab Werk auf 10 ms eingestellt. Verliert ein Laufwerk dabei Schritte, schaltet sie von selbst auf 10 ms zurück.

## Weboberfläche

Auf dem Pico 2 W läuft die Weboberfläche von Jens aus OWL (aus seinem Projekt [tastatur-amiga](https://github.com/Jensausowl/tastatur-amiga)). Die IP-Adresse steht im Companion-Menü (Shift + F12) im Eintrag "IP: ...", die gibst du im Browser ein. In der Kopfzeile steht "Greaseweazle Version by FrankyByte" mit der Versionsnummer. Im Kasten "Echtes Diskettenlaufwerk (Greaseweazle)" stellst du dieselben Werte ein wie im Menü, dazu das Vorauslesen. Über "Laden" bei `greaseweazle.adf` bekommst du nebenbei eine ADF-Kopie der Diskette.

## Grenzen

- Geschriebene Spuren gehen etwa eine Sekunde nach dem letzten Zugriff auf die Diskette, eine nach der anderen. Herausnehmen erst, wenn die Statuszeile "ready" zeigt und die LED am Laufwerk aus ist.
- Nur normale AmigaDOS-Disketten (DD, 880 KB). Kopiergeschützte Spiele gehen nicht, weil der Core mit Sektoren arbeitet, nicht mit dem rohen Magnetsignal.
- Für den Pico W (RP2040) gibt es keine aktuelle Fassung, er hat zu wenig Speicher für die Schreibpuffer.
- Der Quellcode (Patch gegen FPGA-Companion) kommt in dieses Repository nach.

## Versionen

- vB15: Nachprüfung offener SD-Anfragen nach Zeit, Anzeige "wait …" für hängende Anfragen, BL616-Variante mit 2-KB-Blöcken beim Senden
- vB14: Wiederholung nach NAK im selben USB-Frame (Schreiben über PIO-USB geht jetzt), Variante für den Micro-USB des Pico, Basis v1.4.38
- vB13: Spur wird vor dem Schreiben komplett vorbereitet, bis zu sechs Versuche bei USB-Fehler, Anzeige der USB-Rate
- vB12: Disketten-Anfragen gingen während direkter HDF-Zugriffe verloren (Hänger beim Formatieren), Fehlergrund in der Statuszeile
- vB11: Nachprüfung nach jeder Antwort an den Kern, kein Datenverlust nach einem gescheiterten Lesen
- vB10: Schreiben ohne vorheriges Lesen, Zurückschreiben Spur für Spur, mehrere USB-Pakete pro Frame
- vB9: NaNoMigDisk-Version unter About und in der Kopfzeile "Floppy Drive vB9", neuer Menüeintrag "IP: ..." mit der IP-Adresse für die Weboberfläche. Der Laufwerkstreiber ist auf dem Stand von vB8.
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

What's new in vB15: writing works over the Pico's PIO-USB now. It used to send only one 64-byte packet per millisecond, too slow for the 80 KB a track needs in 200 ms. The companion now sends several packets per frame and retries NAKed packets at once. A hang while formatting is fixed: the NanoMig raises no SD interrupt for a floppy request that arrives during a direct-mapped HDF transfer, so the companion now also polls every 20 ms. Formatting writes tracks without reading them first, write-back goes track by track, and write errors keep the data in the cache and show the reason. Reading is tested, writing in vB15 is not yet tested on real hardware.

Three variants: `NaNoMigDisk_vB15_PICO2W.uf2` (USB ports of the carrier board), `..._PICO2W_USB.uf2` (hub on the Pico's own micro USB, OTG adapter) and `NaNoMigDisk_vB15_BL616_nano20k(_v3923).bin` for the Tang's BL616 without a Pico (debugger image from FPGA-Companion v1.4.38 at 0x0, companion at 0x130000).

Install on the Pico 2 W: hold BOOTSEL, plug it into the PC, copy the .uf2 to the RP2350 drive, or use EasyTang Flash 2.1 BETA (Pico tab, "Pico 2 W with NaNoMigDisk"). Power the floppy drive separately with 5 V. No copy-protected disks. Beta, use at your own risk. Apache-2.0.
