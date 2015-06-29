Welcome to the WBA2SS15MichelsWalgerGerstenberg wiki!

**Arbeitstitel:**  Kickercheck

**Problemstellung:**

Der kleine Tobi geht jeden morgen voller Elan zum Kickertisch am Campus.Auch in seinen Pausen rennt Tobi fast täglich in den Keller zum Kicker ,nur um festzustellen ,dass dieser belegt ist.  Hat der Zug nach Gummersbach einmal Verspätung, so steht Tobi morgens allein am Kicker und hat niemanden zum spielen ☹.  Auf diese Weise gehen ihm täglich wertvolle Minuten verloren und seine Stimmung leidet. 
Beim wöchentlichen Kickerturnier werden Punktetabellen auf Papier geführt, die Anmeldung zum Turnier erfolgt formlos unmittelbar vor dessen Beginn. Um seinen Stand auf der Tabelle abzurufen oder selbst Turniere zu planen muss Tobi sich an den Organisator wenden.

**Projektidee:** 

Wäre es nicht praktisch könnte Tobi schon im Zug oder beim Mittagessen checken ob der Kickertisch gerade belegt ist ? Wenn er eine zentrale Anlaufstelle für die Organisation von Matches oder ganzen Turnieren hätte und jederzeit seinen Stand in der Tabelle abrufen könnte?
Mit Kickercheck könnte Tobi von seinem Smartphone aus Partner für Matches zwischen den Vorlesungen suchen  ohne den Tisch aufzusuchen, Turniere könnten dezentral organisiert und Punktestände mobil eingesehen werden. Über Spielerrankings könnten Matches auf die Fähigkeiten der Spieler abgestimmt werden. 

**Dienstgeber** 

* Bereitstellen der Belegungssituation des Kickertischs
* Verwaltung von Spielen 
* Erstellen von Spielstatistiken 
* Verwaltung von Turnieren
* Turnierplan erstellen 
* Turnierplan anpassen 
* Erstellen von Turnierstatistiken 
* Statisitiken bereitstellen 
* Erstellen von Spielerstatisiken 
* Verwaltung von Herausforderungen 
* Spielerranking erstellen 
* Saisoninformation bereitstellen

**Dienstnutzer**

* Check der Belegungssituation des Kickertischs
* Belegungssituation ändern (Spielerzahl ändert sich, Jemand fordert den Tisch)
* Ein Spiel anlegen 
* Einem Spiel beitreten 
* Ein Spiel absagen 
* Abruf von Statistiken eines Spiels 
* Ein Turnier anlegen 
* einem Turnier beitreten 
* Turnierteilnahme widerrufen 
* Turnierergebnisse abrufen
* Spielerprofil anlegen
* Spieler herausfordern
* Spielerranking abrufen 
* Saisoninformation abrufen 
* Spielerprofil abrufen 

**Abwägungen**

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


**JSON anstatt XML (29.6.15)**

Obwohl die XML-Validierung mittlerweile funktioniert und es so möglich ist, die übertragenen Daten an den Server zu validieren und dem Nutzer so möglichst genaue Fehlermeldungen anzuzeigen, hat die Gruppe sich entschieden, JSON für die Datenhaltung zu benutzen. 
Die verwendete Datenbank Redis speichert Key-Value Paare und ist somit für Javascript Objekte gedacht. Außerdem können viele verwendete Module nur mit JSON und nicht mit XML arbeiten. Dadurch waren mit XML Datenhaltung sehr viele Umwandlungen und Parser-Vorgänge notwendig. Durch Datenhaltung in JSON entfallen diese Umwandlungen. 


**Disclaimer**

Es wird die Annahme getroffen, dass alle Spieler die App benutzen und das System nicht missbrauchen. Es wird grundsätzlich von seinem fairen Sportsgeist bei der Austragung der Matches ausgegangen, angemeldete Matches werden in der Regel auch gespielt und alle Spieler haben ein Interesse an erfolgreicher Organisation von Matches und Turnieren. Maßnahmen zum Schutz gegen Missbrauch oder Angriffen übersteigen den Rahmen der diesem Projekt zugrundeliegenden Veranstaltung. 
Auch die Authentifizierung eines Nutzers, beispielsweise durch Session Cookies wird zunächst als gegeben betrachtet. Die  Entscheidung das System als Webservice im REST-Stil und unter Verwendung des HTTP und seiner Verben zu implementieren ist Teil der Aufgabenstellung. 

**Rechte**

Wie bereits erwähnt wird bei der Implementierung ein System zur Authentifizierung vorausgesetzt.  Die Authentifizierung wird bei allen PUT, POST und DELETE Operationen vorausgesetzt, lediglich ein GET auf alle Ressourcen ist im unauthentifizierten Zustand möglich. 

**Datenhaltung**
 
Bevor eine geeignete Form der Datenhaltung gewählt wurde, mussten einige non-funktionale Anforderungen beleuchtet werden. 
Als solche wurden betrachtet: 
* Overhead – Wie groß ist der Unterschied des zu übertragenen Overheads bei Client-Server Interaktionen? 
* Flexibilität – In wieweit lässt sich die gewählte Form auf unterschiedliche Anwendungsbereiche ausweiten? 
* Skalierbarkeit – Geht man von einigen tausend oder mehr Nutzern aus, die das System gleichzeitig nutzen wollen, welche Alternative bietet bessere Eigenschaften bezüglich Überprüfbarkeit , Sicherheit , Performance ? Welche Alternative zeigt die besseren Eigenschaften bezüglich Kompatibilität? 
* Wartbarkeit – Welche Form der Datenhaltung ist auf Entwickler;- und Administratorseite besser erweiterbar? 
* Hypermedia support – Es muss eine Form der Datenkodierung gewählt werden, die die Angabe von Hyperlinks mit semantischer Zusatzinformation unterstützt. 

Nach Abwägung dieser Kriterien wurde die Extensible Markup Language (XML) in Verbindung mit dem Atom Syndication Format zur Repräsentation der Ressourcen gewählt. Primäres Argument für diese Wahl war die Möglichkeit XML-Instanzdokumente durch Verwendung eines eigenen in XML-Schema spezifizierten XML-Namespaces elegant prüfen und validieren zu können. In einem XML-Schema Dokument können valide Requests maschinenlesbar spezifiziert werden und unzulässige requests dadurch frühzeitig erkannt und abgewiesen werden. Der durch die Verwendung dieser Formatfamilie entstandene Mehraufwand bei der Implementierung sowie der zusätzliche Overhead bei der Übertragung von XML-Markup wurde unwesentlich erachtet. Auch eventuelle Performanzvorteile beim Parsing von Alternativdarstellungen wie JSON oder CSV wurden in Anbetracht der voraussichtlichen Benutzerzahlen dieses Service vernachlässigt. 

Da plain-XML kein hypermediafreundliches Format ist wurde es außerdem mit dem Atom Syndication Formats kombiniert. Diese Kombination erlaubt sowohl Hypermedia-Support als auch die Definition eigener Elemente , um Daten im Web mit bedeutungsstarkem Markup anzureichern.  

**Ressourcen**
     
**Ressource Benutzer**
Die Ressource Benutzer beinhaltet seinen Name, Alter, bevorzugte Position , ein Profilbild und seine Spielstatistik.  Diese Entitäten werden nicht als Subressourcen modelliert, weil dies als zu feingranular empfunden wurde. Daraus folgt zwangsläufig, dass bei einer Änderung einer dieser Information mittels PUT stets auch die nichtgeänderten Positionen übermittelt werden müssen.  

**Ressource Match** 
Jedes Match kennt seine Teilnehmer, seinen Austragungsort, Datum und Uhrzeit der Austragung und seinen aktuellen Spielstand. Die Spieler eines Matches werden über Hypermedia Links auf ihre Benutzerressourcen (`<atom:link title="Teilnehmer" rel="http://www.kickercheck.de/rels/Benutzer"`) identifiziert , der Austragungsort ebenfalls als Link auf eine Lokalität-Ressource(
`<atom:link title="Austragungsort" rel="http://www.kickercheck.de/rels/Lokalitaet" href=kickercheck.de/Lokalitaet/{LokalitaetId}/>`). 
Der Spielstand eines Matches hat zwar wenig eigene Attribute , soll aber bei jedem Tor aktualisiert werden , daher wird die Spielstand Information als Subressource des Matches (mit eigenem URI Template) modelliert

`<atom:link title="Spielstand"  rel="http://www.kickercheck.de/rels/Spielstand" href=kickercheck.de/Match/{MatchId}/Spielstand >`.
So können Änderungen mittels PUT ohne Übertragung der gesamten Datenstruktur einer Matchressource stattfinden.

Die Ressource Match soll primär eine Verabredung zum spielen darstellen. 
Es gibt unterschiedliche Ausprägungen einer solchen Verabredung, es muss immer mindestens ein Spieler, ein Austragungsort sowie eine Uhrzeit und ein Datum angegeben werden. 
Datum und Uhrzeit eines Matches werden nicht als Subressourcen modelliert, da dies die Kerninformation eines Matches (Verabredung) darstellt. Es wird außerdem nicht davon ausgegangen  dass diese Information frequent geändert wird.
Es wird sichergestellt, dass ein Match entweder aus 2 oder 4 Mitspielern besteht, damit sein Ergebnis repräsentativ für die Berechnung einer Spielerstatistik ist. 
Wird ein Match in einem Zeitintervall von einer Stunde nicht vollendet (ein Spieler erreicht 6 Punkte) wird es automatisch aus dem System entfernt und geht nicht in die Spielerstatistiken ein.

_Sonderfall :_
Ein Match muss vorzeitig abgebrochen werden : Beide Parteien bekommen die Möglichkeit zu bestätigen ,dass das Match nicht gewertet werden soll . Wenn nur eine Partei abbricht wird das  Spiel als Niederlage für diese Partei gewertet. 

_Möglicher Status eines Matches :_ 
* vor_beginn (Anstoßzeitpunkt liegt in der Zukunft)
* aktiv (Anstoßzeitpunkt liegt in der Vergangenheit)
* abgebrochen (Die Spieler bestätigen einen Spielabbruch)
* beendet (Ein Team erreicht 6 Punkte)

**Subressource Spielstand**:
 
Der aktuelle Spielstand eines Matches wird als dessen Subressource modelliert, da dieser bei jedem Tor aktualisiert werden soll. Damit wird vermieden, dass jedes mal eine vollständige Repräsentation eines Matches an den Server übertragen werden muss, wenn diese Information geändert werden soll. Da ein Spielstand ohne sein zugehöriges Match keine Semantik besäße, ist ein Spielstand nicht als eigenständige Ressource modelliert.  Alternativ wäre für diesen Anwendungsfall die Verwendung des Verbes PATCH sinnvoll gewesen, das nur den veränderten Teil eines Datenobjekts übermittelt. 

**Ressource Turnier** : 

Ein Turnier ist eine geregelte Abfolge von Matches.
Die Attribute eines Turniers sind seine Teilnehmerzahl (immer eine Gerade Anzahl) , sein Typ  (Turniere mit Gruppenphase , reine K.O Turniere , evtl. besondere Modi ) ,sein Austragungszeitraum. Außerdem kann für ein Turnier ein Sichtbarkeitsmodifikator gesetzt werden um private Turniere zu ermöglichen.
Ein Turnier verweist auf mehrere Match-Ressourcen 
`<atom:link title="Match" rel="http://www.kickercheck.de/rels/match" href="http://www.kickercheck.de/Turnier/{TurnierId}"/>`
Für jedes Turnier werden über die teilnehmenden Benutzer Statistiken wie ein durchschn. Spielerniveau ermittelt. Wenn ein Benutzer ein Turnier anlegen will, spezifiziert er den Turniertyp, die Spielerzahl und den Sichtbarkeitsmodifikator , das Turnier wird dann mit leeren Matches (ohne Teilnehmer) angelegt.

Ausprägungen  
Privates Turnier anlegen - Die Teilnehmer eines privaten Turniers sollen vom Turnierersteller spezifiziert werden. Die Semantik der Kombination einer TurnierUri mit den HTTP Verben muss aber bei jeder Ausprägung des Turniers erhalten bleiben , vor diesem Hintergrund muss die URI eines privaten Turniers gewünschten Teilnehmern mitgeteilt werden. So ist sichergestellt, dass (wie bei öffentlichen Turnieren auch) nur jene Benutzer Operationen auf einer Turnierinstanz ausführen können, die dessen URI kennen. 

Öffentliches Turnier - Wird ein Turnier beim erstellen als öffentlich gekennzeichnet, so ist es allen Dienstnutzern zugänglich. Der Service wird Möglichkeiten zum Abruf aller verfügbaren Turniere anbieten. 

**Ressource Lokalität**:
 
Eine Lokalität ist ein Ort, der mind. Einen Kickertisch im System zur Verfügung stellen will. Sie ist identifiziert durch ihre Adresse,  einen Namen und evtl. eine Beschreibung der Lokalität. Jede Lokalität hat mindestens einen Kickertisch als Subressource 
(atom:link rel="Kickercheck.de/rels/Kickertisch" href="http://kickercheck.de/Lokalitaet/{LokalitaetId}/Kickertisch/{KickertischId}").  
Jeder registrierte Nutzer hat die Möglichkeit eine Lokalität im System anzulegen. 
Die Ressource Lokalität wurde nicht als einfache Adresse eines Kickertischs modelliert, da der Charakter des Tischkickersports auf Geselligkeit unter den Spielern beruht und daher zusätzliche Information über das Umfeld des Kickertischs, beispielsweise in einer Kneipe, interessant ist.Diese Zusatzinformation wurde semantisch nicht zu der Ressource Kickertisch gezählt, was die Einführung einer zusätzlichen Ressource notwendig machte. 

**Ressource Kickertisch**: 

Ein Kickertisch ist eine Subressource einer Lokalität, seine Attribute sind sein Hersteller / Typ , ein kurzer Kommentar zu dessen Zustand sowie ein Bild.

**Statuscodes**

| Vorfall | Statuscode | spez. Headerinhalte |
| ------- | ---------- | ------------------- |
| Erfolgreiches Anlegen einer Ressource durch POST | 201 - Created | Location:URI der neuen Ressource |
| Erfolgreiches Abrufen einer Repräsentation durch GET | 200 - OK | Cache-Control:Für die Ressource angemessene Caching Dauer |
| Erfolgreiches Ändern einer Ressource durch PUT | 200 - OK | --- |
| Erfolgreiches Löschen einer Ressource durch DELETE | 204 - No Content | --- |
| Ein Client versucht ohne sich authentifiziert zu haben die eine PUT,POST oder DELETE Operation auszuführen | 401 - Unauthorized | Authenticate mit gewünschtem Authentifizierungsverfahren |
| Ein Client stellt eine Anfrage mit einem nicht unterstützten Content type | 406 - Not Acceptable | Content-Type(Unterstützter Content Type) |
| Ein Client stellt eine Anfrage auf eine URI auf die er trotz Authentifizierung keine Zugriffsrechte hat | 403 - Forbidden | --- |
| Ein Client versucht Matches oder Turniere zu modifizieren ,deren Anstoßzeitpunkt in der Vergangenheit liegt | 405 - Method not allowed | Allow(Erlaubte Verben) | 


**Spezifikation der HTTP Verben und ihrer Semantik**

| Ressource | Verb | URI Template | Semantik | Content Type Req. | Content Type Res. |                                                            
| -------- | ------ | ------------ | -------------------------------------------------------------------- | --- | --- |
| Benutzer | GET    | /Benutzer/{BenutzerId} | Bereitstellung einer Repräsentation des Benutzers | - | application/xml+atom |
|          | PUT    | /Benutzer/{BenutzerId} | Ändern der Informationen eines Benutzers, es muss die gesamte Repräsentation übermittelt werden | application/xml+atom | application/atom+xml |
|          | POST   | /Benutzer | Anlegen eines Benutzers , bei Erfolg einen Locationheader mit der URI der neu erzeugten Ressource , sowie einer Repräsentation erhalten | application/atom+xml | application/xml+atom |
|          | DELETE | /Benutzer/{BenutzerId} | Löschen eines Benutzers aus dem System | - | - |
| Benutzer(Listenressource) | GET | /Benutzer | Liefert eine Liste von Links auf alle im System registrierten und öffentlich zugänglichen Benutzer | - | - | 
| Match    | GET    | /Match/{MatchId} | Bereitstellung einer Repräsentation eines Matches, beinhaltet Links zu seinen Teilnehmern , der Lokalität in der es stattfindet | - | application/atom+xml |
|          | PUT    | /Match/{MatchId} | Ändert die Informationen eines Matches , wenn es noch nicht begonnen hat. Es können Datum & Uhrzeit, Teilnehmer sowie Austragungsort ggf. Kickertisch verändert werden | application/atom+xml | application/xml+atom |
|          | POST   | /Match           | Legt ein Match mit der Information Anstoßzeitpunkt und einem Link auf einer bestehenden Lokalitaet als Austragungsort an , Optional können seine Teilnehmer sowie der konkrete Kickertisch in der Lokalitaet angegeben werden. Die Repräsentation einer Matchressource enthält einen Link auf seine Subressource Spielstand , welche vor Beginn des Matches mit Platzhalterinformation wie Team 1 - - - Team 2 initialisiert wird | application/xml+atom | application/atom+xml |
|          | DELETE | /Match/{MatchId} | Löscht ein Match , wenn es noch nicht begonnen hat | - | - |
| Match Subressource Spielstand | GET | /Match/{MatchId}/Spielstand | Liefert eine Repräsentation eines Spielstands , zugehörig zum Match mit der im Template angegebenen MatchId , diese ist der gängigen Punktedarstellung im Fußball nachempfunden Beispiel: Heißt das Match Team1 vs Team2 bedeutet 4:2  , dass Team1 mit 2 Toren in Führung liegt. | - | application/atom+xml |
|          | PUT | /Match/{MatchId}/Spielstand | Erhöht den Spielstand des Teams das die Operation ausführt im aktuell ausgetragenen Match um 1 | - | application/atom+xml |
| Lokalität | GET | /Lokalitaet/{LokalitaetId} | Liefert eine Repräsentation einer Lokalität, diese enthält Hyperlinks auf alle von ihr gestellten Kickertischressourcen. | - | application/atom+xml |
|           | PUT | /Lokalitaet/{LokalitaetId} | Ändert die Information einer Lokalität , es können Name und Beschreibung verändert werden | application/xml+atom | application/atom+xml |
|           | POST | /Lokalitaet | Erzeugt eine Lokalitaet unter Angabe von Name,Kurzbeschreibung und Adresse. Erzeugt außerdem einen Link auf die URI auf welcher dieser Lokalitaet Kickertische hinzugefügt werden können  | application/xml+atom | application/atom+xml |
|           | DELETE | /Lokalitaet/{LokalitaetId} | Entfernt eine Lokalität samt aller von ihr bereitgestellten Kickertische aus dem System |  - | - |
| Lokalität Subressource Kickertisch | GET | /Lokalitaet/{LokalitaetId}/Kickertisch/{KickertischId} | Liefert eine Repräsentation eines von der Lokalität mit {LokalitaetId} bereitgestellten Kickertischs | - | application/xml+atom |
|           | PUT | /Lokalitaet/{LokalitaetId}/Kickertisch/{KickertischId} | Ändert die Information über den Zustand des Kickertischs , Attribute wie Hersteller und Typ können nach dem Anlegen nicht verändert werden | application/xml+atom | application/atom+xml |
|           | POST | /Lokalitaet/{LokalitaetId}/Kickertisch | Legt einen Kickertisch an und fügt seinen Link in die Repräsentation der Lokalität zu dem er gehört | application/xml+atom | application/xml+atom |
|           | DELETE | /Lokalitaet/{LokalitaetId}/Kickertisch/{KickertischId} | Entfernt einen Kickertisch aus dem System und der Repräsentation der zugehörigen Lokalität | - | - |
| Turnier | GET | /Turniere/Turnier/{TurnierId} | Liefert eine Repräsentation eines Turniers, beinhaltet je nach Turniertyp unterschiedlich viele Links auf Matchressourcen | - | application/atom+xml |
|         | PUT | /Turniere/Turnier/{TurnierId} | Ändert die Informationen eines Turniers wie Typ , Spielerzahl , Austragungszeitraum , sofern das Turnier noch nicht begonnen hat | application/xml+atom | application/xml+atom |
|         | POST | /Turniere | Legt ein Turnier unter Angabe seines Typs , seiner Spielerzahl sowie seines Austragungszeitraums an. Es werden abhängig vom angegebenen Typ unterschiedlich viele Links zu Matches erzeugt | application/xml+atom | application/atom+xml |
|         | DELETE | /Turniere/Turnier/{TurnierId} | Löscht ein angelegtes Turnier aus dem System , sofern es noch nicht begonnen hat | - | - | 

**Service Einstiegspunkt**

Ein im REST-Architekturstil entworfener Webservice bietet einen wohldefinierten Einstiegspunkt von dem aus alle nach der jeweiligen Business-Logik sinnvollen Interaktionen durchführbar sind.
Das Atom-Pub definiert mit dem Service Dokument eine Möglichkeit dem Client diese Interaktionswege aufzuzeigen.
Die URI für den Einstiegspunkt des Kickercheck-Webservice wurde als http://www.kickercheck.de definiert, mit einem GET auf diese URI erhaelt ein Client das Service Dokument , der Content-Type der Response ist application/atomsvc+xml. 
 
**Link Relations**

Wie bereits in der Zielsetzung erwähnt soll im Kickercheck Webservie Hypermedia zum vorantreiben des Application State genutzt werden. Die Repräsentationen der meisten Ressourcen enthalten deshalb Elemente vom Typ Link aus dem Atom-Syndication Format XML-Namespace. 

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

**Dienstnutzer**

Als Referenz 

**Precondition** : Benutzer ist im System identifiziert 

**Use Case 1: Spielerprofil anlegen**

| Absicht des Benutzers                    | Verantwortlichkeit des Systems                            |
| ---------------------------------------- | --------------------------------------------------------- |
|                                          | präsentiere verfügbare Interaktionspfade                  | 
| wähle Interaktionspfad Profil anlegen    | präsentiere Anmeldedialog                                 |
| spezifiziere eigene Profilinformation    | erhalte und prüfe Profildaten , präsentiere Ergebnis      |

**Use Case 2: Match mit Freunden verabreden**

| Absicht des Benutzers                    | Verantwortlichkeit des Systems                            |
| ---------------------------------------- | --------------------------------------------------------- |
|                                          | präsentiere verfügbare Interaktionspfade                  | 
| wähle Interaktionspfad Match erstellen   | präsentiere Matchdialog                                   |
| spezifiziere Datum,Zeitpunkt und Ort der Austragung ,sowie Mitspieler | prüfe Matchdaten, präsentiere Matchrepräsentation |

**Use Case 3: Turnier anlegen**

| Absicht des Benutzers                    | Verantwortlichkeit des Systems                           |
| ---------------------------------------- | -------------------------------------------------------- |
|                                          | präsentiere verfügbare Interaktionspfade                 | 
| wähle Interaktionspfad Turnier anlegen   | präsentiere Turnier                                      |
| spezifiziere Teilnehmerzahl,Typ ,Austragungszeitraum sowie Sichtbarkeit des Turniers | prüfe Turnierdaten , präsentiere Turnierrepräsentation                                                                     |

**Use Case 4: Ein offenes Match verabreden**

| Absicht des Benutzers                    | Verantwortlichkeit des Systems                       |
| ---------------------------------------- | ------------------------------                       |
|                                          | präsentiere verfügbare Interaktionspfade             | 
| wähle Interaktionspfad Match erstellen   | präsentiere Matchdialog                              |
| spezifiziere Datum,Zeitpunkt und Ort der Austragung | prüfe Matchdaten, präsentiere Matchrepräsentation |

**Use Case 5: Einem Match beitreten**

| Absicht des Benutzers                       | Verantwortlichkeit des Systems                         |
| ------------------------------------------- | ----------------------------------------------------   |
| Suche verfügbare Matches                    | präsentiere Suchdialog                                 |
| Spezifiziere gewünschte Matcheigenschaften  | Finde und präsentiere passende Matches                 |
| Spezifiziere gewünschtes Match              | Trage Benutzer als Teilnehmer des spez. Matches ein    |

**Use Case 6: Einem Turnier beitreten**

| Absicht des Benutzers                        | Verantwortlichkeit des Systems                        |
| -------------------------------------------  | ----------------------------------------------------  |
| Suche verfügbare Turniere                    | präsentiere Suchdialog                                |
| Spezifiziere gewünschte Turniereigenschaften | Finde und präsentiere passende Turniere               |
| Spezifiziere gewünschtes Turnier             | präsentiere Turnierrepräsentation                     |
| Bestätige Anmeldewunsch                      | Trage Benutzer als Teilnehmer des spez. Turnieres ein | 


Ausformulierte Use Cases:

Use Case 1:
Ein Match anlegen, zudem ein Freund sich anmelden soll der noch Kickercheck Profil hat.

Der kleine Tobi studiert an der FH Köln am Campus Gummersbach. In seinen pausen ist er immer am Kicker und hofft dort einem Spiel beitreten zu können. 
In einer Vorlesung überredet er seinen Freund Klaus dazu mit ihm nach ende der Veranstaltung eine runde am Kicker zu spielen.  Tobi zeigt Klaus eine App die zur Organisation des Kickers verwendet wird und er erklärt Klaus wie er sich ein Profil dort anlegt. Nachdem Klaus seine Profildaten spezifiziert hat wurde sein Profil von der App erzeugt. 
Tobi erstellt nun ein privates Match und er verschickt eine Einladung an das von Klaus erstellte Profil.

Use Case 2:
Ein Turnier erstellen und austragen. 

Der kleine Tobi muss für sein Studium noch das Fach QQ2 abschließen. Dazu hat er sich überlegt an der FH Köln ein großes Kickertunier zu veranstalten. Zur Organisation des Turnier benutzt er die Kickercheck App.
Er erstellt in der App ein Turnier, spezifiziert dafür das Datum des Turniers und legt außerdem noch die 		Teilnehmerzahl und den Turniertyp fest. Alle Teilnehmer müssen sich nun über die App an diesem Turnier anmelden. Die App erstellt nun automatisch einen Turnierplan und ordnet die Teilnehmer den einzelnen Matches zu. 




Offene Fragen: 
* Kann ein Post auf eine Ressource (z.B Turnier) automatisch mehrere Posts auf Matches auslösen? 
Nein , das Post auf die Ressource Match erzeugt nur das Match , der Dienstgeber ist dann dafür verantwortlich durch weitere Posts Dinge wie Matches zu posten. Man würde in die Repräsentation der hierarchisch Übergeordneten Ressource 
eine URI einbauen ,über den der Spielstand gepostet werden kann. 

* Die Subressource Spielstand hat kein eigenes POST, muss also über ein POST von Match ein Spielstand erzeugt werden?

ToDo: 

* Fertige Implementierung mit Spezifikation vergleichen
* Subressourcen modellieren (Spielstand, Tisch)
* Turnier modellieren
* Use Cases überarbeiten (Szenarien, Umfangreicher)


**Aus Zeitgründen zunächst ausgespart**

**Ressource Account**
Die Ressource Account realisiert das Rechtesystem und beinhaltet lediglich eine eindeutige Email-Adresse sowie ein dazugehöriges Passwort. Ein Account verweist auf eine Benutzerressource. 
E-Mail und Passwort sind keine Sub-Ressourcen, die getrennt voneinander identifiziert werden. Welches Authentifizierungsverfahren am günstigsten für diese Anwendungsdomäne ist wird zunächst nicht näher beleuchtet.

Mittels Querystrings der Form Turnier/{TurnierId}/Match/{MatchId}/Benutzer/{BenutzerId}?select=Name,Profilbild werden Teilinformationen über einen Benutzer in die Repräsentation eines Turniers eingefügt.

**Quellenverweise** : 
Atom Publishing Protocol : https://www.ietf.org/rfc/rfc5023
Atom Syndicate Format : https://ietf.org/rfc/rfc4287










