# Passord og login
### Passord krav
Når brukere registrer seg og velger seg et passord, krever vi minst 8 tegn.
### Hashing og salting
En brukers passord lagres aldri i plain text, men blir hashet med jBcrypt som lager en 184-bit hash som lagres i databasen.
### Login og session
Når en bruker logger inn matches deres passord med hashen i databasen, deretter lages en 64-bit session-key som nettleseren lagrer i localstorage, og som brukes til autentisering på all aktivitet.

# Backend og Java
### REST endepunkter
Når en brukers nettleser (eller lignende) sender POST/GET/PUT/DELETE requests til REST-servicen, må det være med en bearer header med deres sessiontoken. Denne sjekkes mot aktive sessions i databasen, og deres bruker sjekkes for å begrense tilgang på data.
### Javascript og HTML injection
På REST kjøres all text som kommer inn gjennom en String Escaper som tar alle characters som kan påvirke frontend (f.eks <>), og konverterer dem til HTML referanser. Slik kan man fortsatt bruke disse, uten at de påvirker web-appen.
### SQL
Alle våre SQL-kall bruker prepared-statements, som gjør SQL-injection umulig ved å sørge for at kun den informasjonen som skal inn i en statement blir med i en statement.

# Frontend og Javascript
### AjaxAuth 
***Hva er ajaxAuth??*** 

Når du skal skifte passordet til brukeren din så skjer dette i en og samme rest-kall slik at det ikke er mulig å droppe den delen som sjekker om det gamle passordet du oppgir er riktig. 

### SNICKERS OG TWIST

### [<<](System)