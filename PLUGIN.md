# Vedligeholdelse og udrulning

`agents`-repoet er **både et marketplace og et plugin**. Udviklerne tilføjer marketplacet én gang, installerer plugin'et én gang, og får derefter rolleopdateringer uden at gøre noget.

## Struktur

```
agents/
  .claude-plugin/
    marketplace.json          kataloget — skal ligge i repo-roden
  .github/workflows/
    validate.yaml             CI — kører kontrollen ved push til main og ved pull requests
  plugins/agents/
    .claude-plugin/
      plugin.json             plugin-manifestet
    skills/                   de tretten kald
      kickoff/
        SKILL.md
        AGENTS.md             kontrakten, kopieres ind i projekter
        BOARD.md
        beslutningslog.md
        sikkerhed.md          skabelon til dokumentet til I-sikkerhed — udfyldes, kopieres ikke
      architect/              navet — den eneste rolle der interviewer i drift
      mockup/                 skitser til møder med slutbrugere — gætter, spørger ikke
      update/                 opdaterer projektets kopier: kontrakt, workflows og designstandard
      workflow/               valgfrie arbejdsgange, med assets/
      design/                 designstandard til webflader
        SKILL.md
        design.md             standardens dokument, med farveparrene kontrollen læser
        assets/
          design.css          grundværdier og komponenter
          eksempel.html       eksempelsiden, åbnes direkte fra disken
      developer/  tester/  security/           ← tynde dispatch-skills
      reviewer/   debugger/  scout/  status/    ← tynde dispatch-skills
    agents/                   de syv rapportroller
      developer.md  tester.md  security.md  reviewer.md
      debugger.md   scout.md   status.md
    hooks/
      hooks.json              bruger ${CLAUDE_PLUGIN_ROOT}
      check-project-state.cjs
  tools/
    validate.mjs              kontrollen — den samme som CI kører
  docs/                     repoets egne opgaver, rapporter, BOARD og beslutningslog
  AGENTS.md                 repoets egen kontrakt, som rollerne arbejder under her —
                            ikke skabelonen i skills/kickoff/, der kopieres ud i projekter
  CLAUDE.md                 reglerne for at redigere dette repo
  .gitignore                holder bl.a. EVALUERING.md ude, fordi repoet er offentligt
  CHANGELOG.md              hvad der ændrede sig ved hver udgivelse
  README.md                 til brugerne: installér, opdatér, sådan fungerer det
  PLUGIN.md                 denne fil
  PORTAINER.md  AUTHENTIK.md  NGINX-PROXY-MANAGER.md
                            en app i drift: stacken, så login foran, klik for klik
```

## De to mekanismer

**Skills** er indgangene. Alle tretten har `disable-model-invocation: true`, hvilket betyder at de **kun** kan udløses ved at nogen skriver kaldet. Aldrig af modellen ud fra brugerens prosa.

**Agenter** er implementeringerne bag de syv rapportroller. De kører i deres eget kontekstvindue, og deres `tools:`-felt afgør hvad de har med.

**`developer` og `tester` er de eneste agenter med `Edit`.** `developer` skriver koden, `tester` skriver testene, og de to er de eneste roller der må ændre kode. De øvrige fem har ikke `Edit`.

**Alle agenter har både `Bash` og `PowerShell`.** Claude Code på Windows kan tilbyde den ene uden den anden, og en agent hvis liste kun nævner den manglende, har ingen shell — den kan hverken oprette en gren, committe eller køre en test. Fundet ved afprøvningen af task-0032.

**Det er en begrænsning, ikke en lås.** Alle har `Bash`, og alle på nær `status` har `Write`. Fjernelsen af `Edit` gør en kodeændring besværlig, ikke umulig. Skriv den aldrig som om den var umulig.

Agenternes `description` er skrevet som anti-trigger: *"INTERN. Kaldes kun af skillen. Vælg aldrig denne agent ud fra brugerens prosa."* Det er beskrivelsen der styrer automatisk valg, så det er dér det slås fra.

**Kun rapportroller kan overhovedet få en værktøjsliste.** En samtalerolle kører i brugerens tråd og har de værktøjer tråden har. Det er en bevidst afvejning: man kan ikke både tale med en rolle og begrænse den. Det er også grunden til at kun `architect`, `kickoff` og `mockup` er samtaleroller — de to første skal kunne spørge, `mockup` skal kunne rette til mens nogen ser på, og prisen er at de er ubegrænsede.

## Stjernemodellen

`architect` er nav. De øvrige roller peger ikke på hinanden; de returnerer til den. Det har tre konsekvenser for vedligeholdelsen:

- **Der er ingen routingtabel at holde konsistent.** Tidligere skulle hver rolles handoff kende den næste rolles indgang. Nu har hver agent én adresse.
- **En agents retur er en kontrakt.** `RETUR`-blokken er det eneste `architect` ser uden at åbne en fil. Ændres den, ændres hvad navet kan handle på.
- **Filerne bærer al tilstand.** `architect`s tråd er langlivet og bliver komprimeret. Enhver regel der antager at en rolle husker noget fra tidligere i tråden, er forkert.

## Manifesterne

`.claude-plugin/marketplace.json` — kataloget. `name` er offentligt; det er den del brugerne skriver efter `@`. Hver bruger kan kun have ét marketplace pr. navn.

`plugins/agents/.claude-plugin/plugin.json` — plugin'et. **`version` styrer hvornår folk får opdateringer.** En ændring slår igennem når feltet bumpes, ikke når der committes.

Begge skal bumpes ved en udgivelse.

## Prøv af før udgivelsen

```
node tools/validate.mjs
claude plugin validate ./plugins/agents
claude plugin validate .
```

`node tools/validate.mjs` er den samme kontrol som CI kører ved hvert push: manifesternes versioner, frontmatter i alle roller, agentnavne, kodeblokke, hooken, og kontrasten i designstandardens farvepar. Den skal køres før versionen bumpes.

### Kør en uudgivet udgave i en session

**`--plugin-dir` mod arbejdstræet virker ikke, når plugin'et allerede er installeret under samme navn.** Klienten står med to kandidater der begge hedder `agents`, og vælger selv hvilken den læser. Den 2026-09-22 blev kilden læst fra den installerede udgave i tre af fire forsøg.

Sådan ser fejlen ud: kaldet svarer, helt som det plejer — men efter den installerede udgaves tekst. Der kommer ingen fejl og ingen advarsel, og ændringen i arbejdstræet ser bare ud til ikke at virke.

Vejen der virker, er en engangskopi uden for repoet under et andet navn:

1. Kopiér mappen `plugins/agents` ud af repoet, fx til `<sti uden for repoet>/agents-preview`.
2. Ret `name` i kopiens `.claude-plugin/plugin.json` til `agents-preview`. Så er der kun én kandidat med det navn.
3. Start klienten mod kopien:

```
claude --plugin-dir "<sti uden for repoet>/agents-preview"
```

Kaldene bærer det nye navn: `/agents-preview:architect` i stedet for `/agents:architect`. Det er samtidig kvitteringen for at det er kopien der læses.

Inde i sessionen skal `/context` vise de syv agenter under **Custom Agents**, og `/help` skal vise de tretten skills.

**Ret i repoet, ikke i kopien.** Har du rettet noget undervejs, kopierer du mappen ud igen og kører `/reload-plugins`. Kopien slettes bagefter; den er et prøveeksemplar, ikke et arbejdstræ.

Virker det i kopien men ikke efter installation, ligger fejlen i marketplacet — ikke i plugin'et.

## Udgiv

Push til GitHub. Marketplacet *er* repoet.

## Installér

Brugernes vej — Node, Git, Claude Code, login og opdatering — står i `README.md`, skrevet til den centrale levering med `Scope: managed`.

Pr. udvikler, uden central levering:

```
claude plugin marketplace add HJK-Automatisering/agents
claude plugin install agents@hjk-agents --scope user
```

`--scope user`, ellers gælder det kun i den ene mappe.

Centralt, så marketplacet er registreret på forhånd — managed settings fra claude.ai admin console, leveret ved sign-in (kræver Team eller Enterprise):

```json
{
  "extraKnownMarketplaces": {
    "hjk-agents": {
      "source": { "source": "github", "repo": "HJK-Automatisering/agents" },
      "autoUpdate": true
    }
  }
}
```

`autoUpdate: true` beder om automatiske opdateringer. **Det virker ikke i skrivebordsappen.**

Appen styrer sine egne opdateringer og sætter `DISABLE_AUTOUPDATER=1` for de sessioner den starter. Det slår også marketplace-opdateringen fra, og `FORCE_AUTOUPDATE_PLUGINS=1` dækker den ikke: katalogget opdateres ikke, uanset hvor mange versioner der udgives.

Lad indstillingen stå. Den skader ikke, og den virker formentlig for den rene CLI. Men **udrulningen skal planlægges som manuel.**

### To Claude Code på samme maskine

Fælden findes på enhver maskine hvor både appen og WinGet-udgaven er installeret.

Skrivebordsappen har sin **egen** Claude Code og holder den opdateret selv. Den `claude` der ligger på PATH — fra WinGet — er en **anden** installation, og den opdaterer sig ikke, fordi appen sætter `DISABLE_AUTOUPDATER=1`.

De to versioneres uafhængigt og kan ligge måneder fra hinanden:

```
Skrivebordsappen   2.1.246
claude på PATH     2.1.185     ← 61 versioner bagud
```

De to deler `~/.claude/plugins`. Så appen læser og skriver samme tilstand som en to måneder gammel binær. Skrivebordsappen har sin egen plugin-administration under **Indstillinger → Customize → Plugins**, og den bruger appens egen, aktuelle installation. Slash-kommandoen `/plugin` findes ikke i appen — men GUI'en gør, og det er den vej der bør bruges.

Køres `claude plugin ...` i en terminal i stedet, er det WinGet-udgaven der udfører det — og den kan være måneder bagud.

Før v2.1.232 hentede Claude Code ikke marketplacet før et opslag. På 2.1.185 læste `claude plugin install` altså et cachet katalog og fandt aldrig en ny version, uden at melde fejl.

**Tjek først, hver gang noget opfører sig ulogisk:**

```
claude --version
```

Er den bagud, så opgradér før al anden fejlsøgning:

```
winget upgrade --id Anthropic.ClaudeCode
```

Luk appen helt først. Det hører i udrulningen: en gammel CLI får kommandoerne til at "virke" uden at der sker noget.

Hooken bruger `args` i exec-form. På en CLI der er ældre end feltet, køres `node` uden argumenter med hook-JSON'en på stdin, og sessionen starter med en `SyntaxError` i stedet for et tjek. Endnu en grund til at `claude --version` er det første der kontrolleres.

### Hvad hver bruger kører ved hver udgivelse

Aflæs først scope'et med `claude plugin list`, og kør `update` med det scope der står der.

```
claude plugin marketplace update hjk-agents
claude plugin update agents@hjk-agents --scope user
```

Står plugin'et med `Scope: managed` — leveret centralt — er den anden linje i stedet:

```
claude plugin update agents@hjk-agents --scope managed
```

To kommandoer, hver gang versionen bumpes. Den første henter katalogget, så klienten overhovedet ved at der findes en nyere version; den anden flytter den installerede version.

Springer man den første over, sker der ingenting — og der kommer ingen fejl. Klienten ved bare ikke bedre.

#### `update` skal have det scope plugin'et står med

`update` opdaterer kun i det scope den får. Scope'et afhænger af hvordan maskinen er sat op, så det aflæses først: `claude plugin list` viser det ud for plugin'et, i feltet `Scope`. Opdateringen køres med det scope der står der.

Får den et andet scope end det plugin'et står med, fejler den:

```
Failed to update plugin "agents@hjk-agents": Plugin "agents" is not installed at scope user
```

Beskeden betyder ikke at plugin'et mangler — kun at det ikke står med det scope kommandoen fik. Efterprøvet på en maskine hvor plugin'et er leveret via managed settings: `claude plugin list` viste `Scope: managed`, og `claude plugin update agents@hjk-agents --scope managed` svarede `updated from … to … for scope managed`.

#### `install` opgraderer ikke

`claude plugin install` på et plugin der allerede er installeret, er en no-op. Den svarer `Plugin "agents@hjk-agents" is already installed (scope: user)` og stopper — med et flueben, uden en fejl, og uden at røre versionen. Kataloget kan stå på den nyeste udgave mens den installerede bliver hvor den er, i ugevis.

`claude plugin update` er kommandoen. Den svarer `updated from X to Y` og **beder om en genstart**: `Restart to apply changes`. Indtil klienten er genstartet, kører sessionen videre på den gamle udgave.

`claude plugin list` viser den **installerede** version — ikke katalogets. Er de to uenige, er det `update` der mangler, og det er det første der skal kontrolleres når en rolleændring ikke slår igennem.

**Begge linjer hører i udgivelsesbeskeden**, og genstarten med dem. En genstart alene henter ingenting — men uden den er den hentede udgave ikke i brug.

Alternativt via Intune eller Group Policy: `HKLM\SOFTWARE\Policies\ClaudeCode`, eller filen `C:\Program Files\ClaudeCode\managed-settings.json`. Bemærk at `C:\ProgramData\ClaudeCode\managed-settings.json` er **udgået** fra v2.1.75 og stadig optræder i ældre vejledninger.

Efterprøvet: et plugin leveret via managed settings står med `Scope: managed` i `claude plugin list`, og `update` skal have `--scope managed` — se *`update` skal have det scope plugin'et står med* ovenfor. Ikke efterprøvet: om managed settings på hver maskine også installerer plugin'et eller blot registrerer kataloget, og dermed om `install`-kommandoen kan undværes. Indtil det er afklaret, er udgangspunktet én `install` pr. udvikler.

## Kontrakten driver

`AGENTS.md` kopieres ind i projektet af `kickoff`. Den følger **ikke** med når plugin'et opdateres, og rollerne læser projektets kopi.

Derfor har kontrakten `kontrakt-version` i frontmatter. Den bumpes når en regel ændres — og SessionStart-hooken sammenligner projektets tal med plugin'ets og siger til når kopien er bagud.

**`kontrakt-version` skal bumpes hver gang en regel i kontrakten ændres.** Glemmes det, siger hooken ingenting, og projekterne kører videre efter de gamle regler uden at nogen ser det. Det er den fejl der er sværest at opdage, fordi rollerne opfører sig konsekvent — bare efter det forkerte.

**Workflows er kopier på samme måde.** `workflow` lægger dokumentet i `docs/workflows/` og selve filen i `.github/workflows/`, og de følger heller ikke med når plugin'et opdateres. Deres stempel hedder `skabelon-version` og står i workflow-dokumentets frontmatter. Hooken sammenligner det pr. fil, som den gør med kontrakten, og `update` henter den nye udgave ind.

Glemmes bumpet, sker det samme som ovenfor: projekterne kører videre på en forældet arbejdsgang, og hverken hooken eller `update` kan se det.

**Designstandarden er også en kopi.** `design` lægger tre filer i `docs/design/`, og de følger heller ikke med. Stemplet hedder `design-version` og står i frontmatter i `design.md`. Hooken sammenligner projektets `docs/design/design.md` med plugin'ets og siger til når kopien er bagud; har projektet ingen `docs/design/design.md`, tier den. `update` kopierer alle tre filer ind igen når plugin'ets stempel er højere, men stopper hvis der er ucommittede ændringer i `docs/design/`, eller hvis `design.md` mangler mens de andre filer findes.

Hvornår de tre stempler skal bumpes, og hvad `node tools/validate.mjs` advarer om, står i `CLAUDE.md`.

**Findes workflow-filen uden sit dokument, er der intet stempel at sammenligne**, og sammenligningen ovenfor ville tie. Derfor har hooken et tjek mere: for hver `.yaml`- og `.yml`-fil i projektets `.github/workflows/` læser den filens hoved. Henviser det til `plugins/agents/skills/workflow/assets/`, er filen vores kopi, og samme hoved siger hvilket dokument i `docs/workflows/` der hører til. Mangler det dokument, siger hooken at udgaven ikke kan aflæses — ikke at kopien er bagud, for det kan ikke vides — og peger på `/agents:update`, som lægger dokumentet på plads.

Kopien kendes på henvisningen og ikke på filnavnet, så et projekts eget workflow der tilfældigvis hedder det samme som vores, ikke udløser noget. Prisen er at en kopi hvor hovedet er fjernet, forbliver usynlig. `node tools/validate.mjs` håndhæver derfor at begge stier står i hver asset under `plugins/agents/skills/workflow/assets/` — fjernes de i en oprydning, fejler kontrollen frem for at gøre hooken blind.

Versionstjekket ligger i hooken og ikke i rollerne, så det findes ét sted i stedet for tretten der kan drive fra hinanden.

## Projekt nul, og projekt nul med skitser

Hookens første tjek er projekt nul: ingen markdown i `docs/tasks/` eller `docs/plans/`, ingen `docs/projekt.md`, ingen `CLAUDE.md`, ingen `AGENTS.md` og ingen commits. Så siger den `PROJEKT NUL` — gå ikke i gang med at skrive filer, kør `kickoff`, `git init` og `.gitignore` før alt andet — og tier om resten.

`mockup` kan lægge en skitse i netop sådan en mappe, midt i et møde. `docs/mockups/` tæller derfor ikke som dokumenter: en mappe med kun skitser er stadig projekt nul, og `kickoff` kører hele processen. Men beskeden er en anden. Ligger der mindst én mappe under `docs/mockups/` med en `NOTER.md`, siger hooken `SKITSER, INTET PROJEKT ENDNU`: den lister skitserne, siger at det er forventet, og at projektet sættes op med `/agents:kickoff` når brugeren er klar — ikke at der ikke må skrives filer. Den minder om at `git init` og `.gitignore` stadig kommer før den første commit.

Den første session i en tom mappe, før skitsen findes, får stadig `PROJEKT NUL`. Kan `docs/mockups/` ikke læses af anden grund end at den mangler, tier hooken helt frem for at gætte.

## Fælden: dobbelte rollefiler

Et projekts eller en brugers `.claude/agents/` **overskriver** plugin-agenter med samme navn. Ligger en rolle begge steder, rammer en rettelse i plugin'et ingenting.

I projekter hvor roller tidligere er kopieret ind, skal mappen slettes. `kickoff` siger det også selv, hver gang den ser en.

Undtagelsen er bevidst brug: skal en ændring af én rolle prøves i ét projekt, lægges netop den fil lokalt. Virker den, løftes den op i plugin'et, og den lokale slettes.

## Udgiv en rolleændring

En udgivelse er en bevidst handling, ikke noget der følger med hver commit. Saml flere ændringer, og udgiv når de hører sammen.

1. Ret filerne, og commit så tit det passer. **Uden at røre versionen.**
2. Skriv posten i `CHANGELOG.md` **først**. Det er teksten til
   udgivelsesbeskeden, og det er dér det viser sig om ændringerne hører sammen.
3. Bump `version` i plugin-manifestet.
4. Bump samme `version` i marketplace-manifestet.
5. Er en regel i kontrakten ændret: bump `kontrakt-version`.
6. Kør `node tools/validate.mjs`.
7. Commit og push.

### Hvilket nummer

Fra 1.0.0 siger tallet brugerne hvad de skal gøre. Ingen betaer; en udgivelse
er en udgivelse.

| Ændring | Led | Eksempel |
|---|---|---|
| Rettelse uden ny regel: en rolle der gjorde noget forkert, en tekst der var uklar | patch | `1.0.0` → `1.0.1` |
| Ny regel, ny rolle, eller `kontrakt-version` / `skabelon-version` / `design-version` bumpet | minor | `1.0.1` → `1.1.0` |
| Rollerne skal kaldes anderledes, eller en rolle forsvinder | major | `1.4.2` → `2.0.0` |

**Et bump af `kontrakt-version` er minor, ikke major.** Det kræver at projekterne
kører `/agents:update`, men `update` bevarer projektets egne afvigelser, og hooken
siger til af sig selv. Det er en handling, ikke et brud. Major er når noget
brugerne gør i dag, holder op med at virke.

Er du i tvivl mellem to led, er det det højeste.

Kontrollen i `.github/workflows/validate.yaml` sætter selv mærket `v<version>`
på det push der bragte det nye nummer ind — for eksempel `v1.0.0-beta.23`.
**Sæt det ikke i hånden.** Er versionen uændret, eller fejler kontrollen, sker
der ingenting. Der oprettes ingen udgivelsesside; teksten står i `CHANGELOG.md`.

Ingen rolle må bumpe versionen her. Det står i `CLAUDE.md` og gælder også en model der redigerer rollerne. Kontraktens regel om at `architect` tilbyder en udgivelse er skrevet til brugerprojekter; dette repo udgives i hånden.

Udviklerne får den ved næste opdateringstjek, eller med `/plugin marketplace update hjk-agents`.

## Tilføj et workflow

Workflows ligger i `plugins/agents/skills/workflow/`. Skillen læser hver `.md`-fil der og tilbyder dem. Et nyt tilføjes ved at lægge en fil - ikke ved at rette i `SKILL.md`.

```markdown
---
navn: <kort-kebab-navn>
formål: <en linje. Det er den tekst udvikleren ser når der spørges.>
foreslå-ja-når: <kriterium der kan afgøres ud fra projektets dokument og CLAUDE.md>
filer:
  - fra: assets/<fil>
    til: <sti i projektet>
---

# <Navn>

## Brug det når
## Brug det ikke når
## Forudsætninger projektet skal opfylde
## Hvem gør hvad
```

Tre regler:

- Et workflow må **ikke** modsige `AGENTS.md`. Det lægger trin ovenpå; det fjerner ikke grænser.
- **Skriv forudsætningerne ned.** Det vigtigste afsnit er ikke hvad workflowet gør, men hvad projektet skal opfylde for at det virker. Skillen samler de uopfyldte i ét emne på `BOARD.md` og markerer menneskets trin i chatten.
- `foreslå-ja-når` skal kunne afgøres uden at gætte. Kan det ikke, lad feltet stå tomt, så foreslås nej.

Filer under `assets/` er **snapshots**. Til få projekter er en kopi fin; til mange er et reusable workflow bedre, så der kun er et sted at bumpe SHA-pins.

## Rollback

Revertér commit'en og bump versionen igen. Skal en udvikler videre med det samme, kan de lægge en lokal `.claude/agents/<rolle>.md` som midlertidig override — og slette den igen bagefter.
