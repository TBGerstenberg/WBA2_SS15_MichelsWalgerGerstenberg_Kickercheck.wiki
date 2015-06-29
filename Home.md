Welcome to the WBA2SS15MichelsWalgerGerstenberg wiki!

**Arbeitstitel:**  Kickercheck


**Abwägungen**


**Rechte**

Wie bereits erwähnt wird bei der Implementierung ein System zur Authentifizierung vorausgesetzt.  Die Authentifizierung wird bei allen PUT, POST und DELETE Operationen vorausgesetzt, lediglich ein GET auf alle Ressourcen ist im unauthentifizierten Zustand möglich. 

**Service Einstiegspunkt**

Ein im REST-Architekturstil entworfener Webservice bietet einen wohldefinierten Einstiegspunkt von dem aus alle nach der jeweiligen Business-Logik sinnvollen Interaktionen durchführbar sind.
Das Atom-Pub definiert mit dem Service Dokument eine Möglichkeit dem Client diese Interaktionswege aufzuzeigen.
Die URI für den Einstiegspunkt des Kickercheck-Webservice wurde als http://www.kickercheck.de definiert, mit einem GET auf diese URI erhaelt ein Client das Service Dokument , der Content-Type der Response ist application/atomsvc+xml. 
 
**Link Relations**

Wie bereits in der Zielsetzung erwähnt soll im Kickercheck Webservice Hypermedia zum vorantreiben des Application State genutzt werden. Die Repräsentationen der meisten Ressourcen enthalten deshalb Links auf Ressourcen mit denen eine Folgeinteraktion im jeweiligen Kontext sinnvoll wäre. 

Die verwendeten Linkbeziehungen zwischen einzelnen Ressourcen sollen zur besseren Übersicht noch einmal aufgelistet werden:
* Benutzer **->**
* Match **->** [2 | 4] Benutzer/Teilnehmer ,  Lokalität , Spielstand
* Lokalität **->** [1..n] Kickertische
* Turnier **->** n - Matches

Das Atom:Link Element verfügt über ein "rel" Attribut, welches Links zu Dokumentationen der hinter dem Link (Atom:Link href-Attribut) verborgenen Ressourcen enthält. In Verbindung mit dem "title" Attribut soll einem Client so zu jedem Link semantische Zusatzinformation über Form der Ressourcen , erlaubte Verben sowie in dem jeweiligen Kontext sinnvolle Anfragen geboten werden.
Kickercheck soll über folgende Rel-URIs verfügen:
http://kickercheck.de/rels/{Ressourcenname} 
Die Implementierung einzelner Dokumente die unter diesen URIs abrufbar sein sollten wird aus Zeitgründen zunächst 
nicht priorisiert.

**Abwägungen zu Atom**

Mit der Verwendung eines Standardisierten Linkformats (atom:link) sowie dem Atom-Pub als Mittel zur Service Discovery stand auch die Verwendung von Atom:Feed und Atom:Entry Elementen zur vollständigen Repräsentation der  Ressourcen im Raum. Von einer Verwendung dieser Formate wurde aus folgenden Gründen abgesehen : 
* Atom bietet Elemente mit starken Semantiken zur Auszeichnung von Text, HTML und XHTML content , die hier definierten Ressourcen sind jedoch in XML repräsentiert. 
* Da Atom:Feed und Atom:Entry primär zur Auszeichnung von Content von Webblogs entwickelt wurde sind gerade für diese Anwendungsdomäne bedeutungsvolle Elemente entstanden , viele dieser Elemente wie "summary" "title" oder "author" ergeben in unserer Anwendungsdomäne jedoch nur wenig semantische Bedeutung. 
* Das "content" Element eines Atom:Entry verfügt nur über schwache semantische Aussagekraft, das Einbetten von selbstdefinierten XML-Darstellungen in dieses Content-Feld wurde nicht als angebracht erachtet


Offene Fragen: 
* Kann ein Post auf eine Ressource (z.B Turnier) automatisch mehrere Posts auf Matches auslösen? 
Nein , das Post auf die Ressource Match erzeugt nur das Match , der Dienstgeber ist dann dafür verantwortlich durch weitere Posts Dinge wie Matches zu posten. Man würde in die Repräsentation der hierarchisch Übergeordneten Ressource 
eine URI einbauen ,über den der Spielstand gepostet werden kann. 

* Die Subressource Spielstand hat kein eigenes POST, muss also über ein POST von Match ein Spielstand erzeugt werden?


**Quellenverweise** : 
Atom Publishing Protocol : https://www.ietf.org/rfc/rfc5023
Atom Syndicate Format : https://ietf.org/rfc/rfc4287









