# 2018-03-15
## Vad har jag gjort?
Jag tänkte på vad jag skulle jobba med och valde att göra en webbshop. Jag började på projektplanen, men hann inte så långt eftersom det tog lång tid att bestämma vad jag skulle jobba med. Jag började även skissa på sidan i Photoshop.
## Vad var svårt?
Det var svårt att komma på något att jobba med. Jag tänkte först göra en chipschatt, sen ett chipsforum men tillslut så valde jag att göra en webbshop. Jag har inte riktigt bestämt vad jag tänkt sälja på sidan men det kommer antagligen att vara chipsrelaterat.
## Vad ska jag göra nästa gång?
Nästa gång ska jag fortsätta skissa och göra ett ER-diagram. Jag borde nog också förbättra projektbeskrivningen, eftersom den i nuläget inte är så detaljerad.

# 2018-03-22
## Vad har jag gjort?
Jag har gjort en skiss i Photoshop och ett ER-diagram. Jag har fixat materialize css och började också lite smått på hemsidan.
## Vad var svårt?
Det var ganska svårt att göra ett ER-diagram, eftersom jag inte riktigt kom ihåg hur det skulle se ut och vad man skulle ta med. Materialize fungerade inte riktigt i början, men det tog inte så lång tid att fixa.
## Vad ska jag göra nästa gång?
Nästa gång ska jag göra register och login-systemet.

# 2018-04-12
## Vad har jag gjort?
Jag har gjort klart login-systemet, nu kan man logga in, skapa ett konto och logga ut. Jag fixade även lite i Materialize css.
## Vad var svårt?
Det var länge sedan jag gjorde ett login-system så det var mycket man glömde, t.ex. använda bcrypt. Det tog även lite tid att fixa olika "gränser", så att användaren inte kan skapa konton utan lösenord eller med samma användarnamn som någon annan.
## Vad ska jag göra nästa gång?
Nästa gång ska jag lägga till produkter, lista upp dem och ifall jag hinner göra så att man kan lägga in dem i sin kundvagn.

# 2018-04-19
## Vad har jag gjort?
Jag har listat upp produkterna och gjort så att man kan lägga till dem i kundvagnen. Man kan lägga till produkter i kundvagnen ifall man är inloggad eller inte. 
## Vad var svårt?
Det var jobbigt att använda sessions. Jag ville göra en session som var en tom lista, men det gick inte att ha det i början av koden (utanför alla gets och posts). Istället så fick jag sätta in en if-sats på alla get, där kollade den ifall sessionen var nil och ifall den var det så gjorde den sessionen till en tom lista. Detta gjorde jag på alla gets eftersom jag inte vet vilken sida användaren går in på först, de har kanske "/items" på favoriter. Det var också lite jobbigt att använda db.execute flera gånger på samma get/post, typ först hitta ett id, sen ett item osv.
## Vad ska jag göra nästa gång?
Nästa gång ska jag fixa så man kan lägga till saker i sin wishlist (endast för de som är inloggade), det borde inte bli så svårt eftersom det ungefär är samma sak som kundvagnen. Jag ska också fixa lite mer i kundvagnen, t.ex. priset för allt.