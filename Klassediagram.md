[_**Link til klassediagram**_](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Class%20Diagram.html#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1cxY6l_y9-xPHlEmQizNkqAp_7CiXyo-S%26export%3Ddownload)

![Class Diagram](https://github.com/StamosUltra/HouseholdManager---Group5/blob/master/docs/Class%20Diagram.png)

![](https://lh5.googleusercontent.com/dAXOF3LoHtVCYGQwlnBCytMfXfa3yhfn6FjBVwo47EkgAraqthTYF_aI6wl-Uth0EI8I7NKBOFpuXdu72Y_w=w1280-h726)

***I tillegg til klassene i klassediagrammet har vi DAO-klasser for alle klassene som tar seg av alle database-kall som har med den gitte klassen å gjøre. Disse holder ikke noen objekter men inneholder kun funksjoner.***
<br>
<br>
Skriver en kort beskrivelse av de viktigste klassene:

### User
Har alle attributtene en bruker har. I tillegg til en tabell med gjeld og en tabell med hva andre personen skylder brukeren og en tabell med alle husholdningene brukeren tillhører.

### Household
Har diverse informasjon i tillegg til tabeller med brukere, administratorer, handlelister, gjøremål og nyheter.
<br><br>
Siden en User kan være del i mange Households og en Household inneholder mange Users så er det aggregering begge veier mellom disse klassene. 

### Shopping list
Har en tabell mer users som har tillgang til den og en tabell med items.

### Shopping trip
Har en userId til brukeren som opprettet turen i tillegg til en tabell med brukere som skal være med å dele på kostnaden av handleturen i tillegg til annen informasjon.

### Chore
Har en brukerId som er ansvarlig for å utføre gjøremålet i tillegg til annen informasjon.

### [<<](System)