# RESTful web service
Prosjektet benytter en RESTful løsning som gjør det mulig å hente og endre ressurser via HTTP metoder som GET, POST og DELETE.

I vårt system er det to hovedressurser /user og /household.

User-service
----
### POST
PATH|DATA|Beskrivelse|Autorisering
---|---|---|---
/user|JSON User-objekt|brukes for å legge til nye brukere i systemet|Ingen autorisering
/user/login|JSON User-objekt|brukes for å logge inn|Ingen autorisering
/user/pwreset|Plain text e-post|brukes for å tilbakestille passord|Ingen autorisering

----
### GET
PATH|RETURNS|Beskrivelse|Autorisering
---|---|---|---
/user/{id}|JSON User-objekt|henter en bruker fra en bruker-id|Krever session med den brukeren
/user/{id}/hh|JSON Household-objekter|henter alle households en bruker er medlem av|Krever session med den brukeren
/user/checksession|Response|sjekker gyldig session|Krever gyldig session
/user/{id}/debt|JSON Debt-objekter|henter en brukers gjeld til andre brukere|Krever session med den brukeren
/user/{id}/income|JSON Debt-onjekter|henter andres brukeres gjeld til en bruker|Krever session med den brukeren

----
### PUT

### [<<](System)