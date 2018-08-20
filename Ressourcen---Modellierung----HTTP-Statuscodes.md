# REST-Spezifikation
### Ressourcen-Modellierung
|Ressource|HTTP-Methode|Semantik|Content-Type (req)|Content-Type (res)|HTTP-Status Code|
|-----|-----|-----|-----|-----|-----|
|/sights|GET|listet alle Sehenswürdigkeiten|application/json|application/json|OK 200 InternalError 500|
|/sights|POST|erstellt neue Sehenswürdigkeiten|application/json|application/json|CREATED 201 Bad request 400|
|/sights/:id|GET|listet ein bestimmte Sehenswürdigkeit|application/json|application/json|OK 200 Not found 404|
|/sights/:id|PUT|bearbeitet eine bestimmte Sehenswürdigkeit|application/json|application/json|OK 200 Not found 404|
|/sights/:id|DELETE|löscht eine bestimmte Sehenswürdigkeit|application/json|application/json|CREATED 201 Bad request 400|


### HTTP Statuscodes
|Statuscode|Bedingung|
|-----|-----|
|200 OK|Anfrage wurde erfolgreich bearbeitet|
|201 Created|Anfrage wurde erfolgreich bearbeitet, die angeforderte Ressource wurde erstellt| |400 Bad request|Die Anfrage-Nachricht war fehlerhaft aufgebaut|
|404 Not found|Die angeforderte Ressource wurde nicht gefunden|
|500 Internal Server Error| Dies ist ein "Sammel-Statuscode" für unerwartete Serverfehler|


# Externer Webservice
### Analyse SightsApi
* **Ziel:** Entfernung wird berechnet vom Standard bis zum Ziel  
* **Bereitstellung folgender Daten:** Entfernung in km 
* **Funktionen:** Entfernung berechnen 
 * **Zugrunde liegendes Datenmodell:** Json
* **Sonstige Anmerkungen:** Keine