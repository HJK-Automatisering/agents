---
nummer: task-0030
titel: Et projekt har intet dokument at sende, når nogen henvender sig til I-sikkerhed
status: afsluttet
kilde: interview
oprettet: 2026-11-26
---

# task-0030 — Et projekt har intet dokument at sende, når nogen henvender sig til I-sikkerhed

## Hvad og hvorfor

Skal en løsning forbi I-sikkerhed — før den tages i brug, når den ændres, eller når de spørger —
skrives beskrivelsen i dag forfra hver gang, ud fra hukommelsen. Hvert projekt der bruger plugin'et,
skal have ét dokument, der kan sendes som det står: hvad løsningen gør, hvilke data den rører,
hvilke systemer den taler med, hvor den kører, hvem der har adgang, logning, backup og
sikkerhedsgennemgange.

I-sikkerhed har ingen skabelon i dag. Der kommer formentlig en; så skiftes overskrifterne ud ét sted.

## Færdig når

- [ ] En skabelon, `plugins/agents/skills/kickoff/sikkerhed.md`, med de afsnit I-sikkerhed skal bruge
- [ ] Kontraktskabelonen har et afsnit om dokumentet: hvad det er, at det beskriver opsætningen og
      ikke navnene, at det ikke nævner personer eller svagheder, og *Hvem gør hvad*
- [ ] Kontraktens tabeller over roller og filer kender `docs/sikkerhed.md`
- [ ] `kickoff` skriver den første udgave i et tomt projekt og et emne i et projekt der kører
- [ ] `architect` ejer dokumentet, retter det før grenen lukkes, og skriver gennemgangene ind
- [ ] `developer` rører det ikke, men skriver ændringerne i sine noter
- [ ] `reviewer` og `security` melder det som fund, når det mangler, er forkert eller nævner et navn
- [ ] `update` regner ikke et manglende dokument for en forskel i strukturen
- [ ] `GUIDE.md`, `PLUGIN.md` og `CLAUDE.md` kender dokumentet
- [ ] Ingen versionsnummer eller stempel er bumpet
- [ ] Repoets kontrol er grøn, bortset fra den ventede advarsel om `kontrakt-version`

## Hvad vi ikke rører

- `AGENTS.md` i roden. Den bringes ajour med `/agents:update` efter et bump af `kontrakt-version`
- `kontrakt-version` og versionsnumrene i manifesterne
- `CHANGELOG.md`. Posten skrives ved udgivelsen
- Hooken. Et manglende dokument er et emne for `architect`, ikke en advarsel ved hver opstart

## Afhænger af

intet

## Beslutninger

- BESLUTTET: dokumentet hedder `docs/sikkerhed.md`. Afvist: `SECURITY.md`, som på GitHub er en
  vejledning i at melde sårbarheder til en anden læser, og `docs/securities/`, hvor fundene ligger
- BESLUTTET: dokumentet beskriver opsætningen — *egen SQL Server*, *egen Portainer*, *dedikeret
  tjenestebruger* — og aldrig navnene. Svar fra mennesket
- BESLUTTET: `architect` ejer dokumentet, og `kickoff` skriver den første udgave, som ved README.
  `security` kontrollerer før udrulning. Svar fra mennesket
- BESLUTTET: ingen ny rolle eller nyt kald. Afvist: et særskilt kald, fordi det kun bliver brugt når
  nogen husker det, og dokumentet bliver forkert netop når en opgave lukkes. Svar fra mennesket
- BESLUTTET: skabelonen ligger som én fil i `kickoff`s mappe, så I-sikkerheds kommende skabelon kun
  skal rettes ét sted. Den bærer intet eget stempel; det tages op, når skabelonen kommer
- BESLUTTET: `kickoff` spørger ikke ekstra for at fylde dokumentet ud. Det interviewet ikke
  afklarede, står som *Ikke afklaret* og bliver et emne
- BESLUTTET: stemplerne bumpes ikke her. Det er menneskets beslutning

## Åbne punkter

## Indvendinger

---

## Developers noter

<Alt over denne overskrift ejes af architect. Alt herunder skrives kun af
developer, som aldrig retter i definitionen ovenfor.>

### Hvad er lavet

Gren `task-0030-security-office-document`.

- **Skabelonen**, `plugins/agents/skills/kickoff/sikkerhed.md`: frontmatter med `titel` og
  `opdateret`, en vejledningsblok der slettes ved udfyldning, og afsnittene *Kort fortalt*, *Ejer og
  kontakt*, *Data*, *Systemer løsningen taler med*, *Drift*, *Adgang*, *Logning*, *Backup og
  gendannelse*, *Sårbarheder* og *Sikkerhedsgennemgange*.
- **Kontraktskabelonen**, `plugins/agents/skills/kickoff/AGENTS.md`: nyt afsnit
  `## Dokumentet til I-sikkerhed` efter stakkens kontaktperson, rækker i roltabellen og filtabellen.
- **`kickoff`**: trin 5c skriver dokumentet i et tomt projekt; tilfælde B skriver et emne i stedet.
  Commit-listen, output og lukningseksemplet nævner filen.
- **`architect`**: job 5, listen over filer den må røre, trin 1 (emne når dokumentet mangler eller
  har *Ikke afklaret*), trin 6 (gennemgangen skrives ind), trin 7 (rettes før grenen lukkes;
  skabelonen findes i `../kickoff/sikkerhed.md`) og trin 8 (`git add`).
- **`developer`**, **`reviewer`**, **`security`**: én regel hver.
- **`update`**: et manglende dokument er ikke en forskel i strukturen.
- **`GUIDE.md`** (roltabellen og et nyt afsnit), **`PLUGIN.md`** (træet), **`CLAUDE.md`** (tabellen).
- **Kontrollen**: `node tools/validate.mjs` gav exit 0 med én ventet advarsel: `kontrakt-version`
  står på 29.

### Hvad er ikke lavet, og hvorfor

- **`kontrakt-version` er ikke bumpet.** Kontrakten har en ny regel, så den skal fra 29 til 30.
  Det er menneskets beslutning.
- **`AGENTS.md` i roden** er ikke rørt. Den bringes ajour med `/agents:update` efter bumpet.
- **`CHANGELOG.md`** er ikke skrevet. Posten skrives ved udgivelsen.

### Uklart

- Når I-sikkerheds skabelon kommer, har projekterne dokumenter med de gamle overskrifter. Om
  skabelonen så skal have sit eget stempel, så `update` kan sige til, er et emne til den dag.
