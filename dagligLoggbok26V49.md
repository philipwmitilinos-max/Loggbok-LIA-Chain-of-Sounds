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

Jag kunde konstatera att frontendens nuvarande lösning använder `localStorage` för att spara en mix. Den nya lösningen behöver i stället stödja flera namngivna mixes som sparas i Java-backendens databas.

**12:00–13:00 – Lunch**

**13:00 och framåt – Fortsatt frontendintegrering**

Efter lunchen fortsatte jag med att anpassa frontendens TypeScript-typer för att kunna kommunicera med Java-backendens mix-endpoints.

Jag identifierade att Java-backendens `MixEq` innehåller åtta separata EQ-värden, medan frontend använder en uppdelning mellan `Amplitude` och `Frequency`.

Jag tog fram en koppling mellan dessa strukturer för att kunna konvertera EQ-värden när mixes skickas till och hämtas från backend.

Jag lade även till följande TypeScript-typer i `mixer.types.ts`:
- `MixEq` – representerar backendens åtta EQ-värden.
- `MixRequest` – representerar informationen som skickas till backend när en mix skapas eller uppdateras.
- `MixResponse` – representerar informationen som backend returnerar.

Nästa steg är att exportera de nya typerna via `api/index.ts` och därefter utöka den befintliga API-klienten med metoder för mixhantering.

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

### 3. Problem och lösningar

En utmaning under dagen var att förstå hur frontendens befintliga API-struktur fungerar och hur den ska användas för att kommunicera med Java-backenden.

Jag undersökte därför den befintliga API-klienten och autentiseringslösningen. Jag kunde konstatera att projektet redan har en gemensam lösning för autentiserade API-anrop genom `useApiClient()` och Auth0.

En annan utmaning var att frontendens och backendens EQ-strukturer skiljer sig åt.

**Lösning:** Jag undersökte båda implementationerna och identifierade hur de åtta EQ-värdena ska kopplas samman. Jag har även skapat en separat TypeScript-typ som motsvarar Java-backendens `MixEq`.

Jag identifierade även att frontendens nuvarande sparfunktion endast hanterar en mix via `localStorage`, medan den nya lösningen behöver stödja flera sparade mixes med egna namn.

Backtrack-ID:n har identifierats i frontend, men deras överensstämmelse med backendens ID:n är ännu inte verifierad.

### 4. Ny kunskap

Jag har fått en bättre förståelse för hur frontendens olika delar samverkar med Java-backenden.

Jag har bland annat lärt mig mer om:

- Hur en befintlig API-klient kan återanvändas för nya backend-endpoints.
- Hur Auth0 används för att hantera autentiserade API-anrop i React.
- Hur TypeScript-typer kan anpassas efter Java-backendens DTO-klasser.
- Hur information kan konverteras mellan olika datastrukturer i frontend och backend.
- Hur React-komponenter hanterar och återställer information från `localStorage`.
- Hur en frontend kan förberedas för att hantera flera sparade objekt i en databas.

Jag har även börjat arbeta med Visual Studio Code för frontendutvecklingen, samtidigt som jag behåller IntelliJ IDEA för Java-backenden.

### 5. Reflektion

Dagen har framför allt handlat om att påbörja frontendintegreringen av MixerLab.

Sprintplaneringsmötet gav en överblick över föregående veckas arbete och vad som behöver genomföras framöver. Under mötet fick vi även se den nuvarande versionen av MixerLab. Johan meddelade att den förväntas bli klar snart.

Efter mötet började jag undersöka frontendens befintliga struktur innan jag gjorde några kodändringar. Det var viktigt att förstå hur projektet redan hanterar API-kommunikation och autentisering så att jag kan bygga vidare på befintliga lösningar.

Jag har nu fått en bättre förståelse för hur MixerLab fungerar och hur informationen från frontend ska överföras till Java-backenden.

Jag har även påbörjat de första kodändringarna genom att skapa TypeScript-typerna för mixhanteringen.

Nästa steg blir att koppla in de nya typerna i API-klienten och implementera funktionerna för att skapa, hämta, uppdatera och ta bort sparade mixes.

**Arbetstid:** 09:30 och framåt.

- 09:30–10:35: Sprintplaneringsmöte.
- 10:35–12:00: Undersökning av frontend och backend.
- 12:00–13:00: Lunch.
- 13:00 och framåt: Fortsatt frontendintegrering och skapande av TypeScript-typer.

**Effektiv arbetstid:** Minst 2 timmar och 30 minuter före lunch. Arbetstiden efter lunch kompletteras när arbetsdagen avslutas.

### Sammanfattning av dagen

Dagen började med ett sprintplaneringsmöte där vi gick igenom föregående veckas arbete och planerade den kommande veckan. Nisse visade den nuvarande versionen av MixerLab och Johan meddelade att den förväntas bli färdig snart.

Efter mötet påbörjade jag frontendintegreringen genom att undersöka projektets befintliga API-struktur, autentisering och MixerLab-komponenter. Jag granskade även Java-backendens entiteter, DTO-klasser och controller för att förstå hur frontend ska kommunicera med backend.

Under eftermiddagen började jag anpassa TypeScript-typerna för mixhanteringen. Jag skapade `MixEq`, `MixRequest` och `MixResponse` i `mixer.types.ts`.

Arbetet med frontendintegreringen är fortfarande pågående. Nästa steg blir att exportera de nya typerna och utöka API-klienten med funktioner för att hantera användarnas sparade mixes.