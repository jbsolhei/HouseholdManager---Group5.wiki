Beskriv kontinuerlig integrasjon-oppsettet prosjektet benytter. 
Beskriv også generelt testene som er laget; hvilke typer tester som er med, hva som er eller ikke er testet, og testdekning. 
Legg ved instruksjoner på hvordan en kjører testene. 

# Fra kildekode
For å kjøre tester med kildekoden kan man bruke [Maven.](https://maven.apache.org/)<br>
`mvn test`

# Travis
Vårt prosjekt benytter Travis for kontinuerlig integrasjon. Travis sørger for å kjøre tester og at alt kompilerer før en branch på GitHub merges til master. På denne måten har vi en ekstra sjekk, og vi kan raskt finne og fikse problemer før de havner i master. Klassene vi har testet med Travis har vært DAO-klassene som henter ut og gjør endringer i databasen. **Mer her pls.**

Brukergrensesnittet har blitt testet av alle medlemmene av teamet etterhvert som de lages. Testingen har bestått av at rest-kallene blir utført ved trykk på ulike knapper og at gal input eller feil i systemet gir tilbakemelding til bruker. Vi har testet med verst mulig input som f.eks ingen input, gal input, misbruk av jQuery og SQL-script. Selve utseendet av brukergrensesnittet har vi testet ved å kjøre brukertester med tilfeldige studenter i tillegg til flere gjennomkjøringer med produkteier på både pc og mobil.

Linker til Travis av våre branches:<br>

Branch|Travis
---|---
master|[![Build Status](https://travis-ci.org/StamosUltra/HouseholdManager---Group5.svg?branch=master)](https://travis-ci.org/StamosUltra/HouseholdManager---Group5)<br>
Joakim-branch|[![Build Status](https://travis-ci.org/StamosUltra/HouseholdManager---Group5.svg?branch=Joakim-Branch)](https://travis-ci.org/StamosUltra/HouseholdManager---Group5)<br>
CamillaBranch|[![Build Status](https://travis-ci.org/StamosUltra/HouseholdManager---Group5.svg?branch=CamillaBranch)](https://travis-ci.org/StamosUltra/HouseholdManager---Group5)<br>
potetBranch|[![Build Status](https://travis-ci.org/StamosUltra/HouseholdManager---Group5.svg?branch=potetBranch)](https://travis-ci.org/StamosUltra/HouseholdManager---Group5)<br>
ole_work|[![Build Status](https://travis-ci.org/StamosUltra/HouseholdManager---Group5.svg?branch=ole_work)](https://travis-ci.org/StamosUltra/HouseholdManager---Group5)<br>
Magnus-work|[![Build Status](https://travis-ci.org/StamosUltra/HouseholdManager---Group5.svg?branch=Magnus-work)](https://travis-ci.org/StamosUltra/HouseholdManager---Group5)

# Codecov
**?**

Code coverage: ![Code Coverage](https://codecov.io/gh/StamosUltra/HouseholdManager---Group5/branch/master/graph/badge.svg)





### [<<](System)