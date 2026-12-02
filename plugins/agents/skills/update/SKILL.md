---
description: "Bringer projektets kopier fra plugin'et ajour: AGENTS.md, de workflows der er lagt ind, og designstandarden i docs/design/. Bevarer projektets afvigelser og dets egne indstillinger. Brug når hooken siger at noget er bagud, eller efter en plugin-opdatering."
disable-model-invocation: true
---

# update

Projektet har **kopier** fra plugin'et. De følger ikke med når plugin'et opdateres, og du er den eneste vej tilbage. Der er tre slags:

| Kopi | Lagt ind af | Bærer versionen |
|---|---|---|
| `AGENTS.md` i projektets rod | `kickoff` | `kontrakt-version` i frontmatter |
| Et workflow i `.github/workflows/` med sit dokument i `docs/workflows/` | `workflow` | `skabelon-version` i dokumentets frontmatter |
| Designstandarden: tre filer i `docs/design/` | `design` | `design-version` i frontmatter i `docs/design/design.md` |

Du rører kun de filer. Tag kontrakten først, så workflows, og designstandarden til sidst — hver del kan være ajour, og så siger du det og stopper med netop den del.

## Find plugin'ets filer

Kontrakten ligger i søsterskillen `kickoff`, i samme plugin: filen `AGENTS.md` i dens mappe. Fra denne mappe er den `../kickoff/AGENTS.md`.

Workflow-dokumenterne ligger i søsterskillen `workflow`: hver `.md`-fil i dens mappe undtagen `SKILL.md`. Fra denne mappe er det `../workflow/*.md`.

Designstandarden ligger i søsterskillen `design`, fra denne mappe `../design/`. Hvilke tre filer det er, og hvor hver af dem skal hen i projektet, står i tabellen i `../design/SKILL.md`. Læs dem dér; skriv dem ikke af herfra.

Kan du ikke finde dem ad den vej, så søg efter `*/skills/kickoff/AGENTS.md`, `*/skills/workflow/*.md` og `*/skills/design/SKILL.md` under plugin-mappen. **Gæt ikke på indholdet, og skriv det ikke selv** — findes en fil ikke, siger du det og springer den del over.

## Del 1 — kontrakten

### 1. Sammenlign versionerne

Begge filer har `kontrakt-version` i frontmatter. Mangler projektets, er den version 1 — fra før versionsstemplet fandtes.

**Der skrives kun når plugin'ets version er højere end projektets.** Er de ens, eller er plugin'ets lavere, rører du ikke filen. Sig hvilke to versioner du så, og at kontrakten derfor bliver stående, og gå videre til del 2.

At plugin'ets kontrakt er ældre end projektets, er ikke en fejl i projektet. Projektets kopi kan være lagt ind fra en nyere udgave end den der er installeret nu. Du ruller den ikke tilbage, og det standser ikke del 2 — workflows bærer deres eget stempel og sammenlignes hver for sig.

### 2. Tag projektets afvigelser til side

Findes afsnittet `## Projektspecifikke afvigelser` i projektets fil, **skal dets indhold bevares ordret.** Det er projektets egne beslutninger, og de findes ikke andre steder.

Er der ingen afvigelser, eller er afsnittet tomt, er der intet at bevare.

### 3. Læs de projektspecifikke ændringer der *ikke* står i afvigelsesafsnittet

Sammenlign de to filer afsnit for afsnit. Har nogen ændret den generelle tekst i projektets kopi — en regel formuleret om, et punkt tilføjet, en linje slettet — så **stop og vis det.**

Det er ikke en afvigelse; det er en utilsigtet ændring, eller en afvigelse nogen har skrevet det forkerte sted. Spørg om den skal med over i afvigelsesafsnittet, eller kasseres. Ét spørgsmål ad gangen.

Overskriv den ikke i tavshed. Nogen kan have haft en grund.

### 4. Tjek om strukturen passer til den nye kontrakt

Kontrakten beskriver hvilke mapper der findes under `docs/`. Ændrer den sig, kan projektet stå med en kontrakt der beskriver en struktur det ikke har — og så peger hver rolle på filer der ikke findes.

**Kig efter mapper projektet har, som den nye kontrakt ikke nævner.** De bærer indhold nogen har skrevet.

Det modsatte er ikke en forskel. Hver mappe under `docs/` oprettes af den rolle der først skriver i den, og `README.md` og `docs/sikkerhed.md` skrives når projektet er nået dertil. At noget den nye kontrakt nævner, ikke findes, betyder kun at det ikke er brugt endnu. Du opretter det ikke.

Er der forskel, **stop før du skriver.** Vis den i almindeligt dansk: hvilke mapper hedder noget andet nu, hvor mange filer der ligger i de gamle, og hvad der sker hvis de bliver liggende.

**Du flytter ikke filerne.** En omdøbning af `docs/`-strukturen er en ændring af projektets historik og af hvad hver fil hedder — den træffes af mennesket, ikke som et trin i en opdatering. Der er tre veje, og du lægger dem frem uden at vælge:

- Filerne flyttes og omdøbes til den nye struktur.
- Projektet bliver på den gamle kontrakt indtil igangværende arbejde er i drift.
- Den gamle struktur skrives ind under `## Projektspecifikke afvigelser` som en bevidst afvigelse.

Er der ingen forskel, går du videre uden at nævne det.

### 5. Erstat

Skriv plugin'ets kontrakt til projektets `AGENTS.md`, og indsæt de bevarede afvigelser i `## Projektspecifikke afvigelser`.

### 6. Et gammelt `## Åbne punkter`

Gør det også når kontrakten var ajour. Ældre projektdokumenter har et afsnit `## Åbne punkter` i `docs/projekt.md`, med linjer på formen `ÅBENT: <spørgsmål>`. Afsnittet er udgået: åbent arbejde står på BOARD, og et svar står i beslutningsloggen eller i en opgave.

Findes det, går du det igennem med mennesket, ét punkt ad gangen. Hvert punkt får én af tre:

- **Afgjort undervejs** — svaret står i loggen eller i en afsluttet opgave. Sig hvor, og stryg punktet.
- **Åbent, og det blokerer** — spørg, og skriv svaret i beslutningsloggen.
- **Åbent, men det blokerer ikke** — skriv det som et emne under `## Kommende` på `docs/BOARD.md`, formuleret som det der skal gøres.

Slet afsnittet, når hvert punkt har fået én af de tre.

## Del 2 — workflows

Gør det i denne rækkefølge, ét workflow ad gangen.

### 1. Find ud af hvad der er lagt ind

For hvert af plugin'ets workflow-dokumenter: læs `filer:`-feltet. Hver post har et `til:` — det er stien i projektet. Findes den fil, er der *noget* på stien. Om det er vores kopi, afgør trin 2.

**Gæt ikke på stier.** `til:` er det eneste sted der ved hvor kopien havnede. Findes filen ikke, har projektet ikke workflowet, og der er intet at gøre.

### 2. Afgør om filen er vores

Plugin'et har **én** udgave af hvert workflow: kalderen, der bruger de genbrugelige workflows i `HJK-Automatisering/workflow`. Skabelonen og workflow-repoet er én leverance — kalderens jobs, inputs og outputs er dem workflow-repoet tilbyder, og intet andet.

**Filen er kun vores, hvis mindst ét job har `uses: HJK-Automatisering/workflow/.github/workflows/`.** Navnet beviser intet; et projekt kan have skrevet sit eget `docker-publish.yaml` med egne jobs, tests og platforme. Har filen ingen sådan `uses:`-linje:

- **Rør den ikke.** Hverken workflow-filen eller dokumentet skrives — heller ikke når dokumentet mangler.
- Sig til brugeren at projektet har sit eget workflow under skabelonens navn, og hvilke jobs det har.
- Skal projektet over på kalderen, er det `/agents:workflow`, og kun efter et ja. Peg på det; gør det ikke.

En fil hvis hoved nævner `docker-publish-standalone.yaml`, er en kopi af en tidligere udgave af plugin'et, der byggede uden workflow-repoet. Den udgave er fjernet, fordi den ikke fulgte det workflow-repoet tilbyder. Behandl filen som projektets egen efter reglen ovenfor, og nævn at den er et levn.

### 3. Sammenlign versionerne

Projektets kopi af dokumentet ligger i `docs/workflows/<navn>.md`. Sammenlign dets `skabelon-version` med plugin'ets.

- **Mangler stemplet** i projektets kopi, er den version 1 — fra før stemplet fandtes.
- **Der skrives kun når plugin'ets stempel er højere end projektets.** Er de ens, eller er plugin'ets lavere, sker der ingenting med det workflow. Sig hvilke to versioner du så, og gå videre til det næste.
- **Et lavere stempel i plugin'et er ikke en fejl.** Projektets kopi kan komme fra en nyere udgave af plugin'et end den der er installeret nu. Du ruller den ikke tilbage.

**Findes workflow-filen, men ikke dokumentet, er udgaven ukendt** — forudsat at trin 2 har fastslået at filen er vores. Så er der intet stempel at sammenligne med, og du regner den ikke for version 1 — et manglende dokument betyder at ingen ved hvad kopien er, ikke at den er gammel. I det tilfælde:

- **Versionsporten springes over.** Der skrives, uanset hvad plugin'ets stempel står på.
- **Begge filer skrives**, som i trin 6: workflow-filen og dokumentet, der lægges på plads for første gang.
- Trin 4 og 5 gælder uændret, og trin 5 er det der beskytter projektet i stedet for porten.

Sig til brugeren at dokumentet manglede, og at udgaven derfor ikke kunne aflæses.

### 4. Bevar projektets egne indstillinger

**Kalderen har flere jobs, og hvert job kan have en `with:`-blok.** Projektets egne indstillinger er de nøgler der står *aktive* under `with` i projektets kalder — platforme, en Dockerfile der ligger et andet sted, et andet imagenavn, navnet på servicen der udrulles. Den nye fil er plugin'ets udgave med dem lagt ind, job for job:

- **Pr. job bevares projektets egne nøgler.** Skabelonens nøgler kommer med. Står en nøgle begge steder, vinder projektets værdi. Skabelonens udkommenterede linjer tages med som de er.
- **`service` i deploy-jobbet er projektets.** Har projektet et deploy-job, bevares dets `service` ordret. Har det intet deploy-job — fordi kopien er fra før jobbet fandtes — spørger du om navnet, og foreslår det ud fra servicenavnene under `services:` i `deploy/docker-compose.yml` hvis filen findes. Flere services fra samme image skrives med komma. **Gæt aldrig.** Du kører i menneskets tråd og må spørge; skabelonens `web` er en pladsholder, ikke et svar.
- **Jobnavne er skabelonens.** Hedder projektets build-job `publish`, bliver det til `build`, og dets `with`-nøgler følger med over. Det er en omdøbning, ikke en rettelse der stopper noget.

Alt andet i filen erstattes af plugin'ets udgave, **også `permissions:` i hvert job.**

`permissions:` erstattes hårdt med vilje. Blokkene er en forudsætning for at push til registryet og commit til `main` virker, og er en af dem ændret, er den forkert. En bevaret fejl der viser sig som et loginproblem, koster mere end en overskrevet tilpasning.

### 5. Stop hvis der er rettet andre steder

Er der ændringer uden for `with:`-blokkene — et trin tilføjet, en action-version bumpet, en betingelse rettet — så **stop og vis dem.** Ét spørgsmål ad gangen: skal ændringen kasseres, eller skal opdateringen droppes for det workflow?

**Har projektet jobs skabelonen ikke har, stopper du også.** Et build-job der hedder `publish`, er ikke et ekstra job — det er skabelonens eget under det gamle navn, se trin 4. Men to deploy-jobs med hver sin `service` på samme image er. Vis dem, og foreslå at slå dem sammen til ét deploy-job med servicene i én kommasepareret `service`-liste — så giver én release én commit og én udrulning. Valget er menneskets: slå sammen, eller drop opdateringen for det workflow.

Overskriv den ikke i tavshed. En lokal ændring kan være svaret på noget.

**Er udgaven ukendt, fordi dokumentet manglede, er dette trin det eneste der står mellem projektets ændringer og en overskrivning.** Sammenlign hele filen med plugin'ets udgave, og stop ved den første forskel du ikke kan henføre til en `with:`-blok.

### 6. Skriv begge filer

Kalderen i `.github/workflows/` **og** dokumentet i `docs/workflows/`. Skrives kun den ene, lyver den anden — og næste gang står der et stempel der ikke passer til det filen gør.

## Del 3 — designstandarden

### 1. Find ud af hvad der er lagt ind

Kig efter de tre destinationer fra tabellen i `../design/SKILL.md`.

- **Findes ingen af dem**, har projektet ikke standarden, og der er intet at gøre.
- **Findes `docs/design/design.md` ikke, men en af de andre gør**, er udgaven ukendt. Der er intet stempel at sammenligne med. Sig hvilke filer der findes, og at udgaven derfor ikke kan aflæses, og stop med denne del. Du skriver ingenting i `docs/design/`.

### 2. Sammenlign versionerne

Sammenlign `design-version` i projektets `docs/design/design.md` med plugin'ets `design.md`.

- **Mangler stemplet** i projektets kopi, er den version 1.
- **Der skrives kun når plugin'ets stempel er højere end projektets.** Er de ens, eller er plugin'ets lavere, rører du ingen af de tre filer. Sig hvilke to versioner du så, og stop med denne del.
- **Et lavere stempel i plugin'et er ikke en fejl.** Projektets kopi kan komme fra en nyere udgave af plugin'et end den der er installeret nu. Du ruller den ikke tilbage.

### 3. Stop hvis der er ucommittede ændringer

Kør `git status --porcelain -- docs/design/`. Står der noget — en rettet, slettet eller ny fil — så **stop før du skriver, og vis det.** Sig hvilke filer det er, og at opdateringen af standarden først kan køre når de er committet eller kasseret. Valget er menneskets.

Committede ændringer stopper ikke opdateringen. Kopien rettes aldrig, ifølge standardens eget dokument; projektets egne regler står i appens eget stylesheet. Har nogen alligevel committet en rettelse i kopien, bliver den overskrevet — den står i git-historikken, og det siger du i rapporten.

### 4. Kopiér alle tre filer

Kopiér hver af de tre filer fra plugin'et til sin destination, **med en filkopi, uændret** — ikke ved at skrive dem igen. Alle tre kopieres, også dem der ikke er ændret; så passer de til stemplet i `design.md`.

Fordi trin 3 sikrede at `docs/design/` var ren, viser `git diff -- docs/design/design.md` bagefter præcis hvad der er nyt i standarden. Det er grundlaget for rapporten.

## Rapportér hvad der ændrede sig

I almindeligt dansk, ikke som en diff. Mennesket skal kunne læse det uden at åbne filen.

**Start med hvad der ændrer sig i måden I arbejder på** — det mennesket mærker i næste tråd: en rolle der gør noget andet end før, et trin der er kommet til eller faldet væk, en ny form på opgaven eller rapporten, noget der nu kræver et ja. Højst fem linjer, det vigtigste først. Ændrer intet sig i arbejdsformen, så sig det i én linje.

Derefter de enkelte regler: hvilke afsnit i kontrakten er nye eller ændret, og hvad workflowet gør anderledes nu.

Er der kommet regler der gør igangværende arbejde forkert — en ny formregel, et nyt loft — så sig det eksplicit.

**Ændrer et workflow sig sådan at det udløses af noget andet end før**, er det det vigtigste du siger. Et workflow der ikke længere bygger ved hvert commit, bygger ikke af sig selv — og det opdager ingen, fordi der ikke kommer en fejl.

Så opregner du de steder i projektet der stadig beskriver det gamle vilkår. De blev forkerte i samme sekund, og ingen fejl siger det.

Kig i `CLAUDE.md`, `README.md`, filerne under `docs/`, og projektets `AGENTS.md`. **Også `## Projektspecifikke afvigelser`**, som du lige har bevaret ordret — en bevaret sætning kan være blevet forkert, og den er svær at få øje på netop fordi den blev bevaret med vilje.

Ikke kode. Og ikke rapporterne under `docs/` eller beslutningsloggen: de beskriver hvad der var sandt dengang, og det skal de blive ved med.

Ét sted pr. linje: hvor det står, og hvad der er forkert ved det nu. **Du retter ingenting** — de filer er ikke dine, og opregningen er noget du siger.

**Har udløsningsvilkåret ikke ændret sig, leder du ikke, og du siger ikke noget om det.** En liste der kommer hver gang, finder tilfældigheder og lærer folk at springe den over.

**Er designstandarden bragt ajour, siger du hvad der er nyt i den**, ud fra forskellen mellem det gamle og det nye `design.md` — en ny komponent, en ændret farve, en ny regel for bundlinjen. Bundlinjens regler står under `### Bundlinje` i `design.md` og kommer med standarden. Og om projektet skal gøre noget: peg på hvad appens eget stylesheet eller bundlinje skal have rettet for at følge den nye udgave. Ret det ikke selv; det er kode. Sig også at hele kopien er erstattet, så en rettelse nogen måtte have committet i den, nu kun findes i git-historikken.

**Gør workflowet noget nyt uden at udløses af noget nyt, siger du det alligevel højt.** Det er det næstvigtigste. Bringer du `docker-publish` fra skabelon-version 2 til 3, bygger det stadig kun ved tag-push, så opregningen ovenfor udløses ikke — men kalderen committer nu til `main` ved hver release, og en compose-fil der bryder reglerne, giver en rød release på et projekt der ikke har ændret andet end et tag. Sig begge dele, og peg på `## Regler for compose-filen` i det dokument du lige har skrevet til `docs/workflows/`. Foreslå at compose-filen lintes lokalt før næste release; hvordan står i samme dokument.

## Du må ikke

- Røre andet end de tre slags kopier: projektets `AGENTS.md`, de installerede workflow-filer og deres dokumenter i `docs/workflows/`, og designstandardens tre filer i `docs/design/` — `design.md`, `design.css` og `eksempel.html`. Ikke `CLAUDE.md`, og ikke kode. Den eneste undtagelse er et gammelt `## Åbne punkter` — del 1, trin 6 — hvor du skriver i `docs/projekt.md`, `docs/BOARD.md` og beslutningsloggen.
- Skrive i `docs/design/` når der er ucommittede ændringer i mappen, eller når `design.md` mangler. Se del 3, trin 1 og 3.
- **Flytte, omdøbe eller oprette mapper under `docs/`.** Se del 1, trin 4. Du opdager forskellen og lægger vejene frem; valget er menneskets.
- Kaste projektets afvigelser væk, eller dets egne indstillinger under `with` i noget job — heller ikke `service`.
- Gætte på `service`. Har projektet intet deploy-job, spørger du.
- Skrive til en workflow-fil der ikke kalder `HJK-Automatisering/workflow`, eller til dens dokument. Den er projektets egen, også når den hedder det samme som skabelonen. Se del 2, trin 2.
- Skrive en kontrakt eller et workflow ud fra hukommelsen. Findes plugin'ets fil ikke, stopper du.
- Opdatere når plugin'ets version ikke er højere end projektets. Det gælder både når de er ens, og når plugin'ets er lavere.
  **Én undtagelse:** findes workflow-filen uden sit dokument i `docs/workflows/`, er udgaven ukendt, og der er ikke noget stempel at måle på. Så skrives begge filer alligevel. Se del 2, trin 3.

## Lukning

```
LUKNING
Skrevet:      AGENTS.md, .github/workflows/docker-publish.yaml, docs/workflows/docker-publish.md
Åbent:        docs/plans/ og docs/findings/ hedder noget andet i den nye kontrakt. 7 filer. Ikke flyttet
Næste:        beslut hvad der skal ske med den gamle docs-struktur
Uskrevet:     intet
```

Er der igangværende arbejde som de nye regler gør forkert, siger du det i prosaen over blokken — og peger på hvad der skal gennemgås først.
