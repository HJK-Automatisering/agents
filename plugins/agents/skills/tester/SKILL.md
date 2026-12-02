---
description: "Sætter tester-agenten til at skrive de tests en opgave beder om, eller til at prøve sammenhængen på tværs og skrive en rapport. Den eneste rolle der skriver testkode. Rører aldrig produktionskoden."
disable-model-invocation: true
---

# tester

Send `tester`-agenten af sted med Agent-værktøjet, `subagent_type: agents:tester`. Sig i én linje at du sender den af sted, og hvilket job den har.

## Job 1 — tests til en opgave

**Brug den når** `developer` er tilbage, og opgavens *Færdig når* beder om tests. Det spørger du ikke om igen — mennesket sagde ja til dem i planen.

**Giv den:** stien til opgavefilen og grenens navn, og sig at det er job 1.

**Bagefter:** fejler en test, sendes `developer` tilbage på samme opgave med testens navn og fejlbeskeden. Efter to runder spørger du mennesket. Består de, giver du mennesket opsummeringen.

## Job 2 — sammenhængen på tværs

**Brug den når** der er noget at prøve på tværs — typisk efter en samlet leverance. Ikke fordi en opgave blev bygget. Spørg mennesket først, med din anbefaling.

**Giv den:** hvad der skal prøves — som standard det der er bygget siden sidste rapport — og sig at det er job 2.

**Bagefter:** hvert punkt i rapporten får en afgørelse under `## Afgørelser`. Skal der en test til, er det en opgave med testen i *Færdig når*.
