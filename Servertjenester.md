# RESTful web service
Prosjektet benytter en RESTful løsning som gjør det mulig å hente og endre ressurser via HTTP metoder som GET, POST og DELETE.

I vårt system er det to hovedressurser /user og /household.

User-service
----
### POST
/user, JSON User-objekt, brukes for å legge til nye brukere i systemet. Ingen autorisering.<br>
/user/login, JSON User-objekt, brukes for å logge inn. Ingen autorisering.<br>
/user/pwreset, Plain text e-post, brukes for å tilbakestille passord. Ingen autorisering.<br>

----
### GET
/user/{id}, JSON User-objekt, henter en bruker fra en bruker-id. Krever session med den brukeren.<br>
/user/{id}/hh, JSON Household-objekter, henter all households en bruker er medlem av. Krever session med den brukeren.<br>

----
### [<<](System)