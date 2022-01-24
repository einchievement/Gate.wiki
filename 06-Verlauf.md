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

Für die Zeitmanipulation war ein komplexes Framework nötig. Dieses umfasste mehrer Aufgaben. Zunächst war es nötig Objekte zu erkennen. Dabei bauten wir eine Variation unterschiedlicher Objekte, um die Manipulierung auch auf Objekte innerhalb einzelner Layer durchzuführen. Dieses Feature ging zunächst auch auf die Flyer anzuwenden (wie in der erstes Präsentation gezeigt), aufgrund fehlender Verwendungszwecke, haben wir dies später aber nicht genutzt (auskommentiert). Zur Erkennung von Objekten einer speziellen Art nutzten wird dann mehrer Möglichkeiten. Dieses Feature umfasste das Erkennen einzelner Objekte, einer Gruppe von Objekte oder aller Objekte. Durch einen Tastendruck nahm man dann die Objekte wieder aus dem Fokus.

## Rewind

Beinhaltet die Hauptfunktionaltiät. Rewind bezeichnet dabei den rückwärtigen Ablauf der Zustände der letzten Minute. Bei diesem Feature bereitet das Networking einige Probleme, da trotz Vorhandensein aller nötigen Komponenten von Photon, der Rewind nicht zufriedenstellend für beide Player sichtbar war. Durch einen RPC, der nochmals alle nötigen Infos des Rigidbodys beinhaltete konnte das Problem gelöst werden. Das Nachvollziehen des Problems und die Ermittlung der resultieren Lösung hat dabei etwas Zeit in Anspruch genommen.

## Freeze

Das Objekt wird im derzeit bestehenden Zustand angehalten, unabhängig ob es sich in der Luft befindet oder am Boden liegt. Alle Krafteinwirkung auf das eingefrorene Objekt werden gesichert und aufsummiert (nach dem Vorbild von Legend of Zelda). Nach Aufhebung des eingesetzten Freeze beeinflusst die eingewirkte Kraft das Objekt so, als hätte es die ganze Einwirkung auf einmal zu spüren bekommen. 

# Bewegende Plattformen

# Nächstes Level

# Objektinteraktion

Um ein funktionstüchtiges Spiel zu schaffen, musste ein Interaktion zwischen Spieler und Objekten geschaffen werden.

## Aufheben & Werfen

Zum Aufheben nutzten wir einen Raycast, der ermittelt ob ein Objekt eines bestimmten Layers in Reichweite liegt. Ist dies der Fall kann der zeitmanipulierende Spieler den CompanionCube auheben. Der Spieler mit der Portal Gun darf dies nicht machen, weil so die konzeptierten Level ihre Komplexität verlieren würden.

## (Creation) Gun

Konnte zunächst mehrere Objekte, welche in unterschiedlichen Layern liegen, produzieren. Dies war jedoch später nicht mehr nötig, da wir uns auf die Manipulierung der Zeit des Companion Cube konzentrierten. Deshalb ist es jetzt nur noch eine Pistole, die Projektile verschießt, um auf im Freeze-Zustand befindliche Objekte einzuwirken.


# Player Hub

# Level

Der Aufbau der Level erfolgte in drei Schritten. Zunächst mussten wir uns überlegen, wie wir das Level überhaupt aufbauen wollen. Im Anschluss erfolgte die Umsetzung und dann passten wir noch das Aussehen an.


## Ideenfindung

Beim Finden neuer Ideen, mussten wir auf eine sinnvolle Umsetzung achten. Es sollten keine einfachen Lösungen geben, die das Level weniger komplex machen sollten. Gleichzeitig mussten beide Player involviert werden, indem die Kräfte der einzelnen Spieler sinnvoll genutzt wurden. 

## Levelumsetzung

Die Umsetzung der Level bedurfte kleinerer und größerer Anpassung. Im Rahmen des Levelaufbaus war die Betrachtung spezieller Sznarien notwendig. Der Spieler sollte nach einem Fall in unzulässige Gebiete an einem festgelegten Ort wieder respawnen, damit dieser einen erneuten Versuch starten konnte. Gleiches gilt für den Companion Cube. Auf Grund multipler Level und der Zusammenspiel zweier Charaktere über das Netzwerk erschien dies komplexer als zunächst gedacht, konnte aber nach dem Ausprobieren einiger Ideen umgesetzt werden. Zum Bewegen der Plattform musste wir uns erneut mit dem anfügen von Animationen an Objekte befassen. Es galt auch herauszufinden, wie ein geschlossen Raum gut ausgeleuchtet werden kann.

## Leveldesign

Zum Leveldesign nutzten wir einige, im Asset Store verfügbare, Assets. Wasser und Lava bilden dabei Flächen ab, die vermieden werden sollten, betreten zu werden. Die Wände erhielten einen Naturstein-Look. Ebenso, das Zielfeld und der Companion Cube sowie weitere Plattformen und Trennwände. Dabei erfolgten Anpassungen an den genutzten Materialien, je nach Notwendigkeit.  

## Beleuchtung

Bei der Beleuchtung haben wir unterschiedliche Positionen des Directional Lights ausprobiert. Allerdings waren dabei immer einige Wände dunkel, da sie nicht richtig beleuchtet wurden. Daraufhin haben wir versucht zwei Directional Lights einzusetzen, die sich gegenüber lagen und in entgegengesetzte Richtungen leuchteten. Dadurch wurden die Wände zwar etwas heller, blieben aber teilweise trotzdem noch zu dunkel. Auch andere Lichtquellen, wie das Point Light, haben wir ausprobiert, wobei sich das Ergebnis nicht verbesserte. Anschließend haben wir uns die Lightning Einstellungen nochmal genauer angeschaut. Im Tab Environment haben wir dann Unter Environment Light die Source auf Color gestellt und die Ambient Color dann auf weiß (255,255,255) gewechselt. Das hat die Level dann so gut ausgeleuchtet, dass alle anderen Lichtquellen entfernt werden konnten.

## Äußere Umstände

Die anhaltende Corona Pandemie und weitere private Umstände (in Gesprächen oder Mails erläutert) erschwerten zum Teil den Fortschritt an dem Projekt,
