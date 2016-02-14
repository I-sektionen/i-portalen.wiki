# Openshift - the complete guide.
Openshit är en PaaS (Platform as a Service) dvs en molntjänst som får vår django applikation att sväva i molnet. Applikationen körs i så kallade "gears". Ett gear kan liknas vid en "dator". Normalt snurrar vår django applikation på två Python gears. (Där alltså själva koden körs.) Samt ett MySQL gear, dvs där databasen finns. Sedan finns det en även en lastbalanserare (HAProxy2). Denna lastbalanserare fördelar traffiken som kommer in till de två Python gear:en, och de två gear:en i sin tur kan prata med databasen. 

## Konton
Det finns flera konton för att hantera olika instanser av iportalen (tex development.i-portalen.se och i-portalen.se). Inloggningsuppgifter har webmaster koll på. (Förhoppningsvis)

## Skalning
För att hantera ökad belastning (tex under ett vintermöte med många simultana användare) så kan applikationen "skalas upp", vilket betyder att flera python gears startas. Detta görs enklast via webinterface:t på openshift.com. 

## RHC
Rhc är ett kommandofönster verktyp (command line tool). Det vill säga det kan hantera openshift instanser, applikationer osv. Mycket av det som görs med rhc kan göras med webinterface:t. För att hantera flera olika konton kan växeln "-l" användas. Tex:

    rhc ssh iportalen -l webmaster@i-portalen.se
    rhc ssh iportalen -l webmaster@island.liu.se 

## Miljövariabler
I framförallt "iportalen_django/iportalen/settings.py" används miljövariabler. Dessa är variabler som är satta i systemet omkring. Tex lösenord till externa system sätts här, detta för att undvika att lösenord sprids via GIT. Även inställningar för olika instanser. Ett exempel är hur mail inte skickas från development instansen. Det variabler som är "våra" som bör sättas/ej sättas är:
(I listan så står det NYCKEL = värde, x betyder att värdet ska vara "hemligt")
* DJANGO_SECRET_KEY = x
* SSL_ENABLED = TRUE
* AWS_ACCESS_KEY_ID