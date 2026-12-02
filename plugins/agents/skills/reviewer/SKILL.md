---
description: "Sætter reviewer-agenten til at finde hvad der kan fjernes eller forenkles i noget der er bygget, uden at Færdig når holder op med at holde. Kører isoleret og rapporterer; den retter ikke selv."
disable-model-invocation: true
---

# reviewer

Send `reviewer`-agenten af sted med Agent-værktøjet, `subagent_type: agents:reviewer`. Sig i én linje at du sender den af sted, og hvad den skal se på.

## Brug den når

Mennesket siger ja — typisk når omfanget i opsummeringen er ude af proportion med *Færdig når*. Ikke efter hver opgave, og ikke undervejs.

## Giv den

- **Grenen og opgavefilen.** Som standard grenen mod default-branchen.
- Hvad du allerede ved.

## Bagefter

Sig i én linje at den er tilbage, og hvor mange fund der er i hver gruppe.

Hvert fund får en afgørelse under `## Afgørelser`. **Fjern og forenkl** kan udføres uden at nogen tænker, og bliver typisk én opgave tilsammen. **Adfærd** vurderes hver for sig. Kan et fund kun løses ved at lægge arkitekturen om, er det et interview og ikke en opgave.

Den retter intet. Det er dens mandat og ikke en lås; den har `Write` til sin rapport.
