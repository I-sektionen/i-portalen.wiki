# Domäner
Vi har våra domäner hos [Binero](https://www.binero.se/)

* 
## Mail
Så här lägger du till en domän i organisationens Google-konto:

1. Logga in på Google Admin console.
1. I översikten klickar du på Domäner Var är det?.
   Om du inte ser Domäner klickar du på Fler kontroller.
1. Klicka på Lägg till/ta bort domäner > Lägg till en domän eller ett domänalias.
1. Om du vill lägga till domänen som ett domänalias för din primära domän väljer du Lägg till ett domänalias till primärt-domännamn.
   Obs! Domänalias för sekundära domäner måste läggas till via Domains API.

1. Om du vill lägga till domänen som en separat domän väljer du Lägg till ytterligare en domän. Vad ska jag välja?
1. Ange namnet på domänen du vill lägga till i kontot.
   Du måste äga domännamnet och det får inte ha registrerats som en del av ett annat Google-konto.
1. Klicka på Fortsätt och verifiera domänägarskap.
   Om domännamnet redan har registrerats som en del av ett Google-konto visas ett felmeddelande. Du kan inte lägga till domänen i detta konto förrän du har tagit bort den från det befintliga kontot.
1. Välj metod för verifiering av äganderätten till domänen och följ instruktionerna för att slutföra verifieringen.
1. Klicka på Kontrollera och fortsätt att konfigurera e-postleverans.
1. Uppdatera domänens MX-poster om du vill dirigera e-post till Googles e-postservrar.
   Gör detta enbart om du har aktiverat Gmail och vill ta emot e-post för den här domänen i användarnas Gmail-inkorgar.
1. Klicka på Jag har slutfört dessa steg.


## Binero

https://www.binero.se/
### Lägg till en domän


### Ändra pekningen av en domän


### DNS-records för mail

| Subdomän | Typ | TTL  | Data                      |
|----------|-----|------|---------------------------|
| @        | MX  | 7200 | 5 alt1.aspmx.l.google.com |
| @        | MX  | 7200 | 5 alt2.aspmx.l.google.com |
| @        | MX  | 7200 | 1 aspmx.l.google.com      |
| @        | MX  | 7200 | 10 aspmx2.googlemail.com  |
| @        | MX  | 7200 | 10 aspmx3.googlemail.com  |