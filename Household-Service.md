### POST
PATH|DATA|Beskrivelse|Autorisering
---|---|---|---
/household|JSON Household-objekt|Legge til ny household|Gyldig session
/household/{id}/users|JSON User-objekt|Legge til ny bruker i household|Household admin
/household/{id}/users/invite|JSON[] emails (string)|Invitere brukere til household|Household admin
/household/invited/{token}|User-id|Legger bruker til household fra invite-token|Gyldig session
/household/{id}/admin|JSON User-objekt|Legg til admin i household|Household admin

## GET
PATH|RESPONSE|Beskrivelse|Autorisering
---|---|---|---
/household/{id}|JSON Household-objekt|Henter info om en household|Household medlem
/household/{id}/admins|JSON[] User-objekter|Henter alle admins i en household|Household medlem
/household/{id}/users|JSON[] User-objekter|Henter alle medlemmer av en household|Household medlem

## PUT
PATH|DATA|Beskrivelse|Autorisering
---|---|---|---
/household/{id}|JSON Household-objekt|Endre household info|Household admin
/household/{id}/admin|JSON User-objekt|Gjør eksisterende medlem admin|Household admin

## DELETE
PATH|RESPONSE|Beskrivelse|Autorisering
---|---|---|---
/household/{id}|Response|Slett household|Household admin
/household/{id}/user|Response|Fjern innlogget bruker fra household|Household medlem
/household/{id}/user/{userId}|Fjern bruker fra household|Household admin