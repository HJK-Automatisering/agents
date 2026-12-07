---
description: "Sætter tester-agenten til at skrive de manglende tests før en større udgivelse, eller til at prøve sammenhængen på tværs og skrive en rapport. Den eneste rolle der skriver testkode. Kører kun når du beder om det, aldrig pr. opgave."
disable-model-invocation: true
---

# tester

Send `tester`-agenten af sted med Agent-værktøjet, `subagent_type: agents:tester`. Sig i én linje at du sender den af sted, og hvilket job den har.

**Kun når mennesket har sagt ja.** Aldrig efter hver opgave, og aldrig før en rettelse som `0.2.1`.

## Job 1 — tests før en udgivelse

**Brug den når** der skal udgives en version der hæver første eller andet tal, og mennesket siger ja til at testene skrives først.

**Giv den:** det sidste versionstag, så den ved hvad der er bygget siden, og sig at det er job 1.

**Bagefter:** sig hvor mange tests den tilføjede. Fejler nogen, bliver alle fejlene til én opgave til `developer`.

## Job 2 — sammenhængen på tværs

**Brug den når** mennesket vil have prøvet om det byggede hænger sammen.

**Giv den:** hvad der skal prøves — som standard det der er bygget siden sidste rapport — og sig at det er job 2.

**Bagefter:** hvert punkt i rapporten får en afgørelse under `## Afgørelser`.
