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

![DHT22](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/dht22-wiring.png)

### Oled kijelző

Az mért adatok megjelenítésére Oled kijelzőt használtam. Az első adatsorban a mért hőmérséklet, a második adatsorban a mért páratartalom található. Előbbi Celsius fokban, utóbbi százalékban mérve.

Funkciók:
- Felbontás: 128x64
- Teljesítmény: 0.06W
- Tápfeszültség tartomány: DC 3V-5V
- Hőmérséklet: -30 °C és 70 °C
- Méret: 29,28mm x 27,1 mm

Csatlakoztatás az alábbi ábra alapján:

![oled](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/oled.jpg)

### Ajtónyitás érzékelő

A Reed YB-32NC egy felületre szerelhető reed relés nyitásérzékelő, ideális beléptető rendszerek ajtóállapot visszajelzésére, ezáltal az általam tervezett okosotthon ajtajához is megfelelt. Az eszköz NC módban működik, vagyis bezárt ajtó esetén ad rövidzárat.

Funkciók:
- Mód: NC (mágneses)
- Érzékenység: 15mm
- Méret : 34 × 7,62 × 13,5 mm
- Terhelhetőség: 0.5A / 30 V DC

Bekötés az alábbi ábra alapján:

![ajtonyitas](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/arduino-door-sensor-wiring-diagram.jpg)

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

![mozgaserzekelo](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/motion.jfif)

### Fényérzékelő / alkonyérzékelő

A fényérzékelő szenzor alkalmas a fényerő mérésére. Az értékeket egy 0-1023 között terjedő skálán adja vissza, így meg tudjuk nézni, mi az a fényerő, ahol már kell az extra világítás, és mi az, ahol már nem.  Ebből kifolyólag ideálisnak találtam az okosotthon projekthez.

Jellemzők:
- Méret: 2.8cm x 1.5cm
- Súly: 2g
- Szükséges feszülség: 5V
- Skála: erős fény - 0, teljes sötétség - 1023

Kábelezés:

![feny](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/feny.PNG)

### Esőszenzor

Ez a szenzor nem a legjobb választás volt, lehetett volna a célnak megfelelőbbet találni, de már nem volt időm újat rendelni. Sajnos nem úgy érzékel, mint gondoltam, nem csupán a nedvességet, hanem a nedves felület méretét is nézi. Ha nagyon esik úgyis az egész vizes...

Paraméterek:
- Méret: 59 x 20 mm
- Érzékelő mérete: 40 x 16 mm
- Áramfelvétel: 20 mA
- Feszültség: 5 V

Csatlakoztatás az alábbi kötési rajz alapján:

![eso](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/Water-sensor.jpg)

## Kódok

### Define és include
A define-okat a program elején helyeztem el. Ide a programba belekerült, hogy melyik eszköz melyik pin-en keresztül kapcsolódik, így a program írása közben már nem kellett az arduinot néznem, mi hova lett bekötve, ezek segítségével meghívhattam a szükséges részeket:

```
#define w1 A1
#define w2 A2
#define hang A3
#define alkony A5
#define mozgas 8
#define ajto 9
#define lampa 11
#define hom 7
#define servo 13
#define riaszto 12
```

Az include-ok tartalmazzák azokat a programrészeket, melyeket kívülről importáltam. Tipikusan ilyen a szenzorokhoz, motorokhoz és adatbázishoz szükséges parancskészlet.

```
#include <Ethernet.h>
#include <MySQL_Connection.h>
#include <Servo.h>
#include <MySQL_Cursor.h>
#include <DHT.h>
#include <U8glib.h>
#include <SPI.h>
```

### Setup és loop
A kódokat 2 részre osztottam: egy setup és egy loop részre:
1. A setup előkészíti a program futását, felkapcsolja az eszközöket, csatlakoztatja az adatbázist:

```
    myservo.attach(servo);
    pinMode(ajto, INPUT_PULLUP);
    Serial.begin(9600);
    while (!Serial);
    pinMode(w1, OUTPUT);
    pinMode(w2, OUTPUT);  
    digitalWrite(w1, HIGH); 
    digitalWrite(w2, HIGH); 
    pinMode(lampa, OUTPUT);
    digitalWrite(lampa, LOW);
    myservo.write(100);
    dht.begin();
    Ethernet.begin(mac, ip);
```
 
2. A loop ismétlődik folyamatosan a program futása közben. A bonyolultabb programrészeket külön függvénybe gyűjtöttem. 

```
  pre=state;
  state = digitalRead(ajto);
  
  if (state == HIGH && pre == LOW){
      Serial.print("Nyit");
      adatbazis(nyit);    
  }
  if(state == LOW && pre == HIGH){
     Serial.print("Csuk");
     adatbazis(csuk);
  }
  delay(10);  
  eso1 = analogRead(w1);
  eso2 = analogRead(w2);
  Serial.print("szenzorok: ");
  Serial.print(eso1);
  Serial.print(" ");
  Serial.println(eso2);
  if(eso1 > 300 and eso2 > 300){
    myservo.write(0);
  }
    
  u8g.firstPage();  
  do{
     kijelzo();
  }while(u8g.nextPage());
   
  Serial.print("alkony: ");
  Serial.println(analogRead(alkony));
  Serial.print("mozgas: ");
  Serial.println(digitalRead(mozgas));
  if(digitalRead(mozgas)==1 and analogRead(alkony)>800){
    digitalWrite(lampa, HIGH);
  }else{
    digitalWrite(lampa, LOW);
  }
  delay(1000);
```
A kódban fellelhető `Serial.print();` parancsok csak az ellenőrzés végett vannak a programban, a folyamatos tesztelés miatt volt rá szükség. Egyéb funkciójuk nincs.

Ezen felül a fenti kódban látható 2 saját függvény, a `kijelzo()` és az `adazbazis()`, melyek a következő célokat szolgálják:

1. A `kijelzo()` az oled kijelzőre rajzolja ki a hőmérséklet és páratartalom értékét:

```
void kijelzo(void) 
{
   u8g.setFont(u8g_font_fub17r);
   u8g.drawStr(0, 20, "Hom: ");
   u8g.drawStr(0, 60, "Para: ");
   u8g.setPrintPos(72, 20);
   u8g.print(dht.readTemperature(), 0);
   u8g.println("°C");
   u8g.setPrintPos(72, 60);
   u8g.print(dht.readHumidity(), 0);
   u8g.println("%");
}
```

2. Az `adazbazis()` a PHP fájlt hívja meg a megfelelő paraméter értékével, attól függően, hogy kinyílt, vagy bezáródott az ajtó:

```
void adatbazis(String val)
{
  if(client.connect(HOST_NAME, HTTP_PORT)) {
    Serial.println("Connected to server");
    client.println(HTTP_METHOD + " " + PATH_NAME + val + " HTTP/1.1");
    client.println("Host: " + String(HOST_NAME));
    client.println("Connection: close");
    client.println(); 
    while(client.connected()) {
      if(client.available()){
        char c = client.read();
        Serial.print(c);
      }
    }
    client.stop();
    Serial.println();
    Serial.println("disconnected");
  } else {// if not connected:
    Serial.println("connection failed");
  }
}
```

A változóknak igyekeztem beszédes nevet adni, így mindenki számára világos, hogy 1-1 változót mire használtam:

```
int eso1=0;
int eso2=0;
int state=0;
int pre = 0;
```

## A kész projekt

### A design

![haziko](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/haziko.jpg)
![haziko2](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/haziko2.jpg)

### A szoba a szükséges eszközökkel

![szoba](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/minden.jpg)

### A bejárati ajtó az érzékelővel

![ajto](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/ajto.jpg)

### Kábelezés (a padláson)

![padlas](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/padlas.jpg)
![hatulrol](https://github.com/SDori-okt/Mikroelektromechanikai-rendszerek/blob/main/img/hatulrol.jpg)

## Használati útmutató

Figyelem! Az okosotthon beüzemelését szakembernek kell elvégeznie. 

Az okosotthon első funkciója a hőmérséklet és páratartalom mérése (és ez által a fűtés szabályozása). A mérő eszközt ne takarja le, különben a készülék nem valós adatokat mér. A mért eredményeket az OLED kijelzőn olvashatja le, felül a hőmérsékletet, majd alatta a páratartalmat.

A kültéri szenzorokat ne takarja le, ne szereljen föléjük semmit, ami megakadályozza a csapadék ráesését! Amikor a nevesség érzékelők esőt érzékelnek automatikusan becsukják az ablakokat, így erre Önnek nem kell figyelnie, így biztonságosan szellőztethet, időjárástól függetlenül.

A következő funkció az ajtónyitások érzékelése. Minden egyes lakásba való belépéskor és kilépéskor naplózza a rendszer az ajtó kinyitásának és becsukásának pontos időpontját. Így amennyiben illetéktelen behatolást észlel, azonnal lekérdezhető ennek pontos időpontja. De nem csak ez a rendszer előnye! Mától másodperc pontossággal tudhatja, családtagjai mikor értek haza vagy mentek el otthonról! (A rendszert ajánlatos biztonsági kamerával kiegészíteni. )

A mozgás- és fényérzékelővel felszerelt helyiségekben automatikusan felkapcsol a villany, amikor belépnek a helyiségbe. Energiatakarékossági szempontból ezt csak szürkület után teszi meg, amiről az alkonyérzékelő gondoskodik.

