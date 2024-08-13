# Overordnet

Programmet vi har tænkt os at lave, er en filmanmeldelsens webapplikation. På siden kan brugere give film en  
rating, samt skrive, redigere, og slette anmeldelser. Muligvis vil man også kunne give en kommentar til anmeldelser.

Vi spurgte ChatGPT efter en liste forslag til hvad programmet kunne handle om, og endte med at gå med én af dem. Dog er det ikke garanteret at vi bruger alle punkter fra forslaget.  
[Her er et link til bilaget til ChatGPT]()

# Teknologier og Målpinde

* Den første målpind er den letteste, da det er kravet på brug af HTML og CSS og Razor. Brugeren tilgår programmet igennem et webapplikation. Webapp'en vil blive lavet i Blazor, hvor vi vil lave Razor filerne som holder C# koden programmet skal bruge. Det er også deri HTML og CSS filerne vil ligge.
* Fordi en person skal kunne bruge programmet, skal der naturligvis også være en GUI.
* Databasen kommer til at blive lavet af en kontekst i en Razor fil, og vil eksistere i form af MSSQL.