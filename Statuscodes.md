**Statuscodes**

| Vorfall | Statuscode | spez. Headerinhalte |
| ------- | ---------- | ------------------- |
| Erfolgreiches Anlegen einer Ressource durch POST | 201 - Created | Location:URI der neuen Ressource |
| Erfolgreiches Abrufen einer Repräsentation durch GET | 200 - OK | Cache-Control:Für die Ressource angemessene Caching Dauer |
| Erfolgreiches Ändern einer Ressource durch PUT | 200 - OK | --- |
| Erfolgreiches Löschen einer Ressource durch DELETE | 204 - No Content | --- |
| Ein Client versucht ohne sich authentifiziert zu haben die eine PUT,POST oder DELETE Operation auszuführen | 401 - Unauthorized | Authenticate mit gewünschtem Authentifizierungsverfahren |
| Ein Client stellt eine Anfrage mit einem nicht unterstützten Content type | 415 - Unsupported Media Type | Accepts (Unterstützter Content Type) |
| Ein Client stellt eine Anfrage ,Service kann keinen im "Accepts" Header angegebenen Content Type bedienen | 406 - Not Acceptable | --- |
| Ein Client stellt eine Anfrage auf eine URI auf die er trotz Authentifizierung keine Zugriffsrechte hat | 403 - Forbidden | --- |
| Ein Client versucht Matches oder Turniere zu modifizieren ,deren Anstoßzeitpunkt in der Vergangenheit liegt | 405 - Method not allowed | Allow(Erlaubte Verben) | 