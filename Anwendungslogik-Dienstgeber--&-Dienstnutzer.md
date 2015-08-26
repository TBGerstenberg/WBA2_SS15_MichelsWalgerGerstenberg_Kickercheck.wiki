##Anwendungslogik Dienstgeber 

Nach der gegebenen Referenzarchitektur sollen sowohl Dienstgeber als auch Dienstnutzer Anwendungslogik ausführen. 
Für den Dienstgeber wurden folgende Operationen als sinnvoll erachtet : 

* **Erstellen von Turnierplänen** - Berechnung von konkreten Paarungen von Teams abhängig von der angegeben Teilnehmerzahl und Teamgröße
* **Versenden von Turniereinladungen** - Sobald ein Turnier angelegt wurde und seine Teilnehmer bekannt sind kann auf dem Dienstgeber jedem dort spezifizierten Teilnehmer eine Einladung zugesandt werden.

##Anwendungslogik Dienstnutzer

Für den Dienstnutzer ist dank seiner Kicker-spezifischen Ressourcen mehr Anwendungslogik denkbar. So wurden zunächst folgende Operationen herausgestellt: 

* **Liveticker** - Da die Logik für die Durchführung eines Matches auf dem Dienstnutzer liegt, könnte er über einen Publish-Subscribe Mechanismus einen Liveticker zu einem Match anbieten. Benutzer müssten sich beim Dienstnutzer subscriben und erhalten ab dann bei jedem Match-Event (Tor, Spielende..) eine Benachrichtigung. 
* **Belegungssituation erfassen** - Die Belegungssituation ist eine Subressource eines Kickertischs auf dem Dienstnutzer. Der Dienstnutzer wird Logik enthalten ,die die Belegungssituation aus dem zu einem Zeitpunkt an einem Tisch abgehaltenen Match (und dessen Teilnehmerzahl) sowie der an einem Tisch gestellten Herausforderungen berechnet. 
* **Nächstgelegene Spielmöglichkeit** - Der Dienstnutzer erweitert die "Austragungsort"-Ressource des Dienstgebers um eine Subressource "Kickertisch" ,da zur Durchführung eines Matches im Kickersport nicht nur ein Ort , sondern eben auch ein Kickertisch vorhanden sein muss. Da bereits ein Austragungsort mit einer Adresse versehen ist und ein Kickertisch seine aktuelle Belegungssituation kennt, könnte daraus der geografisch nächstgelegene, unbesetzte Kickertisch ermittelt werden. 


