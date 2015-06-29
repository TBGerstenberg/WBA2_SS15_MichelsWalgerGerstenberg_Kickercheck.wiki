**Ressource Turnier** : 

Ein Turnier ist eine geregelte Abfolge von Matches.
Die Attribute eines Turniers sind seine Teilnehmerzahl (immer eine Gerade Anzahl) , sein Typ  (Turniere mit Gruppenphase , reine K.O Turniere , evtl. besondere Modi ) ,sein Austragungszeitraum. Außerdem kann für ein Turnier ein Sichtbarkeitsmodifikator gesetzt werden um private Turniere zu ermöglichen.
Ein Turnier verweist auf mehrere Match-Ressourcen 
`<atom:link title="Match" rel="http://www.kickercheck.de/rels/match" href="http://www.kickercheck.de/Turnier/{TurnierId}"/>`
Für jedes Turnier werden über die teilnehmenden Benutzer Statistiken wie ein durchschn. Spielerniveau ermittelt. Wenn ein Benutzer ein Turnier anlegen will, spezifiziert er den Turniertyp, die Spielerzahl und den Sichtbarkeitsmodifikator , das Turnier wird dann mit leeren Matches (ohne Teilnehmer) angelegt.

Ausprägungen  
Privates Turnier anlegen - Die Teilnehmer eines privaten Turniers sollen vom Turnierersteller spezifiziert werden. Die Semantik der Kombination einer TurnierUri mit den HTTP Verben muss aber bei jeder Ausprägung des Turniers erhalten bleiben , vor diesem Hintergrund muss die URI eines privaten Turniers gewünschten Teilnehmern mitgeteilt werden. So ist sichergestellt, dass (wie bei öffentlichen Turnieren auch) nur jene Benutzer Operationen auf einer Turnierinstanz ausführen können, die dessen URI kennen. 

Öffentliches Turnier - Wird ein Turnier beim erstellen als öffentlich gekennzeichnet, so ist es allen Dienstnutzern zugänglich. Der Service wird Möglichkeiten zum Abruf aller verfügbaren Turniere anbieten. 
