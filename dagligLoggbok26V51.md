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

`b7ce3d327 Add Load Mixes modal to MixerLab`

**Undersökning av Record track**

Fortsatte undersöka varför funktionen Record track saknades i feature-branchen.

Genom att jämföra MixerLab.tsx mellan dev och feature-branchen upptäcktes att feature-versionen saknade flera delar av inspelningsfunktionaliteten:

- Importen av RecordingModal.
- State för att öppna och stänga inspelningsmodalen.
- Rendering av RecordingModal.
- Kopplingen till LowerButtonsBar och MobileLayout genom onRecord.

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

**Datum:** 15 december 2026  
**Veckodag:** Tisdag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–10:05 – Videomöte och avstämning**

Deltog i ett videomöte tillsammans med Johan Hellberg (projektledare), Nikola Mirosavljevic och Sakarias Eriksson.

Under mötet tog jag upp frågan om behörighet för att kunna testa betalningsflödet från frontend.

- Johan föreslog att jag skulle använda Stripes testkort för att genomföra tester.
- Testkortet som diskuterades var `4242 4242 4242 4242`.
- Utgångsdatum: `12/34`.
- CVC: `111`.

**10:05–10:40 – Dokumentation och planering**

- Dokumenterade informationen från mötet.
- Gick igenom pågående arbetsuppgifter och planerade det fortsatta arbetet med MixerLab.
- Förberedde arbetet med utvecklingsmiljön.

**10:40–12:00 – Docker och Infisical**

Fortsatte arbetet med att få igång den lokala utvecklingsmiljön med Docker och Infisical.

- Förnyade inloggningen till Infisical efter att den tidigare sessionen hade returnerat ett 401-fel.
- Kontrollerade att rätt Infisical-profil var aktiv.
- Verifierade att `IDENTITY_AUDIENCE` fanns bland projektets secrets utan att visa själva värdet.
- Startade Docker Compose från projektroten `core-platform`.
- Upptäckte att Windows-tjänsten Grafana använde port 3000.
- Stoppade Grafana-tjänsten tillfälligt för att frigöra porten.
- Startade tjänsterna i Docker Compose.
- Upptäckte därefter att frontend saknade miljövariabeln `VITE_IDENTITY_AUDIENCE`.
- Byggde om frontend-imagen med Infisical och startade om frontend-containern.
- Kontrollerade frontend i webbläsaren och verifierade att felet hade försvunnit.

**12:00–13:00 – Lunch**

**13:00–16:30 – Fortsatt arbete med MixerLab**

Fortsatte med de UI-ändringar som diskuterats och planerats för MixerLab.

- Tog bort länken `My saved mixes` från den övre placeringen i MixerLab.
- Upptäckte att knappen `Load mixes` saknades i mobilvyn.
- Lade till `onLoadMixes` i `MobileLayoutProps` och en knapp i mobilens nedre knapprad.
- Kopplade knappen till `handleOpenSavedMixes` i `MixerLab.tsx`.
- Testade mobilvyn och verifierade att knappen visas och att modalen fungerar.
- Upptäckte att knapparna `Save mix` och `Load mixes` hade olika bakgrundsfärger i desktopvyn.
- Ändrade `Load mixes` så att den använder samma CSS-klass som `Save mix`.
- Testade visuellt och verifierade att knapparna nu har samma färg.
- Anpassade bakgrunden bakom `Save Mix`-modalen så att den motsvarar utseendet på `Add Track`.
- Testade visuellt och verifierade att modalernas bakgrund ser likadan ut.

Körde även `npm run build` i frontend efter ändringen av den övre navigeringen. Bygget genomfördes utan kompileringsfel. Vite visade en varning om stora JavaScript-filer, men bygget slutfördes.

**Git-commit och push**

Efter UI-ändringarna skapade jag en commit:

- Commit: `baecf3dc7`
- Meddelande: `Update MixerLab UI buttons and mobile layout`
- Pushade ändringarna till `feature/mixerlab-database-persistence-java`.
- De fyra berörda UI-filerna inkluderades i commiten. Den genererade filen `public/sitemap.xml` lämnades utanför.

**16:30–17:00 – Dokumentation och förberedelser**

- Dokumenterade dagens arbete.
- Sammanställde genomförda ändringar och resultat.
- Förberedde arbetet inför nästa arbetsdag.

### 2. Tekniker och verktyg

- Java och Spring Boot.
- React och TypeScript.
- Docker Desktop och Docker Compose.
- Infisical CLI.
- Vite.
- CSS Modules och CSS.
- Visual Studio Code.
- PowerShell.
- Git och GitHub.
- MixerLab.
- Stripe testmiljö.

### 3. Problem och lösningar

**Problem – Port 3000 upptagen av Grafana**

När Docker Compose skulle startas upptäckte jag att port 3000 redan användes av Windows-tjänsten Grafana.

**Lösning:** Identifierade Grafana-processen och stoppade tjänsten tillfälligt. Därefter kunde frontend startas på port 3000.

**Problem – Saknad miljövariabel i frontend**

Efter att Docker-miljön hade startats visades felet `Missing VITE_IDENTITY_AUDIENCE` i webbläsaren.

**Lösning:** Kontrollerade att variabeln fanns i Infisical och byggde om frontend-imagen med hjälp av Infisical. Startade sedan om frontend-containern och verifierade att felet var borta.

**Problem – Load mixes saknades i mobilvyn**

Knappen `Load mixes` fanns i desktopvyn men saknades i mobilens nedre knapprad.

**Lösning:** Lade till en callback i `MobileLayoutProps`, skapade knappen i mobilvyn och kopplade den till den befintliga funktionen för att öppna modalen. Testade därefter att knappen och modalen fungerade.

**Problem – Olika färger på Save mix och Load mixes**

Knapparna hade olika bakgrundsfärger i desktopvyn.

**Lösning:** Ändrade `Load mixes` så att den använder samma CSS-klass som `Save mix`. Resultatet kontrollerades visuellt.

### 4. Ny kunskap

- Fick mer erfarenhet av att starta och felsöka en lokal utvecklingsmiljö med Docker Compose och Infisical.
- Fick bättre förståelse för hur miljövariabler behöver finnas tillgängliga vid byggandet av frontend-imagen.
- Arbetade vidare med hur samma funktionalitet kopplas till både desktop- och mobilvyn i React.
- Fick mer erfarenhet av att återanvända CSS-klasser för att skapa ett enhetligt utseende mellan knappar och komponenter.

### 5. Reflektion

Dagen började med ett videomöte där jag tog upp frågan om hur jag kan testa betalningsflödet från frontend. Därefter fokuserade jag på att få igång den lokala utvecklingsmiljön med Docker och Infisical.

När utvecklingsmiljön fungerade kunde jag fortsätta med UI-ändringarna i MixerLab. Under arbetet upptäckte jag att `Load mixes` saknades i mobilvyn och att knapparna hade olika färger. Jag kunde åtgärda båda problemen och verifiera resultatet.

Jag kunde även färdigställa och pusha dagens UI-ändringar till min feature-branch.

Arbetet med att återställa funktionen `Record track` återstår. Jag har inte genomfört någon merge från `dev` eftersom jag behöver stämma av med Johan innan jag går vidare med det arbetet.

**Arbetstid:**

- 09:30–10:05 – Videomöte och avstämning.
- 10:05–10:40 – Dokumentation och planering.
- 10:40–12:00 – Docker och Infisical.
- 12:00–13:00 – Lunch.
- 13:00–16:30 – Fortsatt arbete med MixerLab, mobilvyn, CSS, testning samt Git-commit och push.
- 16:30–17:00 – Dokumentation av dagens arbete och förberedelser inför nästa arbetsdag.

**Effektiv arbetstid:**

- 6 timmar och 30 minuter (exklusive lunch).

### Sammanfattning av dagen

Dagen inleddes med ett videomöte med Johan Hellberg, Nikola Mirosavljevic och Sakarias Eriksson. Under mötet diskuterade vi hur jag kan testa betalningsflödet från frontend med Stripes testkort.

Därefter arbetade jag med Docker och Infisical för att få igång den lokala utvecklingsmiljön. Jag löste problemet med att port 3000 användes av Grafana och åtgärdade även ett fel som uppstod eftersom frontend saknade miljövariabeln `VITE_IDENTITY_AUDIENCE`.

Under det fortsatta arbetet med MixerLab tog jag bort länken `My saved mixes` från den övre navigeringen, lade till `Load mixes` i mobilvyn och justerade knapparnas färger så att de överensstämmer. Jag anpassade även bakgrunden bakom `Save Mix`-modalen så att den matchar `Add Track`.

Ändringarna testades visuellt och dagens UI-arbete registrerades i commit `baecf3dc7`, som pushades framgångsrikt till min feature-branch.

Arbetsdagen avslutades med dokumentation och förberedelser inför nästa arbetsdag. Dagens UI-ändringar är genomförda och pushade. Återställningen av `Record track` och eventuell merge från `dev` återstår tills jag har stämt av med Johan.

--

# Daglig loggbok – LIA

**Datum:** Onsdag 16 december 2026  
**Veckodag:** Onsdag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–09:40 – Dagligt videomöte**

Deltog i ett videomöte tillsammans med Johan Hellberg (projektledare) och Sakarias Eriksson.

**09:40–11:10 – Handledning och genomgång av pågående arbete**

Fick handledning av Johan Hellberg kring mitt pågående utvecklingsarbete med MixerLab.

Under mötet gick vi igenom vad jag har arbetat med och diskuterade de problem jag har stött på i projektet.

Följande områden behandlades:

- Fick hjälp med Stripes testkort för betalningar, så att jag kan testa CRUD-funktionerna i MixerLab.
- Fick hjälp med att uppdatera min feature-branch med ändringarna från `dev`.
- Genom att hämta in de senaste ändringarna från `dev` har jag nu fått tillbaka funktionaliteten och de delar som tidigare saknades i min feature-branch.
- Johan gick igenom önskemålet om att ändra och uppdatera UI för **Save mix** och **Load mixes** enligt de designförslag han visade.

**11:10–12:00 – Dokumentation**

- Dokumenterade handledningen och informationen från mötet med Johan.
- Sammanställde vad som behöver göras med UI för Save mix och Load mixes.
- Planerade det fortsatta utvecklingsarbetet.

**12:00–13:00 – Lunch**

**13:00–16:30 – Utveckling av Load Mixes UI och databashantering**

Fortsatte utvecklingen av MixerLab med fokus på sparade mixes och hur dessa ska visas och hanteras i användargränssnittet.

Följande arbete genomfördes:

- Lade till stöd för tidsstämplarna `createdAt` och `updatedAt` för sparade mixes.
- Skapade Flyway-migrationen `V30__add_mix_timestamps.sql` för att lägga till kolumnerna `created_at` och `updated_at` i databastabellen `mixes`.
- Uppdaterade Java-entiteten `Mix` med tidsstämplar.
- Uppdaterade `MixResponseDto` och `MixService` så att tidsstämplarna skickas med i API-svaren.
- Uppdaterade frontendens `MixResponse`-typ så att den innehåller `createdAt` och `updatedAt`.
- Uppdaterade `SavedMixesList` med stöd för att visa vilken sparad mix som för närvarande är öppen i MixerLab genom indikatorn **Already open**.
- Lade till hantering av `activeMixId` i `MixerLab.tsx` för att hålla reda på vilken sparad mix som är aktiv.
- Uppdaterade hanteringen när en aktiv mix tas bort. När den sparade mixen raderas återställs `activeMixId` och `editingMixId`, medan de redan laddade spåren ligger kvar i MixerLab.
- Uppdaterade testerna i `MixControllerTest` för de nya tidsstämpelfälten.

**Testning och verifiering:**

- Körningen av `.\mvnw.cmd clean compile` lyckades.
- Samtliga 358 backendtester passerade utan fel.
- Docker-containrarna byggdes om och startades med Infisical.
- Verifierade att Flyway-migration V30 kördes framgångsrikt.
- Kontrollerade PostgreSQL-tabellen `mixes` och verifierade att kolumnerna `created_at` och `updated_at` hade skapats korrekt.
- Testade borttagning av en aktiv mix och bekräftade att funktionen fungerade.

**Git och GitHub:**

Avslutade arbetspasset med att kontrollera och committa dagens ändringar.

- Skapade commit `dd5599f2c`.
- Commit-meddelande: `Add mix timestamps and improve saved mixes UI`.
- Committade totalt nio filer.
- Pushade ändringarna till `feature/mixerlab-database-persistence-java` på GitHub.
- `frontend/public/sitemap.xml` lämnades utanför commiten och finns fortfarande som en lokal ändring.

**16:30–17:00 – Dokumentation och förberedelser**

- Dokumenterade dagens genomförda utvecklingsarbete.
- Sammanställde testresultat och verifieringar.
- Dokumenterade vad som återstår att göra med Save mix och Load mixes inför nästa arbetsdag.

### 2. Tekniker och verktyg

- Java och Spring Boot.
- React och TypeScript.
- PostgreSQL.
- Flyway Database Migration.
- Hibernate och JPA.
- JUnit och Maven.
- Docker och Docker Compose.
- Infisical CLI.
- Git och GitHub.
- Stripe testmiljö.
- MixerLab.
- CRUD-funktionalitet.
- Save mix och Load mixes.

### 3. Problem och lösningar

**Problem – Saknad funktionalitet i feature-branchen**

Feature-branchen saknade tidigare vissa ändringar och funktioner som fanns i `dev`. Detta påverkade möjligheten att fortsätta utvecklingsarbetet och testa MixerLab.

**Lösning:** Fick handledning av Johan och hjälp med att uppdatera feature-branchen genom att hämta in ändringarna från `dev`. Efter uppdateringen finns de delar som tidigare saknades tillgängliga igen.

**Problem – Testning av betalningsflödet**

Jag behövde hjälp med testkortet för att kunna testa betalningsflödet och CRUD-funktionerna i MixerLab.

**Lösning:** Fick hjälp av Johan med testkortet så att jag kan fortsätta testa funktionerna.

**Problem – Hålla reda på vilken sparad mix som är aktiv**

När en sparad mix öppnas i MixerLab behöver användargränssnittet kunna visa vilken mix som för närvarande är laddad. Det behövs även korrekt hantering om den aktiva mixen tas bort.

**Lösning:** Implementerade `activeMixId` i `MixerLab.tsx` och skickade värdet vidare till `SavedMixesList`. Lade även till hantering som återställer både `activeMixId` och `editingMixId` när den aktiva mixen raderas. Funktionen testades och fungerade.

### 4. Ny kunskap

- Fick ytterligare förståelse för hur Stripe-testkort kan användas vid testning av betalningsflöden.
- Fick handledning kring hur feature-branchen kan uppdateras med ändringar från `dev`.
- Fick ytterligare förståelse för hur viktigt det är att hålla en feature-branch uppdaterad med projektets senaste utveckling.
- Arbetade vidare med tidsstämplar i Java-entiteter med Hibernate.
- Fick praktisk erfarenhet av att lägga till databaskolumner genom Flyway-migrationer.
- Arbetade med att föra tidsstämpeldata från databasen genom backendens DTO:er och vidare till frontendens TypeScript-typer.
- Fick ytterligare förståelse för hur frontend kan hålla reda på vilken sparad resurs som för närvarande är aktiv.

### 5. Reflektion

Dagen började med ett kort videomöte och fortsatte med handledning tillsammans med Johan Hellberg. Under handledningen gick vi igenom mitt tidigare arbete och de problem som hade uppstått i projektet.

Jag fick hjälp med både betalningstestningen och att uppdatera min feature-branch med ändringarna från `dev`. Det innebär att jag nu har tillgång till den funktionalitet som tidigare saknades och kan fortsätta utvecklingsarbetet.

Under eftermiddagen arbetade jag vidare med sparade mixes i MixerLab. Jag implementerade tidsstämplar i databasen och backend samt uppdaterade frontendens hantering av den aktiva mixen. Jag testade även borttagning av en aktiv mix och kunde bekräfta att den fungerade som förväntat.

Backendens tester passerade och databasmigrationen verifierades. Jag avslutade dagen med att committa och pusha nio ändrade filer till GitHub.

Arbetet med Johans önskemål om UI för Save mix och Load mixes är däremot inte helt färdigt. Nästa arbetsdag behöver jag fortsätta med de återstående delarna av designen.

**Kvar att arbeta med nästa arbetsdag:**

- Implementera bekräftelse vid borttagning av en mix i Load mixes, med alternativen **Keep it** och **Delete mix**.
- Fortsätta uppdatera Load mixes enligt designen, bland annat visning av spardatum och en förbättrad tom vy.
- Uppdatera Save mix enligt designen.
- Implementera hantering av mixnamn som redan finns, med alternativen **Replace it** och **Save as new**.
- Implementera bekräftelsemeddelande efter lyckad sparning med alternativet **See all mixes**.
- Fortsätta testa funktionerna och kontrollera att UI fungerar som avsett.

### Arbetstid

- 09:30–09:40 – Videomöte med Johan Hellberg och Sakarias Eriksson.
- 09:40–11:10 – Handledning och genomgång av pågående arbete med Johan Hellberg.
- 11:10–12:00 – Dokumentation av pågående arbete.
- 12:00–13:00 – Lunch.
- 13:00–16:30 – Utveckling av Load Mixes UI och databashantering.
- 16:30–17:00 – Dokumentation av dagens arbete och förberedelser inför nästa arbetsdag.

**Effektiv arbetstid:** 6 timmar och 30 minuter.  
**Total tid på arbetsplatsen:** 7 timmar och 30 minuter, exklusive lunch.

### Sammanfattning av dagen

Dagen inleddes med ett kort videomöte med Johan Hellberg och Sakarias Eriksson. Därefter fick jag handledning av Johan där vi gick igenom mitt pågående arbete med MixerLab och de problem jag hade stött på.

Jag fick hjälp med Stripes testkort för att kunna testa betalningsflödet och CRUD-funktionerna i MixerLab. Vi gick även igenom hur jag skulle uppdatera min feature-branch med ändringarna från `dev`. Efter uppdateringen har jag åter fått tillgång till de delar som tidigare saknades.

Under eftermiddagen arbetade jag med tidsstämplar för sparade mixes och förbättringar i Load Mixes UI. Jag implementerade databasmigrationen V30, uppdaterade backend och frontend samt lade till hantering av den aktiva mixen. Jag verifierade databasmigrationen, körde backendens tester med 358 godkända tester och testade borttagning av en aktiv mix.

Dagens ändringar committades och pushades till GitHub i commit `dd5599f2c`.

Arbetet med Johans designförslag är påbörjat men inte färdigt. Nästa arbetsdag fortsätter arbetet med bekräftelse vid borttagning, förbättringar i Load mixes och uppdateringen av Save mix med dubbletthantering och bekräftelsemeddelande efter sparning.

--

# Daglig loggbok – LIA

**Datum:** Torsdag 17 december 2026  
**Veckodag:** Torsdag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–09:55 – Dagligt videomöte**

Deltog i ett videomöte tillsammans med Johan Hellberg (projektledare), Ellinor Höijer, Nikola Mirosavljevic och Sakarias Eriksson.

Under mötet visade Johan exempel från Claude.ai på olika alternativ för hur användargränssnittet i MixerLab kan utformas för att spara och hämta sparade mixes.

Mötet gav ytterligare vägledning kring hur funktionerna **Save mix** och **Load mixes** ska utvecklas och förbättras.

**09:55–10:30 – Dokumentation och planering**

- Dokumenterade informationen från morgonens möte.
- Gick igenom återstående arbetsuppgifter från föregående arbetsdag.
- Planerade dagens fortsatta utvecklingsarbete med MixerLab.
- Gick igenom Johans designförslag för Save mix och Load mixes.

**10:30–12:00 – Fortsatt utveckling av MixerLab UI**

Fortsatte arbetet med användargränssnittet för Load mixes.

Följande funktioner färdigställdes:

- Lade till bekräftelse vid borttagning av en sparad mix med alternativen **Keep it** och **Delete mix**.
- Lade till visning av spardatum under respektive mixnamn.
- Förbättrade tomvyn så att meddelandet **No saved mixes yet** visas när det inte finns några sparade mixes.
- Lade till knappen **Back to the mixer** i tomvyn.
- Säkerställde att en indikator visas när en mix redan är öppen i MixerLab.
- Ändrade knappen **Edit** till **Open** för att tydligare beskriva funktionen.

Testade funktionerna i webbläsaren och verifierade att borttagning, öppning av mixes, datumvisning och tomvy fungerade som avsett.

Arbetet med Load mixes UI committades och pushades till GitHub.

**Commit:** `0e812c1f8` – `Improve Load Mixes UI`.

**12:00–13:00 – Lunch**

**13:00–17:00 – Utveckling, testning och förbättring av MixerLab UI**

Fortsatte arbetet med Save mix och Load mixes enligt Johans designförslag.

**Save Mix – förbättring av användargränssnittet**

Anpassade Save Mix-modalen för att bättre följa Johans designförslag.

Följande ändringar genomfördes:

- Ändrade rubriken till **Save this mix**.
- Lade till en separat CSS-klass för Save Mix-modalen genom `panelClassName`, så att designen kan anpassas utan att påverka andra modaler.
- Skapade en mörk modal med rundade hörn och diskreta kantlinjer.
- Förbättrade inmatningsfältets utseende och lade till en lila fokusmarkering.
- Lade till hjälptext under inmatningsfältet.
- Anpassade knapparnas placering och utseende med Cancel till vänster och Save mix till höger.

**Förbättrad hantering av dubbletter**

Ändrade dubblettvarningen så att den visas direkt i Save Mix-modalen i stället för i en separat modal.

- Flyttade varningen till samma modal som inmatningsfältet.
- Lade till en separat varningsruta med tydligare visuell utformning.
- Behöll funktionerna **Replace it**, **Save as new** och **Cancel**.
- Anpassade knapparna så att de följer den nya mörka designen.

Testade sparningsflödet och verifierade att varningen visas korrekt samt att Replace it och Save as new fortfarande fungerar.

**Load Mixes – förbättring av användargränssnittet**

Påbörjade en större visuell uppdatering av Load Mixes-modalen enligt Johans designförslag.

Följande ändringar genomfördes:

- Ändrade rubriken från **Load Mixes** till **Load a mix**.
- Lade till en separat CSS-klass för Load Mixes-modalen.
- Anpassade modalens bredd, mörka bakgrund, rundade hörn och rubrik.
- Tog bort den tidigare hjälptexten och den generella Close-knappen längst ned.
- Lade till en räknare som visar antalet sparade mixes, exempelvis **3 saved mixes**.
- Förbättrade strukturen för varje mixkort genom att separera information, statusindikator och knappar.
- Flyttade ihop mixnamnet och statusindikatorn.
- Samlade antal spår och spardatum på en gemensam rad.
- Ändrade statusindikatorn från **Already open** till **Open now**.
- Anpassade Open- och Delete-knapparna.
- Gav mixkorten en mörkare bakgrund, rundade hörn och diskreta kantlinjer.

Testade utseendet i webbläsaren och kontrollerade att de nya mixkorten såg bra ut.

**Kvarstående arbete med Load Mixes:**

- Förbättra utseendet på raderingsbekräftelsen.
- Anpassa tomläget enligt Johans designförslag.
- Kontrollera responsiviteten och testa hela gränssnittet igen.

**Produktionsbygge**

Körde `npm run build` i frontend-projektet.

Resultat: **BUILD SUCCESS**.

Vite visade en varning om att vissa JavaScript-filer är större än 500 kB efter minifiering. Bygget slutfördes ändå utan fel.

**Git och GitHub**

Efter genomförd utveckling och testning kontrollerades ändrade filer med `git status`.

Save Mix-arbetet committades och pushades till GitHub.

**Commit:** `2677d87c7` – `Improve Save Mix UI`.

Ändringen i `public/sitemap.xml`, som genererades vid produktionsbygget, lämnades utanför committen.

De senare visuella förbättringarna av Save Mix och Load Mixes påbörjades efter dessa commits. Det är ännu inte verifierat om dessa senare ändringar har committats eller pushats.

**17:00–17:30 – Dokumentation och förberedelser**

- Dokumenterade dagens genomförda utvecklingsarbete.
- Sammanställde testresultaten för Save mix och Load mixes.
- Dokumenterade genomförda Git-commits och pushar till GitHub.
- Dokumenterade de senare visuella förbättringarna enligt Johans designförslag.
- Sammanställde återstående arbetsuppgifter inför nästa arbetspass.

### 2. Tekniker och verktyg

- Java och Spring Boot.
- React och TypeScript.
- JSX och React Hooks (`useState`).
- React-komponenter och återanvändbara funktioner.
- CSS och responsiv design.
- CSS-klasser och komponentanpassad styling.
- React `ReactNode`.
- MixerLab.
- Save mix och Load mixes.
- API-anrop för att skapa, uppdatera, hämta och ta bort sparade mixes.
- Git och GitHub.
- Claude.ai som stöd för designidéer och alternativa UI-lösningar.
- PostgreSQL och Flyway.
- Docker och Docker Compose.
- Infisical.
- Vite och npm.

### 3. Problem och lösningar

**Hantering av mixnamn som redan finns**

Vid sparning behövde systemet kunna upptäcka om användaren angav ett namn som redan används av en annan mix.

**Lösning:**

Implementerade en kontroll som jämför befintliga mixnamn utan att ta hänsyn till stora och små bokstäver eller inledande och avslutande blanksteg.

Om en dubblett upptäcks får användaren välja mellan att uppdatera den befintliga mixen, spara en ny mix med ett automatiskt nummer eller avbryta.

**Återkoppling efter lyckad sparning**

Användaren behövde ett tydligare sätt att gå från bekräftelsen efter sparning till listan över sparade mixes.

**Lösning:**

Utökade toast-meddelandet med knappen **See all mixes**, som öppnar Load mixes och hämtar den uppdaterade listan.

**Anpassning av modaler utan att påverka andra komponenter**

De befintliga modalerna använde en gemensam Modal-komponent och CSS. Det fanns därför en risk att generella designändringar skulle påverka andra modaler i applikationen.

**Lösning:**

Använde den befintliga egenskapen `panelClassName` för att ge Save Mix och Load Mixes egna CSS-klasser. På så sätt kunde respektive modal få en separat design utan att ändra den gemensamma modalens grundläggande funktionalitet.

**Dubblettvarningens placering**

Den tidigare dubblettvarningen visades i en separat modal. Detta skilde sig från Johans designförslag.

**Lösning:**

Flyttade varningen till Save Mix-modalen och skapade en separat varningsruta med tillhörande knappar. De befintliga funktionerna för att ersätta eller skapa en ny mix behölls.

**Produktionsbygge**

Vid körning av `npm run build` visade Vite en varning om stora JavaScript-filer efter minifiering.

**Resultat:**

Produktionsbygget slutfördes utan fel. Varningen bedömdes inte hindra det fortsatta arbetet.

### 4. Ny kunskap

- Fördjupad förståelse för hur React-state kan användas för att hantera flera tillstånd i ett användargränssnitt.
- Arbetat med dubbletthantering och jämförelse av strängar i TypeScript.
- Fördjupad förståelse för hur befintliga databasposter kan uppdateras genom API-anrop i stället för att skapa nya poster.
- Arbetat med återanvändbara funktioner för att hantera toast-meddelanden.
- Lärt mig hur React-komponenter kan ta emot och visa interaktivt innehåll genom `ReactNode`.
- Fördjupat kunskaperna om hur gemensamma React-komponenter kan anpassas med egna CSS-klasser utan att påverka andra delar av applikationen.
- Arbetat mer med CSS för att skapa ett enhetligt visuellt uttryck mellan olika modaler.
- Förbättrat förståelsen för hur HTML-strukturen i React-komponenter kan organiseras för att underlätta styling.
- Arbetat med tydligare användarflöden för sparning, uppdatering, hämtning och borttagning av mixes.
- Fått mer erfarenhet av att verifiera frontend-funktionalitet genom manuell testning och produktionsbyggen.
- Arbetat vidare med Git genom att skapa commits och pusha färdiga ändringar till en feature branch.

### 5. Reflektion

Dagen inleddes med ett videomöte tillsammans med Johan Hellberg och övriga deltagare. Under mötet visade Johan olika exempel från Claude.ai på hur MixerLabs användargränssnitt för att spara och hämta mixes kan utformas.

Under dagen färdigställdes funktionaliteten för både Load mixes och Save mix. Därefter fortsatte arbetet med att förbättra det visuella utseendet så att det bättre överensstämmer med Johans designförslag.

För Save Mix anpassades modalens utseende med mörk bakgrund, rundade hörn, förbättrat inmatningsfält och tydligare knappar. Dubblettvarningen flyttades dessutom in i samma modal, vilket ger ett mer sammanhängande användarflöde. Funktionerna testades och fungerade som förväntat.

För Load Mixes påbörjades en motsvarande visuell uppdatering. Modalens utseende förbättrades och mixkorten fick en tydligare struktur med mixnamn, antal spår, spardatum och statusindikator. Open- och Delete-knapparna anpassades också till den nya designen. Resultatet kontrollerades i webbläsaren och utseendet bedömdes som bra.

Arbetet med Load Mixes är dock inte helt färdigt visuellt. Raderingsbekräftelsen, tomläget och responsiviteten återstår att gå igenom.

En viktig del av dagens arbete var att använda separata CSS-klasser för respektive modal. Det gör det möjligt att anpassa utseendet utan att påverka andra delar av applikationen.

Produktionsbygget genomfördes utan fel och dagens tidigare färdigställda utvecklingsarbeten committades och pushades till GitHub.

Nästa arbetspass kommer att fortsätta med de återstående visuella förbättringarna av Load Mixes.

### Arbetstid

- 09:30–09:55 – Videomöte med Johan Hellberg, Ellinor Höijer, Nikola Mirosavljevic och Sakarias Eriksson.
- 09:55–10:30 – Dokumentation av mötet och planering av dagens arbete.
- 10:30–12:00 – Utveckling, testning och färdigställande av Load mixes UI.
- 12:00–13:00 – Lunch.
- 13:00–17:00 – Utveckling, testning och förbättring av Save mix och Load mixes UI samt produktionsbygge och Git-arbete.
- 17:00–17:30 – Dokumentation och sammanställning av dagens arbete.

**Effektiv arbetstid:** 7 timmar.  
**Total tid på arbetsplatsen:** 8 timmar, exklusive lunch.

### Sammanfattning av dagen

Under torsdagen färdigställdes funktionaliteten för Save mix och Load mixes i MixerLab. Arbetet fortsatte därefter med att förbättra användargränssnittet enligt Johans designförslag.

Save Mix fick en ny mörk design med förbättrat inmatningsfält, hjälptext och knappar. Dubbletthanteringen flyttades in i samma modal och testades med alternativen Replace it, Save as new och Cancel.

Load Mixes fick en uppdaterad modal och förbättrade mixkort med mixnamn, antal spår, spardatum, Open now-indikator samt Open- och Delete-knappar.

De genomförda visuella ändringarna kontrollerades i webbläsaren. Save Mix-designen är färdig, medan vissa delar av Load Mixes fortfarande behöver anpassas och testas.

Produktionsbygget genomfördes utan fel.

Dagens tidigare utvecklingsarbeten resulterade i två commits som båda pushades till GitHub:

- `0e812c1f8` – Improve Load Mixes UI.
- `2677d87c7` – Improve Save Mix UI.

**Save mix och den grundläggande funktionaliteten för Load mixes är färdigställda. Det visuella arbetet med Load mixes fortsätter nästa arbetspass.**

--

# Daglig loggbok – LIA

**Datum:** 18 december 2026  
**Veckodag:** Fredag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–10:30 – Videomöte**

- Videomöte med Johan Hellberg (projektledare), Ellinor Höijer och Sakarias Eriksson.
- Ellinor visade sitt arbete med 3D-basfiolens ColorPickerUI.
- Jag berättade att min feature branch nästan var redo för code review.
- Informerade om att jag skulle färdigställa UI-arbetet i MixerLab.

**10:30–10:45 – Dokumentation och planering**

- Dokumenterade pågående arbete.
- Planerade dagens arbetsuppgifter och prioriterade det återstående UI-arbetet i MixerLab.

**10:45–12:00 – Fortsatt utvecklingsarbete**

- Fortsatte arbetet med att färdigställa MixerLab-gränssnittet.

**12:00–12:30 – Lunch**

**12:30–13:40 – Utveckling av MixerLab**

- Fortsatte arbetet med att färdigställa Save Mix och Load Mixes.
- Arbetade med modalernas layout och användargränssnitt.

**13:40–16:30 – Färdigställande, testning och Git-arbete**

- Implementerade och färdigställde en scrollbar i Load Mixes-modalen så att användaren kan bläddra bland sparade mixes.
- Förbättrade modalens layout och responsivitet.
- Färdigställde tomläget och felvyn i Load Mixes.
- Implementerade och justerade bekräftelsevyn vid borttagning av sparade mixes.
- Gjorde CSS-förbättringar och städade upp modalernas styling.
- Testade Save Mix och Load Mixes i webbläsaren. Kontrollerade bland annat sparande, hantering av dubbletter, toast-meddelanden, öppning och borttagning av mixes.
- Byggde frontend med `npm run build`. Bygget genomfördes utan fel, men Vite visade en varning om stora JavaScript-bundles.
- Granskade Git-ändringarna och kontrollerade att endast de fyra avsedda UI-filerna skulle inkluderas i committen.
- Skapade commit `e562c9cf6` med meddelandet `Improve MixerLab save and load modals`.
- Pushade committen till GitHub på branchen `feature/mixerlab-database-persistence-java`. Pushen genomfördes framgångsrikt.
- Kontrollerade att ändringarna fanns på GitHub och att `frontend/public/sitemap.xml` inte inkluderades i committen.
- Gick igenom den ursprungliga uppgiften och dess acceptanskriterier för databaspersistens i MixerLab.
- Reflekterade över projektets nuvarande status och nästa steg efter att ha begärt code review.

**16:30–17:00 – Dokumentation och veckosammanställning**

- Dokumenterade dagens arbete.
- Sammanställde veckans arbete i den veckovisa loggboken.
- Avslutade arbetsdagen inför julledigheten.

### 2. Tekniker och verktyg

- React och TypeScript
- CSS
- MixerLab
- Vite och npm
- Git och GitHub
- Feature branch: `feature/mixerlab-database-persistence-java`

### 3. Problem och lösningar

- Inga blockerande problem uppstod under dagens UI-arbete.
- Frontendbygget genomfördes utan fel. Vite visade dock en varning om att vissa JavaScript-bundles är större än rekommenderat.
- `frontend/public/sitemap.xml` hade en lokal ändring som inte skulle ingå i UI-committen. Jag såg till att endast de fyra avsedda UI-filerna inkluderades.
- Efter att utvecklingsarbetet färdigställts uppstod en viss osäkerhet kring vad nästa arbetsuppgift skulle vara. Jag gick därför tillbaka till den ursprungliga user storyn och acceptanskriterierna för att tydliggöra uppgiftens mål och vad som återstår.

### 4. Ny kunskap

- Fick mer erfarenhet av att bygga responsiva modalgränssnitt med separat scrollning av innehåll.
- Arbetade vidare med användarvänliga bekräftelsevyer samt tom- och feltillstånd.
- Fick ytterligare erfarenhet av att granska staged Git-ändringar och säkerställa att endast avsedda filer inkluderas i en commit.
- Fick en tydligare överblick över hur det genomförda arbetet motsvarar den ursprungliga user storyn och dess acceptanskriterier.

### 5. Reflektion

Dagens arbete innebar att jag kunde färdigställa de återstående UI-förbättringarna i MixerLab enligt Johans designförslag. Jag testade funktionerna i webbläsaren och kunde bekräfta att de fungerade som förväntat.

Jag kunde även slutföra Git-arbetet genom att skapa en commit och pusha ändringarna till GitHub. Min feature branch är därmed uppdaterad och jag har bett om code review av arbetet med MixerLabs CRUD-funktioner.

Efter att ha arbetat intensivt med uppgiften under en längre period märkte jag att motivationen och fokuset började avta när utvecklingsarbetet närmade sig en naturlig avslutning. Jag gick därför igenom den ursprungliga uppgiften igen för att påminna mig om målet och vad som faktiskt har genomförts.

Eftersom jag ska vara julledig vecka 52 och 53 känns det naturligt att avsluta arbetsperioden här och invänta återkoppling från code review innan jag fortsätter med eventuella förbättringar.

### Arbetstid

- Kl. 09:30–10:30 – Videomöte med Johan Hellberg, Ellinor Höijer och Sakarias Eriksson.
- Kl. 10:30–10:45 – Dokumentation av pågående arbete och planering av dagen.
- Kl. 10:45–12:00 – Fortsatt arbete med att färdigställa MixerLab-gränssnittet.
- Kl. 12:00–12:30 – Lunch.
- Kl. 12:30–13:40 – Utvecklingsarbete med MixerLab.
- Kl. 13:40–14:30 – Färdigställande av UI, testning, Git-arbete och genomgång av uppgiftens mål.
- Kl. 14:30–15:00 – Dokumentation av dagens arbete och veckosammanställning.

**Effektiv arbetstid: 5 timmar.**

### Sammanfattning av dagen

Dagens huvudsakliga fokus var att färdigställa UI-arbetet i MixerLab. Jag implementerade en scrollbar och förbättrade Load Mixes-modalens responsivitet, tomläge, felvy och bekräftelse vid borttagning. Jag gjorde även CSS-förbättringar och testade funktionerna i webbläsaren.

Frontendbygget genomfördes utan fel. Efter att ha granskat Git-ändringarna skapade jag commit `e562c9cf6` och pushade den till GitHub. Endast de fyra avsedda UI-filerna inkluderades i committen.

Jag gick även igenom den ursprungliga uppgiften och dess acceptanskriterier för att få en tydligare bild av vad som har uppnåtts. Jag har nu bett om code review av mitt arbete med MixerLabs CRUD-funktioner och inväntar återkoppling.

Dagen avslutades med dokumentation och veckosammanställning inför julledigheten vecka 52 och 53.

--
