# Ændringer

Nyeste øverst. Én sektion pr. udgivelse.

Posten skrives **før** versionen bumpes — den er teksten der skal i mailen til
udviklerne. Se `PLUGIN.md`.

Ved hver ny version skal begge køres — `plugin update`, ikke `plugin install`.
Aflæs først scope'et med `claude plugin list`, og kør `update` med det scope der
står der:

```
claude plugin marketplace update hjk-agents
claude plugin update agents@hjk-agents --scope user
```

Står der `Scope: managed`, er plugin'et leveret centralt, og den anden linje er i
stedet:

```
claude plugin update agents@hjk-agents --scope managed
```

`install` er en no-op på et plugin der allerede er installeret, og `update` beder
om en genstart af klienten før den nye udgave er i brug.

---

## 2.1.0

Kontrakten er bumpet fra version 32 til 33. **Kør `/agents:update` i hvert
projekt.**

### `tester` kører ikke længere ved hver opgave

Tests tog for meget tid. I et projekt var testkoden næsten lige så stor som
selve koden, og det meste af udviklingstiden gik hos `tester`.

- **En opgave har ingen tests.** Forløbet er planen, `developer` og
  opsummeringen. `developer` kører de tests der findes for det den har rørt, og
  linteren — ikke hele suiten.
- **`tester` kører kun når du siger ja.** `architect` spørger før en udgivelse
  der hæver første eller andet tal, fx `0.3.0` eller `1.0.0`. Ved en rettelse som
  `0.2.1` spørger den ikke.
- **Én test pr. regel**, og kun hvor en fejl ikke kan ses når du prøver
  funktionen, og hvor den koster noget: en tærskel, en beregning, data der
  maskeres eller slettes, adgang. Ikke udseende, tekst eller markup, ingen
  varianter, og ikke gennem siderne.
- **Fejlende tests bliver én opgave** til `developer`, ikke runder frem og
  tilbage.

### Igangværende arbejde

En opgave der står `planlagt` eller `i-gang` med tests i *Færdig når*: testene
bygges ikke længere med opgaven. Vil du have dem, så sig det til `architect`
før næste større udgivelse. Eksisterende tests bliver stående.

---

## 2.0.0

Rollerne er skrevet om, så de laver mindre, og så du kan se hvad der sker.
Kontrakten er bumpet fra version 31 til 32, og designstandarden fra 4 til 5.
**Kør `/agents:update` i hvert projekt.** Den fortæller selv hvad der ændrer sig.

### Det du mærker

- **Lille eller stort.** `architect` foreslår om arbejdet er lille eller stort,
  og du afgør. Noget lille får højst ét spørgsmål og en kort opgave.
- **Planen før der bygges.** Du ser hvad der bygges, hvad der ikke røres, og om
  der skrives tests. Intet bygges før du siger ja.
- **Én linje når en rolle sendes af sted, og én når den er tilbage.**
- **En opsummering bagefter:** hvad blev lavet, hvorfor, hvad blev ikke lavet,
  hvor stort er det i filer og linjer, og hvordan du prøver det.
- **Gennemgang på forlangende.** Bed `architect` forklare det byggede. Skal noget
  rettes, er det en ny opgave.
- **Samling.** Hænger flere emner sammen, foreslår `architect` at bygge dem som
  én opgave.

### Rollerne

- **`developer`** bygger det mindste der opfylder *Færdig når*, og skriver sine
  valg i opgaven. Den skriver ikke længere tests.
- **`tester`** skriver al testkode, og kun når planen siger tests.
- **`reviewer`** finder hvad der kan fjernes eller forenkles. Tjekket mod
  kontraktens driftsregler er flyttet til `security`.
- **`security`** har to dele: sikkerhed, og om løsningen er klar til drift.
- **`debugger`** bruges kun når ingen kender årsagen til en fejl.
- **`scout`** kan også kortlægge jeres egen kode, når I har mistet overblikket.
  Kortets første del er skrevet til et menneske.
- **`status`** siger også hvad projektet mangler efter kontrakten, og hvilke
  tilbud fra plugin'et det kan vælge. Intet bliver et emne, før du beder om det.
- **`kickoff`** skriver omkring otte filer i én commit. README og dokumentet til
  I-sikkerhed venter, til der er noget at beskrive, og mapperne oprettes når de
  bruges.

### Mindre at læse

Kontrakten er skåret fra omkring 9.000 til 5.000 ord og har to dele: en kerne
alle roller bruger, og driftsreglerne, som kun gælder når projektet har det de
handler om. Beslutningsloggen får kun valg der ændrer løsningen; et afvist fund
begrundes i rapporten. Rapporternes afsnit *Afledte numre* hedder nu
*Afgørelser*. Ældre rapporter virker stadig.

`GUIDE.md` og `OPSAETNING.md` er fjernet. `README.md` har det I skal bruge:
installation, opdatering, hvordan det fungerer, og hvordan et projekt tilpasser
reglerne.

### Bundlinjen følger designstandarden

Bundlinjens regler er flyttet fra kontrakten ind i `docs/design/design.md`. Selve
reglerne er de samme. `/agents:update` henter den nye udgave af standarden i
projekter der har den.

### Agenterne har en shell på Windows

Alle agenter har nu både `Bash` og `PowerShell`. På en maskine hvor Claude Code
kun tilbyder PowerShell, havde de før ingen shell: `developer` kunne hverken
oprette en gren eller committe. Agenterne stopper også kun de processer de selv
har startet, ved deres proces-id.

### Igangværende arbejde

- En opgave der er i gang, og hvis *Færdig når* har tests: `developer` skriver dem
  ikke længere. `architect` sender `tester` af sted bagefter.
- Et `## Åbne punkter` i `docs/projekt.md` fra en ældre udgave lukkes af
  `/agents:update`, ét punkt ad gangen.

---

## 1.12.0

Kontrakten er bumpet fra version 30 til 31, og `docker-publish` fra
skabelon-version 7 til 8. **Kør `/agents:update` i hvert projekt.** Den bringer
`AGENTS.md` ajour, og i projekter med workflowet også dokumentet i
`docs/workflows/`. Kalderen er den samme.

### Kun netværkene `proxy` og `mail`

Compose-lint i `HJK-Automatisering/workflow` tillader fra `v1.9.0`, som `v1`
peger på, kun to eksterne netværk: `proxy` til Nginx Proxy Manager og `mail`
til mail-client. Begge er oprettet på værten uden en stak og har
adgangskontrollen *Public* i Portainer. De gamle navne
`nginx-proxy-manager_default` og `mail-client_default` giver én fejl pr. linje,
hvor de står, og kan ikke undtages.

**Står `mail-client_default` i jeres compose-fil, så ret det til `mail`**, og
kald API'et på `http://mail-client-api:8000` med headeren `X-API-Key`. Nøglen
står i compose-filen som `${NAVN}` og sættes som stakkens variabel. `mail` er
kun til stakke der kalder mail-client.

Kontrakten har et nyt afsnit, `## En stak og dens netværk`. Det siger hvilke
netværk en service står på, og at en stak aldrig tilslutter sig en anden staks
netværk: den arver den staks adgang i Portainer og fejler, når stakken ejes af
et andet team. Rollerne foreslår hverken de gamle navne eller en undtagelse for
`eksternt-netvaerk` uden et ja fra jer. `reviewer` og `security` melder et brud
som fund.

### Workflow-dokumentet har alle 19 regler

Regeltabellen i `docs/workflows/docker-publish.md` følger README i
`v1.9.0` og har nu også `implicit-netvaerk` og `kontakt`. Eksemplet på en
undtagelse for en anden stacks netværk er fjernet. I referencefilen står `db`
nu på `default`, skrevet ud, så filen består `implicit-netvaerk`.

---

## 1.11.0

`docker-publish` er bumpet fra skabelon-version 6 til 7. **Kør
`/agents:update` i hvert projekt med workflowet.** Den bringer dokumentet i
`docs/workflows/` ajour; kalderen er den samme.

### Proxyens netværk hedder `proxy`

Proxyens netværk på Docker-værten hedder nu `proxy`, ikke
`nginx-proxy-manager_default`. Det er oprettet direkte på værten, uden en stak,
og har adgangskontrollen *Public* i Portainer, så alle teams kan sætte deres
stakke på det. Det gamle netværk lukkes.

Compose-lint i `HJK-Automatisering/workflow` kræver `proxy` fra `v1.8.0`, som
`v1` peger på. Det gamle navn giver én fejl pr. linje, hvor det står, og kan
ikke undtages. **Står det i jeres compose-fil, så ret det til `proxy`** — både
under tjenestens `networks:` og på topniveau. Aliaset følger med uændret.

`docs/workflows/docker-publish.md` bruger `proxy` i reglerne og i
referencefilen. Tabellen *Når noget ikke sker* har en ny række om fejlen
`forbidden to join this network`, som kommer, når netværket mangler sin
adgangskontrol i Portainer.

`NGINX-PROXY-MANAGER.md` og `AUTHENTIK.md` siger `proxy`, hvor netværket nævnes.

---

## 1.10.0

Kontrakten er bumpet fra version 29 til 30. **Kør `/agents:update` i hvert
projekt.**

### Et dokument til I-sikkerhed i hvert projekt

Hvert projekt får `docs/sikkerhed.md`: det dokument der sendes, når nogen
henvender sig til I-sikkerhed om løsningen. Det siger hvad løsningen gør, hvilke
data den rører, hvilke systemer den taler med, hvor den kører, hvem der har
adgang, hvad der logges, hvordan der tages backup, og hvornår den sidst er
gennemgået for sikkerhed.

Kontrakten har et nyt afsnit, `## Dokumentet til I-sikkerhed`. Dokumentet
beskriver opsætningen, ikke navnene: *egen SQL Server*, *egen stak i Portainer*,
*dedikeret tjenestebruger*. Det nævner aldrig servere, databaser, brugere,
adresser, personer eller svagheder. Et afsnit uden svar står som *Ikke
afklaret* og bliver et emne.

`kickoff` skriver den første udgave i et nyt projekt ud fra interviewet.
Derefter ejer `architect` dokumentet og retter det, før en opgaves gren lukkes,
når opgaven har ændret data, systemer, drift, adgang, logning eller backup.
`developer` skriver ændringerne i sine noter, og `reviewer` og `security`
melder det, når dokumentet mangler eller ikke passer.

**I et projekt der allerede kører**, opretter `/agents:update` ikke dokumentet.
`architect` gør det til et emne og skriver det sammen med dig, når du siger til.

Skabelonen ligger i `plugins/agents/skills/kickoff/sikkerhed.md`. Kommer der en
skabelon fra I-sikkerhed, er det den fil der rettes.

---

## 1.9.0

Kontrakten er bumpet fra version 28 til 29, og `docker-publish` fra
skabelon-version 5 til 6. **Kør `/agents:update` i hvert projekt.** I
projekter med workflowet bringer den også dokumentet i `docs/workflows/`
ajour; kalderen er den samme.

### Hver stak har en kontaktperson

Overvågningen af Docker-værten, `HJK-Automatisering/docker-monitor`, sender
stakkens kontaktperson en ugentlig rapport om sårbarheder og en morgenmail om
containere der er gået ned. Den finder adressen i labelen `hjk.kontakt`. En
stak uden labelen får ingen mail, og intet siger det.

Kontrakten har et nyt afsnit, `## En stak og dens kontaktperson`. Hver stak
har labelen `hjk.kontakt: ${CONTACT_EMAIL}` på mindst én tjeneste i
compose-filen, og `CONTACT_EMAIL` står i `.env.example` uden værdi. Værdien
sættes kun på stakken i Portainer. Det er den samme variabel som bundlinjens
adresse, så har appen bundlinjen, er det én person og én værdi.

`architect` skriver labelen i opgaven, når en stak sættes op eller flyttes ind
i git. `developer` sætter den i compose-filen, og `reviewer` og `security`
melder det, når den mangler. Står der en stak i drift uden labelen, bliver det
et emne.

`docs/workflows/docker-publish.md` har labelen i referencefilen og
`CONTACT_EMAIL` i opsætningen af stacken. `PORTAINER.md` nævner variablen, hvor
variablerne sættes.

---

## 1.8.0

Kontrakten er bumpet fra version 27 til 28. **Kør `/agents:update` i hvert
projekt.**

### Design kun når du vælger det

Designstandarden er et tilbud, ikke et krav, heller ikke for nye projekter.
Uden standarden laver `architect` ingen emner om standard eller bundlinje. Den
nævner standarden én gang som en mulighed, og `reviewer` melder intet om dem.
Bundlinjen følger standarden og gælder kun projekter der har lagt den ind med
`/agents:design`. Reglen om nye stylesheets uden Ctrl+F5 gælder stadig alle
webløsninger og står nu i sit eget afsnit.

### Workflowet foreslås ved udrulning via Portainer

Skal et projekt udrulles via Portainer og har det ikke `docker-publish`,
foreslår `architect` `/agents:workflow`. Siger du nej, nævner den det ikke
igen.

---

## 1.7.0

Kontrakten er bumpet fra version 26 til 27. **Kør `/agents:update` i hvert
projekt.**

### Proxyens adgangslog for apps bag Authentik

Kontraktens afsnit om en app bag Authentik har et ottende punkt: kan adressen
bære persondata, fx et navn i en søgning, er proxy-værtens adgangslog slået fra
i alle tre `location`-blokke. Punktet er proxy-værtens og ikke appens. Du sætter
det selv efter `NGINX-PROXY-MANAGER.md`, og `architect` lukker opgaven når
tjekket er kørt. `security` tjekker punktet før en udrulning, når den kan se
proxy-værten.

Guidens tjek af loggen bruger nu `N` som pladsholder for proxy-værtens nummer.
Kan tjekket ikke finde loggen, skal det først vise at nummeret er det rigtige.
Guiden viser også hvordan linjer fra før ændringen tømmes.

---

## 1.6.0

Kontrakten er bumpet fra version 25 til 26, og designstandarden fra version 3
til 4. **Kør `/agents:update` i hvert projekt.**

### Mørk tilstand er varm grå over i grøn

Standardens mørke tilstand har fået en ny palet: grå med et grønt skær, varm
hvid tekst og messing som accent i stedet for blå. Beskederne og fareknappen
følger paletten. Lys tilstand er uændret. **Har appen sine egne farver til
mørk tilstand ved siden af standarden, så se dem efter.** De følger ikke med af
sig selv.

### En ny udgave uden Ctrl+F5

Kontrakten har en ny regel: hver webløsning leverer sine stylesheets og
scripts, så en ny udgave bruges ved næste almindelige sidevisning. `reviewer`
melder det, når en fil kan blive hængende i browserens lager. **Har en løsning
i drift brug for Ctrl+F5 efter en udgivelse, så bed `architect` om en opgave på
den.**

---

## 1.5.0

Kontrakten er bumpet fra version 24 til 25, og designstandarden fra version 2
til 3. **Kør `/agents:update` i hvert projekt.**

### Bundlinjen står centreret

Bundlinjen står nu centreret nederst på hver side, i alle webløsninger. Reglen
står i kontrakten, så den gælder også løsninger der ikke bruger standarden.
Standardens stylesheet centrerer den af sig selv. Teksten og indstillingerne er
de samme som før. **Står bundlinjen i venstre side i en løsning uden
standarden, så bed `architect` om en opgave på den.**

### Guiden

`GUIDE.md` siger nu at kopierne af kontrakten, workflows og designstandarden
alle kan blive bagud, og hvad `/agents:update` gør ved hver af dem.

---

## 1.4.0

Kontrakten er bumpet fra version 23 til 24, og designstandarden fra version 1
til 2. Hooken siger at kontrakten er bagud i alle projekter, og at
`docs/design/` er bagud i de projekter der har lagt standarden ind. **Kør
`/agents:update` i hvert projekt.** Den bringer begge dele ajour.

### Rollerne følger designstandarden

Kontrakten har et nyt afsnit, *Webflader og designstandarden*:

- **Et nyt projekt med en webflade bruger standarden fra start.** Et projekt er
  nyt indtil sin første udgivelse — så længe der hverken findes et
  versionsnummer eller et versionstag.
- **En løsning i drift får standarden kun gennem en opgave I har sagt ja til.**
  Ingen rolle bygger udseendet om i forbifarten.

`architect` gør det til et emne på BOARD, når et projekt mangler standarden
eller bundlinjen. `reviewer` melder fund, når en webflade går uden om
standarden, eller når kopien i `docs/design/` er rettet. Skitser fra
`/agents:mockup` bruger standardens udseende og viser bundlinjen med opdigtede
værdier.

### Bundlinjen gælder alle webløsninger

Reglen om bundlinjen er flyttet fra standardens dokument til kontrakten, så den
også gælder løsninger der ikke bruger standarden. Teksten og nøglerne er de
samme som i 1.3.0. **Har en løsning i drift ingen bundlinje, så bed `architect`
om en opgave på den.**

### Standardens stempel

Hooken siger til, når et projekts kopi af designstandarden er bagud, og
`/agents:update` bringer de tre filer i `docs/design/` ajour. Opdateringen
stopper, hvis der ligger ucommittede ændringer i mappen. Committede rettelser i
kopien overskrives — kopien må ikke rettes, og den gamle udgave står i git.

---

## 1.3.0

Intet skal opdateres i projekterne. Kontrakten står uændret på version 23, og
intet af det I gør i dag, holder op med at virke.

### Et fælles udseende for webløsninger

Der er et nyt kald, `/agents:design`. Det lægger en fælles designstandard ind
i et projekt med en webflade: farver, skriftstørrelser, afstande, hjørner og
fokusmarkering, og seks komponenter — knap, formularfelt, tabel, besked,
topbjælke og bundlinje. Det hele er ren CSS uden JavaScript, og alle navne
begynder med `hjk-`, så standarden kan stå ved siden af et framework uden at
ændre dets elementer.

Standarden følger maskinens lyse eller mørke tilstand, og en side kan
overstyre den. Hvert farvepar lever op til WCAG 2.1 AA i begge tilstande. Det
er ikke en påstand: kontrollen i plugin-repoet regner kontrasten efter ved
hver ændring.

Kaldet lægger tre filer i `docs/design/`, heriblandt en eksempelside, der kan
åbnes direkte fra disken. Det kobler ikke selv standarden på appen. I stedet
skriver det to emner på projektets BOARD, som `architect` gør til opgaver.

### En fast bundlinje

Hver webløsning viser nederst på hver side:

> Udviklet af TEAMNAVN. Ved udfordringer kontakt EMAIL. Version X.Y.Z

`TEAM_NAME` og `CONTACT_EMAIL` er påkrævede indstillinger på stakken, og
appen starter ikke uden dem. Versionen er `APP_VERSION`, som `docker-publish`
allerede bygger ind i imaget. Er den tom, fx ved lokal kørsel, udelades
versionsdelen.

**Har projektet en webflade, så kør `/agents:design`, og bed `architect` om
opgaverne på BOARD.**

Rollerne kender ikke standarden endnu. Skitser og gennemgange følger den ikke
af sig selv; det kommer i en senere udgave.

---

## 1.2.0

Kontrakten er bumpet fra version 22 til 23, så hooken siger at kontrakten er
bagud i alle projekter. **Kør `/agents:update` i hvert projekt.** Projekter
uden en app bag Authentik mærker ikke andet end selve opdateringen.

### En app bag Authentik

Kontrakten har et nyt afsnit, *En app bag Authentik*. Det gælder en app der
ikke har sit eget login, men står bag Authentik som forward auth i Nginx Proxy
Manager. Proxyens netværk er delt, så enhver container på det kan kalde appen
direkte og udgive sig for at være en hvilken som helst bruger.

Appen skal derfor kræve en delt nøgle fra proxyen og nægte at starte uden den.
Den må først læse `X-authentik-*`-headerne, når nøglen er tjekket. Den skal
også forbyde at blive vist i en ramme og give formularer et token.

Når en opgave sætter en app bag Authentik, skrives de syv punkter ind i
opgaven. Sikkerhedsgennemgangen holder appen op mod dem før en udrulning. En
app der stoler på headerne uden en nøgle, er et kritisk fund.

**Står der en app i drift bag Authentik, der ikke tjekker en nøgle, så bed om
en opgave på den.**

### To guider til mennesker

`AUTHENTIK.md` og `NGINX-PROXY-MANAGER.md` i roden af plugin-repoet fortsætter
hvor `PORTAINER.md` slutter. De tager en kørende stack hele vejen til en app
som kun én gruppe kan åbne, klik for klik og med et tjek til sidst.

---

## 1.1.0

Kontrakten er uændret. `docker-publish` er bumpet fra skabelon-version 4 til 5,
så hooken siger at kopien er bagud i projekter der har workflowet.
**Kør `/agents:update` i de projekter.** Kalderen er den samme; det er
dokumentet i `docs/workflows/` der bliver rettet.

### Ingen netværk uden grund i compose-filen

Docker-værten har kun plads til omkring 31 netværk, og Portainer løb tør. En
stack opretter sit eget `default`-netværk, så snart én service står på det —
også uden at det er skrevet. Med én service forbinder det ingenting.

`HJK-Automatisering/workflow` v1.4.0 har en ny lint-regel,
`unoedigt-netvaerk`: et netværk stacken selv opretter, må ikke have kun én
service på sig. Står servicen også på proxy-netværket, fjernes `default:`;
står den alene, sættes `network_mode: bridge`. Reglen kører i pull requests
og før hver udrulning, så en stack der bryder den, bliver rød på næste
release. Den kan undtages som de andre.

`docs/workflows/docker-publish.md` har reglen, en kommentar i referencen om
hvorfor `default:` står der, og en linje i fejlsøgningen om Portainers fejl.
Pladsen på værten kommer først tilbage, når de stacks der har et overflødigt
netværk, er rettet og udrullet igen.

---

## 1.0.0

Første udgivelse uden beta. Kontrakt-version 21 → 22.
**Kør `/agents:update` i hvert projekt.** Kontrakten har fået en regel om
README, og hooken siger at kopien er bagud, indtil den er opdateret.

### Tallet betyder noget fra nu af

Der kommer ikke flere betaer. Et patch-nummer (`1.0.1`) er en rettelse. Et
minor-nummer (`1.1.0`) er en ny regel eller rolle — og når kontrakten er
ændret, siger posten her at `/agents:update` skal køres. Et major-nummer
(`2.0.0`) betyder at noget du gør i dag, holder op med at virke.

### `architect` ejer projektets README

Indtil nu ejede ingen rolle `README.md`. Den blev skrevet af den der kom
forbi, oftest `developer` midt i en opgave — og så blev den teknisk og fulgte
ikke med.

Kontrakten siger nu hvad en README er: til mennesker der skal bruge, drive
eller overtage projektet, på dansk og i almindeligt sprog. Den siger hvad
projektet gør, hvordan man kommer i gang, hvilke indstillinger der skal sættes,
og hvor man læser mere. Hvordan koden er bygget op, hører ikke til der.

- **`kickoff`** skriver den første udgave. I et projekt der allerede kører,
  rører den ikke en eksisterende README, men sætter den på BOARD hvis den ikke
  lever op til kontrakten.
- **`architect`** ejer den og retter den på opgavens gren, før grenen lukkes,
  når opgaven har ændret noget en bruger mærker.
- **`developer`** rører den ikke, men skriver nye kommandoer og indstillinger
  i sine noter.
- **`reviewer`** melder den som et fund, når den er bagud, ikke er på dansk,
  eller er skrevet til en udvikler.

---

## 1.0.0-beta.28

Kontrakten er uændret. `docker-publish` er bumpet fra skabelon-version 3 til 4,
så hooken siger at kopien er bagud i projekter der har workflowet.
**Kør `/agents:update` i de projekter.** Kalderen er den samme; det er
dokumentet i `docs/workflows/` der bliver rettet.

### Kun én udgave af `docker-publish`: den der kalder `HJK-Automatisering/workflow`

Plugin'et havde en selvstændig udgave, `docker-publish-standalone.yaml`, der
byggede uden at kalde workflow-repoet. Den var en kopi fra før lint, udrulning
og beskyttede versionstags, og den fulgte ikke med: ældre actions, kun amd64,
ingen `protect_release_tags`, ingen lint og ingen udrulning. Den er fjernet.
Workflow-repoet er offentligt, så også repos uden for organisationen kan kalde
det. Mangler et projekt noget, tilføjes et input i workflow-repoet.

### `/agents:update` overskriver ikke længere et projekts eget workflow

En fil på skabelonens sti blev regnet som plugin'ets kopi alene på navnet. Et
projekt med sit eget `docker-publish.yaml` — med test-job, arm64 og egen
udrulning — fik det erstattet af standalone-udgaven, fordi filen ikke havde en
`uses:`-linje og dokumentet i `docs/workflows/` manglede.

Nu er en fil kun plugin'ets, hvis den kalder `HJK-Automatisering/workflow`.
Gør den ikke det, rører `/agents:update` hverken filen eller dokumentet, siger
at projektet har sit eget workflow, og peger på `/agents:workflow` hvis det
skal skifte.

### `env-fil`-reglen som i workflow v1.3.0

Dokumentets regeltabel siger nu det samme som workflow-repoets README: en
committet `.env` eller `stack.env` fejler kun i compose-filens egen mappe.

---

## 1.0.0-beta.27

Kontrakten er uændret; `/agents:update` er ikke nødvendig.

### `developer` kører ikke længere hele testsuiten

Rollen kørte alle tests efter hver opgave, ofte to gange og nogle gange
flere. I et nyt projekt tager det sekunder. I et projekt med en moden suite
tager det et kvarter pr. kørsel, og en opgave kunne bruge over en halv time
på at vente på den.

Nu kører `developer` testene for de moduler den har ændret, dem den selv har
skrevet, og linteren. Hele suiten er `tester`s og prøves når `architect`
sender den af sted. Skal suiten være grøn før en opgave er færdig, skrives det
i opgavens `Færdig når` — så kører `developer` den én gang, til sidst.

`architect` beder heller ikke længere `developer` om at køre hele suiten, og
kører den ikke selv efter returen.

---

## 1.0.0-beta.26

En ny rolle, `mockup`. Kontrakt-version 20 → 21.
**Kør `/agents:update` i hvert projekt.** Kontrakten har fået regler for
skitser, og hooken siger at kopien er bagud, indtil den er opdateret.

### `/agents:mockup` — en klikbar skitse i mødet med slutbrugeren

Til projektkonsulenter der sidder med en slutbruger og vil vise *"kunne det
her være en løsning?"*. Rollen viser en skitse med fiktive data med det samme
og retter den til mens I ser på. Den gætter frem for at spørge, og skriver
hvert gæt og hver reaktion ned undervejs.

Skitsen er én HTML-fil der åbnes direkte: ingen installation, intet netværk,
og et bånd øverst der siger at data er fiktive. Den viser aldrig rigtige data,
heller ikke i et projekt der kører — der låner den kun datamodellens form.

- **I en tom mappe** opretter den kun `docs/mockups/`. Ingen git, ingen
  kontrakt. Kør `/agents:kickoff` bagefter, når der skal bygges noget.
- **I et projekt sat op med metoden** arbejder den på sin egen gren,
  `mockup-NNNN-slug`, committer kun skitsemappen, og pusher kun efter et ja.

Afsnittet *Til konsulenter* i `GUIDE.md` beskriver resten.

### Skitsen bliver til arbejde for de andre roller

En skitse er en rapport. `architect` læser dens noter og gør hver reaktion,
hvert fravalg og hvert åbent punkt til en opgave — eller afviser det med en
begrundelse. Skitsen selv bygges aldrig videre på; opgaverne bygges forfra.
`status` viser skitser der ikke er behandlet, også dem der kun ligger på
deres egen gren.

Starter projektet fra en skitse, læser `kickoff` noterne før første spørgsmål
og lægger dem frem som udkast, du bekræfter eller retter.

### Hooken og `update`

I en mappe hvor der kun ligger skitser, siger hooken nu
`SKITSER, INTET PROJEKT ENDNU` i stedet for at bede om ikke at skrive filer.

`update` stopper ikke længere fordi et projekt mangler en mappe som en rolle
selv opretter første gang den bruges — `docs/mockups/`, `docs/workflows/` og
`docs/map.md`.

---

## 1.0.0-beta.25

Workflow-skabelonen `docker-publish` 2 → 3. Kontrakt-version uændret på 20.
**Kør `/agents:update` i hvert projekt der har workflowet.** Kaldet spørger om
navnet på servicen, og i et projekt med to deploy-jobs stopper det og foreslår
at slå dem sammen.

### Kalderen følger workflow-repoets v1.2.0 med tre jobs

Kalderen kaldte kun build-jobbet. Nu har den tre. *Lint* holder
`deploy/docker-compose.yml` op mod reglerne i hver pull request. *Build* bygger
og signerer, og nægter at bygge et versionstag der allerede findes. *Deploy*
skriver den nye version ind i compose-filen på `main` ved en release, og
Portainer udruller den ved næste poll. Flere services fra samme image skrives
`service: web,worker`.

Det nye at vide: en release committer nu til `main`, og en compose-fil der
bryder en regel, giver en rød release. Tilbagerulning er `git revert` af
deploy-commit'en.

### Reglerne for compose-filen står i workflow-dokumentet

README og lint-scriptet henviste til "agenternes deploy-kontrakt", en tekst der
aldrig var skrevet. Nu står den i `docs/workflows/docker-publish.md` med lintens
seksten regler under samme navne, undtagelsesformatet `x-undtagelser` og lokal
kørsel af lint-scriptet. Ingen `stack.env` og ingen `env_file`: variabler
sættes på stacken i Portainer og substitueres ind hvor der står `${NØGLE}`, og
hver værdi under `environment:` skal være præcis `${NAVN}`.

`developer` kører lint lokalt før en pull request. `security` holder
compose-filen op mod reglerne før en udrulning.

### `update` bevarer indstillinger pr. job og gætter aldrig på `service`

Kaldet bevarede én `with`-blok. Nu bevarer det projektets egne nøgler i hvert
jobs `with`, tager skabelonens nye linjer med, spørger om `service` hvis
deploy-jobbet mangler, og stopper ved jobs skabelonen ikke har.

---

## 1.0.0-beta.24

Kontrakt-version 19 → 20. **Kør `/agents:update` i hvert projekt.**

### Kommandoer til mennesket står samlet i én blok

Reglen fra beta.22 blev læst forkert. Den åbnede med *én kommando pr. linje*,
og rollerne begyndte at give hver kommando sin egen blok — fem linjer til en
merge blev til fem blokke, der skulle kopieres hver for sig.

Det var aldrig meningen. Blokken var tilladt, men kun i en bisætning, og
klienten beder selv om én kommando pr. blok. Den bisætning tabte.

Sjette regel under `### Til mennesket: chatten` er skrevet om: kommandoer der
hører sammen, står i **én blok, én pr. linje**. Blokken er ønsket, ikke bare
tilladt — også når klienten foreslår andet. Forbuddet mod `&&`, `;` og `cd`
står uændret.

Grunden står nu konkret: mennesket arbejder i PowerShell, og Windows
PowerShell 5.1 kender ikke `&&`. `architect`s trin 8 siger det samme.

---

## 1.0.0-beta.23

Kontrakt-version 18 → 19, og workflow-skabelonen `docker-publish` 1 → 2.
**Kør `/agents:update` i hvert projekt** — den bringer nu også
workflow-kopierne ajour, ikke kun kontrakten.

### `docker-publish` bygger kun på versionstag

Workflowet byggede ved hvert push til `main`. Et commit i en markdown-fil
kostede en ny digest i GHCR, en post i den offentlige Rekor-log og et
`:main`-tag der flyttede sig uden at noget var ændret.

Nu bygger det kun ved push af et semver-tag (`v1.2.3`), ved pull requests — der
bygger men ikke pusher — og ved manuel kørsel. **Uden et tag bygges der aldrig,
og ingen fejl siger det.** Sæt tagget når udgivelsen er besluttet:

```
git tag v1.2.3
git push origin v1.2.3
```

`:main` skrives kun ved manuel kørsel fra `main` og kommer ikke af sig selv
længere. Værter der trækker `:main`, skal flyttes til `:latest`.

### Workflow-kopier bærer et stempel, og `update` synkroniserer dem

Kopien i `.github/workflows/` blev lagt ind dengang workflowet blev valgt, og
fulgte aldrig med siden. Trigger-ændringen ovenfor ville altså aldrig nå ud af
sig selv.

Workflow-dokumentet i `docs/workflows/` har nu `skabelon-version` i sin
frontmatter, som kontrakten har `kontrakt-version`. Er plugin'ets nyere, siger
hooken det ved sessionsstart, og `/agents:update` skriver både workflow-filen
og dokumentet. Projektets egen `with:`-blok bevares ordret; er der rettet
andre steder i filen, stopper kaldet og viser det.

### Hooken opdager en workflow-kopi uden sit dokument

Uden dokumentet er der intet stempel, og versionstjekket tier — en håndlagt
eller fritstående kopi kunne stå forældet i årevis uden at nogen fik det at
vide. Hooken kender nu vores kopier på henvisningen til plugin'et i filens
hoved, uanset hvad filen hedder, og siger til når dokumentet mangler.

`update` lægger det på plads: en kopi uden dokument er en **ukendt** udgave,
ikke en gammel, så der skrives uden at måle på stemplet — og stoppet ved
rettelser i filen gælder stadig.

### `update` ruller aldrig en kopi tilbage

Er projektets kopi *nyere* end plugin'ets — typisk fordi klienten kører en
ældre plugin-udgave — rører `update` den ikke. Reglen dækkede kun "ens" og
"bagud"; nu står den for alle tre udfald, og for kontrakten og hvert workflow
hver for sig.

### `update` opregner det en ændret trigger gjorde forkert

Udløses et workflow af noget andet end før, er det det vigtigste i kaldets
rapport. Bagefter opregner det de steder i projektet der stadig beskriver det
gamle vilkår — `CLAUDE.md`, `README.md`, filerne under `docs/` — ét sted pr.
linje. Det retter ingenting; det siger hvor og hvad.

### Udgivelser af selve plugin'et mærkes af CI

Fra og med denne udgivelse sætter dette repos CI mærket `v<version>` på
merge-commit'en, når manifestversionen har ændret sig og kontrollerne er
grønne. Det manuelle trin blev glemt ved alle fjorten tidligere udgivelser;
de mærkes ikke bagud.

---

## 1.0.0-beta.22

Kontrakt-version 17 → 18. **Kør `/agents:update` i hvert projekt.**

### Kommandoer til mennesket kædes ikke med `&&`

En tråd gav merge- og push-linjerne som én kædet kommando:
`git checkout main && git merge --no-ff <gren> -m "…" && git push origin main`.
Den kan ikke sættes i gang direkte i skrivebordsappen, så mennesket sad med en
linje der skulle klippes fra hinanden i hånden.

Kæden stod ingen steder i skabelonerne — trin 8 skriver allerede én kommando pr.
linje — men intet forbød den, og intet sagde hvorfor det betyder noget.

Sjette regel under `### Til mennesket: chatten`: **én kommando pr. linje, aldrig
kædet med `&&` eller `;`, og aldrig et `cd` foran.** Flere kommandoer må gerne
stå i samme blok, én pr. linje; det er kæden der er problemet, ikke blokken.

To grunde, og den anden holder også hvis klienterne ændrer sig:

- En kæde kan ikke afvikles direkte i alle klienter.
- Den skjuler hvor den stoppede, hvis den fejler midtvejs — og den modsiger
  `architect`s egen regel om at køre linjerne **én ad gangen** og stoppe ved
  første fejl. Det kan man ikke i en kæde. Henvisningen står nu også i trin 8.

---

## 1.0.0-beta.21

Kontrakt-version 16 → 17. **Kør `/agents:update` i hvert projekt.**

### `0.y.z` og `-beta.N` svarer på hver sit spørgsmål

Afsnittet om versionsnumre pakkede de to mekanismer i samme sætning. Så kan de
læses som alternativer man vælger imellem — og det blev de: et projekt havde
skrevet en afvigelse om at `-beta.N` og `0.x` følges ad, uden at nogen havde
taget stilling til om `y` bærer brud i 0.x-serien.

`y` bliver ved med at bære brud — `x` er optaget af at være nul — og det står nu
med tal: `0.3.4` → `0.4.0` når noget bryder, `0.3.4` → `0.3.5` ellers. Første
rigtige udgivelse er `1.0.0`.

De to mekanismer er skilt ad: **`0.y.z` siger hvilken fase projektet er i**, og
**`-beta.N` er en forhåndsudgivelse af et navngivet kommende nummer.** Det ene
forudsætter at intet er lovet endnu; det andet forudsætter at man ved hvad det
færdige tal hedder.

De kan kombineres — `0.4.0-beta.1` er gyldigt — men i en 0.x-serie siger en beta
stort set det samme som `0.` allerede siger. Udgangspunktet er derfor `0.y.z`
alene, medmindre projektet har en **skrevet grund** under
`## Projektspecifikke afvigelser`.

Det gør ikke en eksisterende afvigelse ugyldig. Den står det rigtige sted, og
kontrakten anerkender nu netop den situation — men den kræver en begrundelse.
Har et projekt afvigelsen uden en, er det `architect` der skal stille spørgsmålet
og skrive svaret i beslutningsloggen.

---

## 1.0.0-beta.20

Kontrakt-version 15 → 16. **Kør `/agents:update` i hvert projekt.**

### `architect` anbefaler et trådskifte når tråden er mudret

Signalerne fandtes allerede — emneskift, komprimering, antal agentreturer — men
de stod i kontrakten som en definition af *hvornår en tråd er klar til at lukke*.
Ikke som noget der skulle siges. Derfor blev det aldrig sagt, og tråde kørte
videre længe efter at de var blevet mudrede.

`architect` har nu et stående afsnit med fire ting den faktisk kan se: emnet er
skiftet til noget urelateret, tråden er blevet komprimeret, mange agenter er
vendt tilbage, eller den henter det samme fra filerne igen fordi den ikke længere
stoler på tråden. Ser den et af dem, siger den det i chatten med det samme — én
linje om hvad den så, og forslaget om en frisk tråd.

Tre forbehold gør reglen brugbar frem for irriterende:

- **Den siger at der ikke går noget tabt.** Alt står i filerne, `Uskrevet` skal
  stå på `intet` før lukning, og `Næste` er det første den nye tråd tager fat i.
  Det er dét mennesket er bange for, så det hører i selve forslaget.
- **Aldrig midt i et skridt.** Ikke under et interview, ikke mens en agent er
  ude, ikke mellem en retur og dens triage.
- **Den spørger én gang.** Et nej står, indtil et nyt signal fyrer.

### Udgivelser bliver tilbudt, og versioner holdes efter `x.y.z`

Kontrakten sagde `Du ændrer aldrig et versionsnummer`. Det er blevet til: du
ændrer det aldrig **uopfordret** — og du skal tilbyde det. Et forbud alene
betyder at udgivelser bliver glemt, og så kan ingen se hvad der kører hvor.

`architect` foreslår ved trin 8, sammen med merge-linjerne. **Det er
produktionskoden der kalder på et nummer** — det der kører, eller skal køre, i
test eller drift:

| Kalder på et nummer | Gør ikke |
|---|---|
| Ny funktion i produktionskoden | Logfiler, logudskrifter, loglinjer |
| En rettet fejl | Testkode, og tests der er kørt igennem |
| Ændret adfærd, ændret kontrakt udadtil | Dokumentation og alt under `docs/` |
| En afhængighed der flytter adfærden | Oprydning uden mærkbar adfærd |

Et grønt testrul er ikke en udgivelse; det er en forudsætning for en.

Nummeret følger `x.y.z`: `z` for en rettelse, `y` for noget nyt der ikke bryder,
`x` for noget der bryder. De lavere led nulstilles. Før første rigtige udgivelse
står projektet på `0.y.z`. Forhåndsudgivelser tælles for sig — `1.5.0-beta.1`,
`-beta.2` — og betegnelsen falder bort ved den endelige udgivelse, så
`1.5.0-beta.3` efterfølges af `1.5.0` og ikke af `1.5.1`.

`architect` **læser** den nuværende version i filen eller i tags frem for at
gætte, skriver hvad den næste bliver og hvorfor netop det led, viser linjerne og
spørger. Ja'et er en engangsting, som ved push. Har projektet en `CHANGELOG.md`,
skrives posten før nummeret bumpes.

**Mangler projektet et versionsnummer**, foreslår den ikke et tal — men nærmer
projektet sig test eller drift, siger den at nummereringen mangler, hvor den bør
bo, og at den starter på `0.1.0`. Det bliver et emne, ikke en ændring rollen
laver. Det er lettere at sætte op før den første udrulning end efter.

De øvrige roller rører fortsat aldrig et versionsnummer og nævner det ikke.

---

## 1.0.0-beta.19

Kontrakt-version 14 → 15. **Kør `/agents:update` i hvert projekt.**

To rettelser af reglen fra beta.17. Den var for bred, og den afskrev en fil der
ikke skulle afskrives.

### Det er værdierne der har en plads — ikke nøglerne

Afsnittet hed `## Infrastrukturnavne` og forbød navne. Det ramte for bredt: en
nøgle som `DB_SERVER` blev lige så mistænkelig som værdien bag den, og en rolle
der ikke må nævne nøglen, kan hverken beskrive koden eller stille et brugbart
spørgsmål.

Afsnittet heder nu `## Værdier hører i .env` og åbner med skellet: **nøgler må
altid nævnes, værdier må ikke.** `DB_SERVER` kan stå i kode, i en opgave, i et
fund, i `CLAUDE.md`. Værdien bag den hører i `.env`, som ikke versionsstyres, og
kun der.

Det gælder de **forretningsspecifikke og forretningskritiske** værdier:
organisationens servernavne, databasenavne, skemaer, tabelnavne, tjenestebrugere,
delte stier, interne URL'er og IP-adresser.

**Generiske og ligegyldige værdier er ikke omfattet** — `localhost`, et
portnummer, `utf-8`, en tidszone, en pakkeversion, et feltnavn i et offentligt
API. De må stå hvor det er praktisk. Den gamle formulering kendte ikke det skel,
og en regel der gemmer alt væk, gør projektet svært at læse i stedet for sikkert.

Grænsen er ikke skarp, så den er ikke rollens at flytte: **er rollen i tvivl, er
værdien forretningsspecifik**, og så spørger den. Uden den sætning kan en rolle
tale sig frem til at noget er generisk.

### `.env.example` er ikke afskrevet

Reglen henviste nøglenavnene til `CLAUDE.md` og skrev at `.env.example` ikke
findes, med den begrundelse at `.gitignore`-skabelonen har `.env.*`. Det var at
lade et mønster afgøre en konvention i stedet for at rette mønstret.

Skabelonen har nu `!.env.example`, så `.env.local` og `.env.production` stadig
holdes ude. Filen indeholder nøglenavne uden værdier og er derfor ikke
forretningskritisk. `kickoff` opretter den i skelettrinnet lige efter
`.gitignore`, og `CLAUDE.md` henviser til den frem for at gentage listen — to
lister driver fra hinanden, og den der ligger ved siden af `.env` er den der
bliver holdt ved.

Har et projekt fået nøglenavne skrevet ind i `CLAUDE.md` under beta.17 eller
beta.18, er der ingen hast: et nøglenavn er ikke en hemmelighed. Det falder ind
under reglen om værdier der allerede står i projektet, og bliver en opgave.

---

## 1.0.0-beta.18

Kontrakt-version 13 → 14. **Kør `/agents:update` i hvert projekt.**

### Agenter starter ikke browsere

Den 2026-09-08 startede developer-agenter på et projekt Microsoft Edge headless
med fjernfejlsøgning slået til, for at efterprøve en webflade på en lokal port.
Maskinens endpoint-beskyttelse flaggede det. Det var ikke en falsk positiv i
adfærdsmæssig forstand: en proces der ikke er en browser, og som starter en
browser headless for så at styre den over en lokal socket, har samme adfærd som
tyveri af cookies og sessioner. Beskyttelsen kan ikke se at det peger på en
udviklingsserver. Hændelsen kostede en henvendelse fra IT.

Nyt afsnit i kontrakten, `## Efterprøvning af en webflade`, efter `## Miljø`.
En agent efterprøver en webflade med almindelige HTTP-kald mod sin egen server
og påstande om det HTML der kommer tilbage — ruter, statuskoder, indhold,
felter, fejlbeskeder. Det der kræver øjne og mus hører hos `architect` eller hos
mennesket, og en agent der ikke kan afgøre det uden en browser, returnerer det
som **ikke efterprøvet**. Det er et gyldigt svar, og det står som et gyldigt
svar, så ingen rolle føler sig nødsaget til at finde en vej udenom.

To linjer i `## Aldrig`:

- **Ingen browser startet af en agent.** Ingen headless-tilstand, ingen
  `--remote-debugging-port`, ingen CDP eller anden fjernstyring. Det gælder også
  engangsprofiler og rent lokale adresser — de var netop hvad der blev brugt.
- **Ingen efterladte processer.** Ved samme lejlighed kørte en webserver videre
  i over en halv time efter opgaven, plus en baggrundskommando der hang. Det
  blev opdaget af mennesket, ikke af nogen rolle. Servere, containere og
  baggrundskommandoer stoppes før returnering, og det efterprøves at de er væk.

Ingen rollefil bad om det modsatte: browsere, porte og processer var slet ikke
nævnt i plugin'et før nu. Reglen kolliderer derfor ikke med en instruks — den
lukker et hul.

---

## 1.0.0-beta.17

Kontrakt-version 12 → 13. **Kør `/agents:update` i hvert projekt.**

### Infrastrukturnavne hører i `.env` og ingen andre steder

Servernavne, databasenavne, skemaer, tabelnavne, brugernavne, delte stier,
interne URL'er og IP-adresser stod i projekternes filer — i dokumenter, kort og
kode. Kontrakten sagde kun noget om hemmeligheder og persondata, og et tabelnavn
er ingen af de to. Rollerne havde ingen regel at følge, og `scout` havde det
modsatte: dens kort bad udtrykkeligt om *"tabeller eller samlinger, og hvem der
skriver til dem"*.

Nyt afsnit i kontrakten, `## Infrastrukturnavne`. Navnene hører i `.env`, som
ikke versionsstyres, og de skrives ikke i kode, tests, `docs/`, `CLAUDE.md`,
opgaver, rapporter eller commit-beskeder. Det der skrives i stedet:

- **I kode** læses værdien fra miljøet. Ingen standardværdi — en standardværdi
  er navnet skrevet ned.
- **I tekst** står rollen frem for navnet: *kildedatabasen*, *sagstabellen*,
  *tjenestebrugeren*. Eller nøglen.
- **Nøglerne** står i projektets `CLAUDE.md` — navnene alene, ingen værdier, så
  det kan ses hvad der skal sættes. Der er ingen `.env.example`; `.gitignore`
  udelukker `.env.*`.

To grænser står i afsnittet, fordi reglen ellers gør skade:

- **Kan et navn ikke undgås i kode** — et skema i en migrering, en tabel bundet
  i et ORM — er det et spørgsmål til mennesket. Ingen rolle omskriver kode der
  virker for at flytte et navn.
- **Står der navne i forvejen**, bliver det en opgave. Ikke en rettelse i
  tavshed: navnene står også i historikken, og den kan ikke gøres privat
  bagefter.

Undtagelsen kan kun mennesket gøre, og den skrives i beslutningsloggen. Et navn
der allerede står ét sted, er ikke en tilladelse til det næste.

`scout` er rettet: `## Data` beskriver tabellernes rolle og henviser til fil og
linje, og `## Systemgrænser` beskriver systemet ved hvad det er frem for ved
værtsnavn. `kickoff` forbyder navne i projektdokumentet — også under *Systemer
vi skal leve med*, hvor de ellers landede — skriver kommandoer med nøglen i
stedet for navnet, og lægger nøglenavnene i `CLAUDE.md`.

---

## 1.0.0-beta.16

Kontrakt-version uændret på 12. Ingen `/agents:update` nødvendig.

### Åbne punkter i projektdokumentet blev aldrig lukket

`kickoff` skrev punkter under `## Åbne punkter` i `docs/projekt.md`, og
kontraktens filtabel gør `kickoff` til dokumentets eneste skriver. `architect`
har samtidig direkte forbud mod at røre filer uden for `docs/tasks/`, BOARD og
beslutningsloggen. Blev et punkt afgjort i en `architect`-tråd, landede svaret
derfor i loggen eller i opgaven, mens linjen i `projekt.md` blev stående som
åben. Rollerne fulgte reglerne; der var ingen regel der lukkede punktet, og
ingen rolle der meldte det.

Afsnittet er udgået. Åbent arbejde står ét sted: `docs/BOARD.md` under
`## Kommende` for det grove, og en opgaves `## Åbne punkter` for det definerede.
Et spørgsmål der blokerer, afklares i interviewet før dokumentet skrives. Noget
der først besluttes senere, står under `### Uden for dette dokument`, hvor det
er en oplysning om rammen og ikke en liste nogen skal vende tilbage til.

BOARD fik ikke en ny sektion. Et åbent spørgsmål omformuleres til et emne — det
der skal gøres — fordi BOARD's egen regel er at der ikke står prosa i
tabellerne. Det holder samtidig skabelonen ens med de BOARD-filer der allerede
ligger i projekterne.

**Projekter der allerede har afsnittet:** `/agents:kickoff` lukker det. Hvert
punkt får én af tre — beslutningen skrevet ind under `## Beslutninger`,
spørgsmålet stillet, eller et emne på BOARD — og derefter slettes afsnittet.
`architect` siger til når den ser afsnittet, men retter ikke filen selv.

### Ny fil: `OPSAETNING.md`

Vejen fra en bar maskine til første `/agents:kickoff`: hvilken terminal, Git,
Node, Claude Code, og at den første plugin-opsætning kræver CLI'en selv når
skrivebordsappen er den klient der bruges bagefter. `README.md` og `PLUGIN.md`
henviser til den.

### Guides skrevet beskrivende

`PLUGIN.md`, `GUIDE.md` og `README.md` talte stedvis til den der ejer
udrulningen — *fortæl udviklerne*, *den mail du sender ud* — og gengav
episoder frem for mekanismer. Repoet læses af alle, så teksten forklarer nu i
stedet for at uddelegere. Ingen regler ændret.

---

## 1.0.0-beta.15

Kontrakt-version 11 → 12. **Kør `/agents:update` i hvert projekt.**

### Ja'et til merge og push holdt ikke ved næste gren

Trin 8 kom med i beta.14: `architect` skriver commit-, merge- og push-linjerne
og spørger om den skal køre dem, og tilladelsen gælder kun den ene gang. I den
første afprøvning gjorde den det ikke. Den fik ét ja, og fortsatte derefter med
at committe og merge på de følgende grene uden at spørge igen.

Det var ikke klientens tilladelsesdialog — der lå ingen `git push` i
`settings.local.json`. Det var rollefilen. Betingelsen stod som et afsnit
**efter** "Ja → du kører linjerne", altså efter at instruksen om at køre var
læst, og den var formuleret som en oplysning frem for som en spærre. Tre
rettelser:

- **Gaten er flyttet op** og står nu som det første i trin 8: har du stillet
  spørgsmålet for **denne** gren og fået et ja på **denne** blok? Ellers kører
  du ingenting. Med den ene sætning der forklarer hvorfor det glipper —
  tilladelsen føles som en indstilling mennesket har slået til, og den er en
  engangsting.
- **Spørgsmålet skal bære grennavnet.** *"Skal jeg køre dem for
  `task-0042-schema-baseline`?"* Et ja på et navngivet spørgsmål strækker sig
  ikke lige så let til den næste gren som et ja på "skal jeg køre dem?".
- **Ny linje i `Du må ikke`** — den liste er det der bliver scannet: køre en
  git-linje uden at have spurgt om netop den gren. Og: ja'et er opbrugt når
  blokken er kørt.

Kontraktens undtagelse fra `Du pusher ikke` er skærpet tilsvarende. Samme regel
som i beta.14, sagt så den ikke kan læses som en indstilling.

### To spørgsmål der ligner hinanden

`GUIDE.md` har fået en faldgrube om forskellen. `architect` spørger i samtalen,
pr. gren. Claude Code spørger i sin egen dialog, om lov til at køre kommandoen
— og dén har en "spørg ikke igen", som skriver en linje i
`.claude/settings.local.json`. Trykkes den, prompter klienten aldrig mere for
`git push`, uanset hvad rollen gør. Det er værd at kunne kende forskel på, den
dag det ser ud som om rollen ikke adlyder.

---

## 1.0.0-beta.14

Kontrakt-version 10 → 11. **Kør `/agents:update` i hvert projekt.**

### `architect` lukker grenen — med linjerne, og efter et ja

Rollerne committer, men ingen pushede, og sidste skridt stod ingen steder.
Man sad med en færdig gren og skulle selv huske default-branchens navn,
`--no-ff`, og hvad der egentlig manglede at blive committet. Grønt arbejde blev
liggende i et arbejdstræ, fordi det billigste skridt var det eneste der ikke var
skrevet ned.

`architect` har fået et nyt **trin 8, "Luk grenen"**, mellem vurderingen af
opgaven og lukningen af tråden. Når en opgave er `afsluttet` og grenen ikke skal
bruges til mere, gør den to ting i samme besked:

1. **Skriver linjerne.** Præcis dem der skal køres, i én blok, klar til at
   kopiere. Den slår tilstanden op først — uncommittede filer, aktuel gren,
   default-branchens navn — så blokken passer til virkeligheden. Den gætter ikke
   på `main`. Er der intet uncommitteret, står commit-linjerne der ikke; er
   grenen allerede merget, er der ingen blok.
2. **Spørger om den skal køre dem.** Ét spørgsmål, og så venter den.

**Ja'et gælder kun den ene blok.** Ikke næste gren, ikke næste opgave, ikke
resten af tråden — og et *"det må du gerne fremover"* ændrer det ikke. Et push er
det skridt der giver arbejdet fra sig, og det koster et ja hver gang. Siger du
nej, kører den ingenting: linjerne står der stadig, til dig selv.

Sikringerne i blokken: filerne navngives i `git add` frem for `-A`, merge sker
med `--no-ff`, og der force-pushes ikke. Kører projektet med pull requests,
merges der ikke lokalt — og ved rollen det ikke, spørger den.

**Udrulning er uændret menneskets.** Det er kun merge og push der har flyttet
sig.

### Kontrakten

`Du pusher ikke` har fået én undtagelse: `architect` må køre merge og push, når
den har vist de præcise linjer og fået et ja på netop dem. Alle andre roller
pusher aldrig. Uden undtagelsen vinder kontrakten over rollefilen, og
`architect` ville stå med to regler der modsiger hinanden.

`GUIDE.md` er rettet med. Menneskets tredje opgave er nu at svare på
spørgsmålet — ikke at huske kommandoen.

---

## 1.0.0-beta.13

Kontrakt-version 9 → 10. **Kør `/agents:update` i hvert projekt.**

Dette er den største ændring siden metoden blev lagt ind. Kæden er erstattet af
en stjerne, og fem roller har fået et andet mandat. Læs `GUIDE.md` igen — det
er ikke nok at køre `/agents:update`.

### Hvorfor

Afprøvningen blev målt. På ét nummer gik **55 % af omkostningen til test og
efterprøvning, mod 11 % til selve leverancen** — og testapparatet endte på 5,8
gange så mange linjer som det nummeret leverede.

Proportionalitetsreglerne i `tester` virkede: rollen vurderede konsekvensen,
prioriterede, og skrev ti bevidste fravalg. Volumen faldt alligevel ikke, fordi
den ikke kom fra `tester`s dømmekraft. Den kom fra **routingen**: `architect`,
`developer` og `debugger` pegede alle ubetinget videre på `tester`, og der
fandtes ingen rute forbi. Den billigste testrunde havde et gulv, uanset hvor
lille nummeret var.

En regel inde i en rolle kan ikke løse et problem der ligger i rækkefølgen
mellem roller. Derfor stjernen.

### `architect` er navet

Alle andre roller returnerer til den. Ingen rolle peger på en tredje.

`architect` har nu fem jobs: holde den grove liste, interviewe et emne frem til
en opgave, sende agenter af sted, triagere det de kommer tilbage med, og
vurdere om en opgave er bygget. Den ejer også `docs/BOARD.md` og
beslutningsloggen.

**Det er dig og `architect` der afgør om der skal testes.** Der er ingen station
der fyrer af sig selv. Det er hele rettelsen.

### Kun `developer` ændrer kode

Grundprincip 2 hed før *"kun tre roller ændrer kode"*. Nu er det én.

- **`tester` skriver ikke tests.** Den læser koden, kører hvad der findes,
  prøver sammenhængen, og rapporterer. Skal en kontrol *blive* i projektet, er
  det en opgave. Mutations- og attrap-apparatet er væk.
- **`debugger` retter ikke.** Den reproducerer, indsnævrer og forklarer
  årsagen. Rettelsen bliver en opgave.
- **`developer` er blevet en agent.** Den sidder ikke længere i din tråd. Den
  får én opgave, bygger den, og svarer i opgavefilens noter.

### Der er ingen godkendelse længere

`architect`s oprettelse af en opgave **er** godkendelsen — den hviler på det
interview du var med i. `status: godkendt` findes ikke, og `udkast` heller ikke.

Sig nej undervejs i interviewet, ikke til sidst.

### Fem mapper, fem tællere

| Mappe | Fil | Skrevet af |
|---|---|---|
| `docs/tasks/` | `task-NNNN-slug.md` | `architect` |
| `docs/tests/` | `test-NNNN-slug.md` | `tester` |
| `docs/securities/` | `security-NNNN-slug.md` | `security` |
| `docs/reviews/` | `review-NNNN-slug.md` | `reviewer` |
| `docs/debugs/` | `debug-NNNN-slug.md` | `debugger` |

`docs/plans/`, `docs/findings/` og `docs/rca/` findes ikke længere, og
projektdokumentet er flyttet til `docs/projekt.md` uden nummer.

**Præfikset er obligatorisk.** `task-0001` og `security-0001` findes samtidig,
så et bart `0001` betyder ikke noget.

**Rapporten er kilden, opgaven er dens afkom.** En rapport bærer ikke et
opgavenummer — `tester` læser hele koden, ikke ét nummer. Den afføder opgaver,
og hver opgave skriver i sit `Kilde`-felt hvilken rapport den kom af.

### To statussæt

En opgave og en rapport har ikke samme livscyklus, så de har ikke samme ord.

- **Opgaver:** `planlagt` → `i-gang` → `afsluttet`. `afsluttet` betyder bygget
  **eller** afvist. **En opgave genåbnes aldrig** — skal noget bygges om, er det
  et nyt nummer. Det er `architect` der vurderer, ikke `developer`.
- **Rapporter:** `klar til behandling` → `behandlet`. `behandlet` betyder at
  hvert punkt er blevet en opgave eller er afvist med en begrundelse i loggen.

En rapport der står `klar til behandling`, har uafhentede fund. **Det er det
eneste sted et fund kan forsvinde i en stjerne** — der er ingen kæde der bærer
det videre af sig selv. `status` tæller dem.

**Udrulning er ikke en status.** `afventer udrulning` findes ikke. Udrulning er
en begivenhed; `security` kører før den, og `status` rapporterer afstanden.

### `task-NNNN` har to skrivere

`architect` ejer alt over overskriften `## Developers noter`. `developer`
skriver kun under den — hvad der er lavet, hvad der ikke er, og hvad der er
uklart. Den retter aldrig i definitionen.

**En agent kan ikke spørge.** Noten er dens eneste vej, og `architect` læser
den som et spørgsmål. Det er derfor interviewet skal være færdigt før noget
sendes af sted: en dårligt defineret opgave betales i genudsendelser.

### Handoff er erstattet af to blokke

`ny tråd →` og `her →` er væk. Der er kun én slags tråd, så der er ikke noget
at vælge imellem.

- **`LUKNING`** — `architect` og `kickoff`, når tråden lukkes. Triggeren er
  ikke at tråden er lang, men at den rummer viden filerne ikke gør. Feltet
  `Uskrevet` skal stå på `intet`.
- **`RETUR`** — agenterne. En henvisning og én linje pr. fund, ikke dokumentet.
  Fem rapporter tømt ind i navets tråd fylder den, og så bliver den komprimeret.

Reglen om at spørge `status` før noget nyt startes er væk — den fandtes fordi en
rolle kun kunne se sit eget nummer.

### `scout` er ikke længere en station

Den er noget `architect` sender af sted når den mangler grundlag. Den kører
stadig isoleret, af samme grund som før: du vil ikke have to hundrede filopslag
i din kontekst.

### BOARD er en tilstandsrapport

Faser og *bolden hos* er væk. Fire afsnit: rapporter klar til behandling,
opgaver, kommende, afsluttet. **Ejes af `architect`** — `status` skriver den
ikke, den læser den og melder afvigelser.

### Om at opdatere et projekt der er i gang

`/agents:update` **flytter ikke dine filer.** Den opdager at kontrakten
beskriver mapper projektet ikke har, siger hvor mange filer der ligger i de
gamle, og lægger tre veje frem: flyt dem, bliv på den gamle kontrakt indtil
igangværende arbejde er i drift, eller skriv den gamle struktur ind som en
bevidst afvigelse.

En omdøbning af `docs/` ændrer hvad hver fil hedder. Det er en beslutning, ikke
et trin i en opdatering.

SessionStart-hooken tåler begge strukturer, så et projekt der ikke er migreret,
bliver ikke meldt som projekt nul.

---

## 1.0.0-beta.12

Kontrakt-version 8 → 9. **Kør `/agents:update` i hvert projekt.**

### Fund er taget ud af plan-livscyklussen

`security` og `reviewer` skrev deres fund-filer med `status: udkast`. Ingen
kunne godkende dem — rapportrollerne kører isoleret og kan ikke blive i tråden
og spørge, og ingen anden rolle ejer opgaven. Feltet stod på `udkast` for evigt.

Samtidig siger kontrakten, at `developer` kun implementerer fra et dokument med
status `godkendt`. Kaldt til at udføre fund læste den altså et dokument, dens
egen kontrakt sagde stop på.

- **Fund bærer ikke længere `status`.** Et fund er en observation, ikke et
  forslag der skal godkendes. Der skal besluttes *hvad der gøres ved hvert
  enkelt*, og rollens forslag står i fundets eget `Til:`-felt.
- **Grundprincip 3 gælder planer, ikke fund.** `developer` må udføre et fund
  uden at det er sat til `godkendt`. Den må stadig ikke bygge funktionalitet
  uden en godkendt plan.
- **Menneskets beslutning skrives i `docs/decisions/log.md`.**

### Handoff'en følger fundets routing

`security` pegede altid på `developer`, uanset hvad den selv havde skrevet i
`Til:`-felterne. Nu udledes kaldet af dem, i rækkefølgen `menneske` →
`architect` → `developer`:

- Et `kritisk` fund, eller et fund med `Til: menneske`: `Næste: intet`.
  Afgørelsen tages i samtalen.
- Ellers, hvis noget har `Til: architect`: planændringen først. Den kan
  ugyldiggøre de opgaver de øvrige fund sidder på.
- Ellers `developer`.

`reviewer` havde begge kald, men sagde ikke hvilket der gik først. Nu gør den.

---

## 1.0.0-beta.11

Kontrakt-version uændret på 8. Ingen `/agents:update` nødvendig.

### `kickoff` sætter VS Code op til det virtuelle miljø

Oprettes der en `.venv`, skriver `kickoff` nu også `.vscode/settings.json`, så
terminalen i VS Code starter i miljøet. Filen er gitignoreret — den er
personlig og rejser ikke med projektet.

Det afgørende er `terminal.integrated.env`, som lægger `.venv\Scripts` forrest
i PATH. De almindelige indstillinger — `python.defaultInterpreterPath` og
`python.terminal.activateEnvironment` — afhænger af Python-udvidelsen, og den
ignorerer dem, hvis der allerede er valgt en fortolker for mappen. Det er der i
ethvert projekt der har været åbnet før, og så aktiveres miljøet aldrig.

`PIP_REQUIRE_VIRTUALENV` sættes samtidig, så `pip` nægter at installere, hvis
det alligevel går galt. Fundet ved at fejlsøge et projekt hvor det gik galt.

`.vscode/` er tilføjet til den `.gitignore` `kickoff` skriver.

---

## 1.0.0-beta.10

Kontrakt-version 7 → 8. **Kør `/agents:update` i hvert projekt.**

### Spørgsmålet står først, anbefalingen sidst

Formen på et spørgsmål til mennesket er vendt om. Var:
anbefaling → for → imod → spørgsmål. Er nu:

1. **Spørgsmålet** — én linje, fed, først
2. **For**
3. **Imod**
4. **Anbefalingen** — én sætning, fed, til sidst

Spørgsmålet først, så man ved hvad der skal afgøres, før man læser
argumenterne. Anbefalingen sidst, så den læses som en konklusion frem for et
salgsargument — og så den ikke kan besvares med "ja", før begge sider er set.
`GUIDE.md` kalder det selv en faldgrube: *du godkender uden at læse.*

Rettet i kontrakten, i dens gennemgående eksempel, og i `kickoff` og
`architect`.

### Kontrakten har nu en liste over foretrukne biblioteker

Nyt afsnit **Stak og biblioteker**. To rækker til at begynde med:

| Område | Vi bruger | Frem for |
|---|---|---|
| Databaseadgang i Python | `sqlalchemy` **Core** | `pyodbc`s eget API, og ORM uden begrundelse |
| Logning | `logging` til stdout | `print` |

Det er **standardvalg, ikke forbud**. Et fravalg begrundes i planens stak-tabel
under *Afvist alternativ* og skrives i beslutningsloggen — ikke kun i en tråd.
Står et område ikke i tabellen, er der ingen præference, og `architect` vælger
som hidtil.

`pyodbc` skal stadig installeres — den er driveren. Præferencen er at lade `sqlalchemy`
eje forbindelsen og parameteriseringen, ikke at fjerne pakken.

Afviger et projekt bevidst, hører det i `## Projektspecifikke afvigelser` i
projektets egen `AGENTS.md`. `/agents:update` bevarer det afsnit.

---

## 1.0.0-beta.9

Kontrakt-version 6 → 7. **Kør `/agents:update` i hvert projekt** efter
opdateringen; ellers arbejder rollerne videre efter de gamle regler.

### Rettelser der ændrer adfærd

- **Rapportrollerne blev kaldt med et navn der ikke findes.** De fire
  dispatch-skills bad om `subagent_type: reviewer` i stedet for
  `agents:reviewer`. Hvert kald kostede en fejlet runde. Rettet.
- **`developer` satte planen til `færdig`, når testene kørte.** Kontrakten
  siger at `færdig` betyder i drift. Planen bliver nu stående på `i-gang`, og
  det er fasen på `BOARD.md` der flyttes.
- **`docker-publish` blev beskrevet som ubrugelig.** Forudsætningslisten
  påstod at der ikke fandtes tags i `workflow`-repoet, så kalderen ikke kunne
  resolve `@v1`. Det passer ikke — tagget findes. Teksten er erstattet af en
  kommando du selv kan køre.
- **`workflow`-skabelonen i `PLUGIN.md` lærte forkerte feltnavne fra sig**
  (`formaal`, `foreslaa-ja-naar`). Et workflow skrevet efter den ville blive
  vist uden formål og altid foreslået nej.

### Kontrakten

- **Hvem opretter grenen.** Reglen om én gren pr. nummer sagde ikke hvem eller
  hvornår. Nu: den rolle der først skriver en fil på nummeret opretter den, og
  skifter til den hvis den findes fra en tidligere tråd.
- **Handoff-blokken modsagde sig selv.** "Hvert svar slutter med denne blok"
  mod "en rolle der har stillet et spørgsmål, afslutter ikke". Blokken skrives
  nu kun i den omgang der afslutter arbejdet — et spørgsmål bærer ingen blok.
  Til gengæld bærer en rolle der stopper, fordi projektet ikke er sat op, nu
  en blok med kaldet til `kickoff`.
- **Filstrukturen** kender nu `docs/workflows/`, og fund-filerne er navngivet
  præcist: `NNNN-security.md`, `-review.md`, `-test.md`.
- **Ingen rolle sætter `færdig`.** Reglen lovede før at rollen skriver status,
  når mennesket har merget og rullet ud — men på det tidspunkt er ingen tråd
  åben. Feltet står nu på `i-gang`, og fasen på `afventer udrulning`, indtil et
  menneske siger at det er i drift. Der kommer stadig ingen release-rolle; den
  er fortsat bevidst udenfor.
- **BOARD kolliderer, når to numre er i gang.** Det er ventet, og der står nu
  hvordan konflikten løses: behold begge rækker, filerne har ret, kør
  `/agents:status` bagefter.

### Scopet holdes nede to steder mere

- **`architect` må ikke lave mere om end målet kræver i et system der virker.**
  Er der kode i drift, er udgangspunktet den mindste ændring der opfylder
  målet. En omskrivning skal have sin egen begrundelse, og tjener den ikke
  målet, er den sit eget nummer. Planen har fået et afsnit **Hvad vi ikke
  rører** — er det tomt i et system i drift, er der lavet en omlægning.
- **`status` holder det leverede op mod det der blev bedt om.** Den læser nu
  også prosateksten i `0000` og er den eneste rolle der ser begge dele på én
  gang. Er der langt imellem, rejser den spørgsmålet — uden et forhold og uden
  en grænse, for et tal ville blive et mål.

### Testene stopper af sig selv

Afprøvningen gav 4.600 linjer test til 301 linjers leverance. Det var ikke
grundighed — det var en tjekliste uden bremse. `tester` sagde "dæk den lykkelige
sti, grænseværdier (0, 1, tom, maks, negativ, manglende værdi), fejlstier",
uden at spørge om nogen af værdierne overhovedet kunne opstå.

- **Fem ting er nu altid `tung`** og kan ikke vurderes ned: produktionsdata,
  persondata, adgang og autorisation, uvalideret input udefra, og noget der
  ikke kan rulles tilbage.
- **Bevisbyrden vender med konsekvensen.** Ved `let` og `normal` testes et
  tilfælde kun hvis du kan sige hvor det opstår. Ved `tung` testes det,
  medmindre du kan pege på noget der gør det umuligt.
- **Grænseværdier slås op, ikke gættes.** Kan en værdi blive negativ eller
  mangle, står det i planens datamodel. Står der at et antal aldrig er null,
  måler en test for det typesystemet og ikke systemet. Kan det ikke afgøres
  fra planen, spørges der.
- **`tester` slutter med at forelægge fravalgene i samtalen** og bede om et ja.
  Det er dér der kan bedes om mere — så mere bliver en beslutning i stedet for
  standarden.

### Sagt ærligt

- **Rapportrollerne er ikke teknisk låst.** Dokumentationen påstod fem steder
  at `security`, `reviewer`, `scout` og `status` ikke *kan* rette filer. De har
  ikke `Edit`, men tre af dem har `Write` og alle fire har `Bash`. "Må ikke" er
  en instruktion overalt — ikke en lås. Teksten siger det nu.

### Hooken ved sessionsstart

- Et projekt med en kontrakt bliver ikke længere meldt som projekt nul.
- Advarslen om manglende `.gitignore` forsvinder ikke længere, når kontrakten
  også er bagud. Begge vises.
- Kører nu også efter en komprimering, så en lang tråd ikke mister beskeden.

### Dokumentation

- `GUIDE.md`s opsætning brugte `marketplace update` som førstegangskommando.
  Den fejler. Nu står både installation og opdatering.
- Antallet af kald stod som ti fem steder. Der er elleve — `workflow` manglede
  i strukturdiagrammet, så optællingen var korrekt af et forkert træ.
- Blandet retskrivning ryddet op i otte filer. `reviewer`s skabelon brød ud af
  sin egen kodeblok og var halvt så lang som de andres.

### Nyt

- **`CLAUDE.md`** i roden: reglerne der gælder, når nogen redigerer dette repo
  med Claude. Herunder at repoet er offentligt.
- **`tools/validate.mjs`** og en GitHub Actions-kontrol: manifesternes
  versioner, frontmatter, agentnavne, kodeblokke og hooken. Kør den lokalt med
  `node tools/validate.mjs` før du bumper versionen.
- **Denne fil.**
