1. [Lötübungen](#lötübungen) (nach Ermessen)
2. Komponenten mit der [BOM](https://github.com/RT-CUSTOMZ/wortuhr-mini/blob/main/Platinen/Kombiplatine%20THT/bom/ibom.html) [bestücken](#bestückung). (pro Uhr ca. 5h)
3. [LED Streifen](#led-streifen) (WS2812b) schneiden (18 Leds lang, 19 Streifen pro Uhr) und Stiftleisten anlöten. (pro Uhr ca. 2h)
4. [Software](https://github.com/RT-CUSTOMZ/wortuhr-mini/wiki/Software) Flashen. (pro Uhr ca. 30min)
5. [Pappgitter](https://github.com/RT-CUSTOMZ/wortuhr-mini/tree/main/Pappgitter) lasern und zusammenstecken. (pro Uhr ca. 3h)
6. [Folie plottern](#folie-plottern) [und rakeln](#folie-rakeln). (pro Uhr ca. 30min)
7. Folie auf Bilderrahmen übertragen. (pro Uhr ca. 3h)
8. Alle Einzelteile zusammenfügen. (pro Uhr ca. 1h)
9. Die Dateien auf den ESP hochladen

## Lötübungen 
Auf Lochraster Platine Widerstände, Kondensatoren und Stiftleisten auflöten, mit Silberdraht Leitungen anlegen

## Bestückung
1. Doppelplatine trennen und Stege abschleifen
2. Angefangen mit den Widerständen Bauteile nach Höhe aufsteigend verlöten

   
    **Wichtig: Alle Bauteile sind auf der bedruckten Seite angebracht, die andere Seite ist nur für Lötstellen da**
3. Darauf achten dass die Elkos richtig herum sind (- auf Elko Richtung gefüllte Hälfte des Drucks)
4. Die Diode D1 muss hochkannt geknickt angebracht werden, Strich der Diode Richtung Halbkreis, andere Seite Richtung A (Anode)
5. Der MCP1826 Wandler (U2) ist am besten mit Lötpaste und Heissluft aufzulöten
6. Beim DCDC Wandler darauf achten, dass Input und Output auf der richtigen Seite sind.
7. Beim DS3231 Modul müssen die bestehenden Horizontal gewinkelten Stiftleisten ausgelötet und durch Vertikale Richtung Knopfzelle zeigende Buchsenleisten ersetzt werden. Hierzu am besten die Stiftleisten zuerst an der Plastikbrücke auseinander Knipsen, dann einzeln auslöten

## LED Streifen
1. Streifen alle 18 LEDs an den Lötkontakten durchtrennen
2. Lange Pins in dreier Gruppen zerteilen
3. Pins auf beiden Seiten anlöten, hierzu am besten zuerst eine Ecke an einen der Kontakte löten und ausrichten, dann die restlichen anlöten
4. Alle Streifen mit dem LED Tester ausprobieren, dazu an einen Streifentester und am Ausgang das Kurze Stück LEDs mit Buchsenleiste anschließen

## Pappgitter Lasern und zusammenbauen
1. Laser Bauraum klären und in Inkscape eine Leinwand in der Größe anlegen
2. Leinwand mit [17x Horizontal.svg und 20x Vertikal.svg](https://github.com/RT-CUSTOMZ/wortuhr-mini/tree/main/Pappgitter) füllen, möglichst in diesem Verhältnis
3. Die Konturen der Formen müssen auf 1px stehen und 255,0,0 Rot sein
4. Auf den Laser hochladen und mit dem passenden Profil für 2mm Graupappe ausschneiden lassen
5. Zusammenstecken, in eine Richtung nur Vertikal, in die andere nur Horizontal 

## Plotter hochfahren
1. ![Plottern_1](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/1Laptopverbinden.jpg)
2. ![Plottern_2](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/2Klingeeinlegen.jpg)
3. ![Plottern_3](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/3Plottereinschalten.jpg)
4. ![Plottern_4](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/4Blatteinlegen1.jpg)
5. ![Plottern_5](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/5Blatteinlegen2.jpg)
6. ![Plottern_6](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/6Blatteinlegen3.jpg)
7. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/7Blatteinlesen1.jpg)
8. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/8Blatteinlesen2.jpg)
9. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/9Test1.jpg)
10. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/10Test2.jpg)
11. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/11Test3.jpg)
12. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/12Plottern_1.png)
13. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/13Plottern_2.png)
14. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/14Plottern_3.png)
15. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/15Plottern_4.png)
16. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/16Plottern_5.png)
17. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/17Plottern_6.png)
18. ![Plottern_7](https://raw.githubusercontent.com/RT-CUSTOMZ/wortuhr-mini/refs/heads/main/Bilder/Plottern/18Plottern_7.png)

## Folie plottern
1. Plotter hochfahren, Teststück einlegen und einscannen
2. Testmuster ausschneiden und prüfen ob die Tiefe, der Anpressdruck und die Messerschärfe passen
3. 42x42cm Blatt einlegen und einscannen
4. [Stencil_13_08_26.eps](https://github.com/RT-CUSTOMZ/wortuhr-mini/blob/main/Buchstabenmatrix/Stencil_13_08_26.eps) ausschneiden lassen

## Folie Rakeln
Zuerst wird die Folie incl. Träger- und Transferfolie gerakelt, damit die Folie einen guten Halt auf der Transferfolie hat.

Dann kommt der schwierigste Teil, für den 2-3 Leute benötigt werden. Die erste Person fängt an die Trägerfolie an der Ecke mit dem Buchstaben S vorsichtig zu lösen. Die anderen beiden sind dafür verantwortlich, dass die erste Person, die Folie nicht zu schnell löst und Buchstaben mit abreißt. Buchstaben, die sich nicht von der Trägerfolie lösen, sollten von diesen Personen behutsam mit einer Pinzette von der Trägerfolie gelöst werden und auf die Transferfolie gedrückt werden. Alternativ kann der Folienabzieher mit der Trägerfolie ein kleines Stück zurück gehen und versuchen den Buchstaben selbst wieder anzudrücken. Ist der Buchstabe angedrückt sollte dieser beim erneuten Abziehen von einer Pinzette auf die Transferfolie gedrückt werden. Zuerst sollte die Folie diagonal abgezogen werden, bis sie waagerecht über die Seite von den Buchstaben S und G gezogen werden kann.

Ist die Trägerfolie komplett gelöst, schaut im Licht, ob noch Buchstaben hochstehen oder sich Luftblasen gebildet haben. Ist dies der Fall so löst diesen KLEINEN Teil der Folie mit einer Pinzette komplett von der Transferfolie und streicht in anschließend vorsichtig wieder drauf. Sind keine Luftblasen mehr vorhanden, wird die Folie mit einer Spüli-Wasser-Mischung so eingesprüht, dass sie überall leicht mit Wasser benetzt ist, aber nicht in Wasser schwimmt. Direkt im Anschluss eine Folie von der Plexiglasscheibe abziehen und diese auch einsprühen. Das Plexiglas wird nun langsam auf die Folie herabgesenkt. Dazu halten zwei Personen die Scheiben an einer Kante der Folie passend an. Ein dritter hält die Scheibe an der oberen Kante fest und senkt diese langsam ab. Beim Absenken sollte die Luft bereits mit den Händen herausgestrichen werden.

Nun geht es ans Rakeln. Dazu dreht man die Platte so, dass die Transferfolie oben liegt. Angefangen wird oben in der Mitte. Von dort wird nach rechts und links gerakelt. So arbeitet man sich bis nach Unten durch. Rakelt mit Druck, aber dennoch vorsichtig, damit die Transferfolie nicht zerreißt. Diesen Vorgang wiederholt ihr so oft, bis von der anderen Seite keine Luftbläschen mehr zu sehen sind. Dann kann die Transferfolie vorsichtig abgezogen werden. NICHT ZERKNÜLLEN! Im Anschluss die Folie auf der anderen Seite der Scheibe abziehen und die Transferfolie stattdessen auf diese Seite der Scheibe kleben, indem zwei Personen die Transferfolie an den Ecken nah über die Plexiglasscheibe halten und die dritte Person von der Mitte aus nach außen rakelt. Überstehende Reste der Transferfolie mit dem Cuttermesser abschneiden.
