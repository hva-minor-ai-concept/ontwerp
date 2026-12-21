# Distributie van recepten via GitHub

Voorstel voor de manier waarop studenten de recepten en de startcode krijgen, en hoe wij als docenten het overzicht houden. Ter bespreking.

## Het voorstel in het kort

We maken één GitHub-organisatie voor de minor. Daarin staat per recept een repository die als template is ingesteld. Studenten maken van elke template een eigen kopie met de knop **Use this template**. Die kopie staat in hun eigen account, los van onze repo, en zet hun werk online via GitHub Pages.

Er zijn twee andere routes bekeken: forks en GitHub Classroom. Die staan verderop, met de voor- en nadelen.

## Hoe het werkt

### Aan onze kant

We maken een organisatie aan, bijvoorbeeld `minor-ai-hva`, met alle docenten als owner. Elke map in onze werkmap wordt een repo in die organisatie: `01-portfoliosite`, `03-gebarenschakelaar`, enzovoort. Bij elke repo zetten we in **Settings** het vinkje **Template repository** aan.

Een repo bevat het recept als `README.md` en de startcode, zoals `index.html` en `sketch.js`. De student leest het recept dus op dezelfde plek als waar die werkt.

### Aan de kant van de student

In week 1 maakt de student een GitHub-account. Daarna maakt die met **Use this template** het portfolio aan, met als naam precies `gebruikersnaam.github.io`. GitHub zet die repo vanzelf online op dat adres.

Elke experimentweek maakt de student opnieuw een kopie van de template van die week, met de naam uit het recept. Bijvoorbeeld `gebarenschakelaar`. Pages zet de student één keer aan. Het werk staat dan op `gebruikersnaam.github.io/gebarenschakelaar/`.

De student past daarna de README aan tot een eigen recept, met bij "Gebaseerd op" een link naar ons origineel. Na zes weken staan er zeven repo's in het account: het portfolio en zes experimenten. Zie `structuur-studentaccount.md` voor het volledige overzicht.

### Waarom templates

Een kopie uit een template heeft geen band met het origineel. Studenten zien geen sync-knop en geen meldingen over voor- of achterlopen. Ons origineel kunnen ze ook niet per ongeluk wijzigen. Voor studenten die nog nooit met GitHub hebben gewerkt, is een losse kopie het eenvoudigst.

Daarnaast bepaalt de student bij het aanmaken zelf de naam van de repo. Voor het portfolio is dat nodig, omdat de naam `gebruikersnaam.github.io` moet zijn. De repo's staan in het account van de student en blijven na de minor van de student.

## Hoe wij het overzicht houden

GitHub laat niet zien wie een template heeft gebruikt. Dat is het belangrijkste nadeel van deze route. We vangen het op met vaste namen en één lijst.

In week 1 leveren studenten hun GitHub-gebruikersnaam in op DLO. Omdat de repo-namen in de recepten vastliggen, kennen we daarna alle adressen:

| Wat | Adres |
|---|---|
| Portfolio | `https://gebruikersnaam.github.io` |
| Werk van een experiment | `https://gebruikersnaam.github.io/gebarenschakelaar/` |
| Recept van een experiment | `https://github.com/gebruikersnaam/gebarenschakelaar` |

Met die lijst maken we in de organisatie een overzichtspagina: per student een rij, per experiment een kolom, met links naar het werk en het recept. Een GitHub Action kan één keer per dag de datum van de laatste commit per repo ophalen en in de tabel zetten. Dan zien we welke studenten deze week nog niets hebben gecommit. Studenten merken daar niets van.

De vrijdaginlevering op DLO, met link en pdf, blijft het formele moment. De overzichtspagina is voor de begeleiding tussendoor.

## Wat we doen bij een fout in een template

Dit is de zwakke plek van templates. Een student die de template al heeft gebruikt, heeft een eigen kopie en krijgt onze correctie niet vanzelf.

We beperken het risico op drie manieren. We testen elke template volledig voordat de week begint, het liefst door een collega die het recept niet heeft geschreven. We scheiden in de startcode het deel dat studenten aanpassen van het deel dat ze laten staan, bijvoorbeeld `sketch.js` tegenover `startcode.js`. Bij een fout in het tweede deel is de instructie dan eenvoudig: "Vervang `startcode.js` door de nieuwe versie." Dat is één bestand kopiëren en plakken. En een correctie in de tekst van een recept melden we in de les of op DLO. Een tekstfout blokkeert meestal niemand.

## Alternatief 1: forks

Bij een fork maakt de student met de knop **Fork** een kopie die gekoppeld blijft aan onze repo.

Voordelen:

- Een correctie van ons kunnen studenten in één keer binnenhalen met **Sync fork**.
- In onze organisatie zien we per repo de lijst van alle forks. Het overzicht zit dan in GitHub zelf.
- Bovenaan elke studentrepo staat vanzelf "forked from", met een link naar ons origineel.

Nadelen:

- Een sync werkt alleen als de student de regels die wij corrigeren niet zelf heeft veranderd. Bij een conflict biedt GitHub in de webinterface de knop **Discard commits** aan. Die gooit het werk van de student weg. Voor deze doelgroep vinden we dat een reëel risico.
- De README, die de student herschrijft tot een eigen recept, botst vrijwel altijd. Correcties in de recepttekst moeten dus toch via DLO.
- Een fork heeft de naam van ons origineel. Voor het portfolio moet de student de repo daarna in Settings hernoemen naar `gebruikersnaam.github.io`. Dat is een extra stap waar het mis kan gaan.
- De meldingen "X commits ahead" en "X commits behind" en de sync-knop roepen vragen op bij studenten die net met GitHub beginnen.

Forks worden interessant als we verwachten vaak code te moeten corrigeren. Kiezen we later toch voor forks, dan moeten we het docentdeel en het studentdeel van de code strikt scheiden.

## Alternatief 2: GitHub Classroom

GitHub Classroom is gemaakt voor onderwijs. Wij maken per experiment een opdracht. Studenten accepteren die via een link, en Classroom maakt dan automatisch een repo per student aan in onze organisatie.

Voordelen:

- Een dashboard met alle studenten en hun repo's per opdracht. Dat geeft het meeste overzicht van de drie routes.
- Repo-namen en rechten regelt Classroom zelf. Studenten kunnen zich niet vergissen in de naam.
- Deadlines, een koppeling met een studentenlijst en eventueel automatische feedback zitten erin.

Nadelen:

- De repo's staan in onze organisatie. De websites staan dan op het adres van de organisatie, dus niet op `gebruikersnaam.github.io`.
- Daardoor valt het idee van één eigen domein per student weg. Het portfolio en de experimenten staan niet meer samen onder het adres van de student. Een API-sleutel die de student opslaat, werkt dan niet meer automatisch in alle experimenten.
- Na de minor staat het werk nog steeds in onze organisatie. Wil de student het portfolio blijven gebruiken, dan moet de repo worden overgezet.
- Classroom-repo's zijn standaard privé. GitHub Pages op privé-repo's vraagt een Education- of betaald abonnement voor de organisatie.
- Het is voor ons meer werk om op te zetten: een classroom, een studentenlijst en per experiment een opdracht.

Classroom past goed bij een cursus waarin wij de repo's beheren en beoordelen. Het past minder goed bij deze minor, omdat het portfolio juist van de student moet zijn.

## Vergelijking

| | Template | Fork | Classroom |
|---|---|---|---|
| Eenvoud voor de student | hoog | gemiddeld | hoog |
| Repo van de student | ja | ja | nee, van de organisatie |
| Eigen adres `gebruikersnaam.github.io` | ja | ja, na hernoemen | nee |
| Correcties in één keer doorvoeren | nee | ja, zolang er geen conflict is | beperkt |
| Overzicht voor docenten | via eigen lijst en overzichtspagina | via de forklijst in GitHub | via het dashboard |
| Opzetwerk voor docenten | laag | laag | hoger |

## Wat we nog moeten afspreken

- De naam van de organisatie, en wie er owner wordt.
- Wie de templates test voordat een week begint.
- Hoe we de gebruikersnamen verzamelen in week 1, en wie de overzichtspagina bouwt.
- Of studenten hun account met tweestapsverificatie als huiswerk voor de eerste lesdag aanmaken. GitHub verplicht tweestapsverificatie, en het instellen kost in de les veel tijd.
