## Roadmap för I-portalen
###UX Förbättingar

#### AJAX för bättre UX
##### Sammafattning
Datautbyte med servern (login, hämta artiklar, event) borde ske asynkront för snabbare och bättre användarupplevelse
​
##### Expected Results
- Inloggning sker utan att sidan laddas om
- Fler artiklar kan hämtas utan att ladda om sidan
- Artiklar publiceras utan att sidan laddas om
- Användaruppgifter uppdateras utan att sidan laddas om
-  ...osv

#### Add modals to display user events and bookings to reduce friction and page-loads
​In the user-tools menu, show the information in corresponding links show up as modal instead

### Innehåll
#### Mailutskick när en sida varit oredigerad en längre tid
##### Sammanfatting
När en sida varit oredigerad en längre tid bör ett mail skickas ut till den ansvariga för sidan som får kolla så att informationen stämmer.

#### Fixa en mer komplett kalendervy



### Säkerhet
- Maximum nr of failed login attempts before lockdown of ip _[#162](https://github.com/I-sektionen/i-portalen/issues/162)_
- In order to improve user securtiy add minimum length of password (Django 1.9) _[#161](https://github.com/I-sektionen/i-portalen/issues/161)_

### Användarförslag
Dessa förslag är idéer från användare som vi vill spara men som vi inte ser att vi inom en överskådlig framtid kommer genomföra. Issue nr är för att kunna öppna det gamla issuet när utveckling av idén påbörjas.

- Flödesruta (för närliggande deadlines) som flyter i början av feeden _[#187](https://github.com/I-sektionen/i-portalen/issues/187)_
- Användare ska kunna ha förtur till vissa event _[#141](https://github.com/I-sektionen/i-portalen/issues/141)_

   Förslag till en funktion som kan läsa av om någon som anmäler sig ska ha förtur till ett event. T.ex. om casekursen har event som är uppdelade i 4 delar så vill de att de som har varit på tidigare moment i just den kursen ska ha förtur till nästkommande moment.
- Rekrytering via i-portalen _[#266](https://github.com/I-sektionen/i-portalen/issues/266)_
   
   Utskott och föreningar skall kunna rekrytera tillsammans på en gemensam sida där man skall kunna annonsera och söka medlemmar
- Ha någon knapp/funktion som gör så att studie-relaterat material+kursutvärderingar blir mer synligt och lättillgängligt.
- Instagramflöde på organisationssidor _[#267](https://github.com/I-sektionen/i-portalen/issues/267)_
- Exjobbsportal _[#411](https://github.com/I-sektionen/i-portalen/issues/411)_
- Påminnelsemail när event du är anmäld till närmar sig _[#410](https://github.com/I-sektionen/i-portalen/issues/410)_
- Stöd för fler språkighet _[#192](https://github.com/I-sektionen/i-portalen/issues/192)_, _[#193](https://github.com/I-sektionen/i-portalen/issues/193)_
- Jobbportal, en sida där företag kan lägga upp annonser gällande lediga tjänster osv. Detta är dock något som kan innebära intäktsbortfall från den nuvarande annonseringen som bedrivs på i-portalen. Därför behöver NärU kontaktas för att detta byggs enligt en modell som tillåter annonsplatser/freemium/premium-tjänster. 

- Införa möjlighet att ta betalt för events i samband med anmälan. Detta är någonting som skulle kunna användas för evenemang som t ex Integreras åreresa. 
- Statistiktjänst - Utskott/föreningar skall kunna se hur deras inlägg har gått med simpel statistik. Statistik av särskilt intresse kan vara t ex hur många "unika" medlemmar som anmäler sig till en förenings evenemang. På detta sätt skulle man exempelvis kunna se hur många olika medlemmar som deltar på IFORMS events och inte bara hur många anmälningar dem har. 

- En synlig knapp som hänvisar till information om studenternas välmående. En stor undersökning har gjorts och där kom det fram att studenternas psykiska välmående är lågt bland våra studenter. Därför pågår ett arbete med Arbetsmiljöombudet (AMO). Vi skulle kunna premiera detta med att visa upp detta på i-portalen. 

- Införa möjlighet att lagra och erbjuda sektionens podcast "Ett glas vin" via i-portalen/s3 eller dyl och på detta sätt komma undan den kostnad som finns i nuläget för att lagra det på podomatic.
