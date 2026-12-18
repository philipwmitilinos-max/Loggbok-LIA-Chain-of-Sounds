# Veckologgbok – Vecka 46

**Period:** 9–13 november 2026  
**Arbetsplats:** Chain Of Sounds  
**Vecka:** Första LIA-veckan

## 1. Sammanfattning av veckans arbetsuppgifter

Under min första vecka på LIA hos Chain Of Sounds har jag arbetat med en uppgift som handlar om att ändra MixerLab så att användarnas mixes sparas i en databas i stället för i webbläsarens `localStorage`.

Veckan började med att jag bekantade mig med projektets struktur och undersökte hur frontend, backend och databasen kommunicerar med varandra. Jag undersökte framför allt hur MixerLab hanterar backtracks, tracks och användarnas inställningar samt hur befintlig data sparas.

Under veckan hade jag flera möten med Johan Hellberg där vi gick igenom uppgiftens krav och diskuterade hur implementationen skulle genomföras.

Inledningsvis undersökte jag den befintliga lösningen i C# och .NET 10. Jag påbörjade även en domänklass för Mix i Mixer.Domain. Efter ett möte med Johan den 11 november beslutade vi dock att all användardata ska hanteras i Java i stället för C#. Därför flyttades implementationen till `studio-bass-api`.

Jag skapade en ny Git-branch för Java-implementationen och började bygga upp de klasser som behövs för att hantera sparade mixes.

Arbetet under veckan omfattade bland annat:

- Undersöka MixerLabs befintliga funktionalitet och projektets arkitektur.
- Undersöka hur användare, backtracks, tracks och andra entiteter representeras i databasen.
- Skapa Java-entiteten `Mix` och klassen `MixEq`.
- Skapa `MixRepository` för databasoperationer.
- Skapa `MixRequestDto` och `MixResponseDto`.
- Implementera `MixService` för att skapa, hämta, uppdatera och ta bort mixes.
- Implementera `MixController` med tillhörande API-endpoints.
- Konfigurera Lombok och Maven.
- Installera och konfigurera Infisical CLI.
- Starta PostgreSQL och Java-tjänsten med Docker Compose.
- Arbeta med Flyway-migrationen V26.
- Verifiera backend och API-endpoints genom Swagger.
- Påbörja enhetstester för `MixService` med JUnit 5 och Mockito.

Mot slutet av veckan hade jag färdigställt den grundläggande backendfunktionaliteten för mixhanteringen och påbörjat arbetet med enhetstester.

## 2. Möten och avstämningar

Under veckan hade jag flera möten som hjälpte mig att förstå uppgiften och planera arbetet.

- **Måndag:** Inledande videomöte där vi gick igenom LIA-uppgiften och arbetet.
- **Tisdag:** Videomöte med Johan Hellberg där vi gick igenom kraven för den nya sparfunktionen.
- **Onsdag:** Möte med Johan Hellberg där vi beslutade att flytta implementationen från C# till Java och använda `studio-bass-api`.
- **Torsdag:** Uppföljningsmöte med Johan Hellberg om Java-implementationen och databasanslutningen. Jag fick även instruktioner om att installera Infisical CLI.
- **Fredag:** Kort videomöte med Clara Westberg samt veckouppföljning med Nisse Palm där jag redogjorde för vad jag hade arbetat med under veckan.

## 3. Tekniker och verktyg

Under veckan har jag arbetat med och fått erfarenhet av följande tekniker och verktyg:

- Java och Spring Boot.
- C# och .NET 10.
- React och TypeScript.
- Spring Data JPA och Hibernate.
- Entity Framework Core.
- PostgreSQL.
- Flyway.
- Maven och Lombok.
- Docker och Docker Compose.
- Infisical CLI.
- Swagger.
- JUnit 5 och Mockito.
- IntelliJ IDEA och Visual Studio Code.
- Git och GitHub.

## 4. Utmaningar och problemlösning

En av de största utmaningarna under veckan var att sätta mig in i ett befintligt projekt med flera olika tekniker och lager. Jag behövde undersöka hur frontend, backend och databasen fungerar tillsammans innan jag kunde börja implementera den nya funktionen.

En annan viktig förändring var att implementationen först påbörjades i C# men senare flyttades till Java efter diskussion med Johan Hellberg. Jag behövde därför anpassa arbetet och sätta mig in i hur projektets befintliga Java-backend var uppbyggd.

Jag stötte även på problem med Maven och Lombok. Vid kompileringen saknades flera getters och setters. Genom att uppdatera Lombok-versionen och konfigurera Maven Compiler Plugin kunde jag lösa problemet.

Databasanslutningen var ytterligare en utmaning. Jag saknade först de miljövariabler och databasuppgifter som behövdes för att starta Java-tjänsten. Efter att ha installerat Infisical CLI kunde jag använda projektets konfiguration och starta PostgreSQL och Java-tjänsten med Docker Compose.

Det största problemet mot slutet av veckan var Flyway-migrationen V26. Tabellen `mixes` existerade redan i databasen eftersom Hibernate tidigare hade skapat den när `ddl-auto=update` var aktiverat.

Jag undersökte de befintliga tabellerna och deras relationer och anpassade därefter migrationen. Genom att använda bland annat `CREATE TABLE IF NOT EXISTS` kunde jag få migrationen att genomföras.

Jag fick även ett problem med det första enhetstestet för `MixService`, där jag hade använt `@Mock` i stället för `@InjectMocks`. Efter att ha ändrat annoteringen kunde jag testa den riktiga servicelogiken med Mockito.

## 5. Nya kunskaper och erfarenheter

Under min första LIA-vecka har jag fått praktisk erfarenhet av att arbeta i ett större befintligt projekt och utveckla en ny funktion som behöver integreras med projektets befintliga arkitektur.

Jag har framför allt lärt mig mer om:

- Hur Spring Boot-applikationer är uppbyggda med entiteter, repositories, services och controllers.
- Hur JPA används för att representera databastabeller och relationer mellan entiteter.
- Hur `@ManyToOne`, `@Embedded` och `@ElementCollection` används i JPA.
- Hur DTO-klasser används för att överföra information mellan frontend och backend.
- Hur Hibernate och Flyway samverkar vid hantering av databasschemat.
- Hur Docker Compose används för att starta flera tjänster tillsammans.
- Hur Infisical CLI används för att hantera miljövariabler och hemligheter.
- Hur Lombok konfigureras tillsammans med Maven.
- Hur Swagger används för att kontrollera API-endpoints.
- Hur JUnit 5 och Mockito används för att skriva isolerade enhetstester.

Jag har även fått bättre förståelse för hur Git-branches kan användas för att separera olika delar av utvecklingsarbetet.

## 6. Reflektion och nästa steg

Min första vecka på LIA har varit lärorik och innehållit många nya utmaningar. Jag har fått sätta mig in i ett större projekt, förstå dess arkitektur och anpassa mig till projektets arbetssätt och tekniker.

En viktig del av veckan var beslutet att flytta implementationen från C# till Java. Det innebar att jag behövde ändra min ursprungliga plan och börja arbeta med `studio-bass-api`. Jag tycker att jag har kommit långt under veckan eftersom jag lyckats bygga upp de grundläggande Java-klasserna och implementera funktionaliteten för att hantera sparade mixes.

Jag har även fått arbeta praktiskt med databaskonfiguration, Docker, Infisical och Flyway. Det tog tid att lösa problemen med utvecklingsmiljön och databasmigrationen, men jag har fått en bättre förståelse för hur dessa delar fungerar tillsammans.

Mot slutet av veckan kunde jag verifiera att backend startade korrekt och att de nya API-endpointsen fanns tillgängliga i Swagger. Jag har även kommit igång med enhetstesterna för `MixService`.

### Nästa veckas mål

Under nästa vecka planerar jag att:

- Fortsätta utveckla och komplettera enhetstesterna för `MixService`.
- Testa funktionerna för att uppdatera och ta bort mixes.
- Kontrollera att användare endast kan hantera sina egna mixes.
- Fortsätta arbetet med controller-tester.
- Undersöka hur frontend ska kommunicera med de nya Java-endpointsen.
- Påbörja anpassningen av MixerLab i frontend så att mixes kan sparas och hämtas från databasen.
- Fortsätta följa projektets kodstandard och arbetssätt.

--

# Veckovis LIA-loggbok

**Vecka:** 47  
**Datum:** 16–20 november 2026  
**Arbetsplats:** Chain of Sounds

### 1. Sammanfattning av veckan

Veckan har främst handlat om att fortsätta utvecklingen av databaspersistensen för MixerLab i Java-projektet `studio-bass-api`.

Veckan började med ett sprintplaneringsmöte tillsammans med Johan Hellberg och Nisse Palm. Vi gick igenom veckans prioriteringar och arbetet med MixerLab. Jag fick även klartecken från Johan att skapa en lokal databas för utvecklingsarbetet.

Under måndagen fortsatte jag utveckla enhetstesterna för `MixService` med JUnit 5 och Mockito. Jag arbetade med CRUD-operationer, felhantering och användarrelationer. Jag förbättrade även testklassens struktur med `@BeforeEach` och `ArgumentCaptor`.

På tisdagen slutförde jag samtliga 15 tester i `MixServiceTest`. Alla tester blev godkända. Därefter började jag arbeta med integrationstester och skapade `MixIT.java`. Mitt första integrationstest, som kontrollerar att en mix sparas i PostgreSQL, gick igenom utan fel.

Under onsdagen fortsatte jag med integrationstesterna. Jag fick fem tester godkända som kontrollerar användarrelationer, EQ-inställningar, track-ID:n och hämtning av användarens mixar. Jag stötte samtidigt på problem med uppdateringsfunktionen och undersökte två misslyckade tester i GitHub Actions kopplade till Flyway-migrationen V26.

Torsdagen var en föranmäld frånvarodag.

På fredagen gick jag igenom Copilots kodgranskning av PR #261. Jag identifierade sex kvarstående förbättringsområden inom bland annat HTTP-tester, autentisering, validering och felhantering. Jag undersökte även databasmigrationerna och Git-branchernas historik.

Jag uppdaterade CI-konfigurationen med `workflow_dispatch` för att möjliggöra manuell körning. Ändringen committades och pushades till test-branchen. Därefter försökte jag starta CI manuellt, men saknade förutsättningarna för att göra detta. Jag försökte även köra Java Backend lokalt, men PowerShell kunde inte hitta Maven.

### 2. Tekniska kunskaper

Under veckan har jag arbetat med och fördjupat mina kunskaper inom:

- Java och Spring Boot.
- JUnit 5 och Mockito för enhetstester.
- Testcontainers och PostgreSQL för integrationstester.
- Spring Data JPA och Hibernate.
- JPA-relationer mellan entiteter.
- `@BeforeEach`, `ArgumentCaptor` och `@Transactional`.
- Flyway och databasmigrationer.
- Git, branches, commits och pull requests.
- GitHub Actions och CI-konfiguration.
- YAML och PowerShell.

Jag har framför allt fått bättre förståelse för skillnaden mellan enhetstester och integrationstester samt hur Hibernate hanterar relationer och databastransaktioner.

### 3. Utmaningar och problemlösning

En utmaning under veckan var att få integrationstesterna att fungera korrekt med Hibernate.

Jag stötte bland annat på `LazyInitializationException` när track-ID:n skulle hämtas. Detta löstes genom att använda `@Transactional` på testmetoden.

Vid testningen av uppdateringsfunktionen uppstod även ett `UnsupportedOperationException` när Hibernate försökte ändra en oföränderlig lista. Detta problem återstår att lösa.

En annan större utmaning var felen i GitHub Actions. Jag undersökte testloggarna och kunde identifiera att två tester i `FlywaySchemaReconciliationIT` misslyckades på grund av V26-migrationen. Problemet åtgärdades därefter i test-branchen och markerades som löst i Copilots kodgranskning.

Jag undersökte även varför GitHub Actions inte startade automatiskt för PR #261. Jag lade till `workflow_dispatch`, men kunde inte starta en manuell körning eftersom ytterligare förutsättningar på repositoryts default branch krävs.

Som alternativ försökte jag köra Java Backend lokalt. Det gick inte eftersom Maven inte kunde hittas av PowerShell. Detta behöver undersökas vidare.

### 4. Personlig utveckling

Den här veckan har jag fått arbeta mer självständigt med testning och felsökning i ett befintligt projekt.

Jag har blivit bättre på att läsa testresultat och loggar för att identifiera var problem uppstår. Jag har även fått mer erfarenhet av att arbeta med både enhetstester och integrationstester.

Arbetet med Copilots kodgranskning har hjälpt mig att se implementationen ur ett bredare perspektiv. Jag har fått en tydligare bild av varför det är viktigt att inte bara kontrollera att funktionaliteten fungerar, utan även att tänka på säkerhet, felhantering, prestanda och testbarhet.

Jag har också fått mer erfarenhet av Git-branchhantering och hur ändringar kan publiceras utan att påverka andra delar av projektets arbetsflöde.

### 5. Reflektion och nästa vecka

Jag tycker att veckan har varit lärorik och att jag har kommit vidare med MixerLabs databaspersistens.

En viktig milstolpe var att slutföra de 15 enhetstesterna och därefter komma igång med integrationstesterna mot PostgreSQL. Jag har också fått en bättre förståelse för hur olika delar av backend-systemet samverkar.

Det finns fortfarande några problem att lösa innan arbetet kan betraktas som färdigt. Framför allt behöver jag fortsätta med uppdateringsfunktionen, förbättra testerna enligt Copilots granskning och säkerställa att databasmigrationerna fungerar korrekt.

**Fokus inför nästa vecka:**

- Lösa problemet med uppdatering av track-ID:n.
- Fortsätta utveckla och förbättra integrationstesterna.
- Åtgärda de sex kvarstående förbättringsområdena från Copilots kodgranskning.
- Verifiera V26-migrationen genom en ny CI-körning.
- Få Maven att fungera lokalt så att Java Backend kan testas.
- Fortsätta arbetet enligt den planerade Git-branchstrukturen.

**Sammanfattningsvis** har veckan inneburit stora framsteg inom testning och databaspersistens, men även en del felsökning kring Hibernate, Flyway och CI. Jag har fått en bättre förståelse för hur man utvecklar, testar och kvalitetssäkrar funktionalitet i ett större Java-projekt.

--

# Veckovis LIA-loggbok

**Vecka:** 48  
**Datum:** 23–27 november 2026  
**Arbetsplats:** Chain of Sounds

## 1. Sammanfattning av veckan

Veckan har främst handlat om att kvalitetssäkra backend-implementationen för MixerLabs databaspersistens i Java-projektet `studio-bass-api` och att påbörja undersökningen inför frontend-integrationen.

Veckan inleddes med sprintplanering tillsammans med teamet och individuell handledning med Johan Hellberg. Vi diskuterade bland annat GitHub Actions och hur arbetet med test-branchen och feature-branchen skulle hanteras. Efter Johans förslag mergades test-branchen in i feature-branchen. Den tidigare Pull Requesten #261 stängdes och en ny Pull Request, #265, skapades mot `dev`.

Under måndagen genomförde jag en omfattande backend-verifiering med Maven Wrapper. `MixServiceTest`, `MixIT` och `FlywaySchemaReconciliationIT` passerade. Hela bygget avslutades med `BUILD SUCCESS`, och samtliga sju automatiserade kontroller i GitHub Actions passerade.

Jag fortsatte även granskningen av Copilots tidigare kodgranskningsanmärkningar. Jag undersökte framför allt Flyway-migrationen V26 och upptäckte att de befintliga integrationstesterna inte uttryckligen verifierade denna migration. Därför skapade jag `MixFlywayMigrationIT`, som använder Testcontainers och PostgreSQL för att kontrollera att migrationen skapar tabellerna `mixes` och `mix_tracks` samt deras foreign keys.

Under måndagen och tisdagen arbetade jag även med Code Quality Bots kommentarer. Jag gjorde ändringar i `Mix`-entitetens `toString()`-hantering genom att använda `@ToString` och `@ToString.Exclude`. Ändringarna verifierades med Maven och publicerades senare tillsammans med övriga teständringar.

På tisdagen fortsatte jag med testningen av `MixController`. Jag skapade `MixControllerTest` och implementerade tester för controllerns fyra HTTP-endpoints:

- Skapa en mix.
- Hämta användarens mixes.
- Uppdatera en mix.
- Ta bort en mix.

Samtliga fyra tester passerade. Jag körde därefter `.\mvnw.cmd clean verify`, vilket avslutades med `BUILD SUCCESS`. Jag fortsatte också granskningen av Copilots nya kodgranskningspunkter, framför allt kring JWT-subject, användaridentifiering och felhantering.

Under onsdagen arbetade jag med att skapa en generell testklass för `UserService`. Jag skapade `UserServiceTest.java` med mockade beroenden och implementerade 13 tester som täcker användarhantering, medlemskap, Free Trial och uppdatering av användarroller.

Jag fortsatte även med MixerLab-relaterad testning. I `MixService` ersatte jag generella `RuntimeException` med `MixNotFoundException` när en mix inte hittas. Jag kompletterade även `MixControllerTest` med tester för HTTP 400 och HTTP 404. Samtliga 15 tester i `MixServiceTest` och samtliga 8 tester i `MixControllerTest` passerade.

På torsdagen fortsatte jag med integrationstester för användarägarskap. Jag lade till tester som verifierar att en användare inte kan uppdatera eller ta bort en annan användares mix. Jag löste även ett `LazyInitializationException` genom att använda `@Transactional` på berörda testmetoder.

Jag arbetade också vidare med valideringen av JWT-subject i `UserService`. Med hjälp av `StringUtils.hasText(subject)` lade jag till kontroll av null, tomma strängar och strängar som endast innehåller blanksteg. Tre nya tester lades till och `UserServiceTest` genomfördes med 16 godkända tester.

Under torsdagens eftermiddag påbörjade jag undersökningen av frontend-integrationen för MixerLab. Jag granskade bland annat `MixerLab.tsx`, `mixer.client.ts`, `mixer.types.ts`, `eqTypes.ts` och `useApiClient.ts`. Jag identifierade hur den nuvarande lösningen sparar en mix i `localStorage` och vilka förändringar som behövs för att i stället kunna spara flera namngivna mixes i Java-backenden.

På fredagen deltog jag i en muntlig LIA-redovisning på IT-Högskolan mellan kl. 09:00 och 11:00. Jag berättade kort om min praktik hos Chain of Sounds och vad jag har arbetat med under LIA-perioden.

Efter redovisningen utfördes inget ytterligare utvecklingsarbete eftersom jag kände mig under vädret. Arbetet med frontend-integrationen pausades därför till nästa arbetstillfälle.

## 2. Tekniska kunskaper

Under veckan har jag arbetat med och fördjupat mina kunskaper inom:

- Java och Spring Boot.
- Spring Data JPA och Hibernate.
- PostgreSQL och Testcontainers.
- Flyway och SQL-migrationer.
- JUnit 5, Mockito och AssertJ.
- MockMvc och HTTP-tester.
- Spring MVC och Bean Validation.
- Spring Security och JWT.
- `StringUtils.hasText()` för validering.
- `@Transactional` och Hibernate lazy loading.
- Lombok, `@ToString` och `@ToString.Exclude`.
- Maven Wrapper och `clean verify`.
- Git, branches, commits och Pull Requests.
- GitHub Actions och CI/CD.
- Copilot Code Review och Code Quality Bot.
- React och TypeScript.
- React Hooks, bland annat `useEffect` och state.
- Auth0 och autentiserad API-kommunikation.
- `localStorage` och frontendens API-klientstruktur.
- IntelliJ IDEA och PowerShell.

Jag har framför allt fördjupat mina kunskaper inom testning av backend-funktionalitet, databasmigrationer, användarägarskap och säker hantering av användaridentitet.

Jag har även fått en bättre förståelse för hur frontendens befintliga API-klient kan byggas ut för att kommunicera med Java-backendens nya mix-endpoints.

## 3. Utmaningar och problemlösning

En viktig del av veckan var att hantera tidigare kodgranskningsanmärkningar och kvalitetssäkra backend-implementationen.

### Flyway-migration och databastester

Jag upptäckte att de befintliga integrationstesterna inte uttryckligen verifierade Flyway-migrationen V26. `MixIT` använde Hibernate för att skapa databasschemat och hade Flyway avstängt i testprofilen.

**Lösning:**

Skapade `MixFlywayMigrationIT` med Testcontainers och PostgreSQL. Testet verifierar att V26 skapar tabellerna `mixes` och `mix_tracks` samt deras foreign keys.

Testet genomfördes framgångsrikt med ett test, noll fel och noll misslyckade tester.

### Problem med Hibernate och LazyInitializationException

Vid integrationstesterna för användarägarskap uppstod ett `LazyInitializationException` när testet försökte komma åt `trackIds` efter att Hibernate-sessionen hade stängts.

**Lösning:**

Lade till `@Transactional` på berörda testmetoder. Därefter kunde testerna genomföras.

### Testning av användarägarskap

Det behövde verifieras att användare inte kan uppdatera eller ta bort andra användares mixes.

**Lösning:**

Lade till integrationstester som kontrollerar att användarägarskapet respekteras vid uppdatering och borttagning av mixes.

### Validering av JWT-subject

Vid granskningen av `UserService` upptäckte jag att metoden `getOrCreateUserBySubject()` saknade en uttrycklig kontroll av om subject är null, tomt eller endast innehåller blanksteg.

**Lösning:**

Införde validering med `StringUtils.hasText(subject)` och lade till tre tester för att verifiera hanteringen av ogiltiga subject-värden.

### Testning av UserService

Vid arbetet med `UserServiceTest` uppstod problem med testdata för Free Trial och betalda medlemskap.

**Lösning:**

Undersökte den bakomliggande affärslogiken i `UserService` och `User`. Jag upptäckte att testdatan behövde innehålla rätt roller, betalningsdatum och ett framtida utgångsdatum för att motsvara villkoren i applikationen.

Efter att testdatan kompletterats fungerade testerna som förväntat.

### Felhantering i MixService

Vid granskningen upptäckte jag att `updateMix()` och `deleteMix()` använde generella `RuntimeException` när en mix inte hittades.

**Lösning:**

Ändrade metoderna så att de använder `MixNotFoundException`. Uppdaterade även tillhörande tester för att kontrollera att rätt undantag kastas.

### HTTP-validering i MixController

De tidigare controller-testerna saknade tester för vissa felaktiga requests.

**Lösning:**

Kompletterade `MixControllerTest` med tester för:

- HTTP 404 när en mix inte hittas vid uppdatering eller borttagning.
- HTTP 400 när en mix skapas med ett tomt namn.
- HTTP 400 när en mix uppdateras med ett tomt namn.

Kontrollerade även att `MixService` inte anropas när valideringen misslyckas.

### Undersökning av frontend-integrationen

Vid granskningen av frontend upptäckte jag att MixerLab fortfarande använder `localStorage` för att spara en enda mix. Den nuvarande datastrukturen saknar även ett namn och ett databas-ID.

Backendens `MixRequestDto` kräver ett namn, och frontendens EQ-struktur skiljer sig från backendens `MixEq`.

**Planerad lösning:**

Bygga vidare på den befintliga Mixer API-klienten och `useApiClient()` för att skapa autentiserad kommunikation med Java-backenden. Frontendens TypeScript-typer behöver också anpassas till backendens DTO:er.

Inga frontend-ändringar genomfördes under veckan. Arbetet bestod av undersökning och planering.

### Sjukdomskänsla under fredagen

Efter den muntliga LIA-redovisningen på fredagen kände jag mig under vädret och kunde därför inte fortsätta med det planerade utvecklingsarbetet.

**Hantering:**

Valde att avstå från fortsatt programmering under resten av dagen. Frontend-integrationen skjuts upp till nästa arbetstillfälle.

## 4. Personlig utveckling

Den här veckan har jag fått arbeta mer självständigt med kvalitetssäkring och förbättringar av backend-implementationen.

Jag har fått mer erfarenhet av att analysera kodgranskningsanmärkningar och undersöka den bakomliggande orsaken till problem innan jag genomför förändringar.

Arbetet med `UserServiceTest` har gett mig bättre förståelse för hur man testar affärslogik och hur viktigt det är att testdata motsvarar de faktiska villkoren i applikationen.

Jag har även utvecklat min förståelse för integrationstester och hur Hibernate hanterar relationer och transaktioner.

En annan viktig erfarenhet har varit att arbeta med säkerhet och användarägarskap. Jag har fått en tydligare bild av varför det är viktigt att kontrollera användarens identitet innan en operation genomförs.

Under veckan har jag också fått bättre förståelse för hur olika delar av frontendprojektet är organiserade och hur befintliga API-klienter används för autentiserad kommunikation.

Fredagens muntliga LIA-redovisning gav mig dessutom erfarenhet av att sammanfatta och presentera mitt arbete inför klassen.

## 5. Reflektion och nästa vecka

Jag tycker att veckan har varit produktiv och att jag har gjort flera viktiga framsteg med MixerLabs databaspersistens.

En viktig milstolpe var att få backendens tester och verifiering att fungera samtidigt som jag fortsatte förbättra felhantering, användarägarskap och validering.

Jag har även arbetat vidare med Copilots och Code Quality Bots kodgranskningsanmärkningar. Genom att undersöka problemen och komplettera testerna har jag fått en bättre förståelse för hur viktigt det är att kvalitetssäkra både funktionalitet och säkerhet.

Under torsdagen började jag undersöka frontend-integrationen. Jag har nu en bättre bild av hur MixerLab fungerar och vilka delar som behöver anpassas för att stödja flera sparade mixes med egna namn.

Fredagens redovisning genomfördes som planerat, men på grund av sjukdomskänsla kunde jag inte fortsätta med utvecklingsarbetet efteråt.

### Fokus inför nästa vecka

Under nästa vecka planerar jag att:

- Fortsätta frontend-integrationen för MixerLab.
- Utöka TypeScript-typerna i `mixer.types.ts` så att de motsvarar backendens DTO:er.
- Lägga till API-metoder för att skapa, hämta, uppdatera och ta bort mixes i `mixer.client.ts`.
- Använda den befintliga autentiserade API-lösningen genom `useApiClient()`.
- Anpassa EQ-värdena i frontend så att de kan skickas till och hämtas från backendens `MixEq`.
- Implementera stöd för flera sparade mixes med egna namn.
- Undersöka hur användaren ska kunna välja och återställa en tidigare sparad mix.
- Fortsätta kontrollera att frontendens backtrack-ID:n motsvarar de ID:n som backend förväntar sig.
- Testa integrationen mellan frontend och Java-backenden.
- Fortsätta följa upp eventuella kvarstående kodgranskningsanmärkningar.

**Sammanfattningsvis** har veckan inneburit stora framsteg inom backendens testning, säkerhet och felhantering. Jag har även påbörjat förberedelserna för nästa större steg i arbetet: att koppla MixerLab i frontend till Java-backendens databaslösning.

--

# Veckologgbok – LIA

**Vecka:** 49  
**Datum:** 30 november–4 december 2026  
**Arbetsplats:** Chain Of Sounds

## 1. Sammanfattning av veckan

Veckan har framför allt handlat om att fortsätta utvecklingen av MixerLabs databasintegration och arbeta med frontendens kommunikation med Java-backenden. Jag har även arbetat med att återställa befintlig funktionalitet i `UserService` efter en merge från `dev`, samt undersökt backendens utvecklingsmiljö och problem med Flyway-migreringarna.

### Måndag 30 november – Frontendintegrering och API-klient

Veckan började med ett sprintplaneringsmöte där vi gick igenom föregående veckas arbete och planerade kommande arbetsuppgifter. Nisse visade den nuvarande versionen av MixerLab.

Efter mötet började jag undersöka frontendens och backendens befintliga struktur för att förstå hur kommunikationen mellan dem fungerar. Jag gick bland annat igenom React-komponenter, API-klienter, autentisering med Auth0 och Java-backendens entiteter, DTO-klasser, controller och service.

Jag upptäckte att frontendens befintliga lösning använder `localStorage` för att spara en mix. Den nya lösningen behöver i stället stödja flera namngivna mixes som sparas i Java-backendens databas.

Jag skapade därför en separat API-klient under `frontend/src/api/mixes/`. Den innehåller TypeScript-typer och metoder för att hämta, skapa, uppdatera och ta bort mixes. Jag registrerade även klienten i projektets övergripande `ApiClient`.

Dessutom skapade jag funktionen `mapEqValuesToMixEq()` för att konvertera frontendens EQ-inställningar till den struktur som Java-backenden förväntar sig.

Dagens ändringar committades och pushades framgångsrikt till GitHub.

**Commit:** `66d905caf` – `feat: add Java mixes API client`

### Tisdag 1 december – Implementering av sparfunktionen

Under tisdagen fortsatte jag frontendintegreringen av MixerLab.

Jag återanvände projektets befintliga `Modal.tsx` och implementerade ett formulär där användaren kan ange ett namn på sin mix. Därefter kopplade jag sparfunktionen till Java-backendens API-klient genom `api.mixes.createMix()`.

API-anropet skickar med mixens namn, backtrack-ID, EQ-inställningar och valda track-ID:n. Jag lade även till felhantering och notifieringar för lyckad respektive misslyckad sparning.

Under arbetet behövde jag installera npm-paketen, åtgärda ett problem med `async` och `await` samt konfigurera frontendens lokala miljövariabler i `.env.local`.

Jag körde ESLint och Prettier och kunde därefter genomföra ett lyckat produktionsbygge med `npm run build`. Frontend kunde även startas och sidan öppnas.

Ändringarna committades och pushades till GitHub.

**Commit:** `2fc10c0c9` – `feat: add named mix saving to Java backend`

När jag försökte testa kommunikationen med Java-backenden upptäckte jag däremot att API-anrop returnerade HTTP 409 Conflict med felmeddelandet `Request violates database constraints`. Även anropet `GET /api/users/me` påverkades. Jag kunde inte fastställa den bakomliggande orsaken och planerade att diskutera problemet med Johan.

### Onsdag 2 december – Dokumentation och internetavbrott

Onsdagen började med ett kort digitalt scrum-möte tillsammans med Clara Westberg och Sakarias Erikson. Johan deltog inte, vilket innebar att jag inte kunde ställa mina frågor om autentiseringen och användarhanteringen.

Efter mötet fortsatte jag med dokumentation och arbetet med MixerLab samt felsökningen av autentiseringen.

Klockan 10:15 försvann internetuppkopplingen. Jag kunde därför inte fortsätta felsökningen eller genomföra de planerade testerna.

Dagens effektiva arbetstid blev 45 minuter. De återstående arbetsuppgifterna flyttades fram till nästa arbetsdag.

### Torsdag 3 december – Återställning av UserService och testning

Under torsdagen deltog jag i ett digitalt scrum-möte tillsammans med Johan Hellberg, Clara Westberg och Ellinor Höijer.

Under mötet fick jag ett förtydligande kring behörigheterna för MixerLab. Johan förklarade att en vanlig användare ska kunna spara en mix i databasen, medan funktionerna för att spara, hämta och ändra mixes är tänkta att ingå i betalversionen.

En stor del av dagen gick därefter åt till felsökning efter att jag hade hämtat den senaste versionen från `dev` och mergat den till min feature-branch.

Under mergningen uppstod en konflikt i `UserService`. Efter att ha accepterat den inkommande versionen upptäckte jag att den aktuella filen saknade flera metoder och delar av den tidigare funktionaliteten. En rollback tog dessutom bort delar av mitt tidigare arbete.

Jag jämförde därför olika versioner av `UserService` och återställde funktionaliteten stegvis. Jag återställde bland annat MailerLite-integrationen, kontrollerade användarhanteringen och behöll valideringen av användarens `subject`.

Jag uppdaterade även `normalizeFirstName()` så att tomma värden och e-postadresser inte används som förnamn. Dessutom korrigerade jag ett felmeddelande för saknad e-postadress.

Efter ändringarna körde jag först de riktade MailerLite-testerna:

- 36 tester kördes.
- 0 misslyckade tester.
- 0 fel.
- Resultat: `BUILD SUCCESS`.

Därefter körde jag hela testsviten med `.\mvnw.cmd clean test`:

- 358 tester kördes.
- 0 misslyckade tester.
- 0 fel.
- 0 överhoppade tester.
- Resultat: `BUILD SUCCESS`.

När testerna hade passerat granskade jag ändringarna med `git diff`, skapade en commit och pushade den till GitHub.

**Commit:** `d5191fc9b` – `Fix UserService MailerLite validation tests`

### Fredag 4 december – Stripe, Infisical och Flyway

Fredagen började med ett digitalt scrum-möte. Jag fick information om att ett möte med Nisse var planerat till kl. 13:00 för att diskutera den gångna arbetsveckan. Mötet genomfördes dock inte under den planerade tiden.

Under förmiddagen undersökte jag backendens befintliga utvecklingsmiljö och gick igenom Stripe-integrationen. Jag granskade bland annat `StripeWebhookService.java`, `StripeWebhookController.java` och `StripeProperties.java` för att förstå hur betalningsrelaterade webhook-händelser hanteras.

Jag undersökte även Infisical, som används för att hantera projektets miljövariabler och hemligheter. Jag upptäckte att fel konto användes och loggade därför in med IT-Högskolans konto. Därefter fungerade kommandot `infisical export --env=dev`, vilket bekräftade att jag kunde hämta utvecklingsmiljöns secrets.

Under eftermiddagen fortsatte jag felsökningen av Flyway-migreringarna. Jag upptäckte att två migrationsfiler använde samma versionsnummer, V26. Jag flyttade därför mix-migreringen från V26 till V29 eftersom V27 och V28 redan används.

Efter att Docker-tjänsten byggts om försvann den ursprungliga konflikten med dubbla V26-versioner. Däremot uppstod ett nytt fel: `Migration checksum mismatch for migration version 26`.

Jag jämförde databasens migrationshistorik med migrationsfilerna i min arbetsgren och `origin/dev`. Jag upptäckte att databasens tidigare migrationshistorik inte stämmer överens med migrationsfilerna i den aktuella grenen.

Jag gick även igenom `MixIT.java` och `MixFlywayMigrationIT.java` för att förstå hur mix-funktionaliteten och databasmigreringarna testas.

Den första migrationskonflikten är åtgärdad lokalt, men backendens uppstart blockeras fortfarande av checksummefelet. Jag har inte kört `flyway repair` eller ändrat databasens migrationshistorik.

Avslutningsvis dokumenterade jag veckans arbete och sammanställde instruktioner för hur frontend och backend ska startas inför ett lokalt integrationstest.

## 2. Tekniska kunskaper

Under veckan har jag arbetat med flera delar av projektets teknikstack och fått fördjupad förståelse för hur frontend, backend, databasen och utvecklingsmiljön samverkar.

### Frontend och API-integration

- Skapat en separat API-klient för Java-backendens mixhantering.
- Arbetat med TypeScript-typer och DTO-anpassning mellan frontend och backend.
- Implementerat API-metoder för att hämta, skapa, uppdatera och ta bort mixes.
- Arbetat med React state och formulär för att spara namngivna mixes.
- Återanvänt befintliga React-komponenter, bland annat `Modal.tsx`.
- Arbetat med asynkrona funktioner genom `async` och `await`.
- Använt Auth0 och projektets befintliga autentiserade HTTP-klient.
- Arbetat med lokala miljövariabler i `.env.local`.
- Använt npm, ESLint, Prettier och Vite för att kontrollera, formatera och bygga frontend.

### Java och backend

- Arbetat med `UserService` och dess beroenden.
- Återställt MailerLite-integrationen.
- Arbetat med validering av användaruppgifter.
- Genomfört riktade tester och hela testsviten med Maven Wrapper.
- Fått mer erfarenhet av att felsöka befintlig funktionalitet efter en merge och rollback.
- Undersökt hur Stripe-webhooks hanteras i Spring Boot.
- Gått igenom hur webhook-signaturer verifieras med HMAC-SHA256.

### Databas och utvecklingsmiljö

- Arbetat med Flyway och databasmigreringarnas versionshantering.
- Undersökt hur Flyway använder checksummor för att kontrollera migrationsfiler.
- Jämfört databasens migrationshistorik med migrationsfiler i olika Git-grenar.
- Arbetat med PostgreSQL och Docker Compose.
- Använt Infisical CLI för att hämta miljövariabler och hemligheter.
- Undersökt hur Testcontainers används för att testa databasmigreringar mot PostgreSQL.
- Gått igenom hur frontendens Vite-server och backendens Docker-tjänst startas separat inför lokal integrationstestning.

## 3. Utmaningar och problemlösning

### HTTP 409 Conflict vid användarhantering

När jag försökte testa kommunikationen mellan frontend och Java-backenden upptäckte jag att API-anrop returnerade HTTP 409 Conflict.

Även `GET /api/users/me` påverkades och returnerade felmeddelandet `Request violates database constraints`.

Jag kunde inte fastställa den bakomliggande orsaken under tisdagen och onsdagen. Problemet behöver undersökas vidare tillsammans med projektledaren och genom kontroll av backendens användarhantering och databasrelationer.

### Internetavbrott

På onsdagen försvann internetuppkopplingen kl. 10:15. Det gjorde att jag inte kunde fortsätta felsökningen eller genomföra de planerade testerna.

Arbetet fick därför pausas och de återstående uppgifterna flyttades fram.

### Merge-konflikt och återställning av UserService

Efter mergningen från `dev` upptäckte jag att `UserService` saknade flera metoder och delar av tidigare funktionalitet. En rollback tog även bort delar av mitt eget arbete.

Jag löste detta genom att jämföra olika versioner av filen och stegvis återställa funktionaliteten.

Jag återställde MailerLite-integrationen, kontrollerade användarhanteringen och korrigerade problem med valideringen av förnamn och felmeddelandet för saknad e-postadress.

Efter ändringarna passerade samtliga 36 riktade tester och hela testsviten med 358 tester. Arbetet committades och pushades till GitHub.

### Felaktigt Infisical-konto

Infisical använde en tidigare sparad profil med fel konto. Jag loggade ut och genomförde en ny inloggning med IT-Högskolans konto.

Efter detta fungerade `infisical export --env=dev`, vilket bekräftade att åtkomsten till utvecklingsmiljön fungerade.

### Dubbla Flyway-versioner och checksummefel

Under fredagen upptäckte jag att två migrationsfiler använde versionsnummer V26.

Jag flyttade `V26__create_mixes_tables.sql` till `V29__create_mixes_tables.sql`. Efter ombyggnad av Docker-tjänsten försvann konflikten med dubbla versionsnummer.

Därefter upptäckte jag ett checksummefel för migration 26. Undersökningen visade att databasens migrationshistorik skiljer sig från migrationsfilerna i den aktuella arbetsgrenen.

Jag har identifierat problemet, men någon slutlig lösning är ännu inte genomförd. Jag har inte kört `flyway repair` eller ändrat databasens migrationshistorik.

### Integrationstester för Mix

Jag granskade `MixIT.java` och `MixFlywayMigrationIT.java` för att förstå hur mix-funktionaliteten och databasmigreringarna testas.

Eftersom mix-migreringen har flyttats från V26 till V29 behöver testets antaganden om migrationsversionen kontrolleras. Inga ändringar i testet har ännu genomförts.

## 4. Personlig utveckling

Under veckan har jag fått arbeta mer självständigt med både frontend och backend. Jag har behövt undersöka befintlig kod, förstå hur olika delar av systemet hänger ihop och anpassa nya funktioner efter projektets befintliga struktur.

Jag har utvecklat min förmåga att felsöka genom att jämföra olika versioner av kod och identifiera vilka delar av funktionaliteten som behöver återställas efter en merge.

Torsdagens arbete gav mig särskilt värdefull erfarenhet av att återställa en serviceklass stegvis och därefter verifiera ändringarna med både riktade tester och hela testsviten.

Jag har även fått bättre förståelse för hur viktigt det är att kontrollera migrationshistorik och versionsnummer innan databasmigreringar körs mot en befintlig databas.

Arbetet med Infisical, Docker och Stripe har också gett mig en bredare förståelse för hur ett större projekt hanterar miljövariabler, hemligheter och externa tjänster.

Jag har dessutom fortsatt att dokumentera mitt arbete och använda Git och GitHub för att spara och publicera genomförda ändringar.

## 5. Reflektion och nästa vecka

Veckan har innehållit både framsteg och tekniska problem.

Jag kom vidare med frontendintegreringen av MixerLab genom att skapa en separat API-klient och implementera en första version av sparfunktionen. Jag kunde även bygga och starta frontend.

Samtidigt upptäckte jag problem med användarhanteringen och HTTP 409 Conflict, vilket gjorde att jag inte kunde verifiera att sparfunktionen fungerar hela vägen mot databasen.

Torsdagen blev en viktig dag eftersom jag lyckades återställa funktionaliteten i `UserService` efter problemen med mergningen från `dev`. Att samtliga 358 tester passerade gav en tydlig bekräftelse på att återställningen fungerade enligt de befintliga testerna.

Fredagens arbete gav mig bättre förståelse för backendens utvecklingsmiljö och Flyway. Jag lyckades åtgärda den lokala konflikten med dubbla migrationsversioner, men checksummefelet behöver fortfarande lösas innan backend kan starta korrekt.

En viktig lärdom från veckan är att inte bara fokusera på den nya funktionaliteten, utan även kontrollera att befintliga delar av systemet fortsätter fungera efter ändringar och mergningar.

### Fokus inför nästa vecka

- Fortsätta undersöka Flyways checksummefel för migration 26.
- Jämföra databasens migrationshistorik med migrationsfilerna i den aktuella arbetsgrenen och `origin/dev`.
- Bestämma en säker lösning för migrationsordningen utan att skriva över eller förlora befintlig information.
- Kontrollera och vid behov anpassa `MixFlywayMigrationIT.java` efter att mix-migreringen flyttats till V29.
- Få Java-backenden att starta korrekt i Docker.
- Fortsätta felsöka HTTP 409 Conflict och användarhanteringen.
- Testa kommunikationen mellan frontend och Java-backenden när backend fungerar.
- Verifiera att en vanlig användare kan spara en mix enligt projektets krav.
- Fortsätta utveckla funktionerna för att hämta och återställa sparade mixes.
- Kontrollera och hantera eventuella kvarstående Git-konflikter.

**Sammanfattningsvis** har veckan inneburit framsteg inom frontendintegreringen av MixerLab, återställning av backendfunktionalitet och felsökning av utvecklingsmiljön. Jag har implementerat en första version av sparfunktionen och fått samtliga 358 tester för projektet att passera efter återställningen av `UserService`. Samtidigt återstår problem med autentiseringen och Flyways migrationshistorik innan jag kan verifiera hela databasintegrationen. Nästa vecka blir därför fokus att lösa dessa problem och fortsätta arbetet med att få MixerLabs sparfunktion att fungera tillsammans med Java-backenden.

--

# Veckologgbok – LIA

**Vecka:** 50  
**Datum:** 7–11 december 2026  
**Arbetsplats:** Chain Of Sounds

## 1. Sammanfattning av veckan

Veckan har framför allt handlat om att färdigställa och verifiera databaspersistensen för MixerLab i Java-backenden samt att utveckla frontendens funktioner för att skapa, hämta, uppdatera och ta bort sparade mixar.

Under veckan har jag arbetat med både backend och frontend. Jag har bland annat löst problem med Flyway-migrationerna, återställt den lokala PostgreSQL-databasen, förbättrat säkerheten för Mixer-endpointsen och utvecklat en separat sida för sparade mixar.

### Måndag 7 december – Databasåterställning, Flyway och säkerhet

Veckan började med ett Daily Scrum- och sprintplaneringsmöte tillsammans med teamet. Vi gick igenom föregående veckas arbete och planerade veckans arbetsuppgifter.

Huvuddelen av dagen ägnades åt att lösa Flyway-problemet som hindrade Java-backenden från att starta. Den lokala PostgreSQL-databasen hade en äldre migrationshistorik som inte längre stämde överens med projektets aktuella migrationsordning.

Efter att ha säkerställt att en fungerande databasbackup fanns beslutade jag att återställa den lokala databasen. Jag tog bort den gamla Docker-volymen och skapade en ny PostgreSQL-databas.

Efter återställningen kunde Flyway validera samtliga 29 migrationer och databasschemat var uppdaterat till version 29. Jag kontrollerade även att tabellerna `mixes` och `mix_tracks` hade skapats med rätt kolumner och relationer.

Därefter körde jag integrationstesterna:

- `MixFlywayMigrationIT`: 1 test godkänt.
- `MixIT`: 9 tester godkända.
- Maven avslutades med `BUILD SUCCESS`.

Jag gick även igenom de centrala Java-klasserna för MixerLab och granskade Spring Security-konfigurationen. Under granskningen upptäckte jag att utvecklingsprofilen tillät samtliga GET-anrop utan autentisering.

Jag ändrade därför `SecurityConfigDev.java` så att alla Mixer-endpoints kräver autentisering med JWT.

Ändringen committades och pushades till GitHub.

**Commit:** `e69e74061` – `Secure mixer endpoints in dev profile`

Vid dagens sista omstart uppstod dock ett nytt problem där Flyway hittade två migrationsfiler med versionsnummer 26. Detta behövde undersökas vidare.

### Tisdag 8 december – Flyway-migrationer och första frontendtestet

Under tisdagen fortsatte jag felsökningen av de dubbla Flyway-migrationerna.

Undersökningen visade att den gamla filen `V26__create_mixes_tables.sql` fortfarande fanns kvar i arbetskatalogen och Git, trots att den avsedda namnändringen till V29 redan hade gjorts.

Jag tog bort den gamla V26-filen och säkerställde att Git registrerade ändringen som en namnändring:

`V26__create_mixes_tables.sql` → `V29__create_mixes_tables.sql`

Därefter byggde jag om projektet från grunden med Maven och kontrollerade innehållet i den färdiga JAR-filen.

**Testresultat:**

- 358 tester kördes.
- 0 misslyckade tester.
- 0 fel.
- 0 överhoppade tester.
- Maven avslutades med `BUILD SUCCESS`.

Efter detta byggdes Docker-imagen om och backend startades via Infisical. Flyway validerade samtliga 29 migrationer och Spring Boot startade korrekt.

Jag skapade även en ny säkerhetskopia av PostgreSQL-databasen och verifierade den med `pg_restore --list`.

Under eftermiddagen startade jag frontendmiljön och testade MixerLabs sparfunktion mot Java-backenden. Jag kunde spara en namngiven mix med backtrack-ID och EQ-värden.

När jag försökte öppna sidan `/mixes` visades däremot en 404-sida. Jag började därför undersöka frontendens routingstruktur för att hitta orsaken.

Dagens ändringar i `MixerLab.tsx` committades och pushades till GitHub.

**Commit:** `cc8ef33f2` – `Add database persistence for MixerLab mixes`

### Onsdag 9 december – Utveckling av sidan för sparade mixar

Onsdagen började med ett Daily Stand-up-möte tillsammans med mina kurskamrater från IT-Högskolan.

Efter att ha startat utvecklingsmiljön fortsatte jag undersöka varför `/mixes` visade 404. Jag konstaterade att det saknades både en frontend-sida och en route för att visa sparade mixar.

Jag beslutade därför att skapa en separat sida för att visa användarens sparade mixar.

Arbetet omfattade bland annat:

- Skapa `src/hooks/useSavedMixes.ts` för att hantera hämtning av sparade mixar.
- Använda `useApiClient()` och `api.mixes.getMixes()` för kommunikationen med backend.
- Hantera laddningsstatus, fel och möjligheten att försöka hämta mixarna igen.
- Skapa sidkomponenten `src/pages/Mixes.tsx`.
- Lägga till en route för `/mixes` i `mixerLabRoutes.tsx`.
- Skapa komponenten `SavedMixesList.tsx` för att visa sparade mixar.
- Skapa och anpassa CSS för listan och sidan.

Jag testade därefter GET-anropet i webbläsarens Network-flik.

Backend returnerade två sparade mixar med information om ID, namn, backtrack, EQ-inställningar och sparade spår. Båda mixarna visades korrekt på sidan och webbläsarens Console visade inga fel.

Jag körde även `npm run build`. Bygget genomfördes utan kompileringsfel, även om Vite visade en varning om en JavaScript-fil som var större än 500 kB efter minifiering.

Dagens ändringar delades upp i flera commits och pushades till GitHub:

- `8d49761a5` – `Add useSavedMixes hook scaffold`
- `b348b242a` – `Add saved mixes loading hook`
- `c35b2a904` – `Add saved mixes page and route`
- `537874427` – `Add saved mixes list component and styling`

### Torsdag 10 december – Implementering av DELETE och PUT

Torsdagen började med ett Daily Sprint/Scrum-möte tillsammans med Nisse Palm, Johan Hellberg och övriga deltagare. Under mötet tog jag upp frågan om var funktionen för att hämta sparade mixar ska placeras i MixerLab.

Under förmiddagen undersökte jag den befintliga frontendstrukturen och möjligheten att hantera sparade mixar direkt från MixerLab.

Efter en omstart av datorn behövde jag återställa utvecklingsmiljön. Jag upptäckte att Docker Compose inte fick tillgång till projektets miljövariabler från Infisical.

Problemet löstes genom att starta Docker Compose via:

`infisical run -- docker compose up -d`

Därefter startade backend och databaser korrekt.

Under eftermiddagen prioriterade jag att färdigställa DELETE och PUT på sidan `/mixes`.

**DELETE – Ta bort sparade mixar**

Jag kompletterade `useSavedMixes.ts` med funktionen `deleteMix` och kopplade den till backendens DELETE-endpoint.

Jag lade även till en Delete-knapp för varje sparad mix och såg till att listan uppdateras efter en lyckad borttagning.

Testerna visade att rätt mix togs bort från databasen och försvann från listan.

**PUT – Uppdatera sparade mixar**

Jag implementerade ett redigeringsflöde där användaren kan välja en sparad mix på `/mixes` och öppna den i MixerLab.

Arbetet omfattade bland annat:

- Lägga till en `onEdit`-callback i `SavedMixesList.tsx`.
- Använda `useNavigate` och `useLocation` från React Router.
- Skicka den valda mixen till MixerLab via navigation state.
- Lägga till `editingMixId` för att identifiera vilken mix som redigeras.
- Skapa `mapMixEqToEqValues()` för att konvertera backendens EQ-struktur till frontendens format.
- Återställa mixens namn, backtrack, EQ-inställningar och sparade spår.
- Anpassa sparfunktionen så att den använder POST för nya mixar och PUT för befintliga mixar.

Under testningen upptäckte jag att mixens namn tömdes när sparfönstret öppnades vid redigering. Jag korrigerade detta så att namnet endast återställs när en ny mix skapas.

Därefter testade jag att ändra namn, EQ-inställningar, backtrack och spår. Ändringarna sparades korrekt och kunde återställas när mixen öppnades igen.

Dagens ändringar committades och pushades framgångsrikt till GitHub.

**Commit:** `6d53ff8c6` – `Implement saved mixes update and delete functionality`

### Fredag 11 december – CRUD-verifiering och navigering

Fredagen ägnades åt att verifiera att MixerLabs databasintegration fungerar och att de olika CRUD-funktionerna kan användas tillsammans med Java-backenden.

Jag startade utvecklingsmiljön med Infisical och Docker Compose och kontrollerade att backend, databaser och frontend var igång.

Därefter genomförde jag tester av samtliga CRUD-funktioner:

**POST – Skapa en mix**

- API:t returnerade `201 Created`.
- En ny mix med namnet `Test5_All_the_things_big_band` skapades.
- Mixen fick ID 4.

**GET – Hämta sparade mixar**

- API:t returnerade tre sparade mixar.
- Jag öppnade mix med ID 4 i MixerLab.
- Mixens namn, backtrack, EQ-inställningar och valda spår återställdes korrekt.

**PUT – Uppdatera en mix**

- Jag ändrade `highFrequency` från 100 till 94.
- API:t returnerade `200 OK`.
- En efterföljande GET-förfrågan bekräftade att värdet 94 hade sparats.

**DELETE – Ta bort en mix**

- API:t returnerade `204 No Content`.
- Jag kontrollerade att mixen hade försvunnit från frontendens lista.

Jag verifierade även användarendpointen `/api/users/me`. GET och OPTIONS-anropen returnerade `200 OK`, vilket bekräftade att den testade kommunikationen och CORS fungerade.

Ett direktanrop till `/mixes` utan JWT returnerade `401 Unauthorized`. Detta var förväntat eftersom Mixer-endpointsen kräver autentisering.

Jag gick även igenom de fem acceptanskriterierna i Trello. Samtliga fem bedömdes vara uppfyllda utifrån den genomförda verifieringen. De första fyra markerades som klara, medan det femte ännu inte hade markerats som klart i Trello.

Under dagen fortsatte jag också arbetet med navigeringen mellan MixerLab och sidan `/mixes`.

Jag flyttade länken för att öppna sparade mixar till `MixerLab.tsx`-komponenten och lade till en separat navigeringslänk tillbaka till MixerLab från sidan `/mixes`.

Navigeringen testades och fungerade.

Ändringarna committades och pushades framgångsrikt till GitHub.

**Commit:** `6909b131c` – `Fix navigation between MixerLab and Mixes`

## 2. Tekniska kunskaper

Under veckan har jag arbetat med och fördjupat mina kunskaper inom flera delar av projektets teknikstack.

### Java och backend

- Java och Spring Boot.
- Spring Data JPA och Hibernate.
- Spring Security och OAuth2 Resource Server.
- JWT-autentisering.
- REST API och CRUD-operationer.
- DTO-klasser, entiteter, repositories, services och controllers.
- Maven och Maven Wrapper.
- JUnit 5 och Mockito.
- Testcontainers och integrationstester.

### Databas och utvecklingsmiljö

- PostgreSQL 16.
- Flyway och databasmigrationer.
- SQL och databastabeller.
- Foreign keys och databasrelationer.
- Docker och Docker Compose.
- Infisical CLI.
- Databassäkerhetskopiering med `pg_dump`.
- Verifiering av säkerhetskopior med `pg_restore`.

### Frontend och API-integration

- React och TypeScript.
- React Hooks, bland annat `useState`, `useEffect` och `useCallback`.
- React Router, `useNavigate` och `useLocation`.
- Vite och npm.
- REST API-kommunikation.
- HTTP-metoderna GET, POST, PUT och DELETE.
- Navigation state.
- Hantering av laddningsstatus och fel i React.
- Konvertering mellan frontendens och backendens datatyper.
- CSS och responsiv layout.
- Webbläsarens Developer Tools, Network och Console.

### Versionshantering och planering

- Git och GitHub.
- Feature-branches.
- Commits och push.
- Git-hantering av filnamnsändringar.
- Trello och acceptanskriterier.

## 3. Utmaningar och problemlösning

### Flyway-migrationer och databasens migrationshistorik

En av veckans största utmaningar var att lösa problemen med Flyway.

Den lokala databasen hade en äldre migrationshistorik som inte stämde överens med projektets aktuella migrationsfiler. Det uppstod först ett checksummefel och därefter en konflikt med två migrationsfiler som använde versionsnummer 26.

**Lösning:**

Jag säkerställde först att en databasbackup fanns och återställde därefter den lokala PostgreSQL-databasen.

Jag upptäckte sedan att den gamla mixmigrationen fortfarande fanns kvar i arbetskatalogen och Git. Jag tog bort den gamla V26-filen och säkerställde att namnändringen till V29 registrerades korrekt.

Efter en ren Maven-byggning kunde Flyway validera samtliga 29 migrationer och backend startade korrekt.

### Problem med miljövariabler och Infisical

Vid uppstart av backend saknades vissa miljövariabler. Vid ett senare tillfälle startade inte databaskontainern korrekt efter en omstart av datorn.

**Lösning:**

Jag undersökte hur projektet använder Infisical för att tillhandahålla miljövariabler och secrets.

Genom att starta Docker Compose via `infisical run -- docker compose up -d` kunde containrarna starta med rätt konfiguration.

### Säkerhet för Mixer-endpointsen

Vid granskningen av `SecurityConfigDev.java` upptäckte jag att den generella GET-regeln tillät anrop utan autentisering.

Det innebar att även användarspecifika Mixer-endpoints kunde nås utan JWT.

**Lösning:**

Jag lade till en mer specifik regel för `/mixes/**` som kräver autentisering. Regeln placerades före den generella GET-regeln.

Ändringen committades och pushades till GitHub.

### 404 på sidan för sparade mixar

När jag försökte öppna `/mixes` visades en 404-sida.

Undersökningen visade att frontend saknade både en sida och en route för att visa sparade mixar.

**Lösning:**

Jag skapade `Mixes.tsx`, lade till en route i `mixerLabRoutes.tsx` och byggde upp `useSavedMixes.ts` samt `SavedMixesList.tsx`.

Efter ändringarna kunde sidan öppnas och hämta sparade mixar från backend.

### Olika datatyper för EQ-inställningar

Frontendens `EQValues` och backendens `MixEq` har olika strukturer.

**Lösning:**

Jag skapade `mapMixEqToEqValues()` för att konvertera backendens data till frontendens format vid inläsning av en sparad mix.

Detta kompletterar den befintliga konverteringsfunktionen som används när mixar sparas.

### Mixens namn tömdes vid redigering

Vid testning av PUT upptäckte jag att mixens namn tömdes när sparfönstret öppnades för en befintlig mix.

**Lösning:**

Jag ändrade `handleSaveMix()` så att namnet endast återställs när användaren skapar en ny mix. Vid redigering behålls det befintliga namnet.

Efter korrigeringen kunde jag ändra och spara mixens namn tillsammans med övriga inställningar.

### Navigering mellan MixerLab och sparade mixar

Under arbetet upptäckte jag att en navigeringslänk inte gick att klicka på som förväntat.

**Lösning:**

Jag flyttade länken till en annan del av MixerLab-komponenten och lade till en separat navigeringslänk på sidan `/mixes` för att komma tillbaka till MixerLab.

Efter ändringarna testades navigeringen och fungerade.

## 4. Personlig utveckling

Den här veckan har jag fått arbeta mer självständigt med att integrera frontend och backend i ett befintligt projekt.

Jag har fått större förståelse för hur olika delar av en fullstack-applikation samverkar, från React-komponenter och API-klienter till Java-backend, autentisering och PostgreSQL.

Arbetet med Flyway har gett mig mer erfarenhet av databasmigrationer, migrationshistorik och hur viktigt det är att hantera versionsändringar korrekt.

Jag har även fått arbeta mer med säkerhet genom att granska Spring Security och se till att användarspecifika API-endpoints kräver autentisering.

Under frontendutvecklingen har jag fått mer praktisk erfarenhet av React Hooks, React Router och hur data kan skickas mellan sidor. Jag har även fått en bättre förståelse för hur man separerar datahämtning, tillståndshantering och presentation i olika komponenter.

En annan viktig erfarenhet har varit att testa funktionalitet på flera nivåer. Jag har både kontrollerat API-svar, verifierat databasuppdateringar och testat att informationen återställs korrekt i frontend.

Jag har också fortsatt utveckla mitt arbetssätt med Git genom att dela upp ändringar i separata commits och kontrollera vilka filer som ska inkluderas innan jag pushar till GitHub.

## 5. Reflektion och nästa vecka

Vecka 50 har varit en produktiv vecka med flera viktiga framsteg i arbetet med MixerLabs databaspersistens.

En av de viktigaste milstolparna var att lösa problemen med Flyway och få Java-backenden att starta korrekt igen. Efter att migrationskonflikten hade åtgärdats kunde jag verifiera att samtliga 29 migrationer fungerade och att integrationstesterna passerade.

Jag kunde därefter fortsätta med frontendintegrationen. Under veckan utvecklade jag en separat sida för sparade mixar och implementerade funktionalitet för att hämta, uppdatera och ta bort mixar.

En viktig del var att få redigeringsflödet att fungera. Användaren kan välja en sparad mix, öppna den i MixerLab, ändra dess inställningar och spara ändringarna till databasen.

Fredagens tester blev en viktig verifiering av arbetet. Jag kunde testa samtliga CRUD-operationer och kontrollera att informationen sparades och återställdes korrekt. Jag verifierade även autentisering och CORS för de testade endpointsen.

Navigeringen mellan MixerLab och sidan med sparade mixar justerades också och fungerade efter ändringarna.

Samtliga fem acceptanskriterier i Trello bedömdes vara uppfyllda, men det femte kriteriet hade ännu inte markerats som klart i Trello.

### Fokus inför nästa vecka

Under nästa vecka planerar jag att:

- Fortsätta förbättra användargränssnittet för hantering av sparade mixar.
- Undersöka möjligheten att visa och hantera sparade mixar direkt i MixerLab utan att behöva lämna sidan.
- Gå igenom Johans designförslag för hur sparade mixar ska presenteras i MixerLab.
- Undersöka hur en modal eller liknande komponent kan användas för att visa sparade mixar.
- Implementera möjligheten att välja och ladda en sparad mix direkt från MixerLab.
- Undersöka hur DELETE kan utföras direkt från MixerLab.
- Säkerställa att befintlig redigeringsfunktion och PUT fortsätter fungera med det nya användarflödet.
- Fortsätta testa och verifiera funktionerna i frontend och backend.
- Uppdatera Trello när det femte acceptanskriteriet har markerats som klart.

**Sammanfattningsvis** har vecka 50 inneburit stora framsteg i arbetet med MixerLabs databaspersistens. Jag har löst Flyway-problemen, förbättrat autentiseringen, utvecklat frontendens sida för sparade mixar och implementerat funktionalitet för att skapa, hämta, uppdatera och ta bort mixar. CRUD-funktionerna har verifierats mot Java-backenden och navigeringen mellan sidorna fungerar. Nästa steg blir att förbättra användarupplevelsen genom att flytta hanteringen av sparade mixar närmare själva MixerLab-gränssnittet.

--

# Veckovis LIA-loggbok

**Vecka:** 51  
**Datum:** 14–18 december 2026  
**Arbetsplats:** Chain Of Sounds

## 1. Sammanfattning av veckan

Veckan har framför allt handlat om att fortsätta förbättra användargränssnittet för MixerLabs databaspersistens. Arbetet har fokuserat på att anpassa Save Mix- och Load Mixes-funktionerna efter Johans designförslag samt att färdigställa och testa de nya gränssnitten.

Under veckan har jag även arbetat med databasens tidsstämplar för sparade mixar, hanterat Git-brancher och pull requests samt gått igenom den ursprungliga user storyn och dess acceptanskriterier.

### Måndag 14 december – Återställning av feature-branch och MixerLab

Veckan började med ett videomöte tillsammans med Johan Hellberg, Nikola och Sakarias. Under mötet visade Johan ett förslag på hur MixerLabs gränssnitt skulle kunna förbättras.

Efter mötet fortsatte jag arbetet med att återställa min feature-branch efter att den tidigare Pull Requesten hade återställts genom en revert av PR #265.

Jag genomförde en Git-revert och skapade commit:

**Commit:** `54a4b2897`

Därefter återställde jag tidigare sparade lokala ändringar och fortsatte arbetet med MixerLab.

Jag flyttade knappen för sparade mixar från den övre delen av gränssnittet till den nedre knappraden och ändrade benämningen till Load mixes. Jag kopplade även funktionen till hämtningen av sparade mixar från Java-backenden.

Ändringarna testades och pushades till GitHub.

### Tisdag 15 december – Utvecklingsmiljö och gränssnittsjusteringar

Tisdagen började med ett möte tillsammans med Johan Hellberg, Nikola och Sakarias. Under mötet diskuterade vi bland annat testning av Stripe och hur testkort kan användas.

Därefter arbetade jag med att starta utvecklingsmiljön och lösa problem med Infisical och Docker.

Jag stötte bland annat på problem med Infisical-profilen och en portkonflikt där Grafana använde port 3000. Jag upptäckte även att miljövariabeln `VITE_IDENTITY_AUDIENCE` saknades.

Efter felsökning kunde jag logga in i Infisical, kontrollera rätt profil och starta Docker Compose. Jag byggde även om frontend efter att miljövariablerna hade korrigerats.

Under dagen fortsatte jag med användargränssnittet för MixerLab. Jag tog bort länken för sparade mixar från den övre navigeringen, anpassade Load mixes för mobilvyn och justerade färgerna på knapparna och bakgrunden i Save Mix-modalens gränssnitt.

Ändringarna committades och pushades till GitHub.

**Commit:** `baecf3dc7`

### Onsdag 16 december – Tidsstämplar och databasverifiering

Onsdagen ägnades åt fortsatt utveckling av backendens databashantering för sparade mixar.

Jag deltog i ett möte med Johan Hellberg och Sakarias där vi bland annat diskuterade Stripe-testning och den fortsatta utvecklingen av MixerLab.

Jag fortsatte därefter med att implementera tidsstämplar för sparade mixar. Syftet var att kunna registrera när en mix skapades och när den senast uppdaterades.

Arbetet omfattade:

- Skapa Flyway-migrationen `V30__add_mix_timestamps.sql`.
- Lägga till kolumnerna `created_at` och `updated_at` i tabellen `mixes`.
- Uppdatera Java-entiteten `Mix` med `@CreationTimestamp` och `@UpdateTimestamp`.
- Använda `Instant` för tidsvärdena.
- Uppdatera `MixResponseDto` med `createdAt` och `updatedAt`.
- Anpassa `MixService` för att hantera de nya fälten.
- Uppdatera frontendens TypeScript-typ `MixResponse`.
- Anpassa berörda tester i `MixControllerTest`.

Jag körde därefter Maven-kompilering och hela testsviten.

**Testresultat:**
- 358 tester kördes.
- 0 misslyckade tester.
- 0 fel.
- 0 överhoppade tester.
- Resultat: `BUILD SUCCESS`.

Jag byggde även om Docker-imagen och kontrollerade att Flyway-migrationen hade applicerats korrekt. Med hjälp av PostgreSQL kontrollerade jag att tabellen `mixes` innehöll de nya kolumnerna med rätt datatyper och standardvärden.

Ändringarna committades och pushades till GitHub.

**Commit:** `dd5599f2c`

### Torsdag 17 december – Save Mix och Load Mixes

Torsdagen började med ett videomöte tillsammans med Johan Hellberg, Ellinor, Nikola och Sakarias.

Under mötet visade Johan designförslag för Save Mix och Load Mixes. Vi gick igenom hur användaren ska kunna spara, öppna och ta bort mixar direkt från MixerLab.

Efter mötet fortsatte jag med att implementera designförslagen.

**Load Mixes**

Jag arbetade med att förbättra listan över sparade mixar. Bland annat lade jag till:

- Bekräftelse vid borttagning med alternativen Keep it och Delete mix.
- Visning av när en mix sparades.
- Funktionen Open i stället för Edit.
- Markering av vilken mix som är öppen.
- Ett tomt läge när användaren inte har några sparade mixar.

Ändringarna committades och pushades.

**Commit:** `0e812c1f8` – `Improve Load Mixes UI`

**Save Mix**

Jag fortsatte därefter med att förbättra Save Mix-modalens utseende och funktionalitet.

Arbetet omfattade bland annat:

- Ändra rubriken till Save this mix.
- Lägga till en förklarande text om vad som sparas.
- Förbättra hanteringen av dubbletter.
- Visa en varning direkt i modalen när ett mixnamn redan används.
- Lägga till alternativen Replace it och Save as new.
- Anpassa knapparna för att spara eller avbryta.
- Förbättra notifieringen efter en lyckad sparning med länken See all mixes.

Ändringarna committades och pushades.

**Commit:** `2677d87c7` – `Improve Save Mix UI`

### Fredag 18 december – Slutjusteringar, testning och code review

Fredagen började med ett videomöte tillsammans med Johan Hellberg, Ellinor och Sakarias.

Därefter fortsatte jag arbetet med att färdigställa Save Mix- och Load Mixes-gränssnitten.

Jag arbetade bland annat med:

- Anpassning av scrollbar för listan med sparade mixar.
- Responsivitet för mindre skärmar.
- Förbättringar av tomläget och felvyn.
- Slutjusteringar av bekräftelsen vid borttagning.
- Förbättringar av modalernas CSS och layout.

Jag testade därefter funktionerna i webbläsaren. Save Mix, hantering av dubbletter, notifieringar, Load Mixes, öppning av sparade mixar och borttagning fungerade vid testningen.

Jag körde även `npm run build`. Bygget genomfördes utan kompileringsfel. Vite visade däremot en varning om att vissa JavaScript-filer är större än 500 kB efter minifiering.

Innan commit granskade jag ändringarna med `git diff` och kontrollerade vilka filer som skulle inkluderas. Jag såg till att endast de fyra avsedda UI-filerna lades till och att den genererade filen `sitemap.xml` inte inkluderades.

Ändringarna committades och pushades till GitHub.

**Commit:** `e562c9cf6` – `Improve MixerLab save and load modals`

Mot slutet av dagen gick jag återigen igenom den ursprungliga user storyn och acceptanskriterierna för MixerLab. Jag ville säkerställa att arbetet fortfarande följer uppgiftens ursprungliga mål och inte enbart fokuserar på CRUD-funktionerna.

Jag hade även begärt en code review av arbetet med CRUD-funktionaliteten. Granskningen är ännu inte genomförd och jag väntar på återkoppling.

Dagen avslutades med att dokumentera veckans arbete inför julledigheten under vecka 52 och 53.

## 2. Tekniska kunskaper

Under veckan har jag arbetat med och fördjupat mina kunskaper inom flera delar av projektets teknikstack.

### Java och backend

- Java och Spring Boot.
- Spring Data JPA och Hibernate.
- Java-entiteter och DTO-klasser.
- `Instant` för tidsstämplar.
- Hibernate-annoteringarna `@CreationTimestamp` och `@UpdateTimestamp`.
- Maven Wrapper.
- JUnit 5 och Mockito.
- Backendtester och verifiering av API-funktionalitet.

### Databas och utvecklingsmiljö

- PostgreSQL.
- Flyway och databasmigrationer.
- SQL och ändringar av befintliga databastabeller.
- `TIMESTAMP WITH TIME ZONE`.
- Docker och Docker Compose.
- Infisical CLI.
- Kontroll av databasschema med PostgreSQL.

### Frontend och användargränssnitt

- React och TypeScript.
- React-komponenter och state-hantering.
- CSS och responsiv design.
- Modalhantering.
- Hantering av sparade mixar.
- Bekräftelseflöden vid borttagning.
- Felhantering och tomlägen.
- Vite och npm.
- Webbläsartestning.

### Versionshantering och samarbete

- Git och GitHub.
- Feature-branches.
- Git revert och återställning av tidigare ändringar.
- Commits och push.
- Pull Requests.
- Code review.
- Granskning av ändringar med `git diff`.

## 3. Utmaningar och problemlösning

### Återställning av feature-branch

Efter att den tidigare Pull Requesten hade återställts behövde jag återställa min feature-branch och tidigare lokala ändringar.

**Lösning:**

Jag genomförde en Git-revert och återställde därefter tidigare sparade ändringar. Jag kontrollerade branchens status och fortsatte arbetet från den återställda versionen.

### Problem med Infisical och Docker

Vid uppstart av utvecklingsmiljön stötte jag på problem med Infisical-profilen, en portkonflikt med Grafana och en saknad frontendmiljövariabel.

**Lösning:**

Jag loggade in i Infisical, kontrollerade rätt profil och löste portkonflikten. Jag kompletterade även frontendens miljökonfiguration med `VITE_IDENTITY_AUDIENCE` och byggde om frontend.

### Implementering av tidsstämplar

En del av arbetet var att lägga till information om när en mix skapades och senast uppdaterades.

**Lösning:**

Jag skapade Flyway-migrationen V30 och uppdaterade Java-entiteten, DTO-klasserna, servicen och frontendens TypeScript-typer.

Jag verifierade ändringarna genom att köra hela testsviten och kontrollera databasschemat efter migrationen.

Det är ännu inte verifierat separat att `updated_at` ändras vid varje uppdatering av en mix.

### Anpassning av Save Mix och Load Mixes

En utmaning var att anpassa de befintliga funktionerna efter Johans designförslag utan att påverka den bakomliggande funktionaliteten.

**Lösning:**

Jag arbetade stegvis med React-komponenterna och CSS-filerna. Jag behöll befintliga funktioner för att spara, öppna, uppdatera och ta bort mixar samtidigt som användargränssnittet byggdes om.

Jag testade därefter funktionerna i webbläsaren och kontrollerade att bygget fungerade.

### Hantering av dubbletter och borttagning

Användaren behöver kunna hantera mixar med samma namn och kunna ångra ett borttagningsbeslut innan mixen tas bort.

**Lösning:**

Jag lade till en tydligare hantering av dubbletter med alternativen Replace it och Save as new. För borttagning implementerade jag en bekräftelse med Keep it och Delete mix.

## 4. Personlig utveckling

Under veckan har jag fått arbeta mer med att förbättra användarupplevelsen i en befintlig applikation.

Jag har fått större förståelse för hur viktigt det är att inte bara utveckla funktionalitet som fungerar tekniskt, utan även se till att användaren förstår hur funktionerna ska användas.

Arbetet med Save Mix och Load Mixes har gett mig mer praktisk erfarenhet av att anpassa React-komponenter och CSS efter designförslag. Jag har även fått arbeta med responsivitet och olika tillstånd i användargränssnittet, exempelvis tomlägen, felmeddelanden och bekräftelseflöden.

Genom arbetet med tidsstämplar har jag också fått mer erfarenhet av hur information kan hanteras genom hela applikationen, från databasmigration och Java-entitet till DTO och frontendens TypeScript-typer.

Jag har även utvecklat mitt arbetssätt kring Git genom att återställa en feature-branch, granska ändringar innan commit och säkerställa att endast avsedda filer inkluderas.

En annan viktig erfarenhet har varit att gå tillbaka till den ursprungliga user storyn och kontrollera att implementationen fortfarande uppfyller uppgiftens övergripande mål.

## 5. Reflektion och nästa vecka

Vecka 51 har varit en produktiv vecka där jag har kunnat färdigställa flera förbättringar av MixerLabs användargränssnitt.

En viktig del av veckan var att anpassa Save Mix och Load Mixes efter Johans designförslag. Jag har arbetat med både funktionalitet och presentation och kunde testa de nya gränssnitten i webbläsaren.

Jag har även genomfört backendändringar för att spara tidsstämplar på mixar. Maven-testsviten passerade med 358 godkända tester och Flyway-migrationen applicerades korrekt i databasen.

Under fredagen kunde jag färdigställa och pusha de sista UI-ändringarna. Jag har även gått igenom den ursprungliga user storyn för att säkerställa att jag fortfarande arbetar mot rätt mål.

En viktig sak som återstår är code review av CRUD-implementationen. Jag har begärt en granskning men har ännu inte fått någon återkoppling. Därför betraktar jag inte arbetet som formellt granskat eller godkänt.

Jag har också identifierat att vissa delar behöver verifieras ytterligare, bland annat att `updated_at` uppdateras när en mix ändras.

### Fokus inför nästa arbetsperiod

Efter julledigheten planerar jag att:

- Följa upp den begärda code reviewn av CRUD-implementationen.
- Gå igenom och åtgärda eventuella synpunkter från kodgranskningen.
- Fortsätta kontrollera att implementationen uppfyller den ursprungliga user storyn och samtliga acceptanskriterier.
- Verifiera att `updated_at` ändras när en mix uppdateras.
- Kontrollera att sparade mixar finns kvar efter att webbläsaren stängts och öppnats igen.
- Fortsätta testa Save Mix och Load Mixes tillsammans med backendens databasfunktioner.
- Följa upp eventuella återstående förbättringar i användargränssnittet.

**Sammanfattningsvis** har vecka 51 inneburit viktiga framsteg inom både frontend och backend för MixerLab. Jag har färdigställt och pushat förbättringarna av Save Mix och Load Mixes, implementerat tidsstämplar för sparade mixar och verifierat backendens testsvit med 358 godkända tester. Arbetet med CRUD-funktionaliteten är genomfört och code review är begärd, men granskningen återstår. Nästa steg blir att följa upp återkopplingen och fortsätta kvalitetssäkra att hela lösningen uppfyller den ursprungliga user storyn.
--
