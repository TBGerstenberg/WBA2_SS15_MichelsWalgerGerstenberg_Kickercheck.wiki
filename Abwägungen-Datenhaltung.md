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

**JSON anstatt XML (29.6.15)**

Obwohl die XML-Validierung mittlerweile funktioniert und es so möglich ist, die übertragenen Daten an den Server zu validieren und dem Nutzer so möglichst genaue Fehlermeldungen anzuzeigen, wurde uns Seitens der Betreuer nahegelegt auf JSON umzuschwenken. 
Die verwendete Datenbank Redis speichert Key-Value Paare und ist somit für Javascript Objekte gedacht. Außerdem können viele verwendete Module nur mit JSON und nicht unmittelbar mit XML arbeiten (Faye). Dadurch waren mit XML Datenhaltung sehr viele Umwandlungen und Parsing-Vorgänge notwendig. Durch Datenhaltung in JSON entfallen diese Umwandlungen. 
