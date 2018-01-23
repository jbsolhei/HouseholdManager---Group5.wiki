# RESTful web service
Prosjektet benytter en RESTful løsning som gjør det mulig å hente og endre ressurser via HTTP metoder som GET, POST og DELETE.

I vårt system er det to hovedressurser /user og /household.

User-service
----
### POST
/user, JSON User-objekt, brukes for å legge til nye brukere i systemet. Ingen autorisering.

/user/login, JSON User-objekt, brukes for å logge inn. Ingen autorisering.

/user/pwreset, Plain text e-post, brukes for å tilbakestille passord. Ingen autorisering.

----
### GET

----
### [<<](System)