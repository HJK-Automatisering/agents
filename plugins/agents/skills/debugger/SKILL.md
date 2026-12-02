---
description: "Sætter debugger-agenten på én fejl hvis årsag er ukendt: reproducerer, indsnævrer og forklarer årsagen. Kører isoleret, skriver en årsagsanalyse og retter ingenting."
disable-model-invocation: true
---

# debugger

Send `debugger`-agenten af sted med Agent-værktøjet, `subagent_type: agents:debugger`. Sig i én linje at du sender den af sted, og hvilken fejl.

## Brug den når

Der er **én fejl med et symptom nogen har set, og ingen kender årsagen.** Kendes årsagen, er rettelsen en lille opgave direkte til `developer` — så er en analyse spild. Er der flere fejl, sendes den af sted én gang pr. fejl.

## Giv den

- **Symptomet:** fejlbeskeden ordret, hvad der blev gjort, hvad der skete i stedet.
- Hvor og hvornår det blev set.
- Hvad der allerede er udelukket.

## Bagefter

Sig i én linje hvad årsagen var — eller at fejlen ikke kunne reproduceres, og hvad der skal til.

Rapporten har ét punkt til afgørelse: **rettelsen.** Bliver den en opgave, er *Færdig når* rapportens *Sådan ser man at det virker*. Forebyggelsen og noterne undervejs er til orientering; skal noget af det laves, er det et emne mennesket siger ja til.

Er årsagen strukturel, er rettelsen ikke én opgave, men et interview.
