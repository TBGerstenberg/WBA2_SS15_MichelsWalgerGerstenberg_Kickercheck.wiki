**Aus Zeitgründen zunächst ausgespart**

**Ressource Account**
Die Ressource Account realisiert das Rechtesystem und beinhaltet lediglich eine eindeutige Email-Adresse sowie ein dazugehöriges Passwort. Ein Account verweist auf eine Benutzerressource. 
E-Mail und Passwort sind keine Sub-Ressourcen, die getrennt voneinander identifiziert werden. Welches Authentifizierungsverfahren am günstigsten für diese Anwendungsdomäne ist wird zunächst nicht näher beleuchtet.

**Validierung von Requests**
Der erste Versuch der Implementierung des Services führte zu einer Lösung , die xml als Format zur Datenhaltung verwendete. Dazu wurde ein XML-Schema entworfen ,dass für jede Ressource diverse Regeln festlegt. Da es jedoch seitens der Mentoren Bedenken ggü. der Verwendung von XML in Verbindung mit den im Rahmen dieser Veranstaltung 
vorgegebenen Technologien (Faye,Redis..) gab wurde die Entscheidung noch einmal revidiert. Statt einer Workaround-Lösung die mehrfach zwischen XML und JSON parst wurde ab diesem Zeitpunkt nurnoch mit JSON gearbeitet. Die Validierung von requests wurde mittels JS-Abfragen teilweise wieder eingebaut, jedoch nicht in dem Umfang den die Verwendung eines XML-Schemas eingebracht hätte. 

**Unterschiedliche Turniertypen**
Bei der Konzeption des Dienstgebers waren unterschiedliche Typen von Turnieren geplant, das generieren eines Spielplans wurde jedoch nur exemplarisch Anhand eines "Liga" Turnieres (Modus Jeder gegen Jeden , Sieg durch Punkte) durchgeführt.

 
