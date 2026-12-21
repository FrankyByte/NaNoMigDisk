# NaNoMigDisk: die Menüs

Echtes Diskettenlaufwerk am NanoMig, FPGA-Companion mit Greaseweazle-Erweiterung von FrankyByte, Stand vB15 (Pico 2 W, BL616)

Mit dieser Firmware hängt ein echtes 3,5-Zoll-Laufwerk über einen Greaseweazle V4.1 am NanoMig auf dem Tang Nano 20K. Für den Amiga ist das ein ganz normales Laufwerk: Diskette rein, und das Icon erscheint auf der Workbench. Diese Seite beschreibt alles, was sich dafür einstellen lässt, im Menü auf dem Bildschirm und im Browser.

## Bedienung des Menüs

**Das Companion-Menü öffnest du mit Shift + F12.** Das normale Kern-Menü mit F12 ist etwas anderes, dort tauchen die Greaseweazle-Einstellungen nicht auf.

- Pfeil hoch und runter wählen eine Zeile aus.
- Enter oder Leertaste öffnen einen Eintrag. In der Seite "Floppy Drive" schalten sie den Wert der Zeile eine Stufe weiter.
- Esc oder die oberste Zeile mit dem kleinen Pfeil davor bringt dich eine Ebene zurück.

## Das Menü "Companion"

Nach Shift + F12 siehst du fünf Einträge.

![Companion-Menü nach Shift + F12](bilder/menue_companion.png)

*Das Companion-Menü nach Shift + F12.*

### About

Zeigt, welche Software läuft. Oben steht die Companion:

![About mit Version v1.4.37-37-g2fd6c16-dirty](bilder/menue_about.png)

*About mit Companion-Version, NaNoMigDisk-Version und IP-Adresse.*

- Die Versionsnummer der Companion, zum Beispiel `v1.4.37-37-g2fd6c16-dirty`. Das heißt: aufgebaut auf dem Release v1.4.37, 37 Änderungen später, Stand 2fd6c16 des FPGA-Companion-Projekts. "dirty" steht für eigene Änderungen, hier die Greaseweazle-Erweiterung. Diese Nummer bleibt bei allen NaNoMigDisk-Versionen gleich.
- Darunter die NaNoMigDisk-Version, zum Beispiel "FrankyByte GW vB15", bei der Variante für den Micro-USB des Pico "FrankyByte GW vB15 USB". Daran erkennst du, welche Fassung drauf ist. Ältere Fassungen bis vB8 zeigen diese Zeile noch nicht.
- Die IP-Adresse der Companion im WLAN, zum Beispiel "IP: 192.168.178.57". Ohne WLAN steht dort "IP: no network".
- Das Board, für das sie gebaut ist (Pico2, Pico2-W) und die Version des Pico SDK.

Mit Pfeil runter scrollst du weiter. Unter "Core" stehen Name und Version des NanoMig-Kerns, der gerade im FPGA läuft. Diese Angaben braucht man, wenn man einen Fehler meldet.

### Floppy Drive (Greaseweazle)

Die Seite für das echte Laufwerk. Sie ist weiter unten ausführlich beschrieben.

### IP: ...

Der dritte Eintrag zeigt die IP-Adresse der Companion, zum Beispiel "IP: 192.168.178.57". Diese Adresse gibst du im Browser ein, um die Weboberfläche zu öffnen. Ist die Companion nicht im WLAN, steht dort "IP: no network". Drückst du Enter, erscheint die Adresse noch einmal groß als Meldung für 5 Sekunden.

Die Adresse vergibt dein Router. Sie kann sich nach dem Einschalten ändern. Dann steht hier einfach die neue.

### Load Core from USB

Öffnet die Dateiauswahl für einen USB-Stick an der Companion. Du kannst einen FPGA-Kern als .fs- oder .bin-Datei auswählen. Die Companion lädt ihn über JTAG direkt in das FPGA und startet danach neu. Der Kern landet dabei nur im Arbeitsspeicher des FPGA, nicht im Flash. Nach dem Aus- und Einschalten läuft wieder der geflashte Kern. So kannst du einen anderen Kern ausprobieren, ohne etwas zu flashen.

Ohne USB-Stick erscheint "No USB mass storage device connected!". Das ist kein Fehler.

### Scan Bluetooth

Sucht 10 Sekunden lang nach Bluetooth-Geräten. Angenommen werden Joysticks, Gamepads, Tastaturen und Mäuse, andere Geräte nicht. Das Gerät muss dabei im Kopplungsmodus sein. Fragt es nach einer PIN, zeigt das Menü "Please enter pin '123456'". Verbindet oder trennt sich ein Gerät, meldet das Menü auch das. Den Eintrag gibt es nur bei Firmware für Boards mit Funk, also Pico W und Pico 2 W.

## Die Seite "Floppy Drive"

In der Kopfzeile steht "Floppy Drive" mit der NaNoMigDisk-Version, zum Beispiel "Floppy Drive vB15" (das Bild unten ist noch von vB8). Darunter sind vier Einstellungen und darunter eine Statuszeile. Alle Einstellungen speichert die Companion in der Datei `greaseweazle.cfg` auf der SD-Karte, sie bleiben also nach dem Ausschalten erhalten.

![Seite Floppy Drive mit Drive DF0, Disk change Motor, Floppy Boot ON, Drive type PC (straight)](bilder/menue_floppy_drive.png)

*Die Seite "Floppy Drive". Unten die Statuszeile, hier "GW V1.6 found".*

### Drive

Legt fest, als welches Laufwerk der Amiga das echte Laufwerk sieht: DF0, DF1, DF2, DF3 oder Off. Jedes Enter schaltet eine Stufe weiter, nach DF3 kommt Off und danach wieder DF0.

- DF0 ist das interne Laufwerk, wie beim echten Amiga. Von hier bootet der Amiga auch.
- DF1 bis DF3 gehen nur, wenn im Kern-Menü (F12) so viele Laufwerke eingeschaltet sind.
- Off: Die Companion lässt das Laufwerk in Ruhe. Das brauchst du, wenn du nur mit ADF-Dateien arbeiten willst.

Das echte Laufwerk ersetzt im gewählten Slot jede ADF-Datei. Umgekehrt gilt das auch: Legst du im Kern-Menü (F12) für dieses Laufwerk eine ADF ein oder wirfst aus, schaltet die Companion das echte Laufwerk ab. In der Statuszeile steht dann "Off (image mounted)". Zurück geht es, indem du hier wieder das Laufwerk auswählst.

Hintergrund: Der NanoMig liest Disketten immer als ADF-Datei von der SD-Karte. Die Companion liest deshalb jede Spur der echten Diskette über den Greaseweazle und schreibt sie in die Datei `greaseweazle.adf` auf der SD-Karte. Die legt sie beim ersten Mal selbst an (880 KB, das dauert ein paar Sekunden). Der Amiga liest aus dieser Datei. Was der Amiga hineinschreibt, schreibt die Companion etwa eine Sekunde später auf die echte Diskette und liest es zur Kontrolle noch einmal. Die Datei nicht löschen, solange das Laufwerk aktiv ist. Im Browser ist sie dagegen geschützt.

### Disk change

Bestimmt, wie die Companion merkt, dass eine Diskette eingelegt oder herausgenommen wurde. Ein echtes Amiga-Laufwerk meldet das über Pin 2 des Floppy-Steckers. Diesen Pin kann der Greaseweazle aber nicht lesen, nur Pin 34. Deshalb gibt es zwei Möglichkeiten.

Motor: Funktioniert mit jedem Laufwerk ohne Umbau. Die Companion schaut zuerst auf den Schreibschutz-Sensor des Laufwerks, dafür muss sich nichts drehen. Ohne Diskette melden die meisten Laufwerke "schreibgeschützt", weil nichts vor dem Sensor sitzt. Springt der Sensor um, lässt die Companion den Motor kurz laufen und prüft auf Indeximpulse. Nur so lässt sich sicher sagen, ob eine Diskette drin ist. Daraus ergibt sich:

- Schreibbare Diskette (Lasche geschlossen): Das Einlegen wird sofort erkannt, das Herausnehmen auch. Im Leerlauf dreht der Motor nicht.
- Leeres Laufwerk: Der Motor dreht alle 10 Sekunden kurz.
- Schreibgeschützte Diskette: Für den Sensor sieht sie aus wie ein leeres Laufwerk. Die Companion prüft deshalb alle 20 Sekunden mit dem Motor, ob sie noch drin ist. Beim Einlegen kann es bis zu 10 Sekunden dauern, bis sie erkannt wird.

Manche Laufwerke melden ohne Diskette "beschreibbar". Das merkt die Companion von selbst und prüft dann nur noch nach Zeit.

Pin 34: Wie beim echten Amiga, ganz ohne Motor im Leerlauf. Die Companion liest die Diskwechsel-Meldung auf Pin 34. Ohne Diskette prüft sie alle 2 Sekunden. Dafür muss die Meldung aber auch auf Pin 34 ankommen.

- PC-Laufwerke haben die Diskwechsel-Meldung (DSKCHG) fast immer auf Pin 34. Das passt ohne Umbau.
- Amiga-Laufwerke haben auf Pin 34 ein anderes Signal (/RDY). Dafür ist ein Kabelumbau nötig: Ader 34 zwischen Laufwerk und Greaseweazle trennen, Ader 2 vom Laufwerk auf Pin 34 am Greaseweazle legen, Pin 2 am Greaseweazle frei lassen. Vor dem Einschalten mit dem Messgerät prüfen.

Nach dem Herausnehmen bleibt die Meldung gesetzt, bis der Kopf einen Schritt macht. Ohne Diskette löst die Companion das mit einem Trick der Greaseweazle-Firmware: Sie gibt an Spur 0 einen Schritt nach außen aus. Die meisten Laufwerke ignorieren den, setzen die Meldung aber trotzdem zurück, und es bleibt leise. Bewegt sich ein Laufwerk dabei doch, stellt die Companion auf echte Schritte um. Dann klickt es alle 2 Sekunden, genau wie beim Amiga ohne Diskette.

### Floppy Boot

ON oder OFF. Legt fest, ob der Amiga von der Diskette im echten Laufwerk starten darf.

- ON: Wie beim echten Amiga. Liegt eine bootfähige Diskette in DF0, startet sie vor der Festplatte.
- OFF: Der Amiga startet immer von der Festplatte (HDF), auch wenn eine Workbench- oder Spieldiskette im Laufwerk liegt. Die Diskette erscheint trotzdem auf der Workbench und lässt sich ganz normal benutzen.

Hintergrund: Kickstart startet nur von einer Diskette, deren Bootblock eine gültige Prüfsumme hat. Bei OFF dreht die Companion diese Prüfsumme in der Kopie auf der SD-Karte um. Kickstart hält die Diskette dann für nicht bootfähig und geht weiter zur Festplatte. Das Dateisystem schaut nicht auf diese Prüfsumme. Die echte Diskette wird nie verändert. Schreibt der Amiga auf Spur 0, setzt die Companion vorher die richtige Prüfsumme wieder ein.

Die Umstellung gilt ab dem nächsten Lesen von Spur 0. Am einfachsten machst du danach einen Reset.

### Drive type

Welches Laufwerk am Greaseweazle hängt und wie es angeschlossen ist. Davon hängt ab, über welche Leitungen die Companion das Laufwerk auswählt und den Motor schaltet.

- Amiga: Amiga-Laufwerk an einem geraden Kabel. Der Greaseweazle arbeitet dann im Shugart-Modus und spricht das Laufwerk als Nummer 0 an (Auswahl Pin 10, Motor Pin 16).
- PC (twist): PC-Laufwerk am normalen PC-Floppykabel, hinter dem Dreher in der Mitte des Kabels. Das ist der übliche Anschluss.
- PC (straight): PC-Laufwerk an einem geraden Kabel ohne Dreher.

Ein PC-Laufwerk ist ab Werk als zweites Laufwerk eingestellt (DS1). Ein Laufwerk mit 1,44 MB liest und schreibt Amiga-DD-Disketten ganz normal. Zum Schreiben nimmst du trotzdem besser DD-Disketten.

Beim Umstellen schließt die Companion das Laufwerk, verbindet sich neu mit dem Greaseweazle und erkennt die Diskette danach neu.

Amiga-Laufwerke schalten den Motor nur in dem Moment, in dem sie ausgewählt werden. Die Companion wählt das Laufwerk deshalb nach dem Motor-Befehl kurz ab und wieder an. PC-Laufwerke stört das nicht.

### Die Statuszeile

Die unterste Zeile zeigt, was gerade passiert:

| Anzeige | Bedeutung |
|---|---|
| No Greaseweazle | Kein Greaseweazle am USB gefunden |
| GW V1.6 found | Greaseweazle mit Firmware 1.6 erkannt, noch keine Diskette |
| GW: ... | Der Greaseweazle hat mit einem Fehler geantwortet, dahinter steht welcher |
| DF0: no disk | Laufwerk aktiv, keine Diskette drin |
| DF0: disk inserted | Diskette erkannt und dem Amiga gemeldet, "(wp)" heißt schreibgeschützt |
| DF0: reading track 40 | Der Amiga will etwas von Spur 40, sie wird gerade gelesen |
| DF0: caching 45% | Vorauslesen läuft (siehe Browser) |
| DF0: ready | Alles fertig, das Laufwerk wartet |
| DF0: writing track 40 | Geänderte Spur wird auf die Diskette geschrieben |
| DF0: write protected! | Der Amiga hat geschrieben, die Diskette ist aber schreibgeschützt |
| DF0: wr err trk 40 (verify) | Die Spur wurde geschrieben, ließ sich aber auch nach drei Versuchen nicht fehlerfrei zurücklesen. Oft eine schwache Stelle auf der Diskette |
| DF0: wr err 40 usb 180k/s | Die Daten kamen nicht schnell genug zum Greaseweazle (Flux Underflow), dahinter die gemessene Rate. Gebraucht werden etwa 300 KB/s |
| DF0: wr err trk 40 (gw) | Der Greaseweazle hat beim Schreiben einen anderen Fehler gemeldet |
| DF0: wr err trk 40 (seek) | Der Kopf hat die Spur nicht gefunden |
| wait 01/440 q | Der Kern wartet seit mehr als 2 Sekunden auf eine Antwort: Laufwerks-Bits, Sektor, "q" = liegt beim Greaseweazle-Teil, "-" = dort nicht angekommen. Bitte mit Foto melden |
| Off | Laufwerk ausgeschaltet |
| Off (image mounted) | Im Kern-Menü wurde eine ADF für dieses Laufwerk eingelegt |
| Out of memory | Zu wenig Speicher für die Puffer |

## Im Browser

Auf dem Pico 2 W läuft zusätzlich die Weboberfläche von Jens aus OWL. Sobald die Companion im WLAN ist, zeigt sie ihre IP-Adresse kurz auf dem Bildschirm an. Ab vB9 steht sie außerdem dauerhaft im Companion-Menü (Shift + F12) im Eintrag "IP: ...". Diese Adresse gibst du im Browser ein, zum Beispiel `http://192.168.178.57`. Oben auf der Seite steht "Greaseweazle Version by FrankyByte" mit der Versionsnummer. Daran erkennst du, dass die Firmware mit dem Laufwerk drauf ist.

Für das echte Laufwerk gibt es den Kasten "Echtes Diskettenlaufwerk (Greaseweazle)". Er hat fünf Auswahlfelder und darunter den Zustand. Jede Änderung gilt sofort, ein Speichern-Knopf ist nicht nötig. Ganz unten auf der Seite, unter dem Bereich "SD-Karte", erscheint eine Bestätigung, zum Beispiel "Floppy Boot OFF".

![Kasten Echtes Diskettenlaufwerk (Greaseweazle) in der Weboberfläche](bilder/web_greaseweazle.jpg)

*Der Kasten in der Weboberfläche mit den fünf Auswahlfeldern.*

Menü und Browser stellen dieselben Werte ein. Was du im Browser änderst, steht beim nächsten Öffnen auch im Menü mit Shift + F12, und umgekehrt. Die Seite fragt den Stand alle 2 Sekunden neu ab. Ein Feld, das du gerade aufgeklappt hast, wird dabei nicht überschrieben.

### Laufwerk

Entspricht "Drive" im Menü. Zur Auswahl stehen Aus, DF0, DF1, DF2 und DF3. Hier wählst du den Wert direkt aus der Liste, im Menü schaltet Enter dagegen eine Stufe weiter. Alles andere gilt wie oben unter "Drive" beschrieben: DF1 bis DF3 nur, wenn der Kern so viele Laufwerke hat, und eine ADF im selben Laufwerk schaltet das echte Laufwerk ab.

### Diskwechsel

Entspricht "Disk change". Motor oder Pin 34, mit derselben Bedeutung wie oben. Für ein PC-Laufwerk ist Pin 34 meist die bessere Wahl, weil der Motor dann im Leerlauf gar nicht anläuft.

### Floppy Boot

ON oder OFF, wie im Menü. Bei OFF startet der Amiga von der Festplatte, auch wenn eine bootfähige Diskette im Laufwerk liegt. Nach dem Umstellen einmal Reset drücken. Den Knopf "Reset" gibt es oben rechts auf derselben Seite.

### Laufwerkstyp

Entspricht "Drive type". Die Namen sind im Browser auf Deutsch:

- Amiga: Amiga-Laufwerk am geraden Kabel
- PC (Kabel mit Dreher): im Menü "PC (twist)"
- PC (gerades Kabel): im Menü "PC (straight)"

Nach dem Umstellen verbindet sich die Companion neu mit dem Greaseweazle. Im Zustand steht dann kurz wieder "GW V1.6 found", danach wird die Diskette neu erkannt.

### Vorauslesen

ON oder OFF. Diese Einstellung gibt es nur im Browser, im Menü auf dem Bildschirm war dafür kein Platz mehr. Ab Werk steht sie auf ON.

- ON: Nach dem Einlegen liest die Companion die ganze Diskette in die Datei `greaseweazle.adf` auf der SD-Karte. Sie fängt damit an, sobald der Amiga eine Sekunde lang nichts mehr anfragt. Will der Amiga zwischendurch etwas, kommt das zuerst dran. Im Zustand steht währenddessen "DF0: caching 45%". Der Motor läuft dabei einmal am Stück, je nach Laufwerk knapp eine Minute. Danach kommt jeder Zugriff sofort, ohne Warten und ohne Motor. Nur Schreiben geht noch auf die echte Diskette.
- OFF: Die Companion liest eine Spur erst, wenn der Amiga sie braucht. Der erste Zugriff nach einer Pause dauert dann knapp eine Sekunde, weil der Motor erst anlaufen muss. Dafür dreht die Diskette nur so lange, wie der Amiga wirklich etwas liest.

ON ist für die meisten Fälle besser. OFF lohnt sich bei alten Disketten, die man so wenig wie möglich drehen lassen will, oder wenn man nur kurz eine Datei holen möchte.

### Zustand

Dieselbe Anzeige wie die Statuszeile im Menü, die Bedeutungen stehen in der Tabelle weiter oben. "GW V1.6 found" heißt: Der Greaseweazle ist bereit, es wurde aber noch keine Diskette erkannt.

### Was sich sonst auf der Seite auf das Laufwerk bezieht

In der Liste "Laufwerke" steht beim echten Laufwerk "Echte Diskette (Greaseweazle)" statt eines Dateinamens. "Auswerfen" schaltet dort das echte Laufwerk ab, genau wie eine ADF im Kern-Menü. Zurück geht es über das Feld "Laufwerk".

Unter "SD-Karte" taucht die Datei `greaseweazle.adf` auf. Solange das echte Laufwerk aktiv ist, lässt sie sich weder löschen noch überschreiben. Über "Laden" kannst du sie auf den PC holen. Darin steht nur, was schon gelesen wurde, mit Vorauslesen also nach dem Einlesen die ganze Diskette. So bekommst du nebenbei eine ADF-Kopie deiner Diskette. "Einlegen in ..." solltest du bei dieser Datei nicht benutzen. Lege die Diskette lieber über das Feld "Laufwerk" ein.

Die übrigen Teile der Seite (Hochladen, Ordner, Reset) stammen von Jens und funktionieren wie in seinem Projekt beschrieben.

## Was geht und was nicht

- Es funktionieren nur normale AmigaDOS-Disketten: DD, 880 KB, 11 Sektoren pro Spur. Kopiergeschützte Originale mit eigenem Format laufen so nicht.
- Lässt sich ein Sektor auch nach vier Versuchen nicht lesen, bekommt der Amiga an dieser Stelle Nullen. Einen Lesefehler wie am echten Amiga gibt es nicht, weil der NanoMig die Prüfsummen der Sektoren selbst erzeugt.
- Geschriebene Spuren gehen etwa eine Sekunde nach dem letzten Zugriff auf die Diskette. Herausnehmen erst, wenn die LED am Laufwerk aus ist.
- Bei einer schreibgeschützten Diskette verwirft die Companion Änderungen und meldet "write protected!". AmigaDOS selbst bekommt davon nichts mit.
- Schlägt das Schreiben einer Spur fehl, behält die Companion die Daten im Zwischenspeicher. Der Amiga sieht weiter seine eigenen Daten, auf der Diskette steht an dieser Stelle aber noch der alte Stand. Ändert der Amiga die Spur noch einmal, versucht die Companion es erneut.
- Den BL616 im Tang gibt es ohne Weboberfläche und ohne Bluetooth. Vorauslesen ist dort fest an.
- Der Kopf bewegt sich mit 4 ms pro Spur. Commodore gibt für 3,5-Zoll-Laufwerke 3 ms an, 4 ms lassen etwas Luft. Verliert ein Laufwerk trotzdem Schritte, schaltet die Companion von selbst auf die 10 ms der Greaseweazle-Firmware zurück.
- Das Laufwerk braucht Strom. Ein USB-Hub ohne eigenes Netzteil reicht meist nicht für Greaseweazle und Motor zusammen.

## Danke

An das Team von MiSTle-Dev für NanoMig und die FPGA-Companion, an Keir Fraser für den Greaseweazle und an Jens aus OWL für die Weboberfläche.
