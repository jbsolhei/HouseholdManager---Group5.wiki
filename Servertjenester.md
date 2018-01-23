# RESTful web service
Prosjektet benytter en RESTful løsning som gjør det mulig å hente og endre ressurser via HTTP metoder som GET, POST og DELETE.

I vårt system er det to hovedressurser /user og /household.

[User-Service](User-service)

User-service
----
### POST
PATH|DATA|Beskrivelse|Autorisering
---|---|---|---
/user|JSON User-objekt|Legge til nye brukere|Ingen
/user/login|JSON User-objekt|Logge inn|Ingen
/user/pwreset|Plain text e-post|Tilbakestille passord|Ingen

### GET
PATH|RETURNS|Beskrivelse|Autorisering
---|---|---|---
/user/{id}|JSON User-objekt|Henter en bruker fra en bruker-id|Session med gjeldende bruker
/user/{id}/hh|JSON[] Household-objekter|Henter alle households en bruker er medlem av|Session med gjeldende bruker
/user/checksession|Response|Sjekker gyldig session|Gyldig session
/user/{id}/debt|JSON[] Debt-objekter|Henter en brukers gjeld til andre brukere|Session med gjeldende bruker
/user/{id}/income|JSON[] Debt-onjekter|Henter andres brukeres gjeld til en bruker|Session med gjeldende bruker

### PUT
PATH|DATA|Beskrivelse|Autorisering
---|---|---|---
/user/{id}|JSON User-objekt|Opdatere brukerinfo|Session med gjeldende bruker
/user/{id}/password|JSON User-objekt|Opdatere passord|Session med gjeldende bruker

### DELETE
PATH|RETURNS|Beskrivelse|Autorisering
---|---|---|---
/user/{id}|Response|Sletter en bruker|Session med gjeldende bruker
### [<<](System)