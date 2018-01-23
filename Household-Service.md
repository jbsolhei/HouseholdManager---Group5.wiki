### POST
PATH|DATA|Beskrivelse|Autorisering
---|---|---|---
/household|JSON Household-objekt|Legge til ny household|Gyldig session
/household/{id}/users|JSON User-objekt|Legge til ny bruker i household|Household admin
/household/{id}/users/invite|JSON[] emails (string)|Invitere brukere til household|Household admin
/household/invited/{token}|User-id|Legger bruker til household fra invite-token|Gyldig session
/household/{id}/admin|JSON User-objekt|Gjør bruker til admin i household|Household admin

## GET

## PUT

## DELETE