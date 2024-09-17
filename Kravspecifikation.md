## Introduktion
Vi har fået til opgave at lave en webapplikation der indeholder HTML, CSS og Razor. Udover de tre, skal webapplikationen også ha' en GUI. Opgaven kræver også at vi laver en database der kan administreres, og en API der lader applikationen og databasen snakke sammen.  
Vi har valgt at lave en program der lader brugere læse og skrive filmanmeldelser, der gemmes på databasen.

## Funktionelle krav
* Alt kommunikation mellem webapplikationen og databasen skal ske igennem en API.

* Næsten alle sider skal have en Navbar
    1. Kun Login og Opret Bruger skal ikke ha' en navbar
    2. Navbaren skal kunne fører tilbage til startsiden
    3. baren skal have en søgebar
    4. Baren skal have enten en Login og Opret Bruger knap hvis man ikke er logget in, eller Brugernavn samt billede hvis man er logget in. Se figur 1 og 2
    5. Brugerens navn og billede bliver hentet fra databasen
    6. Brugeren kan foldes ud til at vise detaljer og log ud. Se figur 2

* Startsiden er default siden
    1. Det meste af siden skal være optaget af en liste af tilfældige film, og to specielt udvalgte film der møder et tilfældigt krav. se figur 1
    2. Siden skal have en liste af genre. For hver genre skal der være et link der fører til en liste med de ti bedste film. se figur 2
    3. Når en bruger er logget in, skal der være en ekstra række som viser en håndfuld af de sidste film de anmeldte. Se figur 2

* Loginsiden skal tilgås fra navbaren
    1. Login Siden skal ha' en Loginform med felterne: Brugernavn og adgangskode.
    2. Man skal kunne gå til Opret Bruger siden
    3. Man skal kunne vende tilbage til forrige side
    4. Formen skal validere at den er fyldt før den sendes
    5. efter validering, skal databasen tjekkes 0for om brugeren findes og om adgangskoden er korrekt
    6. Hvis login forsøget er godkendt, skal man sendes tilbage til den seneste side man var på der ikke var Opret Bruger eller Login

* Opret Bruger side
    1. Tilgås fra navbaren
    2. Der skal være en form med felterne: brugernavn, adgangskode, email og land
    3. Land skal være en dropdown liste man vælger fra
    4. Brugeren skal kunne vende tilbage til forrige side
    5. Formen Skal godkende at alle felter er fyldt før den kan submittes
    6. Når formen er submittet, bliver databasen tjekket for om brugernavnet er i brug
    7. Hvis brugernavnet er i brug, skal et nyt angives
    8. Hvis brugernavnet ikke er i brug, bliver den nye bruger gemt i databasen
    9. Efter oprettelse skal brugeren logges in
    10. Efter oprettelse skal applikationen vende tilbage til den sidste side man var på, som ikke er Opret Bruger eller Login

* Brugerside
    1. Brugeren kan se info om sin egen eller andres konto
    2. Indeholder følgene brugerdata: brugernavn, profil billede, land, oprettelsesdato, antal anmeldelser, favorit film, favorit genre og en liste af alle anmeldte film
    3. Brugeren kan tilgå sin egen ved at trykke på Detaljer under bruger i navbar
    4. Brugeren kan tilgå andres detaljer ved at trykke på deres bruger der kan findes under filmanmeldelser, eller søges efter
    5. Brugerdata hentes fra databasen
    6. Profil billede kan ændres her

* Søgning
    1. Delt op i 2 dele: Film og bruger
    2. Siden skal have 2 knapper der lader brugeren springe til toppen af film- eller brugerdelen. Se figur 3
    3. Filmdelen viser de film der passer søgningen med deres plakat og navn
    4. Brugerdelen viser matchene brugers billede og navn
    5. Alle film og brugere der ligner hvad der blev søgt hentes fra databasen

* Filmside 
    1. Siden består af to dele: info og anmeldelser
    2. Filminfo og filmanmeldelser hentes fra databasen
    3. Siden skal altid vise følgene filmdata: navn, plakat, gennemsnitlige stjerne rating, rating fordeling, antal anmeldelser
    4. Info viser mere filmdata: Synopse, udgivelsesdato, genre, spilletid, aldersgrænse, instruktør, producer, stemmer og skuespillere
    5. Info skal kunne foldes sammen for at vise anmeldelser
    6. Brugeren skal kunne lave en ny anmeldelse
    7. Anmeldelsen er en form med titel, stjerne rating, og begrundelse
    8. Formen skal validere at alle felter er fyldt
    9. Når formen er godkendt tilføjes anmeldelsen til databasen
    10. Hver anmeldelse står i forkortet form, med kun rating og titel i en liste
    11. Brugerens egen anmeldelse står altid øverst
    12. Når brugeren vælger en anmeldelse, kan de se den bruger der skrev den, titel, rating, begrundelse og brugerkommentarer til anmeldelsen
    13. Brugeren kan lægge flere kommentarer under alle anmeldelser

![Figur 1, Startsiden, navbar - ikke Logget In](https://github.com/Dyerag/P3-Masterfag-Filmanmeldelse/blob/b9a97683647e81a7f11cfeb2c3a96435075f1662/Diagram/Film%20anmeldelse%20Mockup/Start%20Side.png)
_Figur 1_

![Figur 2, Startsiden, Navbar - Logget In](https://github.com/Dyerag/P3-Masterfag-Filmanmeldelse/blob/main/Diagram/Film%20anmeldelse%20Mockup/Start%20Side%20-%20Logged%20ind.png)
_Figur 2_

![Figur 3, Søgning](https://github.com/Dyerag/P3-Masterfag-Filmanmeldelse/blob/main/Diagram/Film%20anmeldelse%20Mockup/Film%20S%C3%B8gning.png)  
_Figur 3_

## Ikke-funktionelle krav

