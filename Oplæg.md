# Overordnet

Programmet vi har tænkt os at lave, er en filmanmeldelsens webapplikation. På siden kan brugere give film en  
rating, samt skrive, redigere, og slette anmeldelser. Muligvis vil man også kunne give en kommentar til anmeldelser.

Vi spurgte ChatGPT efter en liste forslag til hvad programmet kunne handle om, og endte med at gå med én af dem. Dog er det ikke garanteret at vi bruger alle punkter fra forslaget.  
[Her er et link til bilaget til ChatGPT](https://github.com/Dyerag/P3-Masterfag-Filmanmeldelse/blob/main/bilag/chatGPT.PNG)

# Teknologier og Målpinde

* Den første målpind er den letteste, da det er kravet på brug af HTML og CSS og Razor. Brugeren tilgår programmet igennem en webapplikation. Webapp'en vil blive lavet i Blazor, hvor Razor HTML og CSS bruges.
* En API vil blive brugt til at kommunikere mellem program og database, og vil være  i sit eget C# program.
* Fordi en person skal kunne bruge programmet, skal der naturligvis også være en GUI.
* Databasen kommer til at blive lavet af en kontekst i en Razor fil, og vil eksistere i form af MSSQL.
* Til sikkerheden har vi umiddelbart tænkt os at prøve jwt tokens, men der er ingen garanti for at det er hvad vi bruger i sidste ende, for det er noget nyt.