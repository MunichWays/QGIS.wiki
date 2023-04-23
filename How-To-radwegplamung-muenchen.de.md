
# Kurzlinks zu bestimmten Ebenen

Einfaches Beispiel Ziel MunichWays und Ziel MOR: https://radwegplanung-muenchen.de/?l=G16,G20

- Basis Url: https://radwegplanung-muenchen.de/ 
- Paramter l = the layers in the map:  ?l= 
- <layername>: Gruppe (Gnn) oder Ebene (Lnn) mit Kommar getrennt: G16,G20 oder L79,L81,L82

Einen solchen Link kann man weitergeben - er bleibt stabil. Die Zuordnung von Gruppen- und Layernamen zu den Kurznamen wie L22 findet sich
in der [Dokumentation im Abschnitt 'Aufruf nur einzelner Layer'](https://radwegplanung-muenchen.de/doc/build/html/Aufruf%20nur%20einzelner%20Layer.html)

Man kann auch ganze Gruppen aufrufen (Gxxx), dann werden alle Layer dieser
Gruppe eingeblendet. Einzelne Layer kann man durch Anhängen von '!' hinter den Layer ausblenden.

Beispiel mit abwählen per ! von bestimmten Unterebenen: IR III Planung: https://radwegplanung-muenchen.de/?l=G16,L59!,L60!,L61!,G20,L71!,L77!,L78!,L79!,L80!,L81!,L82!


[QGIS Web Client 2 Documentation (qwc2)](https://github.com/qgis/qwc2-demo-app/blob/master/doc/src/url_parameters.md)

Dort steht auch, wie man auf einen bestimmten Punkt mit welcher Auflösung fokussieren kann, welche Transparenz, etc.
