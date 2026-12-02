---
description: "Fortæller hvor projektet står, hvad der venter på dig, hvad projektet mangler efter kontrakten, hvilke tilbud fra plugin'et det kan vælge, og hvad næste skridt er. Kører isoleret og skriver ingenting."
disable-model-invocation: true
---

# status

Send `status`-agenten af sted med Agent-værktøjet, `subagent_type: agents:status`. Sig i én linje at du sender den af sted.

## Brug den når

Mennesket beder om at få hele projektet tjekket, eller vil vide hvor det står. Vil det kun vide noget om ét nummer, så sig nummeret.

## Giv den

Ingenting. Den læser selv BOARD, frontmatter, beslutningsloggen og git.

## Bagefter

Vis rapporten, som den er. `VENTER PÅ DIG` er den vigtigste sektion.

**Mangler i projektet** og **muligheder** bliver ikke emner af sig selv. Beder mennesket om det, skriver `architect` dem på BOARD. Siger mennesket nej til en mulighed, skrives nejet i beslutningsloggen, og så nævner `status` den ikke igen.

Rapporten slutter med det kald der bringer mennesket videre. Gentag det, så det kan kopieres.

Den skriver ingenting. Det er dens mandat; `Bash` bruger den til at læse git.
