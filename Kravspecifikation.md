## Introduktion
Vi har fået til opgave at lave en webapplikation der indeholder HTML, CSS og Razor. Udover de tre, skal webapplikationen også ha' en GUI. Opgaven kræver også at vi laver en database der kan administreres, og en API der lader applikationen og databasen snakke sammen.  
Vi har valgt at lave en program der lader brugere læse og skrive filmanmeldelser, der gemmes på databasen.

## Funktionelle krav

* Navbar
    1. Ligger i toppen af næste alle side
    2. Kun Log In- og Ny Bruger siden har ikke en navbar
    3. Venstre side har en knap der fører til startsiden
    4. I midten af baren er der en søgebar
    5. Højre side har enten en Log In og Opret Bruger knap hvis man ikke er logget in, eller Brugernavn samt billede hvis man er logget in. Se figur 1 og 2
    6. Brugerens navn og billede bliver hentet fra databasen af -API'en-
    7. Brugeren kan foldes ud til at vise Detaljer og Log Ud knappen. Se figur 2

* Startsiden
    1. applikationen starter på denne side
    2. Det meste af siden bliver optaget af en liste af tilfældige film, og to specielt udvalgte film der møder et tilfældigt krav. se figur 1
    3. Venstre side har links til de ti bedste film i hver genre. se figur 2
    4. Når en brugere er logget in, er der en ekstra række som viser de sidste film de anmeldte. Se figur 2

* Log In siden tilgås fra navbaren
    1. Log In Siden skal ha' en Loginform med felterne: Brugernavn og adgangskode.
    2. Man skal kunne gå til Opret Bruger siden
    3. Man skal kunne vende tilbage til forrige side
    4. Formen skal validere at den er fyldt før den sendes
    5. efter validering, skal programmet kalde på -API'en-, der tjekker databasen for om brugeren findes og om adgangskoden er korrekt
    6. Hvis log in forsøget er godkendt, skal man sendes tilbage til den seneste siden man var på der ikke var Opret Bruger eller Log In

* Opret Bruger siden tilgås fra navbaren
    1. Der skal være en form med felterne: brugernavn, adgangskode, email og land
    2. Land skal være en dropdown liste man vælger fra
    3. Brugeren skal kunne vende tilbage til forrige side
    4. Formen Skal godkende at alle felter er fyldt før den kan submittes
    5. Når formen er submittet, skal -API'en- tjekke databasen for om brugernavnet er i brug

* Bruger siden Lader brugeren se info om sin egen eller andres konto
    1. Indeholder følgene brugerdata: brugernavn, profil billede, land, oprettelsesdato, antal anmeldelser, favorit film, favorit genre og en liste af alle anmeldte film
    2. Brugeren kan tilgå sin egen ved at trykke på Detaljer under bruger i navbar
    3. Brugeren kan tilgå andres detaljer ved at trykke på deres bruger der kan findes under filmanmeldelser, eller søges efter
    4. Brugerdata hentes fra databasen ved hjælp af en -API-
    5. Profil billede kan ændres her

* Søgning er delt op i 2 dele: Film og bruger
    1. Siden skal have 2 knapper der lader brugeren springe til toppen af film- eller brugerdelen. Se figur 3
    2. Filmdelen viser de film der passer søgningen med deres plakat og navn
    3. Brugerdelen viser matchene brugers billede og navn
    4. -API'en- henter alle film og brugere der ligner hvad der blev søgt

* Filmsiden har to dele: info og anmeldelser
    1. Siden skal vise følgene filmdata: navn, plakat, gennemsnitlige stjerne rating, rating fordeling, antal anmeldelser, synopse, udgivelsesdato, genre, spilletid, aldersgrænse, instruktør, producer, stemmer og skuespillere
    2. Filminfo skal kunne foldes sammen for at vise anmeldelserne der ligger bagved
    3. Brugeren skal kunne lave en ny anmeldelse
    4. Anmeldelsen er en form med titel, stjerne rating, og begrundelse
    5. Formen skal validere at alle felter er fyldt
    6. Når formen er godkendt tilføjes anmeldelsen til databasen
    7. Alle Anmeldelserne til filmen bliver hentet fra databasen af en -API-
    8. Hver anmeldelse står i forkortet form, med kun rating og titel i en liste
    9. Listen er sorteret efter ???, men brugerens egen anmeldelse står altid øverst
    10. Når brugeren vælger en anmeldelse, kan de se den brugere der skrev den og, og hvilke den har kommentarer til den
    11. Brugeren kan lægge kommentarer under alle anmeldelser

* 

![Figur 1, Startsiden, navbar - ikke Logget In](https://github.com/Dyerag/P3-Masterfag-Filmanmeldelse/blob/b9a97683647e81a7f11cfeb2c3a96435075f1662/Diagram/Film%20anmeldelse%20Mockup/Start%20Side.png)
_Figur 1_

![Figur 2, Startsiden, Navbar - Logget In](https://github.com/Dyerag/P3-Masterfag-Filmanmeldelse/blob/main/Diagram/Film%20anmeldelse%20Mockup/Start%20Side%20-%20Logged%20ind.png)
_Figur 2_

![Figur 3, Søgning](https://github.com/Dyerag/P3-Masterfag-Filmanmeldelse/blob/main/Diagram/Film%20anmeldelse%20Mockup/Film%20S%C3%B8gning.png)  
_Figur 3_

## Ikke-funktionelle krav

* Alt kommunikation mellem webapplikationen og databasen skal ske igennem en API.