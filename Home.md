Welcome to the WBA2SS15MichelsWalgerGerstenberg wiki!

**Arbeitstitel:**  Kickercheck

**How to start :** 

1. Klone das Repository
2. Navigiere zum Verzeichnis "Dienstgeber" 
3. Starte den Dienstgeber mit dem Kommando `node server.js`, der Dienstgeber lauscht fortan auf Port 3000 auf eingehende Requests. 
4. Navigiere zum Verzeichnis "Dienstnutzer" 
5. Starte den Dienstnutzer mit dem Kommando `node user.js`, der Dienstnutzer nutzt den Port 3001  sowie Port 8000 für den Liveticker. 
6. Die Benutzungsschnittstelle kann nun über einen Browser unter der Adresse `localhost:3001` dargestellt werden. 
7. Für beide Instanzen wurden außerdem Test-Requests für den [Cocoa Rest Client ](http://mmattozzi.github.io/cocoa-rest-client/) erstellt. Diese müssen im Rest-Client über File > Import Requests importiert werden. Die Requests befinden sich im Repository im Verzeichnis "project_kickercheck > Testrequests".



**Anmerkung:** 

Die XML-Version dieses Projektes(ein früherer Irrweg) befindet sich im Verzeichnis "Kickercheck_legacy_version".
Die aktuelle Version liegt im Verzeichnis "project Kickercheck"













