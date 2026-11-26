---
titel: <løsningens navn>
opdateret: ÅÅÅÅ-MM-DD
---

# <løsningens navn> — til I-sikkerhed

<Skabelon. Den kopieres ikke ordret: hvert afsnit udfyldes, og alt i vinkelparenteser
erstattes. Reglerne står i kontraktens `## Dokumentet til I-sikkerhed`. Kort:

- Beskriv opsætningen, ikke navnene. *Egen SQL Server*, *egen stak i Portainer*,
  *dedikeret tjenestebruger med læseadgang*. Aldrig et servernavn, databasenavn,
  brugernavn, en adresse eller en IP-adresse.
- Beskriv ikke svagheder. Fund står i `docs/securities/` og bliver i repoet.
- Står svaret ikke at finde, skrives *Ikke afklaret*, og det bliver et emne på BOARD.
  Gælder et afsnit ikke, skrives *Ikke relevant* og én linje om hvorfor.
- Dansk, almindeligt sprog, til en læser der kender informationssikkerhed, men ikke koden.

Slet denne blok, når dokumentet er udfyldt.>

Dokumentet beskriver løsningen til I-sikkerhed: hvad den gør, hvilke data den
rører, hvor den kører, og hvem der har adgang. Det beskriver opsætningen, ikke
navnene. Servere, databaser, brugere og adresser står ikke her; dem får I af
kontaktpersonen.

## Kort fortalt

<Tre til fem linjer. Hvad løsningen gør, for hvem, og hvad der sker hvis den ikke
kører en dag.>

## Ejer og kontakt

| | |
|---|---|
| Udviklet og driftet af | <enhed eller team, som det står i projektets dokument> |
| Kontaktperson | Den adresse der er sat som kontaktperson på løsningens stak. <Har løsningen en webflade med den fælles bundlinje, står adressen også nederst på hver side.> |
| Bruges af | <hvilke afdelinger eller grupper> |

## Data

| Data | Personoplysninger | Kommer fra | Gemmes | Slettes |
|---|---|---|---|---|
| <hvad, i almindelige ord> | <ingen, almindelige, følsomme eller CPR-nummer> | <hvilken slags system, eller brugerens indtastning> | <i løsningens egen database, kun i hukommelsen, i en fil> | <hvornår, og hvordan> |

<Under tabellen: hvem oplysningerne handler om — borgere, medarbejdere, andre — og
formålet med at løsningen har dem. Lovkrav fra projektets dokument nævnes her.>

## Systemer løsningen taler med

| System | Hvad løsningen gør | Hvordan den logger på |
|---|---|---|
| <hvad det er, fx *organisationens sagssystem* eller *egen SQL Server*> | <læser, skriver, eller begge; og hvad> | <dedikeret tjenestebruger, nøgle til et API, ingen> |

<Står der en tjenestebruger, så sig hvilke rettigheder den har, og at den kun
bruges af denne løsning.>

## Drift

- **Kører:** <fx *som container i en stak på organisationens Docker-vært, styret i Portainer*>
- **Kan nås fra:** <kun internt net, eller også udefra — og gennem hvad>
- **Kryptering på vejen:** <fx *HTTPS, afsluttet i proxyen foran løsningen*>
- **Hemmeligheder:** <hvor adgangskoder og nøgler ligger, fx *som indstillinger på
  stakken, ikke i koden og ikke i repoet*, og hvem der kan se dem>
- **Opdatering:** <hvordan en ny udgave kommer i drift, og hvem der gør det>

## Adgang

- **Brugerne logger på med:** <fx *organisationens fælles login foran løsningen*, eller
  *ingen login — løsningen har ingen brugerflade*>
- **Hvem har adgang:** <hvilke grupper, og hvordan man får og mister adgang>
- **Roller i løsningen:** <må alle det samme, eller er der fx læsere og redaktører>
- **Administrativ adgang:** <hvem kan ændre stakken, indstillingerne og databasen>

## Logning

- **Hvad logges:** <fx *fejl og hvornår løsningen kører; ingen personoplysninger*>
- **Hvor:** <fx *containerens log på Docker-værten*>
- **Hvor længe:** <eller *Ikke afklaret*>
- **Adgangslog i proxyen:** <slået til eller fra, og hvorfor>

## Backup og gendannelse

- **Hvad tages der backup af, og af hvem:** <fx *databasen, af driften af SQL Server*>
- **Hvis løsningen er væk:** <hvad skal genskabes, og hvad kan bygges igen fra koden>

## Sårbarheder

- **Overvågning:** <fx *stakkens kontaktperson får en ugentlig rapport om kendte
  sårbarheder i løsningens container*>
- **Afhængigheder:** <hvordan pakker og grundimage holdes opdateret>

## Sikkerhedsgennemgange

| Dato | Hvad blev gennemgået |
|---|---|
| ÅÅÅÅ-MM-DD | <omfang, fx *udgave 1.2.0 før udrulning*> |

<Kun dato og omfang. Hvad gennemgangen fandt, står ikke her.>
