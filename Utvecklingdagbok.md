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

# 2018-04-26
## Vad har jag gjort?
Jag har lagt till wishlist, gjort så man kan ta bort saker från wishlisten och kundvagnen. Jag har också ändrat lite i cssen.
## Vad var svårt?
Det var lite klurigt att komma på hur man tar bort saker ur kundvagnen eftersom att man kan ha flera av samma produkt, så jag var tvungen att vara försiktig så att inte alla produkterna försvann. Jag löste det genom att ta bort den första av samma produkt. Detta gjorde så att när man klickade på "Ta bort" så kunde en annan produkt (men av samma typ) försvinna, det löste jag genom sortera kundvagnen. Så nu ser man inte vilken av produkterna som försvinner, man ser bara att det är rätt typ av produkt som försvinner.
## Vad ska jag göra nästa gång?
Nu är jag nästan klar. Nästa gång så ska jag göra sidan säkrare, kolla ifall jag glömt något för A och fixa ER-diagram och annat i dokumentet.

# 2018-05-03
## Vad har jag gjort?
Jag har arbetat mot sql-injection. Jag fixade ett nytt ER-diagram som har wishlist och så skrev jag om fil och mappstrukturen.
## Vad var svårt?
Det var inte så jättemycket arbeta med själva webbsidan idag, men jag tycker att det var svårt att skriva om filerna och mappstrukturen. Detta var svårt eftersom jag inte är säker på att jag fick med allt som de gör. 
## Vad kunde jag gjort bättre?
Jag hann inte lägga till någon slags sökning i sidan, jag ville att man skulle kunna bläddra bland gula kläder eller bara kolla på byxor som kostar mer än 5000kr. Jag har lagt in pris, färg och kategori i databasen men jag hann inte lägga till en användning för dem. Jag hade även tänkt ha med recensioner i början, men det hann jag inte lägga till. Jag är inte helt nöjd med mapp- och filstruktursbeskrivningen.