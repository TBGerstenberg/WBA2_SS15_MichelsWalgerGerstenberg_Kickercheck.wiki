## Pitfalls 

**Ressourcendefinition**

Schon in der Konzeptionsphase des Projektes stießen wir auf einige Schwierigkeiten bezüglich der Definition von Ressourcen und Subressourcen sowie der auf ihnen definierten HTTP-Methoden. Die Semantik einer Subressource besagt, dass die Subressource nur in Verbindung mit der hierarchisch übergeordneten Ressource von Bedeutung ist. 

Am Beispiel unserer Dienstgeber - Turnier Ressource lassen sich die aufgetretenen Schwierigkeiten illustrieren:  
Ein Turnier verfügt über die Subressource "Teilnehmer" , die Semantik eines "Teilnehmers ist ohne das Objekt, an dem er "teilnimmt" jedoch nicht definiert, somit ist die Teilnehmercollection als Subressource angebracht. 

Ein Turnier verfügt ebenfalls über die Subressource "Match", was vorallem damit begründet ist, dass Matches mit dem Turnier assoziiert werden mussten ,da Turniermatches bei Beendigung ggf. die Turnierlogik benachrichtigen mussten. Jedoch ist ein Turniermatch mit den gleichen Attributen wie die Ressource Match (Dienstgeber) ausgestattet und verfügt auch alleinstehend über definierte Semantik , die Einführung einer Subressource erscheint deshalb fragwürdig.

**Datenhaltung**

In der aktuellen Implementierung werden Request-Parameter aus dem URI-Template direkt als Keys für die Ressourcen in der Persistenzschicht der Applikation  verwendet. Dieses Vorgehen ist potentiell sehr gefährlich , da es Implementierungsdetails an die Außenwelt preisgibt und somit Angriffspunkte bietet. Aus zeitlichen Gründen wurde diese Missstand noch nicht behoben. 

**Präsentationslogik**

Beim konzipieren der Benutzungsschnittstelle (Website im Browser) kamen einige Fragen bezüglich der Verwendung von AJAX und ejs auf. Für jede direkt abrufbare Seite der Benutzungsschnittstelle wurde eine EJS Seite angelegt , welche über ejs.render vom Dienstnutzer zur Verfügung gestellt wird. Bei Anfragen ,die Schrittweise den Zustand einer Ressource verändern (z.B hinzufügen eines Turnierteilnehmers) wurden mittels (jQuery;-)AJAX Requests abgesetzt, damit die Benutzer-Client Interaktion asynchron zur Client - Dienstnutzer Kommunikation ablaufen kann. Damit sollten schnelle Reaktionen der Benutzungsschnittstelle gewährleistet sein. Eine Schwierigkeit bestand jedoch darin ,dass Änderungen am DOM-Baum, die bei eintreffen einer Antwort eines AJAX-requests getätigt werden , nicht in die EJS-Page übernommen werden ohne das die Seite neu geladen werden muss. Zwar verfügt EJS über Funktionen , um einzelne Teile der Seite dynamisch zu updaten , diese Funktionalität wurde auch durch Zeitmangel jedoch noch nicht umgesetzt.  

