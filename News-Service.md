### News service er en forlengelse av household service
### Alle paths inkluderer /household/{id}

## POST
PATH|DATA|Beskrivelse|Autorisering
---|---|---|---
/news|JSON News-objekt|Legge til ny melding|Household medlem

## GET
PATH|RESPONSE|Beskrivelse|Autorisering
---|---|---|---
/news|JSON[] News-objekter|Henter alle meldinger for en household|Household medlem

## DELETE
PATH|RESPONSE|Beskrivelse|Autorisering
---|---|---|---
/news/{msgId}|Respons|Sletter en melding|Household admin

### [<<<](Servertjenester)