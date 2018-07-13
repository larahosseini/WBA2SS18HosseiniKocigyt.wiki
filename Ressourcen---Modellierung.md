# REST-Spezifikation
### Ressourcen-Modellierung
|Ressource|HTTP-Methode|Semantik|Content-Type (req)|Content-Type (res)|HTTP-Status Code|
|-----|-----|-----|-----|-----|-----|
|/sights|GET|listet alle Sehenswürdigkeiten|application/json|application/json|OK 200 InternalError 500|
|/sights|POST|erstellt neue Sehenswürdigkeiten|application/json|application/json|CREATED 201 Bad request 400|
|/sights/:id|GET|listet ein bestimmte Sehenswürdigkeit|application/json|application/json|OK 200 Not found 404|
|/sights/:id|PUT|bearbeitet eine bestimmte Sehenswürdigkeit|application/json|application/json|OK 200 Not found 404|
|/sights/:id|DELATE|löscht eine bestimmte Sehenswürdigkeit|application/json|application/json|CREATED 201 Bad request 400|
