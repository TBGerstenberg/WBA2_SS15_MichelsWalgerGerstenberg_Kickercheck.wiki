**Attribute**
* Teilnehmerzahl 
* Teamgroesse 
* Typ (Gruppenphase , reine K.O Turniere , Liga ..)
* Sichtbarkeitsmodifikator (ermöglicht den Teilnehmerkreis einzuschränken)
* Match hinzufügen (Link Element für eine sinnvolle Folgeaktion)
* Teilnehmer hinzufügen (Link Element für eine sinnvolle Folgeaktion)
* Spielplan (beinhaltet je nach Turniertyp unterschiedlich berechnete Spielpläne)
* Optional: Austragungsort 
* Optional: Austragungszeitraum 

Ein Turnier ist eine geregelte Abfolge von Matches. Nach Angabe der Rahmenbedingungen wird ein Turnierplan erstellt. 
Das Turnier ist nach dem anlegen noch nicht mit konkreten Matches ausgestattet, da der Dienstgeber für viele Wettkampfarten verwendbar sein soll. Das Posten der Matches (dem erstellten Turnierplan zufolge) wird in die Verantwortung des Dienstnutzers gelegt, der die spezifischen Regeln eines Wettkampfes implementiert. 
In unserem Fall kennt der Dienstnutzer die Regeln eines Kickermatches (bezüglich Teilnehmeranzahl , Teamanzahl , max. Punktestand usw.. ) und postet die Matches eines Turniers mit dieser Konfiguration.
Das Austragungsort Attribut ist optional gehalten , da in vielen Sportarten ggf. dezentral ausgetragene Turniere sinnvoll erscheinen. Gleiches gilt für den Austragungszeitraum ,der nicht zwingend eingeschränkt sein muss. 

**Ausprägungen eines Turniers** 

Privates Turnier anlegen - Die Teilnehmer eines privaten Turniers sollen vom Turnierersteller spezifiziert werden.
(Dies wird ohne Authentifizierungssystem zunächst nicht möglich sein ) 
Die Semantik der Kombination einer TurnierUri mit den HTTP Verben muss aber bei jeder Ausprägung des Turniers erhalten bleiben , vor diesem Hintergrund muss die URI eines privaten Turniers gewünschten Teilnehmern mitgeteilt werden. So ist sichergestellt, dass (wie bei öffentlichen Turnieren auch) nur jene Benutzer Operationen auf einer Turnierinstanz ausführen können, die dessen URI kennen, die Semantik der Verben gegenüber einem öffentlichen Turnier ändert sich jedoch nicht. 

Öffentliches Turnier - Wird ein Turnier beim erstellen als öffentlich gekennzeichnet, so ist es allen Benutzern zugänglich. Der Service wird Möglichkeiten zum Abruf aller verfügbaren Turniere anbieten.

**Subressource Teilnehmer**
Eine collection aller eingetragenen Turnierteilnehmer wurde nicht in die Repräsentation des Turnieres direkt 
eingefügt, damit die Daten eines Turnieres nicht beim hinzufügen eines Teilnehmers übertragen werden müssen. 
Sie beinhaltet lediglich Links auf Teilnehmende Benutzer. So ist sichergestellt, dass die Semantiken der HTTP Verben dem Standard entsprechend implementiert werden können und Operationen wie "add item to collection" nicht als PUT auf die gesamte Turnierressource erfolgen müssen.  

**Subressource Matches**
Eine collection aller Matches des Turnieres wurde ebenfalls als Subressource modelliert.Die Matches eines Turnieres sind ebenfalls Links auf Matchressourcen. Durch die Modellierung als Subressource wird die Zuordnung eines Matches zum übergeordneten Turnier hergestellt, Löschoperationen auf ein Turnier löschen auch alle assoziierten Matches.

