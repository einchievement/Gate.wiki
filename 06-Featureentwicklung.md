Im Verlauf wird ersichtlich, welche Probleme wir bei der Bearbeitung des Projektes hatten und in welcher Art un Weise wir diese dann gelöst haben.


# Networking
Die Einrichtung von PUN zur Bereitstellung der Netzwerkfunktionalität konnte nach Begutachtung der Dokumentation zunächst unproblematisch umgesetzt werden. Die Probleme ergaben sich erst später beim Einbringen der zunächst lokal funktionstüchtigen Codefragmente in den Netzwerkkontext. Welche Probleme jeweils aufgetreten sind beschreiben wir in den entsprechenden Punkten.

# Portale

Die Portale waren das aufwendigste Feature in unserem Projekt, da sie stetig erweitert und verbessert wurden. Am Anfang haben die Portale nur das Transform des Spielers geändert, wenn dieser das Portal betreten hat. Außerdem wurde die Portale zuerst im Singleplayer implementiert.<br>
Danach wurden erhielten die Portale die Funktionalität, dass man durch sie durchschauen kann. Dafür sind wir dann auf die Universal Render Pipeline umgestiegen, damit wir den Shader Graph verwenden konnten. Hierbei sind Probleme mit dem rekursiven Rendern der Portale aufgetreten, die durch das verwenden einer Overlay Camera behoben werden konnten. Die Base Camera, welche als Render Target eine Render Texture hat, stellte die Render Texture dann nur als schwarze Fläche dar. Die Overlay Camera hingegen konnte das auf der Render Texture dargestellte auch wieder abbilden.<br>
Das nächste Feature für die Portale war der flüssige Übergang beim teleportieren. Hierbei wurden dem Portal mehrere Collider, als Trigger, dem Portal hinzugefügt, um die unterschiedlichen Phasen des Teleportierens zu starten. Beim starten wird dann ein Klon des Spielers erstellt, sodass wenn der Player zur Hälfte in dem einen Portal steht, der Klon aus dem anderen Portal zur Hälfte heraus steht. Wenn der Player dann in einen weiteren Trigger geht, hat der Spieler die Kontrolle über den Klon übernommen und der ursprüngliche Player Character zum Klon wurde. Nach dem verlassen des anderen Portals wurde schließlich der Klon zerstört.<br>
Als nächstes wurde dann PUN integriert, sodass die Portale auch im Multiplayer funktionieren. Die Integration gestaltete sich aber eher schwierig, durch das Verhalten mit dem Klon. Deswegen wurde dieses nochmal überarbeitet und vereinfacht. Der wesentliche Unterschied zu vorher ist, dass der Spieler nicht mehr die Kontrolle über den Klon übernimmt, sondern der Player Character den Platz mit dem Klon tauscht.<br>
An der Stelle hatten wir gedacht, dass die Portale fertig sind. Allerdings hat der Companion Cube manchmal nicht richtig mit den Portalen interagiert. Das Problem war hierbei aber nur, dass der Companion Cube zu schnell flog und dadurch manchmal die Trigger nicht ausgelöst hat. Deswegen wurden die Collider vergrößert.

# Animation

Für das Laufen und Runterfallen haben wir Animation eingebaut. Die Animation aus dem Demo Content konnten wir auch problemlos verwenden, aber die die wir von Mixamo verwendet haben, bereiteten einige Probleme.<br>
Die Verwendung des Kyle Robot Avatars war beim Import der Animation nicht möglich, da Unity eine Fehlermeldung zurück gab und die Animation den Character dann bis zu Hüfte in den Boden gesetzt hat. Wenn Unity selber einen Avatar generiert hat, stimmte die Animation der Füße nicht mehr, wodurch der Character zu schweben schien. Die Lösung war dann den Kyle Robot bei Mixamo hochzuladen und anschließend die Animation mit samt Model wieder runterzuladen. Dann konnte man Unity einen eigenen Avatar erzeugen lassen, wodurch die Animation vernünftig lief. Bei den Animationen wo wir das Model nicht mit herunterladen konnten, also bei einem Animations Pack, konnte der von Unity generierte Avatar der vorherigen Animation problems verwendet werden. Dadurch haben am Ende alle Animationen so funktioniert, wie wir das wollten.

# Zeitmanipulation

Für die Zeitmanipulation war ein komplexes Framework nötig. Dieses umfasste mehrer Aufgaben. Zunächst war es nötig Objekte zu erkennen. Dann mussten das Objekt nach erfolgter Bewegung manipulationsfähig sein. Für die Entwicklung dieses Konstrukt an Klassen war neben der Implentierung der Portale auch viel Zeit reingeflossen, da stetige Ergänzungen, je nach Verwendungszweck und Einbindung im Spiel, notwendig. Die Einbindung in PUN funktionierte bis auf die im folgenden Text beschriebenen Probleme im Vergleich zu den Portalen besser.

## Detection
Dazu bauten wir eine Variation unterschiedlicher Objekte, um die Manipulierung auch auf Objekte innerhalb einzelner Layer durchzuführen. Dieses Feature ging zunächst auch auf die Player anzuwenden (wie in der erstes Präsentation gezeigt), aufgrund fehlender Verwendungszwecke, haben wir dies später aber nicht genutzt (auskommentiert). Zur Erkennung von Objekten einer speziellen Art nutzten wird dann mehrer Möglichkeiten. Dieses Feature umfasste das Erkennen einzelner Objekte, einer Gruppe von Objekte oder aller Objekte. Durch einen Tastendruck (Tab) nahm man dann die Objekte wieder aus dem Fokus. Zunächst versuchten wir aber anstatt unterschiedlicher Layer zu verwenden. Ein bestimmten Layer an der Parent Component zu setzen und einen anderen auf dem Child-Objekt. Hier hatte der Raycast jedoch Probleme festzustellen welchen Layer er jetzt betrachten soll und funktionierte, wenn überhaupt nur sehr unzuverlässig. Deshalb packten wur die Objekte dann einfach in unterschiedliche Layer und untersuchten diese im Programmcode nach beiden Layern. Unterschiedliche Layer waren notwendig, da wir sie auch einzeln manipulieren wollten.

## Rewind

Beinhaltet die Hauptfunktionaltiät. Rewind bezeichnet dabei den rückwärtigen Ablauf der Zustände der letzten Minute. Bei diesem Feature bereitet das Networking einige Probleme, da trotz Vorhandensein aller nötigen Komponenten von Photon, der Rewind nicht zufriedenstellend für beide Player sichtbar war. Auch nicht mit PhotonView und den entsprechenden netzwerkfähigen Rigidbody. Durch einen RPC, der nochmals alle nötigen Infos des Rigidbodys beinhaltete und diese synchronisierte konnte das Problem gelöst werden. Das Nachvollziehen des Problems und die Ermittlung der resultieren Lösung hat dabei etwas Zeit in Anspruch genommen. Beim anfänglichen bauen der Funktionalität lief der Rewind zunächst viel zu schnell ab. Hierfür bauten wir eine zusätzliche Verzögerung ein. Wir nutzen auch anfangs eine normale Liste. Aus Performancegründen entscheiden wir uns jedoch die Implentierung so zu verändern, dass ein entsprechendes Array zur Aufnahme aller Statusdaten der letzten Minute erstellt wurde. Da hier die Größe bereits zu Beginn festgelegt ist, iterieren wir über das gesamte Array und beginnen die Iteration erneute von index null, sollte der Pointer am Ende des Arrays angekommen sein. So lief das Schreiben der Zustände ab. Das Lesen für das Rewind musste in entgegengesetzte Richtung stattfinden. Zur optimalen Bestimmung der Verzögerung, Arraygröße und Validierung der Funktionalität waren hier eine Menge Probedurchläufe nötig

## Freeze

Das Objekt wird im derzeit bestehenden Zustand angehalten, unabhängig ob es sich in der Luft befindet oder am Boden liegt. Alle Krafteinwirkung auf das eingefrorene Objekt werden gesichert und aufsummiert (nach dem Vorbild von Legend of Zelda). Nach Aufhebung des eingesetzten Freeze beeinflusst die eingewirkte Kraft das Objekt so, als hätte es die ganze Einwirkung auf einmal zu spüren bekommen.Durch Herumprobieren ermittelten wir die optimale Potenzierung der eingwirkten Kraft, ansonsten war die Implementierung ziemlich straightforward.

## Reset

Alle gespeicherten Zustansdaten, als auch die aufgenommenen Krafteinwirkungen, werden mit Hilfe dieser Funktionalität auf null zurückgesetzt. Dies geschieht indem die zuggrundeliegenden Objekte neu instantiiertw werden. Als wir zunächst nur das Array zurückgesetzt hatte, arbeiteten die restlichen Objekte mit den bereits verfügbaren Daten. Nach gründlicher Betrachtung der anknüpfenden Implementierung erkannte wir dann das fehlerhafte Codesegment. Über RPC wurde der Reset für alle Spieler gleichermaßen durchgeführt.

# Bewegende Plattformen
Für die bewegenden Plattformen mussten mehrer entsprechende Animator-Komponenten erstellt werden, die sich um die gleichmäßigeBewgung kümmerten. Zur Synchronisierung über das Netzwerk erhielten die sich bewegende Plattformen ein Skript, dass diese zum gleichen Zeitpunkt starten ließ. In dieser Art und Weise fielen die Player nicht mehr in Ansicht des anderen Mitspielers herunter. Ein anderes Problem, was sich ergeben hatte, war das ein Spieler der sich auf eine Plattform stellt herunterfiel, sobald sich diese weiterbewegte. Indem man nun den Player als Child-Objekt wurde die Verschiebung des Parent Objektes ebenso auf den Player angewandt. Der Spieler war nun an der Plattform befestigt

# Nächstes Level
Beim Erfolgreichen Durchspielen eines Levels war es nun nötig das nächste Level zu laden. Dafür fügten wir dem Objekt, auf dem der Companion Cube landen musste ein Skript hinzu, das sich darum kümmerte, dass das nächste Level geladen werden konnte und unnötige Objekte für alle Spieler im Netzwerk zerstört wurden. Die falsche Positionierung der Player konnte durch leeres GameObjekt welches die Spawn-Position widerspiegelte leicht behoben werden.

# Objektinteraktion

Um ein funktionstüchtiges Spiel zu schaffen, musste ein Interaktion zwischen Spieler und Objekten geschaffen werden. Aufgrunddessen entwickelten wir das nötige Zusammenspiel von Playern und Objekten.

## Aufheben & Werfen

Zum Aufheben nutzten wir einen Raycast, der ermittelt ob ein Objekt eines bestimmten Layers in Reichweite liegt. Ist dies der Fall kann der zeitmanipulierende Spieler den CompanionCube auheben. Der Spieler mit der Portal Gun darf dies nicht machen, weil so die konzeptierten Level ihre Komplexität verlieren würden.

## (Creation) Gun

Konnte zunächst mehrere Objekte, welche in unterschiedlichen Layern liegen, produzieren. Dies war jedoch später nicht mehr nötig, da wir uns auf die Manipulierung der Zeit des Companion Cube konzentrierten. Deshalb ist es jetzt nur noch eine Pistole, die Projektile verschießt, um auf im Freeze-Zustand befindliche Objekte einzuwirken.


# Level

Der Aufbau der Level erfolgte in drei Schritten. Zunächst mussten wir uns überlegen, wie wir das Level überhaupt aufbauen wollen. Im Anschluss erfolgte die Umsetzung und dann passten wir noch das Aussehen an.

## Ideenfindung

Beim Finden neuer Ideen, mussten wir auf eine sinnvolle Umsetzung achten. Es sollten keine einfachen Lösungen geben, die das Level weniger komplex machen sollten. Gleichzeitig mussten beide Player involviert werden, indem die Kräfte der einzelnen Spieler sinnvoll genutzt wurden. Deshalb entschieden wir uns frühzeitig jeden Spieler im Coop-Modus eine der beiden zur Verfügung stehenden Fähigkeiten zu geben. Somit konnte ein Spieler die Zeit manipulieren, der andere Spiele erhielt die Fähigkeit Portale zu setzen.

## Levelumsetzung

Die Umsetzung der Level bedurfte kleinerer und größerer Anpassung. Im Rahmen des Levelaufbaus war die Betrachtung spezieller Sznarien notwendig. Der Spieler sollte nach einem Fall in unzulässige Gebiete an einem festgelegten Ort wieder respawnen, damit dieser einen erneuten Versuch starten konnte. Gleiches gilt für den Companion Cube. Auf Grund multipler Level und der Zusammenspiel zweier Charaktere über das Netzwerk erschien dies komplexer als zunächst gedacht, konnte aber nach dem Ausprobieren einiger Ideen umgesetzt werden. Zum Bewegen der Plattform musste wir uns erneut mit dem anfügen von Animationen an Objekte befassen. Es galt auch herauszufinden, wie ein geschlossen Raum gut ausgeleuchtet werden kann.

## Leveldesign

Zum Leveldesign nutzten wir einige, im Asset Store verfügbare, Assets. Wasser und Lava bilden dabei Flächen ab, die vermieden werden sollten, betreten zu werden. Die Wände erhielten einen Naturstein-Look. Ebenso, das Zielfeld und der Companion Cube sowie weitere Plattformen und Trennwände. Dabei erfolgten Anpassungen an den genutzten Materialien, je nach Notwendigkeit. 

## Player Hub
Das Player Hub sollte den Zweck der Auswahl einer Fähigkeit erfüllen. Dafür setzten wir zwei Plattformen mit entsprechenden Objekte die sich über den Plattformen an der Wand befanden. Die Objekte haben wir aus dem Asset Store bezogen. Für die Plattformen, die dem Player die Manipulation von Zeit ermöglicht, setzten wir eine Uhr darüber. Im Gegensatz dazu befand sich über der Plattform für die Teleportationsfähigkeit eine Portal Gun. Sobald beide Player eine Ihnen zusagende Plattform betreten hatte kamen sie in das erste Level. Da sie im Playerhub zuvor noch keine Fähigkeiten zugeordnet haben, spawned hier für beide jeweils der Default Player. Nach Auswahl der entsprechenden Fähigkeit wird dann der richtige Player im ersten Level gespawnt. Hierbei gab es zwischenzeitlich ein Problem, dass lediglich ein Player an der richtigen Stelle gespawnt ist und bei dem anderen Player der Default-Player an der falschen Stelle. Der Grund hierführ war eine fehlende Kennzeichnung des entsprechenden zweiten Players, sodass dieser nicht zugeordnet werden konnte


## Beleuchtung

Bei der Beleuchtung haben wir unterschiedliche Positionen des Directional Lights ausprobiert. Allerdings waren dabei immer einige Wände zu dunkel, da sie nicht richtig beleuchtet wurden. Daraufhin haben wir versucht zwei Directional Lights einzusetzen, die sich gegenüber lagen und in entgegengesetzte Richtungen leuchteten. Dadurch wurden die Wände zwar etwas heller, blieben aber teilweise trotzdem noch zu dunkel. Auch andere Lichtquellen, wie das Point Light, haben wir ausprobiert, wobei sich das Ergebnis nicht verbesserte. Anschließend haben wir uns die Lightning Einstellungen nochmal genauer angeschaut. Im Tab Environment haben wir dann Unter Environment Light die Source auf Color gestellt und die Ambient Color dann auf weiß (255,255,255) gewechselt. Das hat die Level dann so gut ausgeleuchtet, dass alle anderen Lichtquellen entfernt werden konnten.


## Äußere Umstände

Die anhaltende Corona Pandemie und weitere private Umstände (in Gesprächen oder Mails erläutert) erschwerten zum Teil den Fortschritt am Projekt.
