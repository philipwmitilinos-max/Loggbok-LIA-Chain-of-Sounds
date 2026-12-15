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
- Jämförde feature-branchen med `dev` och kontrollerade att de 34 berörda filerna fanns kvar.

Återställningen genomfördes framgångsrikt.

**10:50–12:00 – Dokumentation och planering**

Dokumenterade det pågående arbetet och gick igenom dagens situation efter Git-återställningen.

**12:00–12:30 – Lunch**

Lunch.

**12:30–16:50 – Vidareutveckling och testning av MixerLab**

Fortsatte med Johans förslag om att flytta och byta namn på knappen för sparade mixar.

Genomförde följande ändringar:

Flyttade knappen från det övre högra hörnet till den nedre knappraden i MixerLab.

Ändrade knapptexten från My saved mixes till Load mixes.

Kopplade knappen till en modal som visar användarens sparade mixar.

Använde useSavedMixes för att hämta sparade mixar från backend.

Använde SavedMixesList för att visa mixarna och hantera bland annat borttagning och val av mix.

Lade till funktionalitet för att hämta listan på nytt när modalen öppnas.

Tog bort en felaktig import från SavedMixesList.tsx och korrigerade ett stavfel i en CSS-klass.

Genomförda kontroller och tester:

Körningen av npm run build slutfördes utan kompileringsfel.

Vite visade en varning om att vissa byggda filer är större än 500 kB. Det påverkade inte att bygget kunde slutföras.

Öppnade och testade Load mixes i MixerLab. Funktionen fungerade och modalen kunde användas för att visa sparade mixar.

Testade däremot inte hela flödet för att ladda in en vald mix i MixerLab, eftersom det inte gick att genomföra testet med den aktuella medlemsåtkomsten.

Ändringarna committades och pushades till GitHub:

b7ce3d327 Add Load Mixes modal to MixerLab

Undersökning av Record track

Fortsatte undersöka varför funktionen Record track saknades i feature-branchen.

Genom att jämföra MixerLab.tsx mellan dev och feature-branchen upptäcktes att feature-versionen saknade flera delar av inspelningsfunktionaliteten:

Importen av RecordingModal.

State för att öppna och stänga inspelningsmodalen.

Rendering av RecordingModal.

Kopplingen till LowerButtonsBar och MobileLayout genom onRecord.

Orsaken till att knappen inte visas är att onRecord inte skickas vidare till komponenterna i feature-versionen.

Detta var en kodjämförelse och undersökning. Inspelningsfunktionen återställdes eller testades inte under dagen. Arbetet fortsätter nästa arbetsdag.

**16:50–17:00 – Dokumentation och förberedelser**

Dokumenterade dagens arbete och förberedde inför nästa arbetsdag.

### 2. Tekniker och verktyg

- Git och GitHub
- Git revert
- Git stash
- Git status och Git log
- React och TypeScript
- React hooks (`useState`, `useEffect` och egna hooks)
- React Router
- Vite och npm
- MixerLab-komponenter och modaler
- Backend-API för hämtning och hantering av sparade mixar

### 3. Problem och lösningar

**Problem: En merge av dev till feature-branchen ledde till att tidigare utvecklad MixerLab-funktionalitet återställdes.**

**Lösning:** Identifierade revert-mergen i Git-historiken och ångrade den med `git revert -m 1`. Skapade och pushade en ny commit. Lokala ändringar och två databasbackuper skyddades med Git Stash och återfördes efter återställningen.

**Problem: Record track saknades i feature-branchen.**

**Lösning:** Jämförde `MixerLab.tsx` mellan `dev` och feature-branchen. Identifierade att importen, state, modalens rendering och callback-kopplingen saknades. Orsaken är därmed identifierad, men själva återställningen återstår.

**Problem: Vite visade en varning vid frontend-build.**

**Lösning:** Bygget genomfördes ändå utan kompileringsfel. Varningen gällde att vissa byggda filer är större än 500 kB och behöver inte innebära att funktionaliteten är felaktig.

### 4. Ny kunskap

Fick ytterligare erfarenhet av att hantera revert av merge-commits i Git, använda Git Stash för att skydda lokala ändringar och återställa funktionalitet utan att skriva om Git-historiken.

Arbetade även vidare med React och hur komponenter kommunicerar genom props. Fick ytterligare förståelse för hur en överordnad komponent kan hantera state och styra öppning och stängning av modaler.

### 5. Reflektion

Förmiddagen blev mer stressig än planerat på grund av problemen med mergen. Arbetet krävde felsökning och försiktighet för att säkerställa att tidigare utveckling, lokala ändringar och databasbackuper inte gick förlorade.

Efter återställningen kunde jag fortsätta med utvecklingen av MixerLab. Jag fick knappen **Load mixes** på plats och kopplade den till en modal som hämtar och visar sparade mixar. Bygget gick igenom utan kompileringsfel och funktionen kunde testas med godkänt resultat.

Undersökningen av **Record track** visade att flera delar av inspelningsfunktionen saknas i feature-branchen. Jag har identifierat vad som behöver återställas och kommer att fortsätta med detta nästa arbetsdag.

**Fokus inför nästa arbetsdag:**

- Återställa och testa funktionen **Record track** i både desktop- och mobilvyn.
- Fortsätta med förbättringarna av MixerLab.
- Anpassa bakgrunden bakom modalen enligt Johans förslag.
- Fortsätta kontrollera att tidigare funktionalitet finns kvar efter återställningen.

### Arbetstid

- 09:30–10:20 – Videomöte med Johan Hellberg, Nikola Mirosavljevic och Sakarias Eriksson.
- 10:20–10:50 – Återställning av feature-branchen efter merge av `dev`.
- 10:50–12:00 – Dokumentation av pågående arbete och planering av dagen.
- 12:00–12:30 – Lunch.
- 12:30–16:50 – Vidareutveckling och testning av MixerLab.
- 16:50–17:00 – Dokumentation av dagens arbete och förberedelser inför morgondagen.

**Total arbetstid:** 7 timmar och 30 minuter (exklusive lunch).

### Sammanfattning av dagen

Dagen började med ett videomöte där Johan presenterade fyra förslag på förbättringar av MixerLab. Därefter återställdes feature-branchen efter revert-problematiken kring PR #265 och PR #267. Återställningen genomfördes och pushades till GitHub genom commit `54a4b2897`.

Under eftermiddagen flyttades knappen **My saved mixes** till den nedre knappraden och bytte namn till **Load mixes**. En modal för att visa sparade mixar kopplades in och testades med godkänt resultat. Ändringarna pushades genom commit `b7ce3d327`. Frontend-bygget genomfördes utan kompileringsfel.

Vid undersökningen av **Record track** upptäcktes att flera delar av inspelningsfunktionaliteten saknas i feature-branchen. Orsaken har identifierats, men återställningen fortsätter nästa arbetsdag.

**Status:**

- Git-återställningen är genomförd och pushad.
- Funktionen **Load mixes** är implementerad, testad och pushad.
- Frontend-build är genomförd utan kompileringsfel.
- Orsaken till att **Record track** saknas är identifierad, men funktionen är ännu inte återställd.
- Anpassningen av modalens bakgrund återstår.

--

# Daglig loggbok – LIA

**Datum:** Tisdag 15 december 2026  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–10:05 – Videomöte**

Deltog i ett videomöte tillsammans med:

- Johan Hellberg, projektledare
- Nikola Mirosavljevic
- Sakarias Eriksson

Under mötet tog jag upp min behörighet för att kunna testa frontend-funktionaliteten, särskilt möjligheten att testa betalningsflödet.

Johan föreslog att jag skulle använda ett testkort för betalningstester, exempelvis:

- Kortnummer: `4242 4242 4242 4242`
- Utgångsdatum: `12/34`
- CVC: `111`

Detta ska användas för testning i stället för ett riktigt betalkort.

**10:05–10:40 – Dokumentation och planering**

Dokumentation av pågående arbete och planering av dagens arbetsuppgifter.

**10:40–12:00 – Planerat utvecklingsarbete**

Ej specificerat ännu.

**12:00–13:00 – Lunch**

Planerad lunch.

**13:00–16:30 – Planerat utvecklingsarbete**

Ej specificerat ännu.

**16:30–17:00 – Dokumentation och förberedelser**

Dokumentation av dagens arbete och förberedelser inför nästa arbetsdag.

### 2. Tekniker och verktyg

- React och TypeScript
- MixerLab
- Frontend-testning
- Testkort för betalningstestning
- Dokumentation av utvecklingsarbete

### 3. Problem och lösningar

**Problem: Behörighet för testning av frontend**

Jag tog upp att jag saknade möjlighet att genomföra vissa tester av frontend-funktionaliteten.

**Föreslagen lösning:** Johan föreslog att använda ett testkort för att kunna genomföra betalningstester utan att använda ett riktigt betalkort.

### 4. Ny kunskap

Fick information om hur testkort kan användas för att testa betalningsflöden utan att genomföra riktiga betalningar.

### 5. Reflektion

Dagen inleddes med ett videomöte där jag tog upp behörighetsfrågan kring frontend-testning. Jag fick ett förslag på hur jag kan komma vidare med betalningstester genom att använda ett testkort.

Dagens fortsatta arbete kommer att dokumenteras löpande under dagen.

### Arbetstid

- 09:30–10:05 – Videomöte med Johan Hellberg, Nikola Mirosavljevic och Sakarias Eriksson.
- 10:05–10:40 – Dokumentation av pågående arbete och planering av dagen.
- 10:40–12:00 – Planerat utvecklingsarbete.
- 12:00–13:00 – Planerad lunch.
- 13:00–16:30 – Planerat utvecklingsarbete.
- 16:30–17:00 – Dokumentation av dagens arbete och förberedelser inför morgondagen.

**Planerad arbetstid:** 7 timmar (exklusive lunch).

### Sammanfattning av dagen

Dagen inleddes med ett videomöte där jag tog upp behörigheten för frontend-testning. Johan föreslog att använda ett testkort för att kunna testa betalningsflödet.

Efter mötet ägnades tid åt dokumentation och planering. Övriga arbetsuppgifter för dagen kommer att fyllas på i takt med att arbetet genomförs.

**Status:** Dagens planering är påbörjad. Arbetsuppgifterna för eftermiddagen och delar av förmiddagen återstår att specificera.

--
