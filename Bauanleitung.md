1. Lötübungen (nach Ermessen)
2. Komponenten mit der [BOM](https://github.com/RT-CUSTOMZ/wortuhr-mini/blob/main/Platinen/Kombiplatine%20THT/bom/ibom.html) bestücken. (pro Uhr ca. 5h)
3. LED Streifen (WS2812b) schneiden (18 Leds lang, 19 Streifen pro Uhr) und Stiftleisten anlöten. (pro Uhr ca. 2h)
4. [Software](https://github.com/RT-CUSTOMZ/wortuhr-mini/wiki/Software) Flashen. (pro Uhr ca. 30min)
5. [Pappgitter](https://github.com/RT-CUSTOMZ/wortuhr-mini/tree/main/Pappgitter) lasern und zusammenstecken. (pro Uhr ca. 3h)
6. Folie plottern [WortuhrBuchstaben.svg](https://github.com/RT-CUSTOMZ/wortuhr-mini/tree/main/Buchstabenmatrix/WortuhrBuchstaben.svg). (pro Uhr ca. 30min)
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
6. Beim DCDC Wandler darauf achten, dass Input und Out
7. Beim DS3231 Modul müssen die bestehenden Horizontal gewinkelten Stiftleisten ausgelötet und durch Vertikale Richtung Knopfzelle zeigende Buchsenleisten ersetzt werden. Hierzu am besten die Stiftleisten zuerst an der Plastikbrücke auseinander Knipsen, dann einzeln auslöten

## LED Streifen
1. Streifen alle 18 LEDs an den Lötkontakten durchtrennen
2. Lange Pins in dreier Gruppen zerteilen
3. Pins auf beiden Seiten anlöten, hierzu am besten zuerst eine Ecke an einen der Kontakte löten und ausrichten, dann die restlichen anlöten
4. Alle Streifen mit dem LED Tester ausprobieren, dazu an einen Streifentester und am Ausgang das Kurze Stück LEDs mit Buchsenleiste anschließen

## Pappgitter Lasern und zusammenbauen
1. Laser Bauraum klären und in Inkscape eine Leinwand in der Größe anlegen
2. Leinwand mit 17x Horizontal.svg und 20x Vertikal.svg füllen, möglichst in diesem Verhältnis
3. Die Konturen der Formen müssen auf 1px stehen und 255,0,0 Rot sein
4. Auf den Laser hochladen und mit dem passenden Profil für 2mm Graupappe ausschneiden lassen
5. Zusammenstecken, in eine Richtung nur Vertikal, in die andere nur Horizontal 

## Folie plottern
1. Plotter hochfahren, Teststück einlegen und einscannen
2. Testmuster ausschneiden und prüfen ob die Tiefe, der Anpressdruck und die Messerschärfe passen
3. 42x42cm Blatt einlegen und einscannen
4. Stencil_13_08_26.eps ausschneiden lassen

## Folie rakeln und auf Plexiglas übertragen
