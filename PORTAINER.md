# Fra repo til kørende stack i Portainer

Til dig der skal have en app op som Git-stack i Portainer, klik for klik.
Det gøres én gang pr. app; derefter er hver release en commit på `main`,
som Portainer selv opdager.

Hvorfor det er sat sådan op, og hvad der skal være på plads i repoet først,
står i workflow-dokumentet `docs/workflows/docker-publish.md` i app-repoet
under *Opsætning af stacken i Portainer*. Den her er kun klikkene.

`<app>` nedenfor er appens navn, det samme som repoet hedder. Brug det
samme navn hele vejen — til kilden og til stacken — så det kan ses hvad der
hører sammen. `<org>` er organisationens navn på GitHub; hos os er det
`HJK-automatisering`, hos andre noget andet.

## Før du begynder

- `deploy/docker-compose.yml` ligger på `main` i app-repoet og består lint.
- Imaget findes i GHCR i den version compose-filen peger på.
- Du har værdierne til alle variabler compose-filen bruger som `${NØGLE}`.
  Navnene står i `.env.example` i repoet. `CONTACT_EMAIL` er altid med:
  adressen på den der er kontaktperson for stacken.
- Du ved hvem der skal vedligeholde løsningen. Ejeren i Portainer er ikke
  en mærkat; den bestemmer hvem der overhovedet kan se, rette og genudrulle
  kilden og stacken. Står ejeren på **Administrators**, er det kun
  Portainers administratorer, og så er vedligeholdet deres. Hører løsningen
  til en forvaltning, er det forvaltningen der vedligeholder den, og så
  skal forvaltningens team eje både kilden og stacken.

Du skal ikke lave et token i GitHub. Portainer læser alle organisationens
repos med ét fælles login, som den der administrerer
Portainer ejer og fornyer.

## Del 1 — Git-kilden i Portainer

Kilden er Portainers adgang til app-repoet. Den læser kun; den skriver aldrig.

1. Klik på **Sources** under **App Delivery** i menuen til venstre.
2. Klik på **Add New**.
3. Skriv `<app>` i **Source Name**.
4. Indsæt repoets adresse i **Repository URL**, på formen
   `https://github.com/<org>/<app>`. Uden `.git` til sidst.
5. Vælg **GitHub** som **Git Provider**.
6. Vælg det fælles login i stedet for at skrive brugernavn
   og adgangskode. Står det ikke til valg, eller fejler kilden i trin 8 med
   en adgangsfejl, er repoet ikke dækket af login'et. Det retter den der
   administrerer Portainer; lav ikke et token selv.
7. Slå **Enable polling** til, og sæt intervallet til `5m`. Det er den
   længste ventetid fra en release committer til Portainer udruller den.
   Webhook er ikke en mulighed: GitHub kan ikke nå serveren.
8. Klik **Continue**.

   Næste skridt er **Ownership**: hvem der skal vedligeholde kilden. Hører
   løsningen til en forvaltning, vælger du **Restricted** og
   forvaltningens team under **Authorized teams**. Lad den kun stå på
   **Administrators**, hvis det er Portainers administratorer der skal
   vedligeholde løsningen; ingen andre kan så rette kilden. Klik derefter
   **Create**.

## Del 2 — Stacken

9. Klik på **Stacks** i menuen, og dernæst **Add stack**.
10. Skriv navnet i **Name**: `<app>`.
11. Vælg **Repository** under **Build method**. Ikke *Web editor*, ikke
    *Upload*.
12. Vælg kilden fra trin 3 under **Source**.
13. Kontrollér at **Repository reference** peger på `main`, skrevet
    `refs/heads/main`. Det er den gren deploy-jobbet committer til. Et tag
    eller en anden gren giver en stack der aldrig opdateres.
14. Ret **Compose path** til `deploy/docker-compose.yml`. Standardværdien
    er en anden, og med den finder Portainer ingen fil.
15. Variablerne. Enten **Load variables from .env file** med en fil fra din
    egen maskine, eller **Add an environment variable** én ad gangen, med
    navn præcis som i `${NØGLE}` i compose-filen. En variabel der mangler,
    giver ingen fejl: Docker Compose sætter den til tom, og appen starter
    med en tom forbindelsesstreng. Tjek listen mod `.env.example`, før du
    går videre. **Filen med værdierne må aldrig ind i repoet.** Slet den fra
    maskinen, når stacken kører; værdierne ligger nu på stacken.

    Glem ikke **`CONTACT_EMAIL`**, med mailadressen på stackens
    kontaktperson. Compose-filen sætter den i labelen `hjk.kontakt`, og
    overvågningen af Docker-værten, `HJK-Automatisering/docker-monitor`,
    sender adressen en ugentlig rapport om sårbarheder og en morgenmail om
    containere der er gået ned. Uden den får stacken ingen mail, og intet
    siger det. Har appen bundlinjen, viser den samme adresse.

    Har appen bundlinjen fra designstandarden, skal den også have
    **`TEAM_NAME`**, med navnet på teamet der har udviklet den. Appen nægter
    at starte uden `TEAM_NAME` og `CONTACT_EMAIL`, og loggen siger hvilken
    der mangler.
16. Vælg organisationens registry under **Select registries**. Det er det
    der lader Portainer logge ind på `ghcr.io` og pulle imaget. Står der
    intet at vælge, er registryet ikke givet adgang til miljøet; det gør
    den der administrerer Portainer, ikke du.
17. Lad **Re-pull image** og **Force redeployment** stå slået fra, hvis
    felterne vises. Versionstags flytter sig aldrig, så der er intet at
    hente igen, og en tvungen genudrulning genstarter containerne hvert
    interval uden grund.
18. Klik på **Deploy the stack**. Udrulningen kører i baggrunden. At siden
    svarer, betyder at anmodningen er modtaget, ikke at containerne kører.
19. Ejeren, altså hvem der skal vedligeholde stacken. Åbn stacken, og find
    **Ownership**; den står på **Administrators** fra start. Hører løsningen til en forvaltning,
    vælger du **Restricted**, vælger samme forvaltnings team som på kilden i
    trin 8, og klikker **Update ownership**. Kilden og stacken skal have
    samme ejer; ellers kan forvaltningen se stacken, men ikke den kilde den
    kommer fra, eller omvendt. Lad den kun stå på **Administrators**, hvis
    det er Portainers administratorer der skal vedligeholde stacken.

## Del 3 — Tjek

20. Stacken står som kørende, og hver service har en container i *running*.
    Står en i *created* eller genstarter den, så læs containerens log først
    og stackens log dernæst. Loginfejl mod `ghcr.io` er registryet fra
    trin 16; en manglende fil er stien fra trin 14.
21. Containerens log viser `APP_VERSION` ved opstart, og det er versionen
    fra compose-filen.
22. Proxyen finder appen på aliaset fra compose-filen.
23. Første release: tag og push en version, følg kørslen i Actions, og vent
    de fem minutter ud. Compose-filen på `main` viser den nye version,
    stacken viser den nye commit, og containerens log viser den nye
    `APP_VERSION`. Vil du ikke vente, gør **Pull and redeploy** på stacken
    det samme med det samme.

Så er appen i drift fra Git. Ret aldrig image-linjen i Portainers editor
eller i hånden derefter; næste release overskriver den.

Skal appen bag login, så kun én gruppe kan åbne den, fortsætter du i
`AUTHENTIK.md` og derefter `NGINX-PROXY-MANAGER.md`.

## En kilde med sit eget token

Kilder der er oprettet før det fælles login, har deres eget token, typisk kaldt
`portainer-<app>` i GitHub. Flyt dem over, så de ikke stopper den dag
tokenet udløber:

1. Åbn kilden under **App Delivery → Sources**, og vælg det fælles login i
   stedet for brugernavn og adgangskode. Kilden gemmes; stacken rører du
   ikke.
2. Slet det gamle token i GitHub, når kilden har pollet én gang uden fejl.

## Når det delte login udløber

Tokenet bag det fælles login udløber, og når det gør, stopper udrulningerne
stille for alle apps på én gang: Actions er grøn, Portainer henter bare
ikke noget nyt, og ingen får besked. Det ejer den der administrerer
Portainer, ligesom registryets token. Fornyelsen sker ét sted, og alle
kilder følger med. Spørg hvornår de to udløber, hvis du vil vide det.
