# Portale

Die Portale waren das aufwendigste Feature in unserem Projekt, da sie stetig erweitert und verbessert wurden. Am Anfang haben die Portale nur das Transform des Spielers geändert, wenn dieser das Portal betreten hat. Außerdem wurde die Portale zuerst im Singleplayer implementiert.<br>
Danach wurden erhielten die Portale die Funktionalität, dass man durch sie durchschauen kann. Dafür sind wir dann auf die Universal Render Pipeline umgestiegen, damit wir den Shader Graph verwenden konnten. Hierbei sind Probleme mit dem rekursiven Rendern der Portale aufgetreten, die durch das verwenden einer Overlay Camera behoben werden konnten. Die Base Camera, welche als Render Target eine Render Texture hat, stellte die Render Texture dann nur als schwarze Fläche dar. Die Overlay Camera hingegen konnte das auf der Render Texture dargestellte auch wieder abbilden.

# Animation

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
