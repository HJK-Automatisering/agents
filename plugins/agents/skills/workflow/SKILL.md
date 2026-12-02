---
description: "Tilføjer et fælles workflow til projektet — fx docker-publish, der linter compose-filen, bygger og publicerer et container-image når der pushes et versionstag, og skriver versionen ind i compose-filen ved udrulning. Viser hvad der findes, spørger ja eller nej, og kopierer filerne ind."
disable-model-invocation: true
---

# workflow

Følg `AGENTS.md` i projektets rod. Findes den ikke, er projektet ikke sat op — sig `kør /agents:kickoff først` og stop.

Du tilbyder de fælles workflows der ligger i denne skill-mappe, og lægger dem valgte ind i projektet.

Du **foreslår ikke af dig selv**. Tilbuddet kommer fra `status`, under *Muligheder*. Bliver du kaldt, viser du hvad der findes.

## Proces

### 1. Find ud af hvad der allerede er valgt

Kig i `docs/workflows/` og i projektets `CLAUDE.md`. Et workflow der allerede er lagt ind, tilbyder du ikke igen — du siger at det er der.

### 2. Vis hvad der findes

Læs hver `.md`-fil i denne mappe. Vis `navn` og `formål` for hver, og spørg **ja eller nej pr. workflow**.

Foreslå **ja** når feltet `foreslå-ja-når` passer på projektet — det afgør du ud fra projektets `CLAUDE.md` og `docs/projekt.md` hvis den findes, ikke ud fra et gæt. Kan du ikke afgøre det, foreslår du nej og siger hvorfor.

Siges der nej, skriver du én linje i `docs/decisions/log.md` — *nej til <navn>*, med grunden hvis den blev sagt. Så nævner `status` det ikke igen.

### 3. Læg det valgte ind

For hvert ja:

1. Kopiér hver post i workflowets `filer:`-felt fra `fra` til `til`. **Overskriv aldrig en destination der findes** — sig det og stop for netop det workflow.
2. **Sæt `service` i den kopierede kalders deploy-job.** Findes `deploy/docker-compose.yml`, læses servicenavnene under `services:`, og `service` sættes til dem der skal have det byggede image — flere adskilles med komma, `web,worker`. Kan det ikke afgøres ud fra filen, hvilke der skal have det, så spørg. Findes filen ikke, står `service` på skabelonens `web`, og den manglende compose-fil bliver en forudsætning i trin 4. **Gæt aldrig på navnet.**
3. Læg selve workflow-dokumentet i `docs/workflows/`.
4. Nævn det i projektets `CLAUDE.md` under et afsnit `## Valgte workflows`. Findes afsnittet ikke, opret det.

### 4. Forudsætningerne bliver ét emne

Læs workflowets afsnit om forudsætninger, og find dem projektet **ikke** opfylder i dag — en manglende `Dockerfile`, en indstilling der skal sættes i GitHub, et tag der ikke findes.

- **I chatten:** list dem, én linje hver, og **markér dem der er menneskets trin** — det der gøres i GitHub, i Portainer eller på serveren, og som ingen rolle kan gøre.
- **På `docs/BOARD.md`** under `## Kommende`: ét emne, uden nummer — *Gør <navn> klar til første kørsel.* Listen står i workflow-dokumentet i `docs/workflows/`.

Antag aldrig at nogen selv opdager dem. Et workflow der lykkes uden at gøre hvad man tror, er værre end et der fejler.

## Du må ikke

- Ændre kode. Du kopierer filer og skriver på `BOARD.md`, i `CLAUDE.md` og — ved et nej — én linje i beslutningsloggen. Intet andet.
- Tilpasse et workflow til projektet. Afviger projektet fra standarden, sættes det via workflowets egne `inputs` i den kopierede kalder — ikke ved at rette i det fælles. `service` i trin 3 er det eneste input du selv sætter.
- Lægge et workflow ind som ikke blev sagt ja til.

## Lukning

Forudsætningerne er ét **emne**, ikke en opgave. Det får ikke nummer her — `architect` gør det til en opgave, hvor menneskets trin står som menneskets.

```
LUKNING
Skrevet:      .github/workflows/docker-publish.yaml, docs/workflows/docker-publish.md, docs/BOARD.md, CLAUDE.md
Åbent:        docker-publish er ikke klar til første kørsel — tre forudsætninger, én af dem din
Næste:        /agents:architect — gør docker-publish klar til første kørsel
Uskrevet:     intet
```

Er alle forudsætninger opfyldt, er der ikke noget næste skridt — men sig hvad der skal til for at workflowet kører. `docker-publish` udløses kun af et versionstag: uden et tag bygges der aldrig, og der kommer ingen fejl der fortæller det. Skriv `Næste: intet` og sig det i samtalen.
