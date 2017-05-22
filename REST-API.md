###### REST-API
| URI-Template      | Verb          | Wirkung  |
| -------------     |-------------  | ------   |
| /users/login/               | GET          | Redirection zum Login-Formular |
| /users/login/               | POST          | Erstellt neuen Token. Erhaltene JSON-Daten enthalten einen User<br />Mögliche Fehler: User nicht vorhanden<br />Möglicher Fehler: Passwort und Username nicht korrekt|
| /users/login/{token}         | POST          | Prüfung ob Token korrekt<br />Möglicher Fehler: Token wurde nicht ausgestellt<br />Möglicher Fehler: TTL des Token bereits abgelaufen|