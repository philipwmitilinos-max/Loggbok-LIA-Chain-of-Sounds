# Daglig loggbok – LIA

**Datum:** 30 november 2026  
**Veckodag:** Måndag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

Dagen började med ett sprintplaneringsmöte där vi gick igenom föregående veckas arbete och planerade vad som skulle genomföras under den kommande veckan.

**09:30–10:35 – Sprintplaneringsmöte**

Deltagare:

- Nisse Palm – chef och grundare av Chain of Sounds.
- Johan Hellberg – projektledare.
- Clara Westberg.
- Ellinor Höijer – kurskamrat från IT-Högskolan.
- Sakarias Erikson.
- Nikola Mirosavljevic.

Under mötet:

- Vi gick igenom vad vi hade arbetat med under föregående vecka.
- Vi gick igenom planeringen för den kommande veckan.
- Nisse visade och gick igenom den nuvarande versionen av MixerLab.
- Jag frågade när MixerLab förväntas vara färdig. Johan svarade att den ska vara klar snart. Min egen tolkning är att målet är att färdigställa den före jul, men det är inte ett bekräftat slutdatum.

**10:35–12:00 – Undersökning av frontend och backend**

Efter mötet påbörjade jag arbetet med att integrera frontend med Java-backenden för MixerLab.

Jag började med att undersöka frontendprojektets befintliga struktur för att förstå hur API-kommunikationen och autentiseringen fungerar.

Jag undersökte bland annat:

- `mixer.client.ts` – hur frontend kommunicerar med Mixer-backenden.
- `mixer.types.ts` – hur API:ts TypeScript-typer är definierade.
- `api/index.ts` – hur API-klienten och dess typer exporteras.
- `useApiClient.ts` – hur frontend hämtar en autentiserad API-klient via Auth0.
- `components/MixerLab/MixerLab.tsx` – hur MixerLab hanterar och sparar mixens inställningar.
- `pages/MixerLab.tsx` – hur MixerLab-komponenten visas på sidan.
- `eqTypes.ts` – hur EQ-inställningarna är strukturerade.
- `Backtracks/constants.ts` – hur backtracks identifieras i frontend.

Jag undersökte även Java-backendens befintliga implementation genom att gå igenom:

- `Mix` – entitetsklassen för sparade mixes.
- `MixEq` – klassen som hanterar mixens EQ-inställningar.
- `MixRequestDto` – DTO:n som tar emot information från frontend.
- `MixResponseDto` – DTO:n som returnerar information om sparade mixes.
- `MixController` – API-endpoints för att skapa, hämta, uppdatera och ta bort mixes.
- `MixService` – hur mixes skapas, hämtas, uppdateras och tas bort i databasen.

Jag kunde konstatera att frontendens nuvarande lösning använder `localStorage` för att spara en mix. Den nya lösningen behöver i stället stödja flera namngivna mixes som sparas i Java-backendens databas.

**12:00–13:00 – Lunch**

**13:00–17:00 – Fortsatt frontendintegrering**

Efter lunchen fortsatte jag med att anpassa frontendens API-struktur för att kunna kommunicera med Java-backendens mix-endpoints.

Jag började med att undersöka hur projektets befintliga API-klient är uppbyggd. Jag identifierade att den befintliga `mixer.client.ts` kommunicerar med .NET-backenden och använder `mixerBaseUrl`.

Eftersom mixhanteringen ska ligga i Java-backenden behövde jag skapa en separat API-klient som använder Java-backendens basadress via `apiBaseUrl`.

Jag skapade därför en ny mapp:

`frontend/src/api/mixes/`

I den nya mappen skapade jag följande filer:

- `mixes.types.ts` – innehåller TypeScript-typerna `MixEq`, `MixRequest`, `MixResponse` och `MixesApiClient`.
- `mixes.client.ts` – innehåller API-metoderna för att hämta, skapa, uppdatera och ta bort mixes.
- `index.ts` – exporterar den nya API-klienten och dess typer.

I `mixes.client.ts` lade jag till följande API-metoder:

- `getMixes()` – hämtar användarens sparade mixes.
- `createMix()` – skickar en ny mix till Java-backenden.
- `updateMix()` – uppdaterar en befintlig mix.
- `deleteMix()` – tar bort en mix.

API-klienten använder projektets befintliga autentiserade HTTP-klient genom `createAuthenticatedHttpClient()`. På så sätt återanvänder jag den befintliga autentiseringslösningen i stället för att skapa en separat lösning.

Jag uppdaterade även `api/index.ts` för att registrera den nya `mixes`-klienten i projektets övergripande `ApiClient`.

Efter detta gick jag tillbaka och rensade bort de tillfälliga mix-typer och metoder som jag först hade lagt i den befintliga .NET-klienten. Detta för att hålla Java-backendens mixhantering separat från den befintliga Mixer API-klienten.

Jag lade även till `useApiClient()` i `MixerLab.tsx` för att komponenten ska kunna använda den nya API-klienten.

**Hantering av EQ-inställningar**

Under arbetet undersökte jag skillnaderna mellan frontendens EQ-struktur och Java-backendens `MixEq`.

Frontendens EQ är uppdelad i `Amplitude` och `Frequency`, medan Java-backenden använder åtta separata fält.

Jag skapade därför funktionen `mapEqValuesToMixEq()` i `MixerLab.tsx` för att översätta frontendens EQ-värden till den struktur som Java-backenden förväntar sig.

Jag behövde även korrigera ett stavfel i kopplingen mellan frontendens `High mid` och backendens `highMidAmplitude`.

**Undersökning av dialogruta för att spara mixes**

Jag undersökte även projektets befintliga `Modal.tsx` och `modal.css` för att se om de kunde återanvändas när användaren ska ange ett namn på sin mix.

Jag konstaterade att den befintliga modal-komponenten kan användas för detta ändamål, vilket innebär att jag inte behöver skapa en helt ny dialogruta.

Själva formuläret och kopplingen till sparfunktionen återstår att implementera.

**Git och GitHub**

När jag hade slutfört dagens förberedande frontendändringar skapade jag en Git-commit och pushade ändringarna till GitHub.

Commit:

`66d905caf` – `feat: add Java mixes API client`

Följande fem filer ingick i commiten:

- `frontend/src/api/index.ts`
- `frontend/src/api/mixes/index.ts`
- `frontend/src/api/mixes/mixes.client.ts`
- `frontend/src/api/mixes/mixes.types.ts`
- `frontend/src/components/MixerLab/MixerLab.tsx`

Pushen genomfördes framgångsrikt till branchen:

`feature/mixerlab-database-persistence-java`

### 2. Tekniker och verktyg

- Java.
- Spring Boot.
- React.
- TypeScript.
- REST API.
- Auth0.
- Visual Studio Code.
- IntelliJ IDEA.
- Git och GitHub.
- Git Bash.
- `localStorage`.
- Autentiserad HTTP-klient.

### 3. Problem och lösningar

En utmaning under dagen var att förstå hur frontendens befintliga API-struktur fungerar och hur den ska användas för att kommunicera med Java-backenden.

Jag undersökte därför den befintliga API-klienten och autentiseringslösningen. Jag kunde konstatera att projektet redan har en gemensam lösning för autentiserade API-anrop genom `useApiClient()` och Auth0.

En viktig upptäckt var att den befintliga `mixer.client.ts` använder .NET-backendens basadress. Det skulle därför bli fel att lägga Java-backendens mixhantering där.

**Lösning:** Jag skapade en separat `mixes.client.ts` som använder Java-backendens basadress. På så sätt hålls kommunikationen med de två backendtjänsterna åtskild.

En annan utmaning var att frontendens och backendens EQ-strukturer skiljer sig åt.

**Lösning:** Jag undersökte båda implementationerna och skapade funktionen `mapEqValuesToMixEq()` för att översätta frontendens åtta EQ-värden till Java-backendens fältnamn.

Jag identifierade även att frontendens nuvarande sparfunktion endast hanterar en mix via `localStorage`, medan den nya lösningen behöver stödja flera sparade mixes med egna namn.

Jag undersökte därför den befintliga modal-komponenten för att kunna återanvända den när användaren ska namnge en mix.

Backtrack-ID:n har identifierats i frontend, men deras överensstämmelse med backendens ID:n är ännu inte verifierad.

### 4. Ny kunskap

Jag har fått en bättre förståelse för hur frontendens olika delar samverkar med Java-backenden.

Jag har bland annat lärt mig mer om:

- Hur en befintlig API-klient kan återanvändas som grund för nya backend-endpoints.
- Hur man separerar API-klienter när ett projekt använder flera backendtjänster.
- Hur Auth0 används för att hantera autentiserade API-anrop i React.
- Hur TypeScript-typer kan anpassas efter Java-backendens DTO-klasser.
- Hur information kan konverteras mellan olika datastrukturer i frontend och backend.
- Hur React-komponenter hanterar och återställer information från `localStorage`.
- Hur en frontend kan förberedas för att hantera flera sparade objekt i en databas.
- Hur befintliga komponenter kan återanvändas för att undvika onödigt duplicerad kod.
- Hur Git används för att dokumentera och publicera utvecklingsarbetet genom commits och pushar.

Jag har även fortsatt att arbeta med Visual Studio Code för frontendutvecklingen, samtidigt som jag behåller IntelliJ IDEA för Java-backenden.

### 5. Reflektion

Dagen har framför allt handlat om att påbörja och strukturera frontendintegreringen av MixerLab.

Sprintplaneringsmötet gav en överblick över föregående veckas arbete och vad som behöver genomföras framöver. Under mötet fick vi även se den nuvarande versionen av MixerLab.

Efter mötet började jag undersöka frontendens befintliga struktur innan jag gjorde några större kodändringar. Det var viktigt att förstå hur projektet redan hanterar API-kommunikation och autentisering så att jag kan bygga vidare på befintliga lösningar.

Under eftermiddagen blev det tydligt att Java-backendens mixhantering behövde en separat API-klient eftersom projektet redan har en annan klient för .NET-backenden.

Jag har nu skapat grunden för den nya API-klienten, registrerat den i projektets övergripande `ApiClient` och förberett `MixerLab` för att använda den.

Jag har även skapat en funktion för att konvertera EQ-inställningarna mellan frontendens och backendens datastrukturer.

En positiv del av dagen var att jag hann få upp ändringarna på GitHub genom en commit och push. Det innebär att dagens arbete är sparat på min feature-branch.

Själva sparfunktionen är däremot inte färdig ännu. Frontendens knappar och formulär behöver fortfarande kopplas till API-metoderna, och jag behöver testa att kommunikationen med Java-backenden fungerar som förväntat.

Nästa steg blir att implementera formuläret där användaren kan ange ett namn på sin mix och därefter koppla sparfunktionen till Java-backenden.

**Arbetstid:** 09:30–17:00.

- 09:30–10:35: Sprintplaneringsmöte.
- 10:35–12:00: Undersökning av frontend och backend.
- 12:00–13:00: Lunch.
- 13:00–17:00: Fortsatt frontendintegrering, skapande av separat Java API-klient, TypeScript-typer, EQ-konvertering, undersökning av modal-komponenten samt Git-commit och push till GitHub.

**Effektiv arbetstid:** 6 timmar och 30 minuter.

### Sammanfattning av dagen

Dagen började med ett sprintplaneringsmöte där vi gick igenom föregående veckas arbete och planerade den kommande veckan. Nisse visade den nuvarande versionen av MixerLab och Johan meddelade att den förväntas bli färdig snart.

Efter mötet påbörjade jag frontendintegreringen genom att undersöka projektets befintliga API-struktur, autentisering och MixerLab-komponenter. Jag granskade även Java-backendens entiteter, DTO-klasser, controller och service för att förstå hur frontend ska kommunicera med backend.

Under eftermiddagen skapade jag en separat API-klient för Java-backendens mixhantering. Jag skapade nya TypeScript-typer, implementerade metoder för att hämta, skapa, uppdatera och ta bort mixes samt registrerade klienten i projektets övergripande `ApiClient`.

Jag lade även till `useApiClient()` i `MixerLab.tsx` och skapade en funktion för att konvertera frontendens EQ-inställningar till Java-backendens struktur. Dessutom undersökte jag hur projektets befintliga modal-komponent kan återanvändas för att låta användaren namnge sina mixes.

Dagens kodändringar committades och pushades framgångsrikt till GitHub på branchen `feature/mixerlab-database-persistence-java`.

Grunden för frontendens kommunikation med Java-backenden är nu skapad. Själva sparfunktionen, formuläret för mixnamn och hämtningen av sparade mixes återstår att implementera och testa.

--

# Daglig loggbok – LIA

**Datum:** 1 december 2026  
**Veckodag:** Tisdag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–09:35 – Daily Scrum / Sprintmöte**

Deltagare:

- Johan Hellberg – projektledare.
- Clara Westberg.
- Ellinor Höijer – kurskamrat från IT-Högskolan.
- Philip.

Det blev ett kort videomöte där vi gick igenom vad vi arbetar med.

Jag berättade att jag har påbörjat frontendintegreringen av MixerLab mot Java-backenden, men att jag ännu inte har någon fungerande version.

**09:35 och framåt – Fortsatt frontendintegrering av MixerLab**

Efter mötet fortsatte jag arbetet med att integrera frontendens MixerLab med Java-backenden.

Utgångspunkten var arbetet från föregående dag, då jag skapade en separat API-klient för mixhanteringen och registrerade den i projektets övergripande `ApiClient`.

**Genomfört arbete under dagen**

**Steg 1 – Förbereda formuläret för att spara mixes**

- [x] Lagt till state-variabler för att hantera dialogrutan och mixens namn.
- [x] Återanvänt projektets befintliga `Modal.tsx`.
- [x] Skapat ett formulär där användaren kan ange ett namn på sin mix.
- [x] Implementerat funktioner för att öppna och stänga dialogrutan.

**Steg 2 – Koppla sparfunktionen till Java-backenden**

- [x] Ersatt den tidigare lokala sparfunktionen med ett API-anrop.
- [x] Använt `api.mixes.createMix()` för att skicka mixen till Java-backenden.
- [x] Skickat med mixnamn, backtrack-ID, EQ-inställningar och valda track-ID:n.
- [x] Använt `mapEqValuesToMixEq()` för att konvertera EQ-inställningarna till rätt format.
- [x] Lagt till felhantering för API-anropet.
- [x] Lagt till notifieringar för lyckad respektive misslyckad sparning.
- [x] Lagt till engelska kommentarer som beskriver vad `handleSaveMix()` gör.

**Steg 3 – Kontrollera och testa implementationen**

- [x] Installerat projektets npm-paket med `npm install` eftersom ESLint saknades.
- [x] Kört ESLint och kontrollerat resultatet. Inga fel återstod, men fem varningar fanns i andra befintliga filer.
- [x] Formaterat API-filerna med Prettier.
- [x] Åtgärdat ett fel där `await` användes i en funktion som saknade `async`.
- [x] Kört `npm run build` med lyckat resultat.
- [x] Konfigurerat frontendens lokala miljövariabler i `frontend/.env.local` så att Auth0, Java API och Mixer API kunde hittas.
- [x] Startat frontend och bekräftat att sidan kunde öppnas.

Bygget gick igenom utan kompileringsfel. Det förekom dock en varning om att en JavaScript-fil är större än 500 kB efter minifiering.

**Steg 4 – Git och versionshantering**

Under dagen har jag även dokumenterat och laddat upp mina ändringar till GitHub.

- [x] Skapat commit `2fc10c0c9` med meddelandet `feat: add named mix saving to Java backend`.
- [x] Pushat ändringarna till `feature/mixerlab-database-persistence-java`.
- [x] Kontrollerat att pushen genomfördes framgångsrikt.

API-klientens tidigare ändringar finns redan i commit `66d905caf`.

**Steg 5 – Felsökning av inloggning och API-kommunikation**

Efter att frontend hade startat försökte jag testa kommunikationen med Java-backenden.

Vid felsökningen upptäckte jag följande:

- [x] Identifierat ett HTTP 409 Conflict-svar.
- [x] Undersökt svaret från servern, som innehöll meddelandet `Request violates database constraints`.
- [x] Upptäckt att även anropet `GET /api/users/me` returnerar HTTP 409.
- [x] Undersökt att felet uppstår i samband med hämtningen av den inloggade användarens information genom `useCurrentUser.ts`.
- [x] Identifierat att `useMembership.ts` också påverkas eftersom den använder användarinformationen.

Jag har ännu inte hittat den bakomliggande orsaken till databasfelet.

**Beslut inför nästa arbetsdag**

Jag har valt att ta upp inloggningen och användarhanteringen med Johan Hellberg innan jag fortsätter felsökningen.

Jag vill bland annat undersöka hur Auth0, Java-backenden och användaruppgifterna i databasen ska fungera tillsammans.

**Återstående arbete**

**Steg 6 – Hämta användarens sparade mixes**

- [ ] Använda `api.mixes.getMixes()` för att hämta sparade mixes.
- [ ] Undersöka hur listan med sparade mixes ska presenteras i MixerLab.
- [ ] Säkerställa att användaren kan se sina tidigare sparade mixes.

**Steg 7 – Återställa en sparad mix**

- [ ] Hämta information om den valda mixen.
- [ ] Återställa EQ-inställningarna.
- [ ] Återställa vald backtrack.
- [ ] Ladda tillbaka de sparade tracks som tillhör mixen.

**Steg 8 – Testa sparfunktionen mot Java-backenden**

- [ ] Få autentiseringen och användarhanteringen att fungera.
- [ ] Undersöka orsaken till HTTP 409 Conflict.
- [ ] Testa att spara en mix med ett inloggat konto.
- [ ] Kontrollera att mixen faktiskt sparas i databasen.
- [ ] Kontrollera att sparade mixes kan hämtas efter att sidan har uppdaterats.

Jag har ännu inte verifierat att sparfunktionen fungerar hela vägen mot databasen.

**GitHub-konflikt**

Efter att ändringarna pushats upptäckte jag en konflikt på GitHub mellan min feature-branch och `dev`.

Konflikten gäller importer i `MixerLab.tsx`, där både mina importer för Java API-klienten och den befintliga `Modal`-komponenten samt en ny `RecordingModal` från `dev` behöver behållas.

Jag har valt att vänta med konfliktlösningen tills vidare. Ingen konfliktlösning har genomförts.

### 2. Tekniker och verktyg

- Java.
- Spring Boot.
- React.
- TypeScript.
- REST API.
- Auth0.
- Visual Studio Code.
- IntelliJ IDEA.
- Git och GitHub.
- npm.
- ESLint.
- Prettier.
- Vite.
- `localStorage`.
- Autentiserad HTTP-klient.
- `.env.local` för lokal frontendkonfiguration.
- PostgreSQL.

### 3. Problem och lösningar

**Problem 1 – ESLint saknades**

När jag försökte köra `npm run lint` fick jag ett felmeddelande om att ESLint inte kunde hittas.

**Lösning:** Jag körde `npm install` för att installera projektets beroenden. Därefter kunde lint-kommandot köras. Resultatet visade inga fel, men fem varningar i andra befintliga filer.

**Problem 2 – Fel i den asynkrona sparfunktionen**

Vid första försöket att bygga frontend misslyckades bygget eftersom `await` användes i `handleSaveMix()` utan att funktionen var deklarerad med `async`.

**Lösning:** Jag ändrade funktionsdeklarationen till `const handleSaveMix = async () => {`. Därefter gick produktionsbygget igenom.

**Problem 3 – Saknade miljövariabler**

När jag försökte öppna frontend uppstod flera felmeddelanden om saknade miljövariabler:

- `VITE_IDENTITY_DOMAIN`
- `VITE_API_BASE_URL`
- `VITE_MIXER_BASE_URL`

Min befintliga `.env` i projektets rotmapp innehöll endast databasvariabler. Jag undersökte därför `.env.example` och `.env.template` för att hitta projektets konfiguration.

**Lösning:** Jag skapade `frontend/.env.local` och lade till de miljövariabler som frontend behöver för Auth0, Java API och Mixer API. Efter detta kunde frontend startas och sidan öppnas.

**Problem 4 – Varning vid produktionsbygget**

När jag körde `npm run build` fick jag en varning om att en JavaScript-fil är större än 500 kB efter minifiering.

**Resultat:** Bygget slutfördes ändå utan fel. Varningen gäller storleken på byggda filer och har inte hindrat frontend från att starta.

**Problem 5 – HTTP 409 Conflict vid API-anrop**

När jag försökte testa kommunikationen med Java-backenden fick jag ett HTTP 409 Conflict-svar.

Det första svaret innehöll:

`{"message":"Request violates database constraints"}`

Vid fortsatt felsökning upptäckte jag att även `GET /api/users/me` returnerade HTTP 409.

Anropet kommer från `useCurrentUser.ts` och används bland annat av `useMembership.ts` för att hämta information om den inloggade användaren.

Detta tyder på att problemet kan ligga i backendens användarhantering eller databasrelationer, men den exakta orsaken är ännu inte fastställd.

**Lösning och nästa steg:** Jag har valt att inte göra några ändringar på måfå. I stället ska jag prata med Johan Hellberg nästa arbetsdag för att få hjälp att förstå hur Auth0, användarhanteringen och Java-backenden ska samverka.

**Problem 6 – Konflikt på GitHub**

Efter att jag pushat mina ändringar upptäckte jag en konflikt mellan min feature-branch och `dev`.

Konflikten gäller importer i `MixerLab.tsx`.

**Beslut:** Jag har valt att vänta med att lösa konflikten. Den är därför fortfarande olöst.

### 4. Ny kunskap

Dagens arbete har gett mer erfarenhet av:

- Integration mellan React och en Java-baserad REST API.
- Hur frontend skickar DTO-anpassad information till backend.
- Hur en asynkron funktion används för att invänta ett API-anrop med `async` och `await`.
- Hur React state kan användas för att hantera formulär och dialogrutor.
- Hur befintliga komponenter kan återanvändas i en ny funktion.
- Hur Auth0 och miljövariabler används för att konfigurera autentiserade API-anrop.
- Hur npm, ESLint och Prettier används för att kontrollera och formatera frontendkod.
- Hur Vite bygger frontend för produktion.
- Hur Git-commits och push används för att versionshantera och dela ändringar.
- Hur HTTP 409 Conflict kan uppstå vid API-anrop.
- Hur fel i användarhantering och databasbegränsningar kan påverka andra delar av frontend.
- Hur konflikter kan uppstå när en feature-branch ska integreras med `dev`.

### 5. Reflektion

Dagen inleddes med ett kort daily scrum-möte där jag berättade om arbetet med frontendintegreringen av MixerLab.

Under dagen har jag kommit vidare från den förberedande API-strukturen till att implementera en faktisk sparfunktion som skickar mixens information till Java-backenden.

Jag har även återanvänt projektets befintliga modal-komponent för att låta användaren ange ett namn på sin mix. Det gör att användaren kan namnge sina sparade mixes i stället för att bara spara en anonym mix.

En del av arbetet gick åt till att lösa problem med npm, asynkron kod och saknade miljövariabler. Jag kunde till slut bygga och starta frontend utan kompileringsfel.

Jag har även committat och pushat mina ändringar till GitHub.

När jag försökte testa sparfunktionen upptäckte jag däremot problem med HTTP 409 Conflict. Vid fortsatt undersökning visade det sig att även hämtningen av den inloggade användarens information påverkas. Eftersom användarhanteringen även används av medlemskontrollen behöver detta undersökas innan jag kan verifiera hela sparfunktionen.

Jag har därför bestämt mig för att prata med Johan om inloggningen på Chain Of Sounds nästa arbetsdag. Jag vill förstå hur Auth0 och Java-backendens användarhantering ska fungera tillsammans innan jag fortsätter felsökningen.

Jag upptäckte dessutom en konflikt mellan min branch och `dev`, men har valt att vänta med att lösa den.

Dagens arbete har resulterat i att en första version av sparfunktionen är implementerad, produktionsbygget fungerar och ändringarna är uppladdade till GitHub. Däremot återstår att lösa autentiseringsproblemet, verifiera databassparandet och implementera hämtning och återställning av sparade mixes.

**Arbetstid:** 09:30–15:30.

- 09:30–09:35: Daily Scrum / Sprintmöte.
- 09:35–12:00: Fortsatt frontendintegrering, arbete med formuläret och implementation av sparfunktionen.
- 12:00–13:00: Lunch.
- 13:00–15:30: Konfiguration av miljövariabler, kontroll av frontendbygget, Git-commit, push och felsökning av HTTP 409 Conflict samt planering inför mötet med Johan.

**Effektiv arbetstid:** 5 timmar, exklusive lunch.

### Sammanfattning av dagen

Dagen började med ett kort daily scrum-möte med Johan Hellberg, Clara Westberg och Ellinor Höijer. Jag berättade att jag hade påbörjat frontendintegreringen av MixerLab, men ännu inte hade någon fungerande version.

Efter mötet fortsatte jag arbetet med att integrera frontendens MixerLab med Java-backenden.

Jag implementerade en dialogruta där användaren kan ange ett namn på sin mix och kopplade sparfunktionen till Java API-klienten genom `api.mixes.createMix()`. Informationen som skickas innehåller mixens namn, backtrack-ID, EQ-inställningar och valda track-ID:n.

Jag lade även till felhantering, notifieringar och engelska kommentarer i koden.

Under arbetet uppstod problem med saknade npm-beroenden, en asynkron funktion och miljövariabler. Dessa problem åtgärdades och jag kunde därefter köra ett lyckat produktionsbygge och öppna frontend.

När implementationen var klar skapade jag commit `2fc10c0c9` och pushade ändringarna till min feature-branch på GitHub.

När jag därefter försökte testa kommunikationen med Java-backenden upptäckte jag att API-anrop returnerade HTTP 409 Conflict. Vid fortsatt felsökning upptäckte jag att även anropet för att hämta den inloggade användarens information misslyckades.

Jag har ännu inte hittat den bakomliggande orsaken och har därför bestämt mig för att prata med Johan om inloggningen och användarhanteringen nästa arbetsdag.

Jag upptäckte även en konflikt mellan min branch och `dev`, men valde att vänta med att lösa den.

Dagens arbete har resulterat i att en första version av sparfunktionen är implementerad och uppladdad till GitHub. Nästa steg är att reda ut autentiseringsproblemet, verifiera att sparandet fungerar mot databasen och därefter implementera hämtning och återställning av sparade mixes.

Arbetet är fortfarande pågående.

--

# Daglig loggbok – LIA

**Datum:** 2 december 2026  
**Veckodag:** Onsdag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–09:40 – Daily Scrum / Sprintmöte**

Deltagare:

- Clara Westberg.
- Sakarias Erikson.
- Philip.

Det blev ett kort videomöte där vi gick igenom arbetet.

Johan Hellberg deltog inte i mötet idag. Därför fick jag inte möjlighet att ställa mina frågor till honom om inloggningen och autentiseringen på Chain Of Sounds.

Jag planerar i stället att skicka ett meddelande till Johan för att beskriva problemen jag har stött på och få hjälp med hur vi ska gå vidare.

**09:40 och framåt – Fortsatt arbete med MixerLab**

Arbetet fortsätter med frontendintegreringen av MixerLab mot Java-backenden.

Fokus är fortfarande att undersöka problemen med autentiseringen och HTTP 409 Conflict som uppstår vid anropet till `/api/users/me`.

### 2. Tekniker och verktyg

- Java.
- Spring Boot.
- React.
- TypeScript.
- REST API.
- Auth0.
- IntelliJ IDEA.
- Visual Studio Code.
- Git och GitHub.
- PostgreSQL.

### 3. Problem och lösningar

**Problem – Inloggning och användarhantering**

Jag har tidigare upptäckt att anropet `GET /api/users/me` returnerar HTTP 409 Conflict med felmeddelandet:

`Request violates database constraints`.

Jag hade planerat att diskutera problemet med Johan under dagens Scrum-möte, men eftersom han inte deltog kunde jag inte ställa mina frågor.

**Planerad åtgärd:** Skicka ett meddelande till Johan och beskriva problemet för att få hjälp med felsökningen.

### 4. Ny kunskap

Kompletteras under arbetsdagen utifrån dagens arbete och eventuella lösningar.

### 5. Reflektion

Dagen inleddes med ett kort daily scrum-möte med Clara Westberg och Sakarias Erikson.

Jag hade planerat att ta upp problemen med inloggningen och autentiseringen med Johan, men eftersom han inte deltog på mötet behöver jag kontakta honom separat.

Fokus för dagens fortsatta arbete är att komma vidare med autentiseringen så att jag kan testa kommunikationen mellan frontend och Java-backenden.

**Arbetstid:**

- 09:30–09:40: Daily Scrum / Sprintmöte.
- 09:40 och framåt: Fortsatt arbete med MixerLab och felsökning av autentiseringen.

**Effektiv arbetstid:** Kompletteras vid arbetsdagens slut.

### Sammanfattning av dagen

Dagen började med ett kort daily scrum-möte med Clara Westberg och Sakarias Erikson.

Johan deltog inte på mötet, vilket innebar att jag inte kunde diskutera mina frågor om inloggningen med honom. Jag planerar därför att skicka ett meddelande till honom.

Det fortsatta arbetet fokuserar på att lösa problemen med autentiseringen och användarhanteringen så att jag kan gå vidare med att testa MixerLabs sparfunktion mot Java-backenden.

Arbetet är pågående.

--

# Daglig loggbok – LIA

**Datum:** Onsdag 2 december 2026  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**Genomfört arbete**

- **09:30–09:40 – Daglig scrum:** Deltog i ett kort videomöte tillsammans med Clara Westberg och Sakarias Erikson. Johan Hellberg deltog inte, vilket innebar att jag inte kunde ställa mina frågor till honom om inloggningen.
- **09:40–10:15 – Dokumentation och utvecklingsarbete:** Dokumenterade det pågående arbetet och fortsatte arbeta med MixerLab samt felsökningen av autentiseringen.
- **Från 10:15 – Internetavbrott:** Nätverket slutade fungera och jag kunde därför inte fortsätta arbetet.

**Planerade arbetsuppgifter – inte genomförda**

Följande arbetsuppgifter var planerade för dagen men kunde inte genomföras på grund av internetavbrottet:

| Planerad aktivitet                                            | Status                   |
| ------------------------------------------------------------- | ------------------------ |
| Skicka meddelande till Johan om inloggningen och Auth0        | Inte bekräftat genomfört |
| Fortsätta felsöka `GET /api/users/me` som returnerar HTTP 409 | Inte färdigställt        |
| Undersöka Java-backendens användarhantering och databas       | Inte verifierat          |
| Testa inloggning och API-kommunikation                        | Inte genomfört           |
| Testa att spara en namngiven mix via `POST /mixes`            | Inte genomfört           |
| Undersöka hämtning av sparade mixes                           | Inte genomfört           |

### 2. Tekniker och verktyg

- Java och Spring Boot.
- Auth0 och användarautentisering.
- PostgreSQL.
- React och TypeScript.
- MixerLab och Java API.
- HTTP-anrop och API-endpoints.

### 3. Problem och lösningar

- Johan Hellberg var frånvarande under morgonens scrum. Jag kunde därför inte ställa mina frågor om inloggningen.
- Jag planerade att kontakta honom via meddelande för att få hjälp med autentiseringsproblemet.
- Klockan 10:15 försvann internetuppkopplingen. Det gjorde att jag inte kunde fortsätta felsökningen eller genomföra de planerade testerna.
- Arbetet fick därför pausas.

### 4. Ny kunskap

- Fortsatt arbete med dokumentation av den pågående utvecklingen av MixerLab.
- Ingen ny teknisk lösning på autentiseringsproblemet kunde fastställas under dagen.

### 5. Reflektion

Dagen började med ett kort dagligt scrum-möte. Eftersom Johan inte deltog kunde jag inte få svar på mina frågor om inloggningen. Jag planerade därför att skicka ett meddelande till honom.

Efter mötet fortsatte jag med dokumentation av det pågående arbetet och arbetade vidare med MixerLab och felsökningen av autentiseringen. Tyvärr försvann internetuppkopplingen klockan 10:15, vilket gjorde att jag inte kunde fortsätta enligt min arbetsplan.

**Arbetstid**

- 09:30–09:40 – Digital daglig scrum.
- 09:40–10:15 – Dokumentation och fortsatt arbete med MixerLab och autentisering.
- Från 10:15 – Internetavbrott, inget ytterligare arbete kunde genomföras.

**Effektiv arbetstid**

- 45 minuter dokumenterat arbete.

### Sammanfattning av dagen

Dagen inleddes med en kort digital scrum tillsammans med Clara Westberg och Sakarias Erikson. Därefter dokumenterade jag mitt pågående arbete och fortsatte med MixerLab och felsökningen av autentiseringen.

Klockan 10:15 försvann internetuppkopplingen och jag kunde inte fortsätta arbeta. De återstående planerade uppgifterna flyttas därför fram till nästa arbetsdag.

--

# Daglig loggbok – LIA

**Datum:** Torsdag 3 december 2026  
**Arbetsplats:** Chain Of Sounds

## 1. Arbetsuppgifter

### Möte och planering

**Kl. 09:30 till kl. 09:40 – Daglig scrum**

Deltog i ett digitalt scrum-möte tillsammans med Johan Hellberg (projektledare), Clara Westberg och Ellinor Höijer (klasskamrat från IT-Högskolan).

- Tog upp frågan om vilken behörighet jag behöver för att kunna testa databasintegrationen från frontend.
- Johan förklarade att en vanlig användare (standard user) ska kunna spara en mix i databasen.
- Funktionerna för att spara, hämta och ändra mixes är tänkta att ingå i betalversionen.
- Johan meddelade att jag kan kontakta honom om jag har fler frågor.

**Kl. 09:40 till kl. 10:25 – Dokumentation**

Dokumenterade pågående arbete och uppdaterade mina tekniska anteckningar.

### Felsökning och återställning av UserService

**Kl. 10:25 till kl. 12:30 – Felsökning efter merge från dev**

- Hämtade den senaste versionen från `dev` och mergade in den i min feature-branch `feature/mixerlab-database-persistence-java`.
- Under mergningen uppstod en konflikt i `UserService`.
- Valde att acceptera den inkommande versionen från `dev`.
- Vid en senare kontroll upptäckte jag att den aktuella `UserService.java` fortfarande innehöll en äldre version som saknade flera metoder.
- Jämförde olika versioner av `UserService` för att identifiera vilka metoder och vilken funktionalitet som behövde återställas.
- Under felsökningen gjordes även en rollback som tog bort delar av det arbete jag hade utfört. Därför behövde funktionaliteten byggas upp igen stegvis.

**Kl. 12:30 till kl. 13:30 – Lunch**

### Fortsatt arbete med UserService och MailerLite

**Kl. 13:30 till kl. 16:30 – Återställning, felsökning och tester**

Fortsatte arbetet med att återställa funktionaliteten i `UserService` och anpassa den till projektets övriga delar.

- Återställde MailerLite-integrationen i `UserService`.
- Säkerställde att tjänsten använder `MailerLiteService` tillsammans med övriga beroenden.
- Behöll valideringen av användarens `subject` så att ogiltiga värden fortfarande hanteras korrekt.
- Återställde och kontrollerade funktionalitet för bland annat användaruppgifter, marknadsföringssamtycke och hantering av MailerLite.
- Uppdaterade `normalizeFirstName()` så att tomma värden och e-postadresser inte används som förnamn. Förnamn begränsas även till maximalt 100 tecken.
- Korrigerade ett felmeddelande för saknad e-postadress. Ändringen behövdes eftersom ett test kontrollerade att felmeddelandet innehöll ordet `email` med små bokstäver.

**Testning**

Började med att köra de specifika testerna för MailerLite-integrationen:

`UserServiceMailerLiteSyncTest`

- 36 tester kördes.
- 0 misslyckade tester.
- 0 fel.
- Resultat: `BUILD SUCCESS`.

Därefter körde jag hela testsviten med:

`.\mvnw.cmd clean test`

- 358 tester kördes.
- 0 misslyckade tester.
- 0 fel.
- 0 överhoppade tester.
- Resultat: `BUILD SUCCESS`.

### Git, granskning och publicering

Efter att samtliga tester hade passerat granskade jag ändringarna med `git diff`.

- Kontrollerade ändringarna i `UserService.java` och `UserServiceTest.java`.
- Lade till båda filerna för commit med `git add`.
- Skapade en commit med meddelandet `Fix UserService MailerLite validation tests`.
- Pushade ändringarna till GitHub.

**Commit:** `d5191fc9b`

**Kl. 16:30 till kl. 17:00 – Dokumentation**

Dokumenterade dagens arbete, felsökning, lösningar, testresultat och genomförda Git-ändringar.

## 2. Status hittills

**Klart**

- Hämtat senaste versionen från `dev` och mergat den till feature-branchen.
- Undersökt och jämfört olika versioner av `UserService`.
- Återställt MailerLite-integrationen.
- Behållit valideringen av användarens `subject`.
- Korrigerat hanteringen av förnamn och felmeddelandet för saknad e-postadress.
- Anpassat `UserServiceTest` till den uppdaterade konstruktorn med `MailerLiteService`.
- Kört `UserServiceMailerLiteSyncTest` med 36 godkända tester.
- Kört hela testsviten med 358 godkända tester.
- Granskat ändringarna med `git diff`.
- Skapat commit `d5191fc9b`.
- Pushat ändringarna till GitHub.

**Påbörjat**

- Arbetet med databasintegrationen för MixerLab fortsätter i feature-branchen.
- Nästa steg i det arbetet är att fortsätta med funktionaliteten för att spara och hämta användarnas mixes.

**Inte verifierat**

- Databasintegrationen för MixerLab har inte verifierats genom ett frontend-test med vanlig användarbehörighet under dagens arbete.

## 3. Tekniker och verktyg

- Java och Spring Boot.
- `UserService` och `UserServiceTest`.
- MailerLite-integration.
- JUnit och Maven Wrapper.
- Git och GitHub.
- Feature-branch: `feature/mixerlab-database-persistence-java`.
- Merge, rollback, diff, commit och push.

## 4. Ny kunskap

- Fått ett tydligare besked från projektledaren om vilka behörigheter som ska användas vid testning av databasintegrationen från frontend.
- Lärt mig mer om hur konflikter vid merge kan påverka befintlig funktionalitet och hur viktigt det är att kontrollera den faktiska filversionen efter en merge.
- Fått mer erfarenhet av att jämföra olika versioner av en serviceklass och stegvis återställa metoder och beroenden.
- Fått bättre förståelse för hur tester kan identifiera problem med validering och hantering av användaruppgifter.
- Bekräftat vikten av att köra både riktade tester och hela testsviten innan ändringar committas och pushas.

## 5. Reflektion

Dagen började med ett scrum-möte där jag fick ett viktigt förtydligande från Johan kring behörigheterna för MixerLab. Jag vet nu att en vanlig användare ska kunna spara en mix i databasen, medan funktionerna för att spara, hämta och ändra mixes är tänkta att ingå i betalversionen.

En stor del av dagen gick åt till felsökning efter mergningen från `dev`. Jag upptäckte att den aktuella versionen av `UserService` inte innehöll all funktionalitet som behövdes. Efter att en rollback även tog bort delar av mitt tidigare arbete fick jag bygga upp funktionaliteten stegvis igen.

Det var viktigt att inte bara få projektet att kompilera, utan även kontrollera att befintliga funktioner och tester fortfarande fungerade. Efter att ha återställt MailerLite-integrationen och korrigerat två problem med valideringen kunde jag köra hela testsviten med 358 godkända tester.

Jag avslutade dagen med att granska, committa och pusha ändringarna till GitHub. Det känns bra att ha fått tillbaka funktionaliteten och att samtliga tester nu passerar. Nästa steg blir att fortsätta arbetet med MixerLabs databasintegration.

## Arbetstid

- Kl. 09:30 till kl. 09:40 – Digital daglig scrum.
- Kl. 09:40 till kl. 10:25 – Dokumentation av pågående arbete.
- Kl. 10:25 till kl. 12:30 – Felsökning och jämförelse av olika versioner av `UserService` efter mergningen från `dev`.
- Kl. 12:30 till kl. 13:30 – Lunch.
- Kl. 13:30 till kl. 16:30 – Fortsatt arbete med `UserService`, återställning av MailerLite-integrationen, korrigeringar och testning.
- Kl. 16:30 till kl. 17:00 – Dokumentation av dagens arbete.

**Effektiv arbetstid:** 6 timmar och 30 minuter.

## Sammanfattning av dagen

Dagen bestod till stor del av felsökning och återställning av funktionalitet i `UserService` efter mergningen från `dev`. Jag upptäckte att den aktuella filversionen saknade flera metoder och att en rollback hade tagit bort delar av mitt tidigare arbete. Genom att jämföra versioner och arbeta stegvis kunde jag återställa MailerLite-integrationen och korrigera problem med valideringen av användaruppgifter.

Jag körde först de riktade MailerLite-testerna, där samtliga 36 tester passerade. Därefter körde jag hela testsviten och fick 358 godkända tester utan några fel.

Avslutningsvis granskade jag ändringarna, skapade commit `d5191fc9b` och pushade den till min feature-branch på GitHub.

Dagens arbete med återställningen av `UserService` är därmed genomfört, testat och publicerat till GitHub. Arbetet med MixerLabs databasintegration fortsätter.

--

# Daglig loggbok – LIA

**Datum:** Fredag 4 december 2026  
**Veckodag:** Fredag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**Kl. 09:30–09:40 – Daglig scrum**

Deltog i ett digitalt scrum-möte tillsammans med Clara Westberg, Nikola Mirosavljevic och Ellinor Höijer (klasskamrater från IT-Högskolan).

- Fick information om att ett möte med Nisse var planerat till kl. 13:00.
- Syftet med mötet var att diskutera hur den gångna arbetsveckan hade varit.

**Kl. 09:40–10:05 – Dokumentation**

- Dokumentation av det dagliga scrum-mötet.
- Dokumentation av pågående arbete och uppgifter från föregående arbetsdag.

**Kl. 10:05–12:00 – Undersökning av Flyway, Stripe och Infisical**

Fortsatte undersöka den befintliga backendmiljön och hur de olika delarna av systemet fungerar.

- Undersökte Flyway och de nya databasmigreringarna.
- Gick igenom `StripeWebhookService.java`, `StripeWebhookController.java` och `StripeProperties.java` för att förstå webhook-hanteringen.
- Granskade Stripe-konfigurationen i `application.yml`, framför allt `STRIPE_WEBHOOK_SECRET`.
- Undersökte hur projektet använder Infisical för att hantera miljövariabler och hemligheter.
- Loggade in på Infisical med IT-Högskolans konto eftersom den tidigare inloggningen använde fel konto.
- Kontrollerade att Infisical kunde hämta projektets secrets från utvecklingsmiljön `dev`. Kommandot `infisical export --env=dev` fungerade.
- Gick igenom `core-platform/README.md` för att se om instruktionerna kunde hjälpa mig med uppstarten av backend och den lokala utvecklingsmiljön.
- Förberedde uppstarten av `studio-bass-api` i Docker.

**Kl. 12:00–12:40 – Lunch**

**Kl. 12:40–13:00 – Dokumentation**

- Dokumenterade dagens pågående arbete.
- Sammanställde information om Stripe-integrationen, Infisical och felsökningen av backend.

**Kl. 13:00–14:00 – Väntan på digitalt möte**

- Väntade på det planerade videomötet med Nisse.
- Mötet genomfördes inte under den planerade tiden.

**Kl. 14:00–15:45 – Fortsatt felsökning av Flyway-migreringarna**

Fortsatte felsökningen av varför Java-backenden inte kunde slutföra sin uppstart i Docker.

- Identifierade att två migrationsfiler använde samma versionsnummer, V26.
- Bytte namn på `V26__create_mixes_tables.sql` till `V29__create_mixes_tables.sql`, eftersom versionsnummer 27 och 28 redan används.
- Byggde om och startade Docker-tjänsten på nytt.
- Den ursprungliga konflikten med dubbla V26-versioner försvann.
- Därefter upptäcktes ett nytt Flyway-fel: checksum mismatch för migration 26.
- Undersökte databasens migrationshistorik och jämförde den med migrationsfilerna i den aktuella arbetsgrenen och `origin/dev`.
- Kontrollerade även vilka tabeller och kolumner som finns i databasen.
- Gick igenom `MixIT.java` och `MixFlywayMigrationIT.java` för att förstå hur mix-funktionaliteten och Flyway-migreringarna testas.

**Kl. 15:45–17:00 – Dokumentation av dagens och veckans arbete**

- Dokumenterade dagens arbetsuppgifter och felsökning.
- Sammanställde veckans arbete och vad som har genomförts.
- Dokumenterade problemen med Flyway och vad som behöver undersökas vidare.
- Sammanställde instruktionerna för hur frontend och backend ska startas inför ett lokalt integrationstest.

### Fortsatt arbete från föregående dag

- Arbetet med de nya Flyway-tabellerna hann inte genomföras under torsdagen den 3 december.
- Arbetet behövde därför fortsätta under fredagen.
- I samband med uppstarten av Java-backenden upptäcktes en konflikt mellan två databasmigreringar som använde samma versionsnummer.
- Mix-migreringen flyttades från V26 till V29, men därefter upptäcktes ett checksummefel mot databasens befintliga migrationshistorik.

### 2. Tekniker och verktyg

Följande tekniker och verktyg användes under dagen:

- **Java / Spring Boot:** Undersökning av backendens Stripe-integration och uppstart av `studio-bass-api`.
- **Stripe:** Genomgång av webhook-hantering och förberedelser för lokal testning av betalningsflödet.
- **Stripe CLI:** Förberedelser inför lokal testning av Stripe-webhooks.
- **Infisical CLI 0.45.6:** Inloggning och hämtning av miljövariabler från utvecklingsmiljön.
- **Docker Desktop:** Byggning och uppstart av Java-backenden och PostgreSQL-databasen.
- **Docker Compose:** Start av tjänsten `studio-bass-api`.
- **PostgreSQL:** Databas som används av Java-backenden.
- **Flyway:** Undersökning av databasmigreringar, versionshantering och checksummefel.
- **Testcontainers:** Används av integrationstestet för att testa databasmigreringar mot PostgreSQL.
- **JUnit / Spring Boot Test:** Används i integrationstesterna för Mix.
- **PowerShell:** Körning av kommandon för Infisical och Docker.
- **VS Code:** Används för att starta frontendens utvecklingsmiljö.
- **Node.js / npm:** Installation av frontendens beroenden och start av Vite.
- **YAML:** Granskning av `application.yml` och `.infisical.yaml`.
- **Git:** Kontroll av ändringar i migrationsfilerna och jämförelse med `origin/dev`.

### 3. Problem och lösningar

**Problem 1 – Felaktigt Infisical-konto**

Vid försök att hämta projektets secrets upptäcktes att Infisical använde en tidigare sparad profil kopplad till IT-Högskolans konto, medan den aktuella inloggningen använde ett privat Gmail-konto.

**Lösning:**
- Loggade ut och genomförde en ny inloggning med rätt konto: `philip.mitilinos@iths.se`.
- Efter inloggningen fungerade `infisical export --env=dev`.
- Åtkomsten till projektets utvecklingsmiljö kunde därmed verifieras.

**Problem 2 – Dubbla versionsnummer i Flyway**

Vid uppstart av Java-backenden upptäcktes följande fel:

`Found more than one migration with version 26`

Två migrationsfiler använde samma versionsnummer:

- `V26__add_user_email_and_marketing_consent.sql`
- `V26__create_mixes_tables.sql`

**Lösning och status:**
- Identifierade de två migrationsfilerna som orsakade konflikten.
- Kontrollerade vilka migrationsnummer som redan används.
- Bytte namn på `V26__create_mixes_tables.sql` till `V29__create_mixes_tables.sql`.
- Byggde om Docker-tjänsten.
- Den ursprungliga konflikten med dubbla V26-versioner försvann.

**Status:** Den första migrationskonflikten är åtgärdad lokalt, men uppstarten blockeras fortfarande av nästa problem.

**Problem 3 – Flyway checksum mismatch för migration 26**

Efter att mix-migreringen döpts om till V29 upptäcktes följande fel:

`Migration checksum mismatch for migration version 26`

Flyway rapporterade att databasens registrerade checksumma inte stämde överens med checksumma för den lokala migrationsfilen.

**Undersökning:**
- Kontrollerade databasens befintliga migrationshistorik.
- Undersökte vilka migreringar som finns i den aktuella arbetsgrenen.
- Jämförde med `origin/dev`.
- Konstaterade att databasen har en tidigare registrering kopplad till mix-migreringen på version 26.
- I `origin/dev` används V26 för `add_user_email_and_marketing_consent`.
- Kontrollerade även databasschemat och upptäckte att mix-tabellerna finns, men att kolumnerna för användarens e-postadress saknas.

**Lösning och status:**
- Orsaken till att Flyway stoppar uppstarten har identifierats som en skillnad mellan databasens migrationshistorik och de lokala migrationsfilerna.
- Ingen `flyway repair` har körts.
- Ingen ändring av databasens migrationshistorik har genomförts.
- Nästa steg är att jämföra den befintliga V26-migreringen med databasens registrerade historik och bestämma hur migrationsordningen ska hanteras utan att skriva över eller förlora befintlig information.

**Problem 4 – Integrationstestets antaganden om migrationsversion**

`MixFlywayMigrationIT.java` använder `baselineVersion("25")` och bygger på antagandet att mix-tabellerna skapas av migration V26.

Eftersom mix-migreringen nu har flyttats till V29 behöver testets förväntningar kontrolleras.

**Status:**
- Testets upplägg och innehåll har granskats.
- Inga ändringar har gjorts i testet.
- Nästa steg är att anpassa och köra testet när migrationsordningen har bestämts.

### 4. Ny kunskap

Under dagen fick jag ytterligare förståelse för hur Stripe-integrationen fungerar tillsammans med Spring Boot.

- Fördjupad förståelse för hur Stripe skickar webhook-händelser till en lokal backend.
- Lärt mig hur Stripe CLI fungerar som en brygga mellan Stripes tjänster och en lokal utvecklingsmiljö.
- Förstått hur webhook-signaturen verifieras med HMAC-SHA256 och varför den ursprungliga request-payloaden måste användas.
- Fått bättre förståelse för hur Infisical används för att hantera och tillhandahålla miljövariabler och hemligheter.
- Lärt mig hur Infisical kan användas tillsammans med Docker Compose för att starta tjänster med rätt miljövariabler.
- Fördjupad förståelse för Flyways versionshantering av databasmigreringar och varför varje migrering måste ha ett unikt versionsnummer.
- Lärt mig mer om hur Flyway använder checksummor för att upptäcka när en migrationsfil skiljer sig från den version som tidigare körts mot databasen.
- Fått bättre förståelse för hur databasens migrationshistorik kan skilja sig från migrationsfilerna i den aktuella Git-grenen.
- Fördjupad förståelse för hur Testcontainers kan användas för att testa databasmigreringar mot en riktig PostgreSQL-instans.
- Fått erfarenhet av att felsöka en Spring Boot-applikation genom att läsa Docker-loggar och identifiera fel under applikationens uppstart.
- Gått igenom hur frontendens Vite-utvecklingsserver startas separat från backendens Docker-tjänst för att kunna testa kommunikationen mellan dem.

### 5. Reflektion

Dagen har främst handlat om att förstå och undersöka den befintliga Stripe-integrationen samt felsöka uppstarten av Java-backenden.

Jag har fått bättre förståelse för hur olika delar av systemet samverkar, från miljövariabler och Infisical till Spring Boot, Docker, PostgreSQL och Stripe-webhooks.

Ett viktigt framsteg var att få Infisical att fungera med rätt konto och kunna hämta projektets secrets. Docker-byggningen av Java-backenden lyckades också, och PostgreSQL-databasen startade korrekt.

Under felsökningen av Flyway upptäcktes först att två migrationsfiler använde samma versionsnummer. Genom att flytta mix-migreringen från V26 till V29 försvann den första konflikten. Därefter upptäcktes ett checksummefel som visar att databasens befintliga migrationshistorik inte stämmer överens med migrationsfilerna i den aktuella arbetsgrenen.

Jag har också gått igenom de befintliga integrationstesterna för Mix. Det är viktigt att dessa tester fortsätter fungera eftersom de kontrollerar både att mix-data sparas korrekt och att databasmigreringen skapar rätt tabeller och relationer.

Jag har dessutom dokumenterat hur frontend och backend ska startas tillsammans för ett lokalt test. Nästa steg är att få backendens uppstart att fungera innan jag kan verifiera kommunikationen från frontend.

### Arbetstid

- 09:30–09:40 – Digital daglig scrum.
- 09:40–10:05 – Dokumentation av mötet och pågående arbete.
- 10:05–12:00 – Undersökning av Flyway, Stripe-integrationen, Infisical och uppstart av backend i Docker. Genomgång av `core-platform/README.md`.
- 12:00–12:40 – Lunch.
- 12:40–13:00 – Dokumentation av pågående arbete.
- 13:00–14:00 – Väntade på det planerade videomötet.
- 14:00–15:45 – Fortsatt felsökning av Flyway-migreringarna.
- 15:45–17:00 – Dokumentation av dagens och veckans arbete.

**Effektiv arbetstid:** 6 timmar och 50 minuter.

**Sammanfattning av dagen:** Dagens arbete avslutades kl. 17:00. Den första Flyway-konflikten med dubbla V26-versioner har åtgärdats lokalt genom att mix-migreringen flyttats till V29. Ett checksummefel i databasens migrationshistorik återstår. Startinstruktionerna för frontend och backend har dokumenterats, men själva integrationstestet är ännu inte verifierat.