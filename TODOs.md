## Allgemein
* Böttcher soll Zugriff auf Resource Server (RS) für alle ermöglichen

## Authorisation Server (AS)

#### OAuthServiceImpl:
* Dummy-Nutzer anlegen (Admin + User)

#### User:
* Objekt um Rechte/Scope erweitern
* evtl. andere Lösung für public password-getter 

#### Token-Generierung (createToken):
* Prüfung: User bereits registriert? Stimmen User und Passwort überein?
* Random Token generieren
* Informationen zu generiertem Token im AS abspeichern für spätere Validierung

#### Token-Validierung (checkToken):
* Prüfung: Ist Token von diesem AS ausgestellt worden?
* Vorhandene, relevante Infos zu User in einem JWT speichern und zurückgeben

## Resource Server (RS)
* Methoden in MediaResource anpassen, sodass auch Token übergeben werden können
* Jede Methode muss jetzt den Token beim AS validieren lassen
* anhand des JWT prüfen, ob der Nutzer berechtigt ist (Admin darf natürlich alles, was auch der normale User darf)

## Abschließend
* Tests schreiben (Die alten Tests des RS sind evtl. defekt) **aufwändig, nicht zu unterschätzen!!!!!**
* aktuelle Versionen des RS und AS auf Heroku stellen

## Mögliche Erweiterungen
* AS liefert eine Liste aller User (Aufruf nur durch Admin möglich)
* ...