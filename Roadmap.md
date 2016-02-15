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

### Säkerhet
- Maximum nr of failed login attempts before lockdown of ip _#issue 162_
- In order to improve user securtiy add minimum length of password (Django 1.9) _#issue 161_

### Användarförslag
Dessa förslag är idéer från användare som vi vill spara men som vi inte ser att vi inom en överskådlig framtid kommer genomföra. Issue nr är för att kunna öppna det gamla issuet när utveckling av idén påbörjas.

- Flödesruta (för närliggande deadlines) som flyter i början av feeden _#issue 187_
- Användare ska kunna ha förtur till vissa event _#issue 141_

   Förslag till en funktion som kan läsa av om någon som anmäler sig ska ha förtur till ett event. T.ex. om casekursen har event som är uppdelade i 4 delar så vill de att de som har varit på tidigare moment i just den kursen ska ha förtur till nästkommande moment.
- Rekrytering via i-portalen _#issue 266_
   
   Utskott och föreningar skall kunna rekrytera tillsammans på en gemensam sida där man skall kunna annonsera och söka medlemmar
- Instagramflöde på organisationssidor _#issue 267_
- Exjobbsportal _#issue 411_
- Påminnelsemail när event du är anmäld till närmar sig _#issue 410_
- Stöd för fler språkighet _#issue 192_, _#issue 193_
