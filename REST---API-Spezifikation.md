**Spezifikation der HTTP Verben und ihrer Semantik**

| Ressource | Verb | URI Template | Semantik | Content Type Req. | Content Type Res. |                                                            
| -------- | ------ | ------------ | -------------------------------------------------------------------- | --- | --- |
| Benutzer | GET    | /Benutzer/{BenutzerId} | Bereitstellung einer Repräsentation des Benutzers | - | application/json |
|          | PUT    | /Benutzer/{BenutzerId} | Ändern der Informationen eines Benutzers, es muss die gesamte Repräsentation übermittelt werden | application/json | application/json |
|          | POST   | /Benutzer | Anlegen eines Benutzers , bei Erfolg einen Locationheader mit der URI der neu erzeugten Ressource , sowie einer Repräsentation erhalten | application/json | application/json |
|          | DELETE | /Benutzer/{BenutzerId} | Löschen eines Benutzers aus dem System | - | - |
| Benutzer(Listenressource) | GET | /Benutzer | Liefert eine Liste von Links auf alle im System registrierten und öffentlich zugänglichen Benutzer | - | application/json | 
| Match    | GET    | /Match/{MatchId} | Bereitstellung einer Repräsentation eines Matches, beinhaltet Links zu seinen Teilnehmern , der Lokalität in der es stattfindet | - | application/json |
|          | PUT    | /Match/{MatchId} | Ändert die Informationen eines Matches | application/json | application/json |
|          | POST   | /Match           | Legt ein Match mit der Information Startzeitpunkt und einem Link auf einen bestehenden Austragungsort an | application/json | application/json |
|          | DELETE | /Match/{MatchId} | Löscht ein Match | - | - |
|          | PUT | /Match/{MatchId}/Spielstand | Ändert den Spielstand | - | application/atom+xml |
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