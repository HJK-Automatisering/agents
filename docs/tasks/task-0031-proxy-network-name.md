---
nummer: task-0031
titel: Vejledningerne bruger proxyens gamle netværksnavn
status: afsluttet
kilde: interview
oprettet: 2026-11-30
---

# task-0031 — Vejledningerne bruger proxyens gamle netværksnavn

## Hvad og hvorfor

Proxyens netværk på Docker-værten hedder nu `proxy`, ikke `nginx-proxy-manager_default`. Det gamle
netværk hører til proxyens stak i Portainer, så stakken kan ikke låses til administratorer uden at
lukke de andre stakke ude. `proxy` er oprettet direkte på værten, uden en stak, og har adgangskontrollen
*Public* i Portainer, så alle teams kan sætte stakke på det. Det gamle netværk lukkes.

`HJK-Automatisering/workflow` har udgivet `v1.8.0`, og `v1` peger dertil. Compose-lint kræver nu
`proxy` under reglen `eksternt-netvaerk`, giver én fejl pr. linje med det gamle navn og tillader
ingen undtagelse for det.

Vejledningerne i dette repo bruger stadig det gamle navn. Følges de, bygges en ny app på et netværk
der lukkes, og lint går rød. De skal sige det samme som workflow-repoets `README.md` fra `v1.8.0`.

## Færdig når

- [x] `plugins/agents/skills/workflow/docker-publish.md`: reglerne `eksternt-netvaerk` og `alias`
      siger `proxy` og stemmer med `README.md` i workflow-repoet fra `v1.8.0`, også at det gamle
      navn fejler på hver linje og ikke kan undtages
- [x] Samme fil: referencefilen har `proxy` som eksternt netværk og aliaset på `proxy`
- [x] Samme fil: tjekket efter opsætningen og tabellen *Når noget ikke sker* siger at `proxy` er
      oprettet på værten uden en stak og har *Public* i Portainer, og hvad det giver af fejl når
      adgangskontrollen mangler
- [x] `NGINX-PROXY-MANAGER.md` og `AUTHENTIK.md` siger `proxy` alle steder netværket nævnes
- [x] `git grep nginx-proxy-manager_default` rammer kun historiske opgaver, beslutningsloggen og de
      steder der bevidst nævner det gamle navn som det der skal rettes væk fra
- [x] Ingen versionsnummer eller stempel er bumpet på grenen
- [x] Repoets kontrol er grøn, bortset fra den ventede advarsel om `skabelon-version`

## Hvad vi ikke rører

- `docs/tasks/` og `docs/decisions/log.md` ud over denne opgave og nye linjer. Det er historik
- `CHANGELOG.md`. Posten skrives ved udgivelsen
- `skabelon-version` og versionsnumrene i manifesterne. Bumpet er menneskets beslutning
- Reglerne `kontakt` og `implicit-netvaerk` og den ændrede tekst til `unoedigt-netvaerk`, som
  workflow-repoet har haft siden `v1.5.0`, men som `docker-publish.md` ikke kender. Det er et emne for
  sig
- Datoen for lukningen af det gamle netværk. Den hører til værten, ikke til vejledningerne, og bliver
  forkert når den er passeret

## Afhænger af

intet

## Beslutninger

- BESLUTTET: det gamle navn nævnes kun i regelbeskrivelsen og ved undtagelserne, som det lint fejler
  på og som rettes til `proxy`. Ellers står kun `proxy`
- BESLUTTET: tabellen *Når noget ikke sker* får en række om fejlen
  `forbidden to join this network`. Det er den fejl et team får, hvis `proxy` mangler sin
  adgangskontrol i Portainer, fx på en ny vært
- BESLUTTET: `docker-publish.md` bringes ikke ajour med resten af `v1.8.0` her. Det er et eget emne
  på BOARD

## Åbne punkter

## Indvendinger

---

## Developers noter

<Alt over denne overskrift ejes af architect. Alt herunder skrives kun af
developer, som aldrig retter i definitionen ovenfor.>

### Hvad er lavet

Holdt op mod *Færdig når*, punkt for punkt:

- **Reglerne `eksternt-netvaerk` og `alias`** — `plugins/agents/skills/workflow/docker-publish.md`,
  regeltabellen. Teksten er taget ordret fra `README.md` i workflow-repoet ved `v1.8.0` (linje
  675–676): `proxy` er det tilladte eksterne netværk, og det gamle navn fejler på hver linje hvor det
  står, med en besked om at rette til `proxy`.
- **Undtagelserne** — samme fil, ny punktlinje efter den om `.env`: det gamle navn kan ikke undtages,
  netværket lukkes, og en undtagelse for det dækker intet og giver en advarsel (README linje 707–709).
  Jeg har tilføjet `Ret navnet til `proxy`.` til sidst, så punktet siger hvad man gør. Resten af
  undtagelsesafsnittet er urørt; eksemplet med `<andet-system>_default` står stadig.
- **Referencefilen** — samme fil: aliaset står under `proxy:`, og topniveauet har `proxy: external: true`
  med kommentaren `# Proxyens netværk, oprettet på værten uden en stack.` fra README linje 780. Kun
  netværksdelen er ført over; `hjk.kontakt`-labelen, `networks: - default` på `db` og øvrige forskelle
  til README er ikke rørt.
- **Tjekket efter opsætningen** — samme fil, *4. Tjek at det virker*, punkt 3: `proxy` er oprettet
  direkte på værten uden en stack og har adgangskontrollen *Public* i Portainer, så alle teams kan
  sætte stacks på det. Mangler adgangskontrollen, kan en bruger uden administratorret ikke udrulle;
  punktet henviser til fejltabellen.
- **Tabellen *Når noget ikke sker*** — samme fil: rækken om netværket siger `proxy`. Ny række for
  fejlen *stack config file is invalid: network "proxy": forbidden to join this network*: adgangskontrollen
  *Public* mangler, og den der udruller er ikke administrator. Den der administrerer Portainer, sætter
  den. Den ligger kun i Portainers data, så en ny vært skal have den sat igen.
- **`NGINX-PROXY-MANAGER.md` og `AUTHENTIK.md`** — de seks forekomster af det gamle navn i den første og
  den ene i den anden er skiftet til `proxy`. Linjerne er ikke ombrudt, så diffen kun viser navneskiftet.
- **`git grep nginx-proxy-manager_default`** rammer nu kun `docs/tasks/` (task-0007, task-0012 og denne
  opgave) og to linjer i `docker-publish.md`: regelbeskrivelsen og undtagelsespunktet, som begge siger
  at det gamle navn fejler og skal rettes til `proxy`. `docs/decisions/log.md` havde ikke navnet i
  forvejen.
- **Ingen versioner eller stempler bumpet.** `git diff main` rører hverken manifesterne,
  `kontrakt-version`, `skabelon-version` eller `design-version`.
- **`node tools/validate.mjs`** — `OK`, exit 0, med én advarsel: `skabelon-version` står stadig på 6,
  selvom `docker-publish.md` er ændret. Det er den ventede.

Commits: `e8f131f` (docker-publish), `668693d` (de to vejledninger).

Til README/`docs/sikkerhed.md`: ingen nye kommandoer, indstillinger, data eller hemmeligheder.

### Hvad er ikke lavet, og hvorfor

intet. Reglerne `kontakt`, `implicit-netvaerk` og den nye tekst til `unoedigt-netvaerk` fra `v1.8.0`
er bevidst ikke ført over, efter *Hvad vi ikke rører*. `claude plugin validate` er ikke kørt; ingen
manifester er rørt.

### Uklart

- I `docker-publish.md` skriver jeg *stack*, ikke *stak*, fordi filen bruger *stack* alle andre steder
  om en Portainer-stak. Opgaven og `NGINX-PROXY-MANAGER.md` skriver *stak*. Jeg har fulgt filen.
- Om `skabelon-version` skal bumpes før udgivelse. Ændringen ændrer hvad et projekt får at vide om lint
  og om referencefilen, så projekternes kopier er forældede indtil stemplet flyttes. Ikke bumpet, efter
  opgaven; det er menneskets beslutning.
