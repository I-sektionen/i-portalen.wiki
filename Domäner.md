# Domäner
Vi har våra domäner hos [Binero](https://www.binero.se/)

## Binero

***

**Observera att ändringar som görs under `Domäner och Webbplatser -> Webbplatser` kan påverka/radera inställningar under `Domäner och Webbplatser -> DNS` kopiera dem innan du gör några ändringar**

***

### Ändra pekningen av en domän
Om du ska peka en domän till en webbsida som tillexempel att isektionen.se (domänen-du-ändrar.se) ska peka på isektionen-webgroup2.rhcloud.com (domänen.du-vill-peka-till.se) och det ska se ut som att du är på isektionen.se så ska du följa de här stegen i binero:

1. Gå in under Domäner och Webbplatser -> DNS
1. Välj webbplatsen du vill peka om.
1. Kopiera eventuella rader av typen MX som är för mailstödet till en textfil eller liknande, siffran framför är också viktig. Skulle du lyckas ta bort dem utan att notera dem så bör det vara som i tabellen här [DNS-records för mail](#dns-records-f%C3%B6r-mail)
1. Leta sedan upp subdomänet www och notera värdet för denna.
1. Radera raden för www
1. Gå in under Domäner och Webbplatser -> Webbplatser
1. Välj domänen i listan och tryck redigera
   * Service: Vidarebefodring
   * Typ av omdirigering: Server redirect (301)
   * Mål-URL: http(s)://**www**.domänen-du-ändrar.se
     _Ja den ska peka på sig själv, det viktiga är att du har med www_
1. Spara
1. Gå in under Domäner och Webbplatser -> DNS
1. Mata in **MX** raderna en i taget som du kopierade innan kom ihåg att siffran har betydelse
1. Tryck på redigera på subdomänen www
   * Subdomän: www
   * Type: CNAME
   * TTL: 7200
   * Data: domänen.du-vill-peka-till.se
1. **Du är nu klar** (på binero iaf, du behöver fortfarande lägga till den på ex openshift)

### DNS-records för mail

| Subdomän | Typ | TTL  | Data                      |
|----------|-----|------|---------------------------|
| @        | MX  | 7200 | 5 alt1.aspmx.l.google.com |
| @        | MX  | 7200 | 5 alt2.aspmx.l.google.com |
| @        | MX  | 7200 | 1 aspmx.l.google.com      |
| @        | MX  | 7200 | 10 aspmx2.googlemail.com  |
| @        | MX  | 7200 | 10 aspmx3.googlemail.com  |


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
