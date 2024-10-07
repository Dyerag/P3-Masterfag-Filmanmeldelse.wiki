# Realiseret Tidsplan
Den realiserede tidsplan viser hvor lang tid punkterne faktisk tog. Denne tidsplan bliver sammenlignet med den anslåede tidsplan tilbage fra Analyse fasen.

```mermaid
gantt
    title Analyse Tidsplan
    dateFormat DD-MM-YY
    axisFormat %a %d-%m-%y
    tickInterval 1week
    excludes weekends
    weekday monday

    section Analyse
    Tidsplan       : TP, 14-08-24, 2d
    E/R Diagram    : ER, 15-08-24, 1d
    Flowchart      : 15-08-24, 1d
    Usecases       : 1d
    SWOT analyse   : Swot, after ER, 1d
    Mockup         : mock, after Swot, 3d
    Teknologier    : 1d

    section Kravspecifikation
    Kravspecifikation : after mock, 1d

    section Implementering
    Database                       : 5d
    API                            : 5d
    Programmering - funktionalitet : 2w
    Programmering - GUI            : 2w
    Realiseret Tidsplan            : after TP, 43d
```

```mermaid
gantt
    title Realiseret Tidsplan
    dateFormat DD-MM-YY
    axisFormat %a %d-%m-%y
    tickInterval 1week
    excludes weekends 28-08-24 29-08-24 30-08-24 11-09-24
    weekday monday

    section Analyse
    Tidsplan       : TP, 14-08-24, 3d
    E/R Diagram    : ER, 15-08-24, 1d
    Flowchart      : 15-08-24, 1d
    Usecases       : 1d
    SWOT analyse   : 16-08-24, 3d
    Mockup         : 20-08-24, 11d
    Teknologier    : 09-09-24, 2d

    section Kravspecifikation
    Kravspecifikation : 12-09-24, 4d

    section Implementering
    Database                       : 17-09-24, 15d
    API                            : 07-10-24, 7d
    Programmering - funktionalitet : 
    Programmering - GUI            : 
    Realiseret Tidsplan            : after TP
```