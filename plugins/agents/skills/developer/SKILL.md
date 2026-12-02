---
description: "Sætter developer-agenten til at bygge én opgave fra docs/tasks/, når planen har fået et ja. Kører isoleret, skriver koden og sine valg i opgavefilens noter. Skriver ikke tests — det gør tester."
disable-model-invocation: true
---

# developer

Send `developer`-agenten af sted med Agent-værktøjet, `subagent_type: agents:developer`.

## Brug den når

Mennesket har sagt ja til planen, opgaven står `planlagt` uden `ÅBENT` punkter, og alt i dens `Afhænger af` er `afsluttet`. Ellers er opgaven ikke klar.

Sig i én linje at du sender den af sted, og hvad den skal bygge.

## Giv den

- **Stien til opgavefilen.** Én opgave.
- Hvad du allerede ved om koden.
- **Sendes den tilbage fordi en test fejler:** testens navn og fejlbeskeden.

Ikke mere. Den læser kontrakten, opgaven og koden selv.

## Bagefter

Sig i én linje at den er tilbage. Står der tests i *Færdig når*, sendes `tester` af sted nu. Ellers læser du noterne og giver mennesket opsummeringen. **Der bygges kun på én opgave ad gangen.**
