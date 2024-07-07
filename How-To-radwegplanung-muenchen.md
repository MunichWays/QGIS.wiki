# Dokumentation Radwegplanung München
Link zur Homepage: https://radwegplanung-muenchen.de
* "Alle Layer" führt direkt zur [Karte mit allen Ebenen](https://maps.radwegplanung-muenchen.de)
* Oben rechts bei "Karte & Werkzeuge" befindet sich die Ebenen Auswahl unter "Ebenen und Legende" 

# Kurzlinks zu bestimmten Ebenen

## Syntax für den Aufruf bestimmter Layer 

Die Website enthält mehrere hundert Layer. Möchtest du nur einzelne Gruppen oder Layer aufrufen, muss man die Kurznamen (technische Idenifikation) der gewünschten Gruppen oder Layer beim Aufruf mit angeben.

Einfaches Beispiel Ziel MunichWays und Ziel MOR: **https://maps.radwegplanung-muenchen.de/?l=G16,G20**

- Basis Url: https://maps.radwegplanung-muenchen.de/ 
- Paramter l (der Buchstabe L) = the layers in the map:  ?l= 
- <layername>: Gruppe (Gnn) oder Ebene (Lnn) mit Kommar getrennt: G16,G20 oder L79,L81,L82

Einen solchen Link kann man weitergeben - er bleibt stabil. Die Zuordnung von Gruppen- und Layernamen zu den Kurznamen wie L22 findet sich
in der [Dokumentation im Abschnitt 'Aufruf nur einzelner Layer'](https://maps.radwegplanung-muenchen.de/doc/build/html/Aufruf%20nur%20einzelner%20Layer.html)

Man kann auch ganze Gruppen aufrufen (Gxxx), dann werden alle Layer dieser Gruppe eingeblendet. Einzelne Layer kann man durch Anhängen von '!' hinter den Layer ausblenden.

Beispiel mit abwählen per ! von bestimmten Unterebenen: IR III Planung: **https://maps.radwegplanung-muenchen.de/?l=G16,L59!,L60!,L61!,G20,L71!,L77!,L78!,L79!,L80!,L81!,L82!**


[QGIS Web Client 2 Documentation (qwc2)](https://github.com/qgis/qwc2-demo-app/blob/master/doc/src/url_parameters.md)

Dort steht auch, wie man auf einen bestimmten Punkt mit welcher Auflösung fokussieren kann, welche Transparenz, etc.

## Layernamen finden

Die aktuelle Zuordnung der Namen der Layergruppen und der einzelnen Layer zu den Kurznamen (Gxxx, und Lxxx) findet ihr auf dieser Seite, die automatisch aktualisiert wird:

* [Zuordnung Layergruppen und einzelne Layer zu den Kurznamen](https://maps.radwegplanung-muenchen.de/doc/build/html/TOC%20Layer.html)

## Einschränkung
Solche Links enthalten nur die angegebenen Ebenen und ihr könnt später nicht einfach andere Ebenen hinzunehmen. Dazu müsstet ihr über die Hauptseite gehen, wo alle Ebenen angeboten werden. 

## Tipps

Tipp: Ebene "MunichWays Ist" immer als ausgeblendeten Layer mit angeben:
* Layer Kürzel: "MunichWays Ist mit LK (Landkreis)" "Alle Strecken..." ==> G10
* ausgeblendet mitgeben: **G10!**
* Beispiel Radverkehrsmodellierung 2019: https://maps.radwegplanung-muenchen.de/?l=G7!,L195,L352!

Dadurch könnt ihr bei Bedarf die bewerteten Strecken von MunichWays nachträglich leicht einblenden.

Tipp2: Stadtbezirke einzeln: L323 

## vorbereitete Beispiele
* Nützliches und Barrieren (Luftpumpen): [https://maps.radwegplanung-muenchen.de/?l=G7!,L184,L185!,L169!,L170!,L171!,L172!,G65!](https://maps.radwegplanung-muenchen.de/?l=G7!,L184,L185!,L169!,L170!,L171!,L172!,G65!)

**[Liste der Kurzlinks MunichWays](https://docs.google.com/spreadsheets/d/1Sxygzpn0i_KzKAxgQrIkWS9yLDRjfGgnavJl-vMbjKQ/edit?usp=sharing)**
Am Ende der Liste sind die Beispiele aus radwegplanung-muenchen.de: [Kurzlinks MunichWays](https://docs.google.com/spreadsheets/d/1Sxygzpn0i_KzKAxgQrIkWS9yLDRjfGgnavJl-vMbjKQ/edit?usp=sharing)

- Radvorrangnetz mit IR III Stand 16.05.2024 : https://maps.radwegplanung-muenchen.de/?l=L384!,L385,L387,L388,L390,L393
- Radverkehrsmodellierung 2019 | https://maps.radwegplanung-muenchen.de/?l=G7!,L195,L352!
- Nützliches und Barrieren (Luftpumpen) | https://maps.radwegplanung-muenchen.de/?l=G7!,L184,L185!,L169!,L170!,L171!,L172!,G65!
- Tempo 30 und Kitas/Schulen | https://maps.radwegplanung-muenchen.de/?l=G10!,L109,L203,L209,L113,L210,L110,L225,L323 