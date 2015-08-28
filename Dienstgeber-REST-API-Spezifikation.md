## Dienstgeber REST API Spezifikation

Der Dienstgeber bietet die Capability zum Organisieren von Turnieren und Einzelmatches unabhängig von der Sportart oder allgemeiner dem Wettkampf. Seine Ressourcen sind daher so gewählt, dass sie das Turnieren und Matches das Mindestmaß an benötigter Information zur Verfügung stellen , ohne zukünftige Dienstnutzer auf einen bestimmten Sport oder Wettkampf einzuschränken.   

**Spezifikation der HTTP Verben und ihrer Semantik**

| Ressource | Verb | URI Template | Semantik | Content Type Req. | Content Type Res. |                                                            
| -------- | ------ | ------------ | -------------------------------------------------------------------- | --- | --- |
| Servicedokument | GET | / | Bereitstellung eines Servicedokuments, welches die Einstiegspunkte für Interaktionen mit dem Service bereitstellt | - | application/json |
| Benutzer | GET    | /Benutzer/{BenutzerId} | Bereitstellung einer Repräsentation des Benutzers | - | application/json |
|          | PUT    | /Benutzer/{BenutzerId} | Ändern der Informationen eines Benutzers, es muss die gesamte Repräsentation übermittelt werden | application/json | application/json |
|          | POST   | /Benutzer | Anlegen eines Benutzers , bei Erfolg einen Locationheader mit der URI der neu erzeugten Ressource , sowie einer Repräsentation erhalten | application/json | application/json |
|          | DELETE | /Benutzer/{BenutzerId} | Löschen eines Benutzers aus dem System | - | - |
| Benutzer(Listenressource) | GET | /Benutzer | Liefert eine Liste aller im System registrierten und öffentlich zugänglichen Benutzer | - | application/json | 
| Match    | GET    | /Match/{MatchId} | Bereitstellung einer Repräsentation eines Matches, beinhaltet Links zu seinen Teilnehmern und dem Austragungort an dem es stattfindet | - | application/json |
|          | PUT    | /Match/{MatchId} | Ändert die Informationen eines Matches | application/json | application/json |
|          | POST   | /Match           | Legt ein Match mit der Information Startzeitpunkt und einem Link auf einen bestehenden Austragungsort an | application/json | application/json |
|          | DELETE | /Match/{MatchId} | Löscht ein Match | - | - |
| Match(Listenressource) | GET | /Match | Liefert eine Liste aller im System angelegten Matches | - | application/json |
| Austragungsort | GET | /Austragungsort | Liefert die Repräsentation eines Austragungsortes  | - | application/json |
|           | PUT | /Austragungsort/{AustragugnsortId} | Ändert die Information eines Austragungsortes , es können Name , Beschreibung und Adresse geändert werden | application/json | application/json |
|           | POST | /Austragungsort | Erzeugt einen neuen Austragugnsort unter Angabe von Name,Kurzbeschreibung und Adresse. | application/json | application/json |
|           | DELETE | /Austragungsort/{AustragungsortId} | Entfernt einen Austragungsort aus dem System |  - | - |
| Austragungsort (Listenressource) | GET | /Austragungsort | Liefert eine Liste aller im System verfügbaren Austragungsorte |  - | application/json |
| Turnier | GET | /Turnier/{TurnierId} | Liefert eine Repräsentation eines Turniers, beinhaltet je nach Turniertyp  und Teilnehmerzahl unterschiedlich viele Links auf Matchressourcen und Teilnehmer | - | application/json |
|         | PUT | /Turnier/{TurnierId} | Ändert die Informationen eines Turniers wie Typ , Spielerzahl , Austragungszeitraum , sofern das Turnier noch nicht begonnen hat | application/json | application/json |
|         | POST | /Turniere | Legt ein Turnier unter Angabe seines Typs , seiner Spielerzahl sowie seines Austragungszeitraums an. Beinhaltet Links unter denen dem Turnier Matches und Teilnehmer hinzugefügt werden können  | application/json | application/json |
|         | DELETE | /Turnier/{TurnierId} | Löscht ein angelegtes Turnier aus dem System | - | - | 
| Turnier(Listenressource) | GET | /Turnier/{TurnierId} | Löscht ein angelegtes Turnier aus dem System | - | - | 
| Turnier Subresource Matchcollection | GET | /Turnier/{TurnierId}/Match | Liefert die Liste aller Matches eines Turnieres | - | application/json | 
|         | POST | /Turnier/{TurnierId}/Match | Legt ein Match an ,dass zum Turnier mit <TurnierId> gehört | application/json | application/json | 
| Turnier Subressouce Teilnehmercollection | GET | /Turnier/{TurnierId}/Teilnehmer | Liefert eine Liste aller Eingetragenen Teilnehmer aller Turniere | - | application/json | 
|         | PUT | /Turnier/{TurnierId}/Teilnehmer | Fügt dem Turnier mit <TurnierId> einen Teilnehmer hinzu , anders als beim Match wird hier kein neuer Benutzer angelegt, daher wird für diese Operation PUT verwendet | application/json | application/json | 

