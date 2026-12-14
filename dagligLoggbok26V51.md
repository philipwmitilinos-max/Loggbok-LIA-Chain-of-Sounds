# Daglig loggbok – LIA

**Datum:** Måndag 14 december 2026  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–10:20 – Videomöte**

Deltog i ett videomöte tillsammans med:

- Johan Hellberg, projektledare
- Nikola Mirosavljevic
- Sakarias Eriksson

Under mötet presenterade Johan förslag på förändringar i MixerLab:

1. Flytta knappen **My saved mixes** från det övre högra hörnet till den nedre delen av MixerLab, tillsammans med övriga kontrollknappar.
2. Byta namn på knappen från **My saved mixes** till **Load mixes**.
3. Hämta de senaste ändringarna från `dev` och integrera dem i feature-branchen. Säkerställa att befintlig funktionalitet inte försvinner, särskilt funktionen **Record track**.
4. Anpassa bakgrunden för modalen med sparade mixar så att den matchar bakgrunden för **Add Track**. Den nuvarande bakgrunden upplevs som för mörk.

**10:20–10:50 – Återställning av Git-branch**

Arbetade med att återställa min branch `feature/mixerlab-database-persistence-java` efter att ha mergat in `dev`.

- Identifierade att PR #267 hade återställt ändringarna från PR #265.
- Ångrade revert-mergen med `git revert -m 1`.
- Skapade commit `54a4b2897`.
- Pushade återställningen till GitHub.
- Återförde mina lokala ändringar och databasbackuper från Git Stash.
- Kontrollerade att de lokala ändringarna och databasbackuperna fanns kvar.

Återställningen genomfördes framgångsrikt.

**10:50–12:00 – Dokumentation och planering**

Dokumenterade det pågående arbetet och gick igenom dagens situation efter Git-återställningen.

Ingen färdig planering för resten av arbetsdagen har ännu gjorts.

**12:00–13:00 – Lunch**

Planerad lunch.

### 2. Tekniker och verktyg

- Git och GitHub
- Git revert
- Git stash
- Git status och Git log
- React och TypeScript (planerade UI-ändringar)
- Dokumentation av pågående utvecklingsarbete

### 3. Problem och lösningar

**Problem:** En merge av `dev` till feature-branchen ledde till att tidigare utvecklad MixerLab-funktionalitet återställdes.

**Lösning:** Identifierade revert-mergen i Git-historiken och ångrade den med `git revert -m 1`. Skapade och pushade en ny commit.

Lokala ändringar och två databasbackuper skyddades med Git Stash och återfördes efter återställningen.

### 4. Ny kunskap

Fick ytterligare erfarenhet av att hantera revert av merge-commits i Git, använda Git Stash för att skydda lokala ändringar och återställa funktionalitet utan att skriva om Git-historiken.

### 5. Reflektion

Förmiddagen blev mer stressig än planerat på grund av problemen med mergen. Arbetet krävde felsökning och försiktighet för att säkerställa att tidigare utveckling, lokala ändringar och databasbackuper inte gick förlorade.

Återställningen är nu genomförd och pushad till GitHub.

Mötet resulterade också i flera förslag på förbättringar av MixerLab. Dessa behöver tas med i planeringen av det fortsatta arbetet.

### Arbetstid

- 09:30–10:20 – Videomöte.
- 10:20–10:50 – Återställning av feature-branchen.
- 10:50–12:00 – Dokumentation och planering.
- 12:00–13:00 – Planerad lunch.

### Sammanfattning av dagen

Förmiddagen ägnades åt ett videomöte, återställning av feature-branchen efter en merge med `dev` samt dokumentation av det pågående arbetet.

MixerLab-funktionaliteten från PR #265 har återställts och pushats till GitHub genom commit `54a4b2897`. Tidigare lokala ändringar och databasbackuper har bevarats.

Fyra förslag på UI- och funktionsförbättringar i MixerLab har dokumenterats inför fortsatt planering.

**Status:** Git-återställningen är genomförd. Johans förslag är dokumenterade men ännu inte genomförda.

--

# Daglig loggbok – LIA

**Datum:** Måndag 14 december 2026  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–10:20 – Videomöte**  
Deltog i ett videomöte med Johan Hellberg (projektledare), Nikola Mirosavljevic och Sakarias Eriksson. Under mötet diskuterades det fortsatta arbetet med MixerLab och förbättringar som ska genomföras.

Johan presenterade följande förslag:

- Flytta knappen ”My saved mixes” från det övre högra hörnet till gruppen med övriga knappar.
- Ändra knapptexten från ”My saved mixes” till ”Load mixes”.
- Säkerställa att feature-branchen innehåller de senaste ändringarna från `dev`, utan att befintlig funktionalitet försvinner. Särskilt viktigt är att funktionen ”Record track” finns kvar.
- Ändra bakgrunden bakom modalen ”Save Mix” så att den stämmer bättre överens med övriga modaler, exempelvis ”Add track”.

**10:20–10:50 – Återställning av feature-branch**  
Arbetade med att återställa feature-branchen `feature/mixerlab-database-persistence-java` efter att tidigare ändringar hade återställts genom en merge och revert i `dev`.

Undersökte Git-historiken och jämförde brancherna för att säkerställa att arbetet med databaslagring av MixerLab-mixar fanns kvar.

Genomförde en återställning av ändringarna och skapade commit:  
`54a4b2897 Restore MixerLab database persistence after revert`

Ändringarna pushades till remote-branchen. Därefter återställdes lokala filer och databasbackuper från en Git-stash. Stashen behölls som extra säkerhetskopia.

**10:50–12:00 – Dokumentation och planering**  
Dokumenterade det pågående arbetet och gick igenom vad som behövde göras efter mötet.

**12:00–12:30 – Lunch**

**12:30–16:50 – Vidareutveckling och testning av MixerLab**

Arbetade vidare med Johans förslag om att flytta och byta namn på knappen för sparade mixar.

- Flyttade funktionen till den nedre knappraden i MixerLab.
- Ändrade knapptexten till ”Load mixes”.
- Kopplade knappen till en modal som visar användarens sparade mixar.
- Använde `useSavedMixes` för att hämta sparade mixar från backend.
- Använde `SavedMixesList` för att visa mixarna och hantera bland annat borttagning och val av mix.
- Lade till funktionalitet för att hämta listan på nytt när modalen öppnas.
- Rensade bort en felaktig import från `SavedMixesList.tsx` och korrigerade ett stavfel i en CSS-klass.

Körde därefter `npm run build` i frontend. Bygget genomfördes utan kompileringsfel. Vite visade en varning om att vissa byggda filer är större än 500 kB.

Testade funktionen ”Load mixes” och bekräftade att den fungerar.

Ändringarna committades och pushades:  
`b7ce3d327 Add Load Mixes modal to MixerLab`

**Undersökning av Record track**

Undersökte varför knappen ”Record track” saknades i feature-branchen.

Genom att jämföra `MixerLab.tsx` mellan `dev` och feature-branchen upptäcktes att feature-versionen saknade kopplingen till inspelningsfunktionen. Det saknades även import, state och rendering för `RecordingModal`.

Funktionen är därför ännu inte återställd. Arbetet med att återställa inspelningsfunktionen fortsätter nästa arbetsdag.

**16:50–17:00 – Dokumentation och förberedelser**  
Dokumenterade dagens arbete och förberedde inför nästa arbetsdag.

### 2. Tekniker och verktyg

- Git och GitHub – branchhantering, jämförelse av brancher, stash, commit och push.
- React och TypeScript – komponenter, state och hantering av modaler.
- Vite – frontend-build.
- `useSavedMixes` – hämtning och hantering av sparade mixar.
- `SavedMixesList` – presentation och hantering av sparade mixar.
- MixerLab – vidareutveckling av användargränssnittet.

### 3. Problem och lösningar

**Problem: Tidigare ändringar hade återställts i dev**  
Efter en revert i `dev` behövde jag säkerställa att mitt arbete med databaslagring inte gick förlorat.

**Lösning:** Undersökte Git-historiken och återställde ändringarna i feature-branchen. Kontrollerade att de 34 berörda filerna fanns kvar och pushade återställningen.

**Problem: Record track saknades i feature-branchen**  
Vid jämförelse med `dev` upptäcktes att kopplingen till inspelningsfunktionen saknades i `MixerLab.tsx`.

**Lösning:** Identifierade vilka delar som behöver återställas: importen av `RecordingModal`, state för att öppna modalen, själva modalens rendering och kopplingen till `LowerButtonsBar` och `MobileLayout`. Detta arbete är ännu inte genomfört.

### 4. Ny kunskap

Fick ytterligare erfarenhet av att undersöka Git-historik och jämföra brancher efter en revert. Arbetade även vidare med hur React-komponenter kan kommunicera genom props och hur state i en överordnad komponent styr en modal.

### 5. Reflektion

Dagen började med en del stress efter merge- och revert-problematiken. Jag behövde lägga tid på att förstå Git-historiken och säkerställa att tidigare arbete inte hade gått förlorat.

Efter återställningen kunde jag fortsätta med utvecklingen av MixerLab. Jag fick knappen ”Load mixes” på plats, och bygget gick igenom utan kompileringsfel. Funktionen kunde även testas och bekräftas fungera.

Undersökningen av ”Record track” visade att det inte räcker att knappen finns i `LowerButtonsBar`; den måste även få rätt callback och ha inspelningsmodalens funktionalitet kopplad till sig.

**Fokus inför nästa arbetsdag:**

- Återställa och testa funktionen ”Record track” i både desktop- och mobilvyn.
- Fortsätta med förbättringarna av MixerLab.
- Justera bakgrunden bakom ”Save Mix”-modalen enligt Johans förslag.
- Fortsätta kontrollera att tidigare funktionalitet finns kvar efter återställningen.

### Arbetstid

- 09:30–10:20 – Videomöte med Johan Hellberg, Nikola Mirosavljevic och Sakarias Eriksson.
- 10:20–10:50 – Återställning av feature-branch efter merge av `dev`.
- 10:50–12:00 – Dokumentation av pågående arbete och planering av dagen.
- 12:00–12:30 – Lunch.
- 12:30–16:50 – Vidareutveckling och testning av MixerLab.
- 16:50–17:00 – Dokumentation av dagens arbete och förberedelser inför morgondagen.

**Total arbetstid:** 7 timmar och 30 minuter (exklusive lunch).

### Sammanfattning av dagen

Under dagen återställdes arbetet med databaslagring av MixerLab-mixar efter tidigare revert-problematik. Knappen ”My saved mixes” flyttades till den nedre knappraden och bytte namn till ”Load mixes”. En modal för att visa sparade mixar kopplades in, och funktionen testades med godkänt resultat. Frontend-bygget genomfördes utan kompileringsfel.

Vid undersökningen av den saknade funktionen ”Record track” upptäcktes att flera delar av inspelningsfunktionaliteten saknas i feature-branchen. Detta arbete återstår till nästa arbetsdag.
