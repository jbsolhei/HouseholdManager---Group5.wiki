# Passord og login
### Passordkrav
Når brukere registrer seg og velger seg et passord, krever vi minst 8 tegn.
### Hashing og salting
En brukers passord lagres aldri i klartekst i databasen. Passord blir hashet med jBcrypt (en Java-implementasjon av Blowfish-algoritmen) med en tilfeldig generert salt. Dette genererer en 184-bit hash som lagres i databasen.
### Login og session
Når en bruker logger inn matches deres passord med hashen i databasen, deretter genererer tjeneren en tilfeldig session-token knyttet til denne brukeren. Tokenen sendes til klienten, som lagrer denne i nettleserens LocalStorage. Denne tokenen brukes til autentisering på all påfølgende aktivitet.

# Backend og Java
### REST endepunkter
Når en brukers nettleser (eller lignende) sender POST/GET/PUT/DELETE-forespørsler til REST-servicen, sender den med en "Authorization: Bearer"-header som inkluderer brukerens session-token. Denne sjekkes mot aktive sessions hos tjeneren, som videre sjekker om brukeren tilknyttet denne sessionen har rettigheter til å gjøre det den prøver på. Hvert REST-endepunkt som krever autentisering har en @Auth-annotering som i tillegg kan spesifisere hvilke brukerrettigheter som kreves for å benytte endepunktet.
### Javascript og HTML injection
På REST kjøres all text som kommer inn gjennom en String Escaper som tar alle characters som kan påvirke frontend (f.eks <>), og konverterer dem til HTML referanser. Slik kan man fortsatt bruke disse, uten at de påvirker web-appen.
### SQL
Alle våre SQL-kall bruker prepared-statements, som gjør SQL-injection umulig ved å sørge for at kun den informasjonen som skal inn i en statement blir med i en statement.

# Frontend og Javascript
### Ajax
Vi bruker Ajax for å kjøre POST/GET/PUT/DELETE mot serveren, og alle kall som krever gyldig bruker eller spesielle privilegier sendes med en "Authorization: Bearer"-header. I denne headeren inkluderes session-tokenen som klienten har lagret i nettleserens LocalStorage etter brukeren logget inn.
### He.js
He.js sørger for å encode/decode strings fra databasen slik at ingen injection kan komme gjennom.

### [<<](System)