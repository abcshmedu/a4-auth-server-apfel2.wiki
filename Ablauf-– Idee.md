### Sequenzdiagramm – OAuth Allgemein

Das Diagramm zeigt den Ablauf für die Anforderung einer Ressource mittels Access-Token inklusive Token-Generierung.  

![sequence diagram OAuth Allgemein](https://upload.wikimedia.org/wikipedia/commons/f/fc/Authorization-Code-Grant-Flow.png)

Quelle: [wikipedia](https://de.wikipedia.org/wiki/OAuth)

Die Funktionalitäten des Resource Owners, User Agent und Client werden zur Vereinfachung manuell über Postman ausgeführt. 


### Sequenzdiagramm – Token Validierung

Der Austausch der Daten von AS zum RS erfolgt mittels JSON-Web-Token (JWT). Die JWTs können unter der Verwendung von zusätzlichen Bibliotheken verschlüsselt übermittelt werden (siehe hierzu: https://github.com/jwtk/jjwt).  Das JWT sollte beinhalten: TimeToLive (TTL), Scope, Username, UniqueUserID, ...

Beispiele für die Verwendung der JWT liefert die Seite: https://stormpath.com/blog/beginners-guide-jwts-in-java

[[https://github.com/abcshmedu/a4-auth-server-apfel2/blob/master/images_git_wiki/Validate Token.jpg|alt= Sequenzdiagramm – Token Validierung]]

### Sequenzdiagramm – Token Generierung

[[https://github.com/abcshmedu/a4-auth-server-apfel2/blob/master/images_git_wiki/postman_generate_token.jpg|alt= Sequenzdiagramm – Token Generierung]]

Beim obigen Diagramm wird nach der erfolgreichen Eingabe von Passwort und Username der Token direkt an Postman übertragen. Nach dem RFC 6749 (siehe https://tools.ietf.org/html/rfc6749#section-4.1) ist dieser Vorgang allerdings etwas aufwändiger (siehe nachfolgende Abbildung).

Ablauf nach RFC 6749 (hier etwas gekürzt):
1. ...
2. Der User/Resource Owner authentifiziert sich mittels eines User-Agents (z.B. Browser) beim AS
3. Der AS liefert einen "Authorization Code", den der User-Agent an den Client weiterleitet
4. Mit dem Authorization Code kann sich der Client dann bei AS seinen Access Token abholen kann
<br />

     +----------+
     | Resource |
     |   Owner  |
     |          |
     +----------+
          ^
          |
         (B)
     +----|-----+          Client Identifier      +---------------+
     |         -+----(A)-- & Redirection URI ---->|               |
     |  User-   |                                 | Authorization |
     |  Agent  -+----(B)-- User authenticates --->|     Server    |
     |          |                                 |               |
     |         -+----(C)-- Authorization Code ---<|               |
     +-|----|---+                                 +---------------+
       |    |                                         ^      v
      (A)  (C)                                        |      |
       |    |                                         |      |
       ^    v                                         |      |
     +---------+                                      |      |
     |         |>---(D)-- Authorization Code ---------'      |
     |  Client |          & Redirection URI                  |
     |         |                                             |
     |         |<---(E)----- Access Token -------------------'
     +---------+       (w/ Optional Refresh Token)