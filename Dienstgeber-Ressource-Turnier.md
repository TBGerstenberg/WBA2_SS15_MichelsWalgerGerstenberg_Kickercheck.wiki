**Attribute**
* Teilnehmerzahl 
* Typ (Gruppenphase , reine K.O Turniere ..)
* Austragungszeitraum 
* Sichtbarkeitsmodifikator (ermöglicht den Teilnehmerkreis einzuschränken)
* Matches (Links auf Matchressourcen)

Ein Turnier ist eine geregelte Abfolge von Matches. Nach Angabe der Rahmenbedingungen wird ein Turnierplan erstellt. Da die Funktionalität sich für ein Match einzutragen bereits in der Matchressource liegt , können Informationen wie die Teilnehmer eines Turnieres daraus berechnet werden. 

**Ausprägungen eines Turniers** 

Privates Turnier anlegen - Die Teilnehmer eines privaten Turniers sollen vom Turnierersteller spezifiziert werden. Die Semantik der Kombination einer TurnierUri mit den HTTP Verben muss aber bei jeder Ausprägung des Turniers erhalten bleiben , vor diesem Hintergrund muss die URI eines privaten Turniers gewünschten Teilnehmern mitgeteilt werden. So ist sichergestellt, dass (wie bei öffentlichen Turnieren auch) nur jene Benutzer Operationen auf einer Turnierinstanz ausführen können, die dessen URI kennen. 

Öffentliches Turnier - Wird ein Turnier beim erstellen als öffentlich gekennzeichnet, so ist es allen Dienstnutzern zugänglich. Der Service wird Möglichkeiten zum Abruf aller verfügbaren Turniere anbieten. 
