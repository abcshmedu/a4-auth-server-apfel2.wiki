### Sequenzdiagramm – OAuth Allgemein
![sequence diagram OAuth Allgemein](https://upload.wikimedia.org/wikipedia/commons/f/fc/Authorization-Code-Grant-Flow.png)

Quelle: [wikipedia](https://de.wikipedia.org/wiki/OAuth)

Die Funktionalitäten des Ressource Owners, User Agent und Client werden zur Vereinfachung manuell über Postman ausgeführt. 


### Sequenzdiagramm – Token Validierung

Der Austausch der Daten von AS zum RS erfolgt mittels JSON-Web-Token (JWT). Die JWTs können unter der Verwendung von zusätzlichen Bibliotheken verschlüsselt übermittelt werden (siehe hierzu: https://github.com/jwtk/jjwt).  Das JWT sollte beinhalten: TimeToLive (TTL), Scope, Username, UniqueUserID, ...

Beispiele für die Verwendung der JWT liefert die Seite: https://stormpath.com/blog/beginners-guide-jwts-in-java

[[https://github.com/abcshmedu/a4-auth-server-apfel2/blob/master/images_git_wiki/Validate Token.jpg|alt= Sequenzdiagramm – Token Validierung]]