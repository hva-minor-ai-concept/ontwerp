# Structuur van een studentaccount na zes experimenten

Dit overzicht laat zien hoe het GitHub-account van een student eruitziet aan het eind van week 6, vlak voor de midterm. Als voorbeeld nemen we een student met de gebruikersnaam `annadevries`.

De namen van de experimenten zijn werktitels. Alleen de portfoliosite en de gebarenschakelaar zijn al als recept uitgewerkt. De volgorde ligt nog niet vast.

## Het principe

Elke student heeft één portfoliorepo en per experiment één eigen repo. Alle repo's komen voort uit een template van de docenten, via **Use this template**. Er zijn geen forks, en studenten hoeven nooit iets te synchroniseren.

De portfoliorepo heet `annadevries.github.io` en staat online op het hoofdadres. Elke experimentrepo staat online als submap van dat adres. De portfoliosite linkt naar alle experimenten.

## Het account

```
github.com/annadevries
│
├── annadevries.github.io        ← portfolio (week 1)
├── ai-kunstwerk                 ← experiment 1: kickoff, AI-kunstwerk
├── generatief                   ← experiment 2: genereren
├── gebarenschakelaar            ← experiment 3: classificeren
├── aanbevelen                   ← experiment 4: recommender
├── voorspellen                  ← experiment 5: voorspellen
└── clusteren                    ← experiment 6: clusteren
```

## De websites

| Repo | Website | Gemaakt uit template |
|---|---|---|
| `annadevries.github.io` | `https://annadevries.github.io` | `01-portfoliosite` |
| `ai-kunstwerk` | `https://annadevries.github.io/ai-kunstwerk/` | nog te maken |
| `generatief` | `https://annadevries.github.io/generatief/` | nog te maken |
| `gebarenschakelaar` | `https://annadevries.github.io/gebarenschakelaar/` | `03-gebarenschakelaar` |
| `aanbevelen` | `https://annadevries.github.io/aanbevelen/` | nog te maken |
| `voorspellen` | `https://annadevries.github.io/voorspellen/` | nog te maken |
| `clusteren` | `https://annadevries.github.io/clusteren/` | nog te maken |

De portfoliosite werkt vanzelf. Bij elke experimentrepo zet de student GitHub Pages één keer aan, via **Settings** → **Pages** → Branch `main`. Dat staat in stap 1 van elk experimentrecept.

## Wat er in een experimentrepo zit

Elke experimentrepo heeft dezelfde opbouw:

```
gebarenschakelaar/
├── README.md      ← het recept: eerst dat van de docenten, daarna aangepast tot het eigen recept
├── index.html     ← de pagina met het werk
├── sketch.js      ← de code die de student aanpast of laat vibecoden
├── style.css      ← opmaak
└── ...            ← eigen bestanden: beelden, data, een gif van het resultaat
```

De README begint als het docentrecept. In de loop van de week past de student die aan tot een eigen recept. Bij "Gebaseerd op" staat een link naar het origineel. De commitgeschiedenis laat zien wat de student heeft veranderd.

## Hoe de portfoliosite eruitziet

```
annadevries.github.io/
├── README.md      ← het recept van de portfoliosite, later eventueel het eigen recept
├── index.html     ← de portfoliopagina met een blok per experiment
└── foto.jpg       ← optioneel
```

Op de portfoliopagina staat per experiment een blok met een titel, één zin over het werk, een link naar de werkende pagina en een link naar het recept op GitHub. Na week 6 staan er zes blokken. Studenten voegen elke week een blok toe door de AI-chat te vragen het bestand aan te vullen.

## Gedeelde sleutel voor de LLM-proxy

Alle websites van een student staan op hetzelfde domein, `annadevries.github.io`. Een API-sleutel voor llmproxy.hva.nl die de student één keer invoert, staat daardoor in de localStorage van dat domein. Elk experiment dat een taalmodel gebruikt, kan die sleutel uitlezen. De sleutel staat nooit in een repo.

Dat betekent ook dat elke pagina van de student bij de sleutel kan, ook een pagina met gekopieerde code van elders. Met een klein budget per sleutel is dat een acceptabel risico.

## Wat de docent ziet

| Wanneer | Waar | Wat |
|---|---|---|
| Elke vrijdag | DLO | link naar de experimentpagina en een pdf van die pagina |
| Elke vrijdag | GitHub | de README van de experimentrepo, met het eigen recept |
| Midterm | `annadevries.github.io` | het portfolio met zes experimenten |
| Midterm | GitHub, per repo | de commitgeschiedenis als bewijs van eigen werk |
| Kennisparade | alle repo's samen | het receptenboek: zes eigen recepten, elk na te maken |

Het logboek staat niet in GitHub. Dat is privé en blijft in een eigen map van de student.

## Waar de docenten hun materiaal hebben

Aan de kant van de docenten staat één map per recept, zoals deze map nu is opgezet:

```
Minor AI/
├── 01-portfoliosite/
├── 03-gebarenschakelaar/
└── ...
```

Op GitHub wordt elke map een eigen template-repository, bijvoorbeeld in een organisatie voor de minor. Een correctie halverwege de week komt alleen terecht bij studenten die de template daarna nog gebruiken. Wie al een kopie heeft, moet de wijziging zelf overnemen. Houd correcties in templates daarom klein, en meld ze ook in de les of op DLO.
