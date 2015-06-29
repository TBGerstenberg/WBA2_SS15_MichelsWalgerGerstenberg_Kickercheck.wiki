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
