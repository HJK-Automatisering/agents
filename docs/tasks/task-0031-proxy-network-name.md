---
nummer: task-0031
titel: Vejledningerne bruger proxyens gamle netværksnavn
status: planlagt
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

- [ ] `plugins/agents/skills/workflow/docker-publish.md`: reglerne `eksternt-netvaerk` og `alias`
      siger `proxy` og stemmer med `README.md` i workflow-repoet fra `v1.8.0`, også at det gamle
      navn fejler på hver linje og ikke kan undtages
- [ ] Samme fil: referencefilen har `proxy` som eksternt netværk og aliaset på `proxy`
- [ ] Samme fil: tjekket efter opsætningen og tabellen *Når noget ikke sker* siger at `proxy` er
      oprettet på værten uden en stak og har *Public* i Portainer, og hvad det giver af fejl når
      adgangskontrollen mangler
- [ ] `NGINX-PROXY-MANAGER.md` og `AUTHENTIK.md` siger `proxy` alle steder netværket nævnes
- [ ] `git grep nginx-proxy-manager_default` rammer kun historiske opgaver, beslutningsloggen og de
      steder der bevidst nævner det gamle navn som det der skal rettes væk fra
- [ ] Ingen versionsnummer eller stempel er bumpet på grenen
- [ ] Repoets kontrol er grøn, bortset fra den ventede advarsel om `skabelon-version`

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
