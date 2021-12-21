# Dokumentáció
## Felhasznált szenzorok és bekötésük

### Hőmérséklet és páratartalom mérése

A DHT-22 (alternatív néven: AM2302) pára- és hőmérsékletszenzor ideális ökoház, humán-környezet, melegház/speciális környezet monitorozásra, így az általam tervezett okosotthon számára is ideális válaszásnak tűnt.

Funkciók:
- 1 másodperc válaszidő
- Max. 100 méter vezetékhossz
- Működési feszültségtartomány: 3.3-5.5V
- Mérési pontosság: 0.1°C, 0.1RH%
- Csatlakoztatása külső alkatrészt nem igényel

Csatlakoztatás az alábbi ábra alapján:

![DHT22](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/tree/main/img/dht22-wiring.png)

### Oled kijelző

Az mért adatok megjelenítésére Oled kijelzőt használtam. Az első adatsorban a mért hőmérséklet, a második adatsorban a mért páratartalom található. Előbbi Celsius fokban, utóbbi százalékban mérve.

Funkciók:
- Felbontás: 128x64
- Teljesítmény: 0.06W
- Tápfeszültség tartomány: DC 3V-5V
- Hőmérséklet: -30 °C és 70 °C
- Méret: 29,28mm x 27,1 mm

Csatlakoztatás az alábbi ábra alapján:

![oled](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/tree/main/img/oled.jpg)

### Ajtónyitás érzékelő

A Reed YB-32NC egy felületre szerelhető reed relés nyitásérzékelő, ideális beléptető rendszerek ajtóállapot visszajelzésére, ezáltal az általam tervezett okosotthon ajtajához is megfelelt. Az eszköz NC módban működik, vagyis bezárt ajtó esetén ad rövidzárat.

Funkciók:
- Mód: NC (mágneses)
- Érzékenység: 15mm
- Méret : 34 × 7,62 × 13,5 mm
- Terhelhetőség: 0.5A / 30 V DC

Bekötés az alábbi ábra alapján:

![ajtonyitas](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/tree/main/img/arduino-door-sensor-wiring-diagram.jpg)

### Mozgásérzékelő

Jó minőségű érzékelő modul, önálló érzékelőként, összhangban az Arduino™ platformmal vagy más rendszerekkel együtt is használható. Az általam választott célhoz pontosan megfelelőnek tűnt. A PIR mozgásérzékelő modulnak 3 darab pinje (GND, OUT, VCC) és két potmétere van, amelyből az egyik az távolság beállítására szolgál, a másik pedig a késleltetés beállítására.

Funkciók:
- Állítható távolság
- Állítható késleltetés 0.3 - 300 mp
- Blokkolási idő: 0.2 másodperc
- Működési feszültség: DC 5V-20V
- Statikus energiafogyasztás: 65 mA
- Szintkimenet: Magas: 3.3 V, Alacsony: 0 V
- Indukciós tartomány: 120°-nál kisebb, kevesebb mint 7 méter magasságú kúp

Bekötés az alábbi ábra alapján:

![mozgaserzekelo](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/tree/main/img/motion.jfif)

### Fényérzékelő / alkonyérzékelő

A fényérzékelő szenzor alkalmas a fényerő mérésére. Az értékeket egy 0-1023 között terjedő skálán adja vissza, így meg tudjuk nézni, mi az a fényerő, ahol már kell az extra világítás, és mi az, ahol már nem.  Ebből kifolyólag ideálisnak találtam az okosotthon projekthez.

Jellemzők:
- Méret: 2.8cm x 1.5cm
- Súly: 2g
- Szükséges feszülség: 5V
- Skála: erős fény - 0, teljes sötétség - 1023

Kábelezés:

![feny](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/tree/main/img/feny.PNG)

### Esőszenzor

Ez a szenzor nem a legjobb választás volt, lehetett volna a célnak megfelelőbbet találni, de már nem volt időm újat rendelni. Sajnos nem úgy érzékel, mint gondoltam, nem csupán a nedvességet, hanem a nedves felület méretét is nézi. Ha nagyon esik úgyis az egész vizes...

Paraméterek:
- Méret: 59 x 20 mm
- Érzékelő mérete: 40 x 16 mm
- Áramfelvétel: 20 mA
- Feszültség: 5 V

Csatlakoztatás az alábbi kötési rajz alapján:

![eso](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/tree/main/img/Water-sensor.jpg)

## Kódok

### Define és include
A define-okat a program elején helyeztem el. Ide a programba belekerült, hogy melyik eszköz melyik pin-en keresztül kapcsolódik, így a program írása közben már nem kellett az arduinot néznem, mi hova lett bekötve, ezek segítségével meghívhattam a szükséges részeket.

Az include-ok tartalmazzák azokat a programrészeket, melyeket kívülről importáltam. Tipikusan ilyen a szenzorokhoz, motorokhoz és adatbázishoz szükséges parancskészlet.

### Setup és loop
A kódokat 2 részre osztottam: egy setup és egy loop részre. A setup előkészíti a program futását, felkapcsolja az eszközöket, csatlakoztatja az adatbázist. A loop ismétlődik folyamatosan a program futása közben. A bonyolultabb programrészeket külön függvénybe gyűjtöttem. 

A változóknak igyekeztem beszédes nevet adni, így mindenki számára világos, hogy 1-1 változót mire használtam.

## A kész projekt


