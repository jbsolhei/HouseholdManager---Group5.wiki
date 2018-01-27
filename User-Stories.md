### Use case 1
Som bruker<br>
Ønsker jeg å registrere en bruker<br>
Slik at jeg kan får tilgang til Household Manager<br>

* Gyldig epost, navn og telefonnummer må skrives inn.
* Passordet må være på minimum 8 tegn
* Passordet skal krypteres med "hashing og salt"
* Hvis epost eller telefonnummer er registrert fra før skal det vises en feilmelding.
* Hvis bruker ikke fyller inn all informasjon (epost, telenfonnummer, navn, passord) skal det vises en feilmelding. 
* Hvis bruker ikke er invitert til en husstand skal ikke bruker ha tillgang til noen av systemets funksjonaliteter før dette skjer eller bruker selv oppretter en ny husstand. 
* Input skal være sikret mot tomt innhold og misbruk av JavaScript-input og SQL-injections.


### Use case 2
Som bruker<br>
Ønsker jeg å registrere en handleliste og dele den med andre i gruppen<br>
Slik at man kan organisere felles innkjøp<br>

* Navn på handleliste må fylles inn
* Hvem av personene i husstanden som skal ha tilgang til handlelisten må legges til. Default er at alle kan se den.
* Handlelisten kan endres, slettes og arkiveres.
* Arkiverte handlelister kan finnes under egen oversikt.
* Input skal være sikret mot tomt innhold og misbruk av JavaScript-input og SQL-injections.

### Use case 3
Som bruker<br>
Ønsker jeg å legge inn varer på en handleliste<br>
Slik at man husker hva man skal kjøpe<br>

* Varene som skal kjøpes inn skrives inn en og en med navn. 
* Varene kan sjekkes av når en bruker kjøper eller bestemmer seg for å kjøpe en vare. Brukerens navn vil da stå bak varen og varen strekes ut.
* En vare kan slettes
* Input skal være sikret mot tomt innhold og misbruk av JavaScript-input og SQL-injections.

### Use case 4
Som bruker<br>
Ønsker jeg å registere gjøremål knyttet til et tidspunkt og en ansvarlig person<br>
Slik at oppgaver som skal gjøres i husholdningen blir gjort<br>

* Navn på gjøremålet, dato og klokkeslett må fylles inn. 
* Ansvarlig person for gjøremålet må fylles inn.
* Kommentar kan fylles inn (valgfritt)
* Feilmelding kommer dersom noe av informasjonen mangler.
* Input skal være sikret mot tomt innhold og misbruk av JavaScript-input og SQL-injections.

### Use case 5
Som bruker<br>
Ønsker jeg å registrere kostnader<br>
Slik at kostnadene for felles innkjøp blir fordelt<br>

* Kostnader registreres ved å registrere en handletur
* Navn / beskrivelse, totalsum fra handleturen, hvilke personer i husstanden som skal være med å betale for handleturen må fylles inn.
* Tilbakemelding vil gis dersom den obligatoriske informasjonen ikke er fylt inn. 
* Alternativt kan man koble til en handleliste og legge til ekstra kommentar.
* Brukere som blir koblet til en handletur vil få varsel om dette.
* Input skal være sikret mot tomt innhold og misbruk av JavaScript-input og SQL-injections.

### Use case 6
Som bruker<br>
Ønsker jeg å dele informasjon<br>
Slik at jeg kan dele viktig felles informasjon med husholdningen/gruppen<br>

* Beskjeden man vil dele skrives inn.
* Beskjedene i husstanden vises for alle i husstanden.
* Input skal være sikret mot tomt innhold og misbruk av JavaScript-input og SQL-injections.

### Use case 7
Som bruker<br>
Ønsker jeg å se statistikk<br>
Slik at jeg kan følge med på husholdningens/gruppens forbruk og kostnader<br>

* Ovesikt over hvor mange gjøremål som er blitt gjort av de ulike brukerne per mnd (det siste året) i en husholdning skal vises på en graf.
* Brukere kan hukes av/på for å kun få opp noen av brukernes data. 
* Oversikt over hvor mye penger som totalt er brukt per mnd (det siste året) i en husstand skal vises på en graf. 

### Use case 8
Som bruker<br>
Ønsker jeg å opprette husholdninger/grupper<br>
Slik at jeg kan administrere brukertilganger til husholdningen/gruppen<br>

### Use case 9
Som administrator<br>
Ønsker jeg å opprette brukerkontoer<br>
Slik at jeg kan gi nye brukere tilgang til systemet<br>

### Use case 10
Som bruker<br>
Ønsker jeg å endre brukerinformasjonen min<br>
Slik at jeg kan oppdatere passord, navn og husholdningstilhørigheten min<br>

### [<<](Krav)