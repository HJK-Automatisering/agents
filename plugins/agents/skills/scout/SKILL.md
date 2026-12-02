---
description: "Sætter scout-agenten til at lave et kort over en kodebase — fremmed eller projektets egen — med en første del til mennesker. Kører isoleret og skriver docs/map.md forfra."
disable-model-invocation: true
---

# scout

Send `scout`-agenten af sted med Agent-værktøjet, `subagent_type: agents:scout`. Sig i én linje at du sender den af sted.

## Brug den når

- Kodebasen er fremmed — typisk før `kickoff` i et projekt der allerede kører.
- **Mennesket har mistet overblikket** over projektets egen kode, eller kortet er gammelt.

Kan kaldes når som helst. Den læser mange filer, og det er derfor den kører i sit eget vindue: du får kortet, ikke de to hundrede opslag.

## Giv den

- Hvor dybt: som standard nok til at forstå og arbejde i projektet. Skal et bestemt hjørne dækkes grundigt, så sig det.
- Hvad du allerede ved.

## Bagefter

Sig i én linje at kortet ligger i `docs/map.md`, og giv mennesket kortets første del, *Til dig*, med dine egne ord.

Kortet er grundlag. Det får ingen status, og hverken fundene eller *Ikke undersøgt* skal afgøres. Ser mennesket noget der skal laves, er det et nyt emne.
