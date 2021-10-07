# Grundlegend Ideen
### Coop
* Online
* Splitscreen, damit man sieht was der Andere macht (wenn noch Zeit ist)

### Portal Spielmechanik
Beispiel: [PORTAL | Full Gameplay Walkthrough | No Commentary](https://youtu.be/wA82CD9YFG0?t=871) by giedmich
* Momentum behalten
* Portale für eigene weitere Bewegung oder Bewegung von Objekten
* Schalter für Türen * Items for higher speed or bouncing (like fluids in Portal 2)
* Items (Geschwindigkeit, Bouncing), wie die Flüssigkeiten in Portal 2

### Zeit-Manipulation
**Option 1: Rewind** -> Example: [first level of Braid](https://youtu.be/4n2m_j0Kh5k?t=185) by Northernlion

**Option 2: Freeze** -> Example: [Zelda - Breath of the Wild - Mirro Shaz Shrine](https://youtu.be/nrOYDPMw12I?t=6860) by AFGuidesHD

**Option 3: Fast Forward**
* Wachstumsbeschleunigung
* Extremer Alterungsprozess

**Option 4: Slow Down / Slow Motion**
* Bewegende Objekte werden entschleunigt um Spielfortschritt zu erleichtern

### Networking
* PUN

# 1. Konzept
* Jeder Spieler hat nur ein Portal
* Jeder Spieler kann sein Portal nur an dafür vorgesehene Flächen platzieren
* Das blaue Portal kann nur auf blauen Flächen platziert werden, das orangene Portal nur auf orangenen Flächen
* Ein Spieler muss einen Button betätigen, um den anderen Spieler in der Zeit zurückreisen zu lassen
* Beim Zurückreisen muss kein Portal mehr vorhanden sein
* Portalplatzierung nach Einfärbung

![The basic concept of portal and time manipulation mechanics.](https://github.com/einchieved/Gate/blob/master/Wiki-Images/concept_1_mechanics.png)

![A first ides for a layout of a level.](https://github.com/einchieved/Gate/blob/master/Wiki-Images/concept_1_level_idea.png)

* Blaues Rechteck = Fläche für Portal von Spieler 1
* Grünes Rechteck = Fläche für Portal von Spieler 2
* Roter Strich = blockierende Wand
* Rote Straffur = nicht betretbare Fläche
* Kreis = Portal
* Pfeil =Bewegung via Portal
* Gestrichelter Pfeil = Zeitreise
* Lila = Ein-/Ausgang des Levels

# 2. Konzept
* Spieler Eins -> beide Portale
* Spieler Zwei -> Zeitmanipulation
* Ggf. Beide Spieler in unterschiedlichen Räumen (mit Glaswand dazwischen, oder mit einer Art Kontrollraum, ...)

# Aktuelles Konzept
* Person 1 – Zeitmanipulationswerkzeug
* Person 2 – Portal-Gun

… können nur in speziellen Raum getauscht werden, da im Level selbst, das zu unvorhergesehenen Tauschverhalten führen kann

Beschränkte Rewindzeit (Performancegründe) plus Aufzeichnung nur während bei Bewegung.

![A level idea where a cube musst pass through several walls and two ways to accelerate the cube.](https://github.com/einchieved/Gate/blob/master/Wiki-Images/concept_2_level_idea.png)

![Basic functionality of the rewind power. Everything that happend before the last 60 seconds is discarded, as well as everything that has been rewound.](https://github.com/einchieved/Gate/blob/master/Wiki-Images/rewind_concept.png)

Größtes Problem: Funktionierende Level erstellen.