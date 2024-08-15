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
    title Tidsplan
    excludes weekends
    dateFormat DD-MM-YY
    axisFormat %a %d-%m
    tickInterval 1week
    weekday monday

    section Analyse
    Tidsplan       : TP, 14-08-24, 2d
    E/R Diagram    : ER, 15-08-24, 1d
    Flowchart      : 15-08-24, 1d
    Usecases       : 1d
    Teknologier    : tec, after ER, 1d
    Mockup         : mock, after tec, 3d
    SWOT analyse   : 1d
    analyse færdig : milestone, AnalyseMil, after mock, 0d

    section Kravspecifikation
    Kravspecifikation : krav, after AnalyseMil, 1d

    section Implementering
    Database                       : db, after krav, 5d
    API                            : API, after db, 5d
    Programmering - funktionalitet : prog-F, after API, 2w
    Programmering - GUI            : prog-G, after prog-F, 2w
    Realiseret Tidsplan            : after TP, 6w


    section Fremlæggelse
    Fremlæggelse : frem, after prog-G, 1w
```
