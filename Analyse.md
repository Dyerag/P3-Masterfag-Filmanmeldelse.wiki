# Afgrænsning

Ting projektet SKAL indeholde:
1. Blazor (Razor)
2. SQL
3. CSS
4. HTML
5. C#

Det er det top nødvendige ting som opgaven siger vi skal have.

Ting vi har valgt at tilføje
* jwt Token

Vi tilføjede jwt Tokens, for at de dækker Sikkerheds kravet. Derfor er det høj prioritet at vi lærer det.

Vis der er tid tilbage kan vi tilføje:
* En API der henter data om film fra nettet, så vi ikke behøver hardcode det ind i databasen

---

# Tidsplan

```mermaid
gantt
    title Tidsplan Diagram
    dateFormat DD-MM-YY
    axisFormat %a %x
    excludes weekends

    section Analyse
    Tidsplan :14-08-24, 1d
    E/R Diagram :ER, 14-08-24, 1d
    Flowchart :14-08-24, 1d
    Usecases :use ,after ER, 1d
    Teknologier :tec ,after ER, 1d
    Mockup :mock, after tec, 3d
    SWOT analyse :after mock, 1d

    section Kravspecifikation
    Kravspecifikation :after mock, 1d

    section implementering
    Programmering: 14-08-24, 1w
    API: 14-08-24, 1w
    Realiseret Tidsplan: 14-08-24, 1w
    Database: 14-08-24, 1w

    section Fremlæggelse
    Fremlæggelse : 14-08-24, 1w
```