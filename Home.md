Mikro-elektromechanikai rendszer: SenseSystem

Leírás:

Raspberry-alapú hőmérséklet és páratartalom szabályozó rendszer.
A rendszer egy hőmérő és egy páratartalom mérő segítségével figyeli az adott helyiség állapotát és a rendszer grafikus kezelőfelületén keresztül beállított optimális hőmérséklet és páratartalom alapján küld etherneten keresztül egy külső szabályozóeszköznek parancsokat.

Működtetés:

A működéshez szükséges hogy a raspberry pi-hoz valamilyen HDMI kijelző, beviteli eszközökhöz(egér,billentyűzet) és egy etherneten keresztül valamilyen Python szkriptet futtatni képes eszköz legyen csatlakoztatva.   
A rendszert a raspberryn a "Main.py", és a másik eszközön a "Server.py" futtatásával lehet elindítani.
Ezután a raspberry kijelzőjén megjelenik a grafikus kezelőablak amely segítségével üzemeltetni lehet a rendszert. A grafikus felületen keresztül meg kell adni a kívánt hőmérsékletet, és páratartalmat, majd a "Start" gomb megnyomásával lehet elindítani, és a "Stop" gombal lehet megálítani. Futás közben a raspberry üzeneteket fog küldeni a másik eszköznek, és a Sensehat kijelző világítani fog.

Működés:

Server: a szerver statikus Ip-vel és portal ellátva, figyeli a hálózatot és vár üzeneteket a raspberry-től.

Raspberry:

Main.py: Induláskor létrehoz egy tkinter alapú SenseSystem objektumot ami az alapja az egész rendszernek.

SenseSystem(GUI.py): Egy tkinter alapú osztály.
* konstruktor: 
 	1. létrehoz egy SSense osztályú "scan" változót ami a SenseHaten alapul.
	2. létrehozza a UI-hoz szükséges belsőváltozókat és egy "auto" nevű boolean változót ami a meghatározza hogy fut e a rendszer vagy nem
	3. megjeleníti az ablakot
	4. createWidgets(): létrehozza a widgeteket  

* createWidgets:

	* tempUILabel és tempUIEntry: 1. sor várt hőmérséklet bemenet, a bevitel a validateTemp segítségévelvan korlátozva.

 	* humUILabel és humUIEntry: 2. sor várt páratarvalom bemenet, a bevitel a validateHum segítségével van korlátozva.

 	* qtempEntry qtempButton / qhumEntry qhumButton: 3./4. sor aktuális hőmérséklet és páratartalom lekérése és megjelenítése.

 	* startButton: autoRun indítása(rendszer futtatása)

 	* stopButton: "auto" = False(rendszer leállítása)

 	* quitButton: kilépés


* autoRun:
	Ha a rendzser még nem fut akkor "auto" = True, és egy új szálon elindítja a cycle-t.

* cycle:

	* bekapcsolja a kijelzőt.

	* létrehoz egy időzített eseményt ami a senseActivate-t futtatja

	* ezt az esemény addig futtatja amíg "auto" = True

	* amikor végez kikapcsolja a kijelzőt


SSense: Sensehat üzemeltetés

TOLERANCE = 2.0: rendszer toleranciája hogy elkerülje a célértéek körül a folyamatos váltásokat.

* konstruktor: sense nevű SenseHat objektum létrehozása.

* tempStr / humStr: hőmérséklet/páratartalom átadása a UI-nak.

* senseActivate: beolvassa a hőmérsékletet és a páratartalmat a szenzorokról, majd a ezek alapján eldönti hogy mely szabályozó eszközök elindítására kell parancsaot küldeni a szerver eszköznek (locSend alapján). 

Client.py:
	locSend: a szervernek a megadott üzenetet elküldi.

__init__.py: osztályok importálásának biztosítása.