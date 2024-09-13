1. **Navbar**
    1. Ligger i toppen af alle sider undtagen Log In og Ny Bruger
    2. Venstre side har en knap der fører til startsiden
    3. I midten af baren er der en søgebar
    4. Højreside har en Log In og Opret Bruger knap når man ikke er logget in. Se figur 1
    5. Hvis man er logget ind er Opret Bruger og Log In erstattet med brugerens navn og billede. Se figur 2
    6. Brugeren kan foldes ud til at vise Detaljer og Log Ud knappen. Se figur 2

2. **Startside**
    1. Det meste af siden bliver taget af en liste af tilfældige film, og to specielt udvalgte film der møder et tilfældigt krav. se figur 1
    2. Venstre side har links til de ti bedste film i hver genre. se figur 2
    3. Når en brugere er logget in, er der en ekstra række som viser de sidste film de anmeldte. Se figur 2

![Startsiden. navbar - ikke Logget In](https://github.com/Dyerag/P3-Masterfag-Filmanmeldelse/blob/b9a97683647e81a7f11cfeb2c3a96435075f1662/Diagram/Film%20anmeldelse%20Mockup/Start%20Side.png)
_Figur 1_

![Startsiden. Navbar - Logget In](https://github.com/Dyerag/P3-Masterfag-Filmanmeldelse/blob/main/Diagram/Film%20anmeldelse%20Mockup/Start%20Side%20-%20Logged%20ind.png)
_Figur 2_

3. **Log In**
    1. Log In Siden skal ha' en Loginform med felterne: Brugernavn og adgangskode.
    2. Man skal kunne gå til Opret Bruger siden
    3. Man skal kunne vende tilbage til forrige side
    4. Formen skal validere at den er fyldt før man kan sende den
    4. Når man førsøger at log in, skal programmet kalde på API'en, der tjekker databasen for om brugeren findes og om adgangskoden er korrekt
    5. Hvis log in forsøget er godkendt, skal man blive sendt til startsiden, og navbaren skal reflektere at man nu er logget in

4. **Ny Bruger**
    1. Der skal være en form med felterne: brugernavn, adgangskode, email og land
    2. Land skal være en dropdown liste man vælger fra
    3. Brugeren skal kunne vende tilbage til forrige side
    4. Formen Skal godkende at alle felter er fyldt før den kan submittes
    5. 
    