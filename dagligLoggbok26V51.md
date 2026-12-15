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

Deltagare:

- Johan Hellberg (projektledare)
- Nikola Mirosavljevic
- Sakarias Eriksson

Under mötet tog jag upp problemet med behörighet vid testning av frontendens funktioner.

Johan föreslog att jag skulle använda ett testkort för att genomföra betalningstester:

- Kortnummer: `4242 4242 4242 4242`
- Utgångsdatum: `12/34`
- CVC: `111`

**10:05–10:40 – Dokumentation och planering**

Dokumenterade pågående arbete och planerade dagens arbetsuppgifter.

**10:40–12:00 – Docker och Infisical**

Fortsatte arbetet med att få utvecklingsmiljön att fungera lokalt.

- Arbetade med att starta Docker och säkerställa att Infisical kunde injicera projektets miljövariabler.
- Återautentiserade Infisical efter att den tidigare sessionen hade blivit ogiltig.
- Undersökte ett portkonfliktproblem på port 3000.
- Identifierade att Grafana använde porten och stoppade Grafana-tjänsten tillfälligt.

**12:00–13:00 – Lunch**

**13:00–pågående – Felsökning av frontend och Docker**

Fortsatte felsökningen av frontendens miljövariabler.

- Startade projektets Docker-containrar från projektroten.
- Kontrollerade att Infisical injicerade 56 secrets.
- Undersökte felet `Missing VITE_IDENTITY_AUDIENCE` i frontend.
- Byggde om frontend-imagen med Docker.
- Återskapade frontend-containern.
- Testade frontend i webbläsaren och bekräftade att felet var löst.

**Fortsatt arbete – MixerLab och användargränssnitt**

Efter att utvecklingsmiljön fungerade fortsatte jag med de återstående UI-ändringarna i MixerLab.

- Tog bort länken **My saved mixes** från placeringen ovanför panelerna.
- Kontrollerade att **Load mixes** fortfarande fanns i den nedre knappraden i desktopläget.
- Upptäckte att **Load mixes** saknades i mobilvyn.
- Lade till stöd för `onLoadMixes` i `MobileLayout` och kopplade den till den befintliga callbacken `handleOpenSavedMixes`.
- Testade mobilvyn och verifierade att knappen visas och att modalens funktion fungerar.
- Upptäckte att knapparna **Save mix** och **Load mixes** hade olika bakgrundsfärger i desktopläget.
- Ändrade så att båda knapparna använder samma CSS-klass, `saveBtn`.
- Testade i webbläsaren och verifierade att knapparna nu har samma färg.
- Kontrollerade att **Save Mix**-modalens backdrop matchar **Add Track**-modalens utseende.

**Byggtest och Git**

Efter UI-ändringarna körde jag `npm run build` i frontend.

- Vite transformerade 2 566 moduler.
- Bygget avslutades med `✓ built`.
- Inga kompileringsfel uppstod.
- En varning visades om stora JavaScript-filer, men den påverkade inte resultatet.

Därefter förberedde jag ändringarna för Git:

- Kontrollerade vilka filer som var ändrade.
- Lade till fyra UI-filer i staging.
- Lät den automatiskt genererade filen `public/sitemap.xml` ligga utanför commiten.
- Skapade en commit med meddelandet `Update MixerLab UI buttons and mobile layout`.
- Pushade ändringarna till GitHub.

**Commit:** `baecf3dc7`

**Branch:** `feature/mixerlab-database-persistence-java`

Pushen genomfördes utan fel.

### 2. Tekniker och verktyg

- Docker Desktop
- Docker Compose
- Infisical CLI
- PowerShell
- Grafana
- React
- TypeScript
- Vite
- CSS Modules och CSS
- Miljövariabler och secrets
- Webbläsarens utvecklarverktyg
- Git och GitHub
- Git branches och commits

### 3. Problem och lösningar

**Problem 1 – Infisical-sessionen var ogiltig**

Infisical gav ett 401-fel eftersom sessionen inte längre var giltig.

**Lösning:** Genomförde en ny inloggning med `infisical login`. Efter detta fungerade autentiseringen igen.

**Problem 2 – Port 3000 var upptagen**

Docker kunde inte starta frontend eftersom Grafana använde port 3000.

**Lösning:** Identifierade Grafana-processen och stoppade Grafana-tjänsten. Därefter kunde frontend använda porten.

**Problem 3 – Frontend saknade VITE_IDENTITY_AUDIENCE**

Frontend visade felet `Missing VITE_IDENTITY_AUDIENCE`.

**Lösning:** Kontrollerade att variabeln fanns i Infisical, byggde om frontend-imagen och återskapade frontend-containern. Efter en hård omladdning i webbläsaren fungerade frontend utan det tidigare felet.

**Problem 4 – Load mixes saknades i mobilvyn**

Efter att ha kontrollerat desktopvyn upptäckte jag att knappen Load mixes inte fanns i mobilvyn.

**Lösning:** Lade till en ny prop, `onLoadMixes`, i `MobileLayoutProps`, lade till knappen i mobilens nedre knapprad och kopplade den till `handleOpenSavedMixes` i `MixerLab.tsx`.

Testade därefter mobilvyn och verifierade att knappen och modalens funktion fungerade.

**Problem 5 – Olika färger på Save mix och Load mixes**

I desktopläget hade knapparna olika bakgrundsfärger eftersom de använde olika CSS-klasser.

**Lösning:** Ändrade Load mixes-knappen så att den använder samma CSS-klass som Save mix, `saveBtn`. Verifierade visuellt att färgerna matchade.

### 4. Ny kunskap

- Fick mer erfarenhet av hur Infisical injicerar miljövariabler i Docker-processer.
- Fördjupade förståelsen för skillnaden mellan att starta en befintlig Docker-image och att bygga om den.
- Lärde mig att Vite-miljövariabler som börjar med `VITE_` behöver finnas tillgängliga vid byggtillfället.
- Fick mer erfarenhet av att identifiera processer och tjänster som blockerar portar i Windows.
- Fick mer erfarenhet av att hålla funktionalitet konsekvent mellan desktop- och mobilvyer i React.
- Arbetade vidare med props och callbacks för att återanvända befintlig funktionalitet mellan olika komponenter.
- Fick mer erfarenhet av CSS Modules och hur återanvändning av CSS-klasser kan säkerställa ett enhetligt utseende.
- Fördjupade förståelsen för Git staging, commits och push till en befintlig feature-branch.

### 5. Reflektion

Dagens arbete började med att få den lokala utvecklingsmiljön att fungera korrekt. Jag behövde felsöka flera delar som påverkade varandra: Infisical-autentisering, Docker, portkonflikter och frontendens miljövariabler.

När utvecklingsmiljön fungerade kunde jag fortsätta med MixerLab. Under arbetet upptäckte jag att vissa funktioner inte var konsekventa mellan desktop- och mobilvyn. Genom att undersöka komponenterna kunde jag återanvända befintlig funktionalitet och åtgärda problemen utan att skapa en separat modalhantering.

Jag verifierade ändringarna både genom ett lyckat frontendbygge och manuella tester i webbläsaren. Därefter skapade jag en Git-commit och pushade ändringarna till min feature-branch på GitHub.

En viktig del som inte genomfördes idag var återställningen av **Record track**. Den frågan behöver först stämmas av med Johan innan jag går vidare med eventuella merge-ändringar. Jag har därför inte gjort någon merge till `dev`.

### Arbetstid

| Tid            | Aktivitet                                                         |
| -------------- | ----------------------------------------------------------------- |
| 09:30–10:05    | Videomöte                                                         |
| 10:05–10:40    | Dokumentation och planering                                       |
| 10:40–12:00    | Arbete med Docker och Infisical                                   |
| 12:00–13:00    | Lunch                                                             |
| 13:00–pågående | Felsökning av Docker/frontend, MixerLab UI, tester och Git-arbete |
| 16:30–17:00    | Planerad dokumentation och förberedelser                          |

**Planerad arbetstid:** 7 timmar exklusive lunch.

### Sammanfattning av dagen

Dagens arbete har omfattat både utvecklingsmiljön och vidareutveckling av MixerLab.

Jag lyckades få Infisical och Docker att fungera tillsammans med projektets lokala utvecklingsmiljö. Portkonflikten med Grafana löstes och frontendens problem med `VITE_IDENTITY_AUDIENCE` åtgärdades genom att bygga om frontend-imagen.

Därefter slutförde jag flera UI-ändringar i MixerLab. **My saved mixes** togs bort från den övre placeringen, **Load mixes** gjordes tillgänglig i både desktop- och mobilvyn och knapparna fick samma färg. Ändringarna testades och frontendbygget lyckades.

Jag skapade commit `baecf3dc7` och pushade den till GitHub på min befintliga feature-branch.

**Status vid senaste uppdateringen:**

**Genomfört:**

- Infisical-inloggning och injicering av secrets.
- Docker-containrar startade.
- Portkonflikten med Grafana löst.
- Frontendens `VITE_IDENTITY_AUDIENCE`-problem löst.
- MixerLab UI-ändringarna genomförda.
- Load mixes verifierad i desktop- och mobilvyn.
- Modalernas utseende och knappfärger verifierade.
- `npm run build` genomfört utan kompileringsfel.
- Git-commit skapad och pushad till GitHub.

**Återstår eller har inte genomförts:**

- Återställa funktionen **Record track**.
- Stämma av med Johan innan eventuella merge-ändringar.
- PR #268 är fortfarande öppen och har inte mergats.
- Ingen merge till `dev` har genomförts.
- Slutlig dokumentation och avslutning av arbetsdagen återstår.

--
