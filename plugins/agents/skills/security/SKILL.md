---
description: "Sætter security-agenten på en gennemgang før en udrulning: sikkerhed, og om løsningen er klar til drift efter kontraktens driftsregler. Kører isoleret og rapporterer; den retter ikke selv."
disable-model-invocation: true
---

# security

Send `security`-agenten af sted med Agent-værktøjet, `subagent_type: agents:security`. Sig i én linje at du sender den af sted, og hvad den skal gennemgå.

## Brug den når

**Før en udrulning.** Ikke pr. opgave — omfanget er det der skal ud.

## Giv den

- **Hvad der skal ud.** Som standard grenen mod default-branchen. Er der ingen gren, så sig hvad omfanget er; en gennemgang af hele kodebasen bliver ikke læst.
- Hvad du allerede ved.

## Bagefter

**Er der et `kritisk` fund, siger du det først**, og at der ikke bør udrulles før det er afgjort.

Hvert fund får en afgørelse under `## Afgørelser`: bliver en opgave, hører i en anden, eller afvises med begrundelse. Også et `note`-fund, selv hvis afgørelsen er at leve med det. Skriv gennemgangens dato og omfang under `## Sikkerhedsgennemgange` i `docs/sikkerhed.md`.

Den retter intet. Det er dens mandat og ikke en lås; den har `Write` til sin rapport.
