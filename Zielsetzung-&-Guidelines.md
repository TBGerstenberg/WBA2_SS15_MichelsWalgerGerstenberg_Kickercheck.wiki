**Zielsetzung & Guidelines** 
Der Kickercheck Webservice soll so web-friendly wie möglich gestaltet werden. Bezogen auf seine Architektur bedeutet dies, dass es das Ziel sein muss, Level 3 in Richardsons Maturity Modell zu erreichen und möglichst viele Einschränkungen des REST-Architekturstils zu berücksichtigen. Zu diesem Zweck wurden einige Grundregeln für Entwurf und Implementierung aufgestellt:

* URIs bezeichnen Dinge der Realwelt beziehungsweise Geschäftsobjekte, niemals Operationen 
* Ressourcennamen sowie Schnittstellen zum System sollen keinerlei Implementierungsdetails enthalten 
* Die Abbildung einer Ressource als Datenobjekt soll möglichst redundanzfrei sein 
* Die HTTP Verben sollen gemäß der im Web verbreiteten Semantik implementiert werden 
* GET – Liefert eine Repräsentation einer Ressource, ist safe und idempotent 
* PUT – Aendert den Zustand einer Ressource, deren URI vom Server bereits bereitgestellt wurde. PUT ist idempotent und unterstützt nur absolute , keine relativen Änderungen 
* POST – Erzeugt eine neue Ressource auf dem Server , dieser stellt die URI der neuen Ressource in der Antwort zur Verfügung.
* DELETE – Ebenfalls idempotent , entfernt eine Ressource auf dem Server. Nach erfolgreichem delete ist die Ressource nicht mehr von außen abrufbar 
* Die Kombination einer URI mit einem HTTP Verb muss eine eindeutige Semantik haben 
* Der Webservice soll einen einzigen Einstiegspunkt haben, von dort aus kann mit Hilfe von Hypermedia durch die verschiedenen Zustände navigiert werden
* Schließe in die Repräsentation einer Ressource Hypermedia links ein um den Client auf mögliche nächste Zustandsänderungen hinzuweisen 
* Nutze HTTP Statuscodes als Mittel zur Statuskommunikation mit dem Client ,weise bei Fehlerzuständen auf mögliche nächste Schritte zur Behebung des Fehlerzustands hin 
* Verwende so oft wie möglich ETags , so können race conditions vermieden und caching unterstützt werden


**Disclaimer**

Es wird die Annahme getroffen, dass alle Spieler die App benutzen und das System nicht missbrauchen. Es wird grundsätzlich von seinem fairen Sportsgeist bei der Austragung der Matches ausgegangen, angemeldete Matches werden in der Regel auch gespielt und alle Spieler haben ein Interesse an erfolgreicher Organisation von Matches und Turnieren. Maßnahmen zum Schutz gegen Missbrauch oder Angriffen übersteigen den Rahmen der diesem Projekt zugrundeliegenden Veranstaltung. 
Auch die Authentifizierung eines Nutzers, beispielsweise durch Session Cookies wird zunächst als gegeben betrachtet. Die  Entscheidung das System als Webservice im REST-Stil und unter Verwendung des HTTP und seiner Verben zu implementieren ist Teil der Aufgabenstellung. 
