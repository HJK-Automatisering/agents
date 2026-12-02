---
nummer: task-0032
titel: Rollerne laver for meget, og det er svært at se hvem der gør hvad
status: afsluttet
kilde: interview
oprettet: 2026-12-02
---

# task-0032 — Rollerne laver for meget, og det er svært at se hvem der gør hvad

## Hvad og hvorfor

En udvikler der bruger rollerne, har sagt fem ting: AI'en danner for meget kode, alle løsninger
vokser sig store, også når man beder om noget simpelt, han mister overblikket over hvad der sker
og hvad der er bygget, han kan ikke se hvilken rolle der gør hvad, og dokumentationen er ikke
skrevet til mennesker.

Årsagen ligger i reglerne, ikke i modellen: én rute for alt, et gulv under opgavens størrelse men
intet loft, en fast pris på et dusin filer før første linje kode, sidetjek der skaber emner ingen
har bedt om, rapporter hvor hvert punkt bliver arbejde, og en kontrakt på 9.000 ord hvor
driftsreglerne drukner kernen. Mennesket ser heller ikke hvad developer byggede, eller hvorfor.

Planen er gennemgået rolle for rolle med mennesket og låst. Den står herunder, så den overlever
tråden.

## Færdig når

### Fase 1 — kernen

- [x] Kontrakten er én fil i to dele: kernen først, driftsreglerne samlet i en anden del under en
      overskrift der siger hvornår de gælder
- [x] Grundprincipperne siger *developer skriver koden, tester skriver testene* og *planen er
      godkendelsen*
- [x] Det lille spor, samling i bunker, planen før developer, linjen før og efter hver agent,
      opsummeringen efter developer og gennemgangen på forlangende står i kontrakten og i architect
- [x] Gulvet under opgavens størrelse er fjernet
- [x] Beslutningsloggen får kun valg der ændrer løsningen. Et afvist fund begrundes i rapporten. Én
      afgørelse kan dække flere punkter i en rapport, når hvert punkt nævnes ved nummer
- [x] Bundlinjens regler står i designstandardens `design.md`, og kontrakten henviser dertil
- [x] architect er skrevet om efter beslutningerne nedenfor
- [x] developer og tester er skrevet om efter beslutningerne nedenfor

### Fase 2 — kickoff

- [x] kickoff er skrevet om efter beslutningerne nedenfor, og hooken passer med at mapperne
      oprettes efter behov

### Fase 3 — rapportrollerne

- [x] reviewer, security, debugger, scout og status er skrevet om efter beslutningerne nedenfor

### Fase 4 — hjælpekaldene

- [x] mockup, update, workflow og design er skrevet om efter beslutningerne nedenfor

### Fase 5 — dokumentation til mennesker

- [x] `README.md` er skrevet om: hej, installér, opdatér (kun den centralt leverede udgave), og
      sådan fungerer det — rollerne forklaret enkelt, afvigelser forklaret tydeligt med et eksempel
- [x] `GUIDE.md` og `OPSAETNING.md` er fjernet, og intet uden for historikken henviser til dem
- [x] `PORTAINER.md` nævner `TEAM_NAME` ved variablerne
- [x] `PLUGIN.md` og repoets `CLAUDE.md` passer med det nye plugin

### Afprøvning

- [x] Hver fase er prøvet på en ikke-udgivet kopi med én lille og én stor opgave: antal filer der
      oprettes, og hvor lang tid det tager
- [x] Repoets kontrol er grøn, bortset fra de ventede advarsler om stempler
- [x] Intet versionsnummer eller stempel er bumpet på grenen — bumpet sker på release-2.0.0

## Sådan bygger vi det

### På tværs

- **Det lille spor.** En lille ting får en kort opgavefil og går gennem developer, uden interview ud
  over ét spørgsmål. Mennesket afgør om noget er lille; architect foreslår ud fra tre spørgsmål:
  skal det i drift, rører det rigtige data, skal andre bygge videre på det.
- **Samling i bunker.** Én opgave pr. sammenhængende leverance. architect foreslår, mennesket siger
  ja eller nej. Loftet er at *Færdig når* kan vurderes i én læsning — intet tal. Ændringer i et
  system i drift og dele der udrulles hver for sig samles ikke.
- **Planen før developer:** bygger, rører ikke, og antal punkter i *Færdig når*. Ét ja. Planen står
  også i opgavefilen. Ved en stor opgave er den det sidste i interviewet. developer er ikke bundet
  af en liste over hvad den må røre, men respekterer *Rører ikke*.
- **Én linje** når en agent sendes af sted, og én når den er tilbage.
- **Opsummeringen efter developer:** hvad, hvorfor, ikke lavet, omfang i filer og linjer (architect
  måler selv med git), sådan prøver man det, og hvad mennesket skal tage stilling til.
- **Gennemgang på forlangende.** architect forklarer det byggede ud fra grenens forskel, på dansk,
  så dybt mennesket vil. Den ændrer intet. En opgave genåbnes stadig aldrig; rettelser er en ny
  opgave.
- **Beslutningsloggen** får kun valg der ændrer løsningen. Et nej til en mulighed skrives der, og
  så nævnes muligheden ikke igen.
- **Rapporter:** et afvist fund begrundes i rapporten. Én afgørelse kan dække flere punkter, når
  hvert nævnes ved nummer.
- **Tests:** kun når *Færdig når* beder om det. tester skriver al testkode, på samme gren efter
  developer. Fejler en test, går opgaven tilbage til developer — højst to runder, så et spørgsmål
  til mennesket. architect sender tester af sted; developer kan ikke.
- **Tilpasning til et projekt** sker i afsnittet *Projektspecifikke afvigelser* i projektets
  `AGENTS.md`. Ingen lokale roller.

### Rolle for rolle

| Rolle | Ændringer |
|---|---|
| architect | Læser kun BOARD, `CLAUDE.md` og loggen. Sidetjekkene flyttes til status. *Tjek BOARD* og *tjek hele projektet* — det sidste sender status af sted. Formen med for og imod kun ved reelle valg. README og dokumentet til I-sikkerhed rettes kun når opgaven rammer dem, og foreslås når noget kan køre og når drift nærmer sig. Opgaveskabelonen har tre faste felter: Hvad og hvorfor, Færdig når, Rører ikke. Foreslår tests i planen når en fejl koster noget, og reviewer når omfanget er ude af proportion med *Færdig når*. Trådskiftet på tre linjer. Git-gaten og versionsnumrene beholder reglerne, men teksten halveres. Mål: omkring 1.200 ord |
| developer | Den simpleste løsning der opfylder *Færdig når*, med eksempler på hvad der er for meget. Respekterer *Rører ikke*; må den derind, står det under *Uklart*. Nyt afsnit i noterne: *Valg undervejs*. Returen får linjen *Bygget*. Skriver ingen tests |
| tester | Skriver al testkode, men kun når *Færdig når* beder om det. To jobs: tests til en opgave, og sammenhængen på tværs med en rapport. Huller i dækningen meldes kun hvor en fejl koster noget, samlet i ét fund; resten under *Hvad blev ikke prøvet* |
| kickoff | Omkring otte filer i stedet for tolv. README og dokumentet til I-sikkerhed venter. Mapper oprettes når de bruges. Én commit. Formen med for og imod kun ved reelle valg. Kort interview til et lille projekt. Færdig når den første leverance fra ende til anden kan navngives. `projekt.md` får seks afsnit: prosateksten ordret, hvad vi bygger, for hvem, ikke-mål, stak med begrundelse, kommandoer. De gamle åbne punkter flyttes til update |
| reviewer | Spørger *hvad kan fjernes eller forenkles, uden at Færdig når holder op med at holde?* Fund i tre grupper: fjern, forenkl, adfærd. Konkret erstatning bevares. Tjekkene mod kontrakten flyttes til security |
| security | To dele: *Sikkerhed* og *Klar til drift*. Den sidste overtager designstandard, bundlinje, cache og netværk, og har dokumentet til I-sikkerhed og kontaktpersonen. *Uhensigtsmæssigheder* fjernes. Logiske fejl kun ved konsekvens for sikkerhed eller data |
| debugger | Kun når årsagen er ukendt. Ét punkt til afgørelse: rettelsen. *Hvorfor blev det ikke fanget* og *Forebyggelse* bliver én linje |
| scout | Kan kaldes når som helst, også på egen løsning. Kortet erstattes helt hver gang. Første del til et menneske. *Ikke undersøgt* er kun til orientering. Model: `sonnet` |
| status | Overtager sidetjekkene: *Mangler i projektet* (kontraktens krav) og *Muligheder* (designstandard og docker-publish, én gang pr. projekt). Fund bliver kun emner hvis mennesket beder om det. Læser loggen for et nej. Kun sektioner med indhold, undtagen *Venter på dig* og *Afstand til drift*. Viser kortets alder. Model: `sonnet` |
| mockup | Uændret, bortset fra kortere tekst om git |
| update | Overtager de gamle åbne punkter fra kickoff. Rapporten siger tydeligt hvad der ændrer sig i måden der arbejdes på |
| workflow | Tilbuddet kommer fra status. Forudsætningerne bliver ét samlet emne, med menneskets trin markeret |
| design | Tilbuddet kommer fra status. Ét samlet emne på BOARD |

### Udgivelse

Én samlet udgivelse til sidst. Forslaget er 2.0.0, `kontrakt-version` 32 og et bump af
`design-version`, fordi bundlinjens regler flytter ind i standarden. `skabelon-version` bumpes ikke.
Alle bump er menneskets beslutning og sker først når det siger til.

## Hvad vi ikke rører

- Workflow-skabelonerne og deres dokument i `plugins/agents/skills/workflow/docker-publish.md`
- Designstandardens udseende, komponenter og farvepar — kun bundlinjens regler flytter ind
- `AUTHENTIK.md` og `NGINX-PROXY-MANAGER.md`
- Bundlinjens seks krav — de flytter, men ændres ikke
- Repoets egen `AGENTS.md` i roden. Den hentes med `/agents:update` efter udgivelsen

## Afhænger af

intet

## Beslutninger

- BESLUTTET: Kontrakten forbliver én fil — de fleste projekter kører som en stak med en webflade og
  ville læse tillæg alligevel. Afvist: tillæg i egne filer. Måles igen efter afprøvningen
- BESLUTTET: Gennemgang på forlangende genåbner ikke en opgave — mennesket er ikke sikker på at
  opgaven gennemgås. Afvist: at sende developer tilbage på samme opgave efter en gennemgang
- BESLUTTET: tester skriver al testkode — tests skrives af én der vil have koden til at knække.
  Afvist: at developer skriver unit tests tæt på sin egen kode
- BESLUTTET: developer er ikke bundet af en liste over områder den må røre — det mennesket savner,
  er at se hvad der blev bygget og hvorfor. Afvist: binding til *Rører*
- BESLUTTET: Bundlinjens regler følger designstandarden — de gælder kun projekter med standarden.
  Afvist: at de bliver i kontrakten

## Åbne punkter

## Indvendinger

---

## Developers noter

<Alt over denne overskrift ejes af architect. Alt herunder skrives kun af
developer, som aldrig retter i definitionen ovenfor.>

### Hvad er lavet

Fase 1–5, én commit pr. fase. Afprøvet 2026-12-02 på en ikke-udgivet kopi
(`agents-preview`) med `claude -p`, én tur ad gangen:

| | Lille: ordtæller til eget brug | Stor: udlånsapp bag Authentik |
|---|---|---|
| kickoff | 2 spørgsmål, ca. 3 min, 8 filer, 1 emne på BOARD | 6 spørgsmål, ca. 4 min plus skrivning, 9 filer, 12 emner |
| architect til plan | 2 spørgsmål, ca. 2 min, opgave på 8 punkter, ingen tests | 4 spørgsmål, ca. 4 min, opgave på 22 punkter, tests |
| developer | 1 fil, 68 linjer, gren og commit | 10 filer, 1.131 linjer, gren og commit |

Rettet undervejs: kickoff kopierer kontrakten med en filkopi og stopper hvis det
ikke kan; BOARD får kun den første leverance og det mennesket har nævnt;
architect henviser til et afsnit i kontraktens del 2 i stedet for at skrive
reglerne af; architect afgør detaljer selv; alle agenter har `PowerShell` ved
siden af `Bash`.

### Hvad er ikke lavet, og hvorfor

- `tester` er afprøvet i det store projekt efter at testkørslen fik fri
  PowerShell: 26 tests, alle grønne, committet på opgavens gren. Det kræver at
  hele PowerShell-værktøjet er tilladt; et mønster som
  `PowerShell(.venv\Scripts\python.exe *)` matcher ikke. Brugere der kører
  rollerne uden at sidde ved tilladelsesprompten, møder det samme.
- Henvisningen til kontraktens afsnit i *Færdig når* er set virke i en ny
  architect-session. Udvidelsen til workflow-dokumenternes regler er ikke kørt
  igen.
- Afprøvningen fandt også at developer forsøgte `Stop-Process -Name python`.
  Kontrakten forbyder det nu.

### Uklart

- Om beslutningsloggen skal have opgavens egne `BESLUTTET`-valg, når de også
  står i opgaven. architect skrev dem begge steder i det lille projekt.
