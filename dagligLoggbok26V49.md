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

Utgångspunkten är arbetet från föregående dag, då jag skapade en separat API-klient för mixhanteringen och registrerade den i projektets övergripande `ApiClient`.

**Planering för dagens fortsatta arbete**

**Steg 1 – Förbereda formuläret för att spara mixes**

- Lägga till state-variabler för att hantera dialogrutan och mixens namn.
- Återanvända projektets befintliga `Modal.tsx`.
- Skapa ett formulär där användaren kan ange ett namn på sin mix.
- Hantera när dialogrutan öppnas och stängs.

**Steg 2 – Koppla sparfunktionen till Java-backenden**

- Ersätta den nuvarande lokala sparfunktionen med ett API-anrop.
- Använda `api.mixes.createMix()` för att skicka mixen till Java-backenden.
- Skicka med mixnamn, backtrack-ID, EQ-inställningar och valda track-ID:n.
- Använda funktionen `mapEqValuesToMixEq()` för att konvertera EQ-inställningarna.
- Hantera eventuella fel från API-anropet.
- Visa ett meddelande när mixen har sparats.

**Steg 3 – Hämta användarens sparade mixes**

- Använda `api.mixes.getMixes()` för att hämta sparade mixes.
- Undersöka hur listan med sparade mixes ska presenteras i MixerLab.
- Säkerställa att användaren kan se sina tidigare sparade mixes.

**Steg 4 – Återställa en sparad mix**

- Hämta information om den valda mixen.
- Återställa EQ-inställningarna.
- Återställa vald backtrack.
- Ladda tillbaka de sparade tracks som tillhör mixen.

**Steg 5 – Kontrollera och testa implementationen**

- Kontrollera att TypeScript-koden fungerar.
- Kontrollera att frontend kan kommunicera med Java-backenden.
- Kontrollera att autentiseringen fungerar.
- Åtgärda eventuella fel som uppstår.

Prioriteten är att få grundläggande sparfunktionalitet att fungera innan jag går vidare med resterande funktioner.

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
- `localStorage`.
- Autentiserad HTTP-klient.

### 3. Problem och lösningar

Vid arbetsdagens början är frontendintegreringen fortfarande pågående och någon fungerande helhetslösning har ännu inte verifierats.

En viktig del av dagens arbete blir att koppla den nya Java API-klienten till den befintliga MixerLab-komponenten.

En annan utmaning är att ersätta den nuvarande lösningen med `localStorage` utan att förstöra MixerLabs befintliga funktioner för EQ, backtracks och tracks.

**Planerad lösning:** Arbeta stegvis och återanvända befintliga komponenter och funktioner. Börja med att implementera sparfunktionen och därefter gå vidare med hämtning och återställning av sparade mixes.

### 4. Ny kunskap

Dagens arbete förväntas ge mer erfarenhet av:

- Integration mellan React och en Java-baserad REST API.
- Hur frontend skickar DTO-anpassad information till backend.
- Hur autentiserade API-anrop hanteras med Auth0.
- Hur React state kan användas för att hantera formulär och dialogrutor.
- Hur sparade objekt kan hämtas och återställas från en databas.
- Hur frontend kan hantera fel och bekräftelser från backend.

### 5. Reflektion

Dagen inleddes med ett kort daily scrum-möte där jag berättade om arbetet med frontendintegreringen av MixerLab.

Fokus för dagen är att gå från den förberedande API-strukturen till att faktiskt få frontend och Java-backenden att kommunicera med varandra.

Jag vill arbeta stegvis och prioritera att få en fungerande sparfunktion innan jag börjar implementera alla övriga funktioner.

Det är viktigt att testa varje del under arbetets gång så att eventuella problem med API-kommunikation, autentisering eller datamappning upptäcks tidigt.

**Arbetstid:** 09:30 och framåt.

- 09:30–09:35: Daily Scrum / Sprintmöte.
- 09:35–12:00: Fortsatt frontendintegrering och arbete med formuläret för att spara mixes.
- 12:00–13:00: Planerad lunch.
- 13:00 och framåt: Koppla sparfunktionen till Java-backenden, implementera hämtning och återställning av mixes samt testa implementationen.

**Effektiv arbetstid:** Kompletteras vid arbetsdagens slut.

### Sammanfattning av dagen

Dagen började med ett kort daily scrum-möte med Johan Hellberg, Clara Westberg och Ellinor Höijer. Jag berättade att jag har påbörjat frontendintegreringen av MixerLab, men att jag ännu inte har en fungerande version.

Efter mötet fortsatte jag arbetet med frontendintegreringen.

Dagens huvudsakliga mål är att koppla samman den nya Java API-klienten med MixerLab. Jag planerar att börja med ett formulär där användaren kan ange ett namn på sin mix och därefter koppla sparfunktionen till Java-backenden.

När sparfunktionen fungerar är nästa mål att kunna hämta och återställa användarens sparade mixes.

Arbetet är pågående och dagens slutresultat dokumenteras när arbetsdagen avslutas.

--
