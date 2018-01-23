## Chore-Service er en forlengelse av household-service
## Alle paths inkluderer /household/{id}

## POST
PATH|DATA|Beskrivelse|Autorisering
---|---|---|---
/chores|JSON Chore-objekt|Legge til ny chore|Household medlem

## GET
PATH|RESPONSE|Beskrivelse|Autorisering
---|---|---|---
/chores|JSON[] Chore-objekter|Henter all chores for en household|Household medlem

## PUT
PATH|DATA|Beskrivelse|Autorisering
---|---|---|---
/chores|JSON Chore-objekt|Endrer eksisterende chore|Household medlem

## DELETE
PATH|RESPONSE|Beskrivelse|Autorisering
---|---|---|---
/chores/{choreId}|Respons|Sletter ett chore|Household medlem