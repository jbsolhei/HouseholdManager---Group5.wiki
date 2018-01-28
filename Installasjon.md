# Ferdig pakke
### [Downlaod HHManager 1.0.zip](https://github.com/StamosUltra/HouseholdManager---Group5/releases/download/1.0/HHManager_1.0.zip)

For å kjøre, pakk ut alle filene i en mappe og trykk på Start.bat.<br>
Deretter gå til http://localhost:8080/ på din nettleser.

# Manuel installering
Prosjektet bruker [Maven](https://maven.apache.org) til prosjekt styring.<br>
For å raskt og enkelt installere og kjøre fra kildekoden installeres [Maven](https://maven.apache.org)<br>
Last ned kildekoden fra github eller [**her**](https://github.com/StamosUltra/HouseholdManager---Group5/archive/1.0.zip)<br>
Når nedlastingen er ferdig, pakk ut filene til en mappe, naviger til filen pom.xml og åpne et terminal vindu her.<br>
Deretter kjøres følgende kommandoer:<br>
`mvn install`<br>
For å hente alle dependencies, klargjøre prosjektet og generere javadocs.<br>

`mvn tomcat:run`<br>
For å starte prosjektet med tomcat serveren og hoste på [http://localhost:8080/hhapp](http://localhost:8080/hhapp)<br>

### [<<](System)