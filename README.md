# agents

Hej. Det her er de roller vi bruger når Claude Code bygger noget for os. De kommer som et plugin, så alle har de samme roller, og en rettelse når alle på én gang.

Kort fortalt: du taler med én rolle, `architect`. Den spørger hvad du vil have, viser dig en plan, sender en udvikler af sted, og fortæller bagefter hvad der blev bygget og hvorfor. Du siger ja eller nej undervejs.

## Installér

Én gang pr. maskine. Kør det i **PowerShell** — ikke cmd og ikke Git Bash. Hæv administratorrettighederne på pc'en før du begynder.

**1. Node, Git og Claude Code** — i en PowerShell åbnet *som administrator*:

```powershell
winget install --id OpenJS.NodeJS.LTS
```

```powershell
winget install --id Git.Git
```

```powershell
winget install --id Anthropic.ClaudeCode
```

Node bruges af et lille tjek der kører når en session starter. Det siger til når et projekt er nyt, når projektets kopi af reglerne er forældet, og når `.gitignore` mangler. Uden Node virker alt andet, men tjekket kører ikke — og det siger ikke selv til.

Skrivebordsappen hentes fra claude.ai, hvis du vil bruge den. Den og terminalen kan bruges side om side.

**2. Din identitet i git** — i en *almindelig* PowerShell, så den gælder din bruger:

```powershell
git config --global user.name "Fornavn Efternavn"
```

```powershell
git config --global user.email "din@mail.dk"
```

**3. Log ind** — i en almindelig PowerShell. Skriv `claude`, følg dialogen, og afslut med `/exit`. Bruger du appen, logger du også ind dér.

**4. Tjek at plugin'et er der.** Det leveres centralt, når du logger ind. Åbn en ny terminal og kør:

```powershell
claude plugin list
```

`agents@hjk-agents` skal stå med `Scope: managed`. Start så en session og skriv `/agents:` — listen skal vise `kickoff`, `architect` og resten.

## Opdatér

Når der er en ny udgave, kør begge linjer i en almindelig PowerShell — også hvis du kun bruger appen:

```powershell
claude plugin marketplace update hjk-agents
```

```powershell
claude plugin update agents@hjk-agents --scope managed
```

Luk derefter klienten og åbn den igen. Ellers kører sessionen videre på den gamle udgave.

- **`install` opdaterer ikke.** Den svarer `already installed` og gør ingenting, uden en fejl.
- **Springer du den første linje over,** sker der heller ingenting. Klienten kender bare ikke den nye udgave.

Har projektet en ældre kopi af reglerne, siger sessionen det ved start. Kør så `/agents:update` i projektet.

## Sådan fungerer det

**Et nyt projekt** starter med `/agents:kickoff`. Giv den teksten du fik opgaven i, som den er. Den spørger kort ind, ét spørgsmål ad gangen, og lægger et lille skelet ind: et dokument om hvad der skal bygges, reglerne og en oversigt. Den første ting der skal bygges, står øverst.

**Alt andet arbejde** går gennem `/agents:architect`:

1. **Lille eller stort.** `architect` foreslår, du afgør. Noget lille får højst ét spørgsmål. Noget stort får et interview.
2. **Planen.** Du ser hvad der bygges, hvad der ikke røres, og om der skrives tests. Intet bygges før du siger ja.
3. **Bygning.** `developer` bygger på sin egen gren. Du får én linje når den går, og én når den er tilbage.
4. **Opsummeringen.** Hvad blev lavet, hvorfor, hvad blev ikke lavet, hvor stort er det, og hvordan du prøver det.
5. **Merge.** `architect` viser git-linjerne og spørger, hver gang. Udrulning er din.

Vil du forstå det der blev bygget, så bed `architect` om en gennemgang. Er der noget der skal rettes, bliver det en ny opgave.

**Hvor står vi?** Skriv *tjek BOARD* til `architect`, eller *tjek hele projektet* — så får du også hvad projektet mangler, og hvad det kan vælge til.

**Alt står i filer**, ikke i samtalen: `docs/BOARD.md` er overblikket, `docs/tasks/` er opgaverne, og `docs/decisions/log.md` har de valg der ændrer løsningen. En ny tråd mister intet.

## Rollerne

Almindelig tekst udløser ingen rolle. De kaldes med `/agents:<navn>`, men det meste sender `architect` af sted for dig.

| Rolle | Gør | Bruges når | Skriver |
|---|---|---|---|
| `kickoff` | Sætter projektet op | Én gang, ved start | Projektets dokument, `CLAUDE.md`, reglerne |
| `architect` | Taler med dig, skriver opgaver, sender de andre af sted | Altid — her sidder du | Opgaver, overblik, beslutninger, README |
| `developer` | Bygger én opgave | Når du har sagt ja til planen | Koden |
| `tester` | Skriver tests, eller prøver det hele sammen | Når planen siger tests | Testene, eller en rapport |
| `reviewer` | Finder hvad der kan fjernes eller forenkles | Når noget er blevet større end opgaven | En rapport |
| `security` | Sikkerhed, og om det er klar til drift | Før en udrulning | En rapport |
| `debugger` | Finder årsagen til én fejl | Når ingen ved hvorfor noget fejler | En rapport |
| `scout` | Laver et kort over koden | Når koden er ukendt, eller du har mistet overblikket | `docs/map.md` |
| `status` | Fortæller hvor projektet står | Når du vil vide det | Intet |
| `mockup` | Klikbar skitse med fiktive data, til et møde | Før der bygges noget | Sin egen skitsemappe |
| `workflow` | Lægger det fælles build- og udrulningsworkflow ind | Når du siger ja til det | Workflowet |
| `design` | Lægger den fælles designstandard ind | Når du siger ja til den | `docs/design/` |
| `update` | Henter nye regler, workflows og designstandard | Når sessionen siger at kopien er bagud | Projektets kopier |

`kickoff`, `architect` og `mockup` kører i din samtale. De andre kører hver i deres eget vindue og kommer tilbage med en kort besked; detaljerne står i deres fil.

Kolonnen *Skriver* er rollernes mandat — ikke en lås. De fleste kan teknisk skrive mere end de må, og reglerne er instruktioner.

## Tilpas til dit projekt

Reglerne står i `AGENTS.md` i projektets rod. Den er en kopi, og den rettes ikke — så går den tabt ved næste `/agents:update`.

**Gør jeres projekt bevidst noget andet,** så skriv det nederst i `AGENTS.md` under `## Projektspecifikke afvigelser`. Én linje, med hvorfor og hvornår:

```
- `## Stak og biblioteker`: projektet bruger SQLAlchemy ORM — hver opgave henter, ændrer og gemmer den samme sag. Besluttet 2026-10-04.
```

Afsnittet overlever opdateringer, og alle roller læser det.

**Er en regel forkert for alle,** så ret den her i repoet i stedet. Så får alle rettelsen. Se [PLUGIN.md](PLUGIN.md).

Tre ting der ser ud som om alt virker:

- **En `.claude/agents/`-mappe i projektet** overskriver plugin'ets roller, så rettelser aldrig når frem. Slet den.
- **"Spørg ikke igen"** i Claude Codes tilladelsesdialog ved `git push` slår spørgsmålet fra for altid. Den skriver en linje i `.claude/settings.local.json`; fjern linjen, hvis det er sket.
- **Grønt er ikke leveret.** En grøn opgave på en gren, der ikke er merget og udrullet, kører ingen steder.

## Mere

- [PORTAINER.md](PORTAINER.md) — fra repo til en kørende stak i Portainer.
- [AUTHENTIK.md](AUTHENTIK.md) og [NGINX-PROXY-MANAGER.md](NGINX-PROXY-MANAGER.md) — appen bag login.
- [PLUGIN.md](PLUGIN.md) — til dem der vedligeholder og udgiver plugin'et.
- [CHANGELOG.md](CHANGELOG.md) — hvad der er ændret i hver udgave.
