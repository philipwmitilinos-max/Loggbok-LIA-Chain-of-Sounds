# Daglig loggbok – LIA

**Datum:** 7 december 2026  
**Veckodag:** Måndag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–10:30 – Daily Scrum / Sprintplaneringsmöte**

Deltagare:

- Nisse Palm – chef och grundare av Chain Of Sounds.
- Johan Hellberg – projektledare.
- Clara Westberg.
- Sakarias Eriksson.
- Ellinor Höijer – klasskamrat från IT-Högskolan.

Under mötet gick vi igenom vad vi hade arbetat med under föregående vecka och vad vi planerar att genomföra under den här veckan.

**10:30–12:00 – Dokumentation och pågående arbete**

Efter mötet dokumenterade jag informationen från mötet och sammanställde anteckningar om det pågående utvecklingsarbetet.

Under denna tidsperiod behövde jag även göra ett privat ärende, vilket påverkade tiden för dokumentationsarbetet.

**12:00–13:00 – Lunch**

**13:00–15:30 – Felsökning och återställning av lokal PostgreSQL-databas**

Fortsatte arbetet med Flyway-problemet som hindrade Java-backenden från att starta.

Under felsökningen konstaterade jag att den lokala databasens migrationshistorik innehöll en gammal V26-migration som kolliderade med den nuvarande migrationsordningen.

Efter att ha gått igenom problemet beslutade jag att återställa den lokala utvecklingsdatabasen i stället för att försöka reparera den gamla migrationshistoriken.

Genomförda moment:

- Säkerställde att en PostgreSQL-backup (`studio_bass_backup.dump`) fanns och var verifierad.
- Stoppade `studio-bass-api`.
- Stoppade PostgreSQL-containern.
- Tog bort den gamla PostgreSQL-containern.
- Tog bort Docker-volymen `core-platform_studio_bass_postgres_data`.
- Skapade en ny Docker-volym och startade en ny PostgreSQL 16-databas.
- Kontrollerade att PostgreSQL startade och rapporterade statusen `healthy`.
- Startade backend via Infisical så att rätt miljövariabler hämtades.
- Kontrollerade att Flyway kunde validera 29 migrationer och att databasschemat var uppdaterat till version 29.
- Kontrollerade att Spring Boot startade korrekt och att API:t kördes på port 8080.

Det ursprungliga checksummeproblemet för V26 var därmed löst i den nya lokala databasen.

**15:30–16:45 – Verifiering av databasintegration och MixerLab**

Fortsatte verifieringen av MixerLabs databasintegration efter att den nya PostgreSQL-databasen hade skapats.

Kontrollerade Flyways migrationshistorik direkt i PostgreSQL med en SQL-fråga.

Resultatet visade att följande migrationer hade registrerats framgångsrikt:

| Migration | Beskrivning                          | Resultat |
| --------- | ------------------------------------ | -------- |
| V26       | add user email and marketing consent | Success  |
| V27       | add user first name                  | Success  |
| V28       | add user mailerlite optout pending   | Success  |
| V29       | create mixes tables                  | Success  |

Kontrollerade därefter databastabellerna `mixes` och `mix_tracks`.

Resultatet visade att:

- Tabellen `mixes` hade skapats med rätt kolumner.
- Tabellen innehöll samtliga åtta EQ-kolumner.
- `user_id` hade en foreign key till `users(id)` med `ON DELETE CASCADE`.
- Tabellen `mix_tracks` innehöll kolumnerna `mix_id` och `track_id`.
- `mix_id` hade en foreign key till `mixes(id)` med `ON DELETE CASCADE`.

**Integrationstester**

Körde projektets Maven-verifiering med:

`.\mvnw.cmd verify`

Resultatet blev `BUILD SUCCESS`.

Kontrollerade även testresultaten för `MixFlywayMigrationIT.java`.

- 1 test kördes.
- 0 misslyckades.
- 0 fel.
- 0 överhoppade.

Därefter körde jag `MixIT` separat.

- 9 tester kördes.
- 0 misslyckades.
- 0 fel.
- 0 överhoppade.

Även detta test avslutades med `BUILD SUCCESS`.

**Granskning av MixerLabs Java-klasser**

Gick igenom befintliga Java-klasser för att kontrollera att implementationen stämmer överens med den nya databasen.

Granskade:

- `MixService.java`
- `Mix.java`
- `MixEq.java`
- `MixRepository.java`
- `MixController.java`

Kontrollerade bland annat:

- Hur mixar skapas, hämtas, uppdateras och raderas.
- Hur mixar kopplas till rätt användare.
- Hur låt-ID:n sparas i `mix_tracks`.
- Hur EQ-inställningarna mappas till kolumnerna i `mixes`.
- Hur repository-metoderna hämtar mixar baserat på användarens ID.
- Hur JWT används för att identifiera användaren i controllern.

Inga konkreta fel som krävde kodändringar hittades i dessa klasser under granskningen.

**Granskning och justering av Spring Security**

Granskade både `SecurityConfig.java` och `SecurityConfigDev.java`.

Konstaterade att projektet använder Spring-profilen `dev` vid lokal körning.

Upptäckte att `SecurityConfigDev.java` tillät samtliga GET-anrop utan autentisering genom:

`.requestMatchers(HttpMethod.GET, "/**").permitAll()`

Det innebar att även GET-anrop till `/mixes` kunde göras utan JWT.

För att skydda MixerLabs användardata lade jag till följande regel före den generella GET-regeln:

`.requestMatchers("/mixes/**").authenticated()`

Det innebär att samtliga Mixer-endpoints kräver autentisering:

- POST `/mixes`
- GET `/mixes`
- PUT `/mixes/{mixId}`
- DELETE `/mixes/{mixId}`

**Git och GitHub**

Kontrollerade Git-status och säkerställde att endast säkerhetsändringen i `SecurityConfigDev.java` skulle ingå i den aktuella commiten.

Flyway-ändringen V26 till V29 och databasbackupen lämnades utanför commiten.

Skapade följande commit:

`e69e74061 Secure mixer endpoints in dev profile`

Pushade därefter ändringen till GitHub på branchen:

`feature/mixerlab-database-persistence-java`

Pushen genomfördes framgångsrikt.

**16:45–17:00 – Dokumentation och förberedelser inför nästa arbetsdag**

Dokumenterade dagens arbete, testresultat och genomförda kodändringar.

Förberedde nästa arbetsdag genom att sammanställa det återstående problemet med backendens senaste uppstart.

Vid den sista ombyggnaden och omstarten av backend lyckades Docker bygga om API-imagen, men Spring Boot kunde inte starta eftersom Flyway hittade två migrationsfiler med versionsnummer 26.

Filerna som rapporterades var:

- `V26__create_mixes_tables.sql`
- `V26__add_user_email_and_marketing_consent.sql`

Detta behöver undersökas vidare innan frontendtestningen kan påbörjas.

### 2. Tekniker och verktyg

- Java och Spring Boot.
- PostgreSQL 16.
- Flyway.
- Docker och Docker Compose.
- Infisical CLI.
- Hibernate och Spring Data JPA.
- Spring Security och OAuth2 Resource Server.
- JWT-autentisering.
- Git och GitHub.
- PowerShell.
- IntelliJ IDEA.
- Maven.
- JUnit 5.
- Testcontainers.

### 3. Problem och lösningar

**Problem 1 – Flyway checksum mismatch för V26**

Den lokala databasen hade en äldre registrerad V26-migration som skapade tabellerna `mixes` och `mix_tracks`.

Migrationen hade senare ändrats och flyttats till V29, samtidigt som V26–V28 användes för nya användarkolumner.

Detta orsakade en checksumme-konflikt eftersom den lokala databasen fortfarande hade den gamla V26-migrationen registrerad.

**Lösning:**

I stället för att använda `flyway repair` eller manuellt ändra migrationshistoriken beslutade jag att återställa den lokala PostgreSQL-databasen.

Den gamla Docker-volymen togs bort och en ny databas skapades. Därefter kunde Flyway validera samtliga 29 migrationer utan checksummefel.

**Problem 2 – Saknade Identity-miljövariabler**

Vid ett första uppstartsförsök med Docker Compose saknades värden för:

- `IDENTITY_AUTHORITY`
- `IDENTITY_AUDIENCE`

Spring Boot kunde därför inte starta korrekt.

**Lösning:**

Undersökte miljökonfigurationen och konstaterade att projektet använder Infisical för att tillhandahålla miljövariablerna.

Startade därefter backend via Infisical CLI med utvecklingsmiljön `dev`. Infisical injicerade 56 miljövariabler och backend kunde starta korrekt vid det tillfället.

**Problem 3 – Flyway hittade två migrationer med versionsnummer 26 vid dagens sista omstart**

Efter att säkerhetsändringen i `SecurityConfigDev.java` hade committats och pushats byggde jag om och startade backend igen.

Docker-bygget genomfördes framgångsrikt, men Spring Boot avbröt uppstarten när Flyway upptäckte två migrationsfiler med samma versionsnummer:

- `V26__create_mixes_tables.sql`
- `V26__add_user_email_and_marketing_consent.sql`

Detta tyder på att den gamla mixmigrationen fortfarande finns med i den byggda applikationen, trots att den lokala migrationsfilen tidigare hade bytt namn till V29.

**Återstående lösning:**

- Kontrollera vilka migrationsfiler som faktiskt finns i projektets `src/main/resources/db/migration`.
- Undersöka varför den gamla V26-filen fortfarande inkluderas i den byggda JAR-filen.
- Säkerställa att endast en migration med versionsnummer 26 finns.
- Bygga om och starta backend igen via Infisical.
- Kontrollera att Flyway kan validera migrationerna och att backend startar korrekt.

### 4. Ny kunskap

- Fick ytterligare erfarenhet av hur Flyway hanterar migrationshistorik och checksummevalidering.
- Fick praktisk erfarenhet av att återställa en lokal PostgreSQL-databas genom att ta bort och återskapa en Docker-volym.
- Fördjupade förståelsen för skillnaden mellan databasens faktiska schema och Flyways registrerade migrationshistorik.
- Fick ytterligare förståelse för hur Infisical CLI injicerar miljövariabler i en Docker Compose-process.
- Bekräftade att den nya lokala databasen kunde byggas upp med projektets 29 migrationer.
- Fick ytterligare förståelse för hur `@ElementCollection` och `@Embedded` används för att mappa data till separata tabeller respektive kolumner i en befintlig tabell.
- Fördjupade förståelsen för hur Spring Security använder regelordning vid matchning av HTTP-anrop.
- Bekräftade att en mer specifik säkerhetsregel för `/mixes/**` måste ligga före en generell regel som tillåter GET-anrop.
- Fick praktisk erfarenhet av att separera Git-ändringar i olika commits och säkerställa att endast avsedda filer pushas till GitHub.

### 5. Reflektion

Dagens huvudsakliga arbete handlade om att lösa Flyway-problemet som under en längre tid hindrat Java-backenden från att starta korrekt.

Efter flera felsökningsförsök valde jag att återställa den lokala PostgreSQL-databasen i stället för att fortsätta försöka reparera den gamla migrationshistoriken.

Det var viktigt att först säkerställa att en fungerande backup fanns innan databasen återställdes.

Efter återställningen kunde Flyway validera samtliga 29 migrationer och databasschemat rapporterades vara uppdaterat till version 29. Jag kunde även verifiera att tabellerna `mixes` och `mix_tracks` hade skapats med rätt struktur och relationer.

Integrationstesterna för både Flyway-migrationen och Mixer-funktionerna passerade. Jag gick även igenom de centrala Java-klasserna för MixerLab och kontrollerade hur de arbetar mot databasen.

Under granskningen av Spring Security upptäckte jag att utvecklingskonfigurationen tillät GET-anrop utan autentisering. Detta justerades så att samtliga Mixer-endpoints kräver JWT-autentisering. Ändringen committades och pushades till GitHub.

Vid dagens sista omstart uppstod dock ett nytt problem. Flyway hittade två migrationsfiler med versionsnummer 26 i den byggda applikationen. Därför kunde backend inte starta efter den senaste ombyggnaden.

Jag avslutade dagen med att dokumentera problemet och planera fortsatt felsökning.

Det positiva resultatet är att den nya databasen, migrationshistoriken, tabellstrukturen och integrationstesterna har verifierats. Säkerhetsändringen är också sparad på GitHub.

Nästa arbetsdag behöver jag först lösa den dubbla V26-migrationen och få backend att starta korrekt igen. Därefter kan jag fortsätta med frontendtestningen av MixerLabs funktioner för att spara, hämta, uppdatera och radera mixar med JWT-autentisering.

### Arbetstid

- 09:30–10:30 – Daily Scrum / Sprintplaneringsmöte.
- 10:30–12:00 – Dokumentation och privat ärende.
- 12:00–13:00 – Lunch.
- 13:00–15:30 – Felsökning, återställning av PostgreSQL och uppstart av backend.
- 15:30–16:45 – Databaskontroller, integrationstester, granskning av Java-klasser, säkerhetsändring och GitHub-commit.
- 16:45–17:00 – Dokumentation och förberedelser inför nästa arbetsdag.

**Planerad arbetstid:** 09:30–17:00.  
**Arbetstid exklusive lunch:** 6 timmar och 30 minuter, före avdrag för privat ärende.

### Sammanfattning av dagen

Dagen inleddes med ett daily scrum- och sprintplaneringsmöte tillsammans med Nisse Palm, Johan Hellberg och mina kurskamrater. Vi gick igenom föregående veckas arbete och planerade den kommande veckan.

Efter mötet arbetade jag med dokumentation och sammanställde information om det pågående utvecklingsarbetet.

Efter lunch fortsatte jag felsökningen av Flyway-problemet. Eftersom den lokala databasens migrationshistorik innehöll en gammal V26-registrering som inte längre stämde överens med projektets nuvarande migrationsordning beslutade jag att återställa den lokala PostgreSQL-databasen.

Jag tog bort den gamla Docker-volymen och skapade en ny databas. Därefter kunde Flyway validera samtliga 29 migrationer och backend startade korrekt.

Jag fortsatte sedan med att kontrollera migrationshistoriken och databastabellerna `mixes` och `mix_tracks`. Båda tabellerna hade skapats med förväntade kolumner och relationer.

Därefter körde jag integrationstesterna. Både `MixFlywayMigrationIT` och `MixIT` passerade utan fel. Jag granskade även de centrala Java-klasserna för MixerLab och kontrollerade deras koppling till databasen.

Under granskningen av Spring Security upptäckte jag att GET-anrop tilläts utan autentisering i utvecklingsmiljön. Jag ändrade därför `SecurityConfigDev.java` så att samtliga Mixer-endpoints kräver autentisering. Ändringen committades och pushades framgångsrikt till GitHub.

Vid dagens sista omstart av backend uppstod dock ett nytt Flyway-problem. Den byggda applikationen innehöll två migrationsfiler med versionsnummer 26, vilket hindrade Spring Boot från att starta.

Fortsatt arbete kommer därför att fokusera på att hitta och lösa den dubbla V26-migrationen. När backend startar korrekt igen kan jag gå vidare med att testa hela MixerLab-flödet från frontend till backend med JWT-autentisering.

--

# Daglig loggbok – LIA

**Datum:** 8 december 2026  
**Veckodag:** Tisdag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–09:45 – Daily Stand-up**

Deltog i dagens dagliga stand-up-möte där vi gick igenom pågående arbete och dagens arbetsuppgifter.

**09:45–10:05 – Dokumentation**

Dokumenterade information från mötet och sammanställde anteckningar om det pågående utvecklingsarbetet.

**10:05–12:15 – Rätta till Flyway-migrationerna**

Fortsatte arbetet från måndagen den 7 december med att lösa konflikten mellan Flyway-migrationerna.

Vid den senaste uppstarten av backend upptäcktes två migrationsfiler med versionsnummer 26:

- `V26__create_mixes_tables.sql`
- `V26__add_user_email_and_marketing_consent.sql`

Undersökningen visade att den gamla mixmigrationen fortfarande låg kvar i Git och arbetskatalogen, trots att den avsedda namnändringen till V29 redan hade gjorts tidigare.

Jag korrigerade detta genom att ta bort den gamla V26-filen och lägga till namnändringen från V26 till V29 i Git. Git identifierade ändringen korrekt som en namnändring.

Därefter genomfördes följande:

- Kontrollerade migrationsfilerna i `src/main/resources/db/migration`.
- Säkerställde att V26 endast innehöll `V26__add_user_email_and_marketing_consent.sql`.
- Säkerställde att `V29__create_mixes_tables.sql` fanns kvar.
- Byggde om projektet från grunden med `mvn clean package`.
- Kontrollerade innehållet i den färdiga JAR-filen och verifierade att den gamla V26-migrationen inte längre inkluderades.

**Testresultat:**

- 358 tester kördes.
- 0 failures.
- 0 errors.
- 0 skipped.
- Maven BUILD SUCCESS.

Efter detta byggdes Docker-imagen om och backend startades via Infisical.

**Backendverifiering:**

- Flyway validerade samtliga 29 migrationer.
- Databasen hade aktuell migrationsversion 29.
- Ingen ytterligare migration behövde köras.
- Hibernate och JPA startade korrekt.
- Tomcat startade på port 8080.
- Spring Boot startade utan migrationsfel.

En ny säkerhetskopia av PostgreSQL-databasen skapades och verifierades.

Följande säkerhetskopior finns kvar:

- `studio_bass_backup_2026-12-07.dump`
- `studio_bass_backup_2026-12-08.dump`

Den nya säkerhetskopian kontrollerades med `pg_restore --list`. Verifieringen visade bland annat tabellerna `mixes` och `mix_tracks` samt Flyways migrationshistorik. Samtliga 29 migrationer var registrerade med lyckad status.

**12:15–13:15 – Lunch**

**13:15–16:40 – Starta utvecklingsmiljön och testa MixerLab**

Fortsatte arbetet med att förbereda och testa frontendens kommunikation med Java-backenden.

För att starta den lokala utvecklingsmiljön följde jag den dokumenterade startordningen:

1. Startade Docker Desktop och kontrollerade att Docker Engine fungerade.
2. Startade backend med miljövariabler från Infisical och Docker Compose.
3. Kontrollerade att både backend och PostgreSQL kördes med status `healthy`.
4. Granskade backend-loggarna och verifierade att Flyway, PostgreSQL, Hibernate, JPA och Spring Boot startade korrekt.
5. Öppnade frontendprojektet i Visual Studio Code.
6. Installerade frontendens beroenden med `npm install`.

Npm-installationen genomfördes, men rapporterade 9 säkerhetsproblem: 1 low, 4 moderate, 3 high och 1 critical.

Npm rapporterade även att ett installationsskript för `browser-tabs-lock` behövde godkännas. Jag valde att inte köra `npm audit fix` eftersom det kan ändra paketversioner och påverka projektet.

Därefter startades frontend med Vite.

**Test av sparning av MixerLab-mixar**

Testade att spara en mix från frontend genom Java-backendens API med `api.mixes.createMix()`.

Testet returnerade följande information:

- ID: `2`
- Namn: `Test2_DuckTime`
- Backtrack ID: `2`
- EQ-värden: Samtliga åtta värden sparades med värdet 50.
- Track IDs: Tom lista eftersom inga ljudspår ingick i testmixen.

Detta bekräftade att frontend kunde kommunicera med backend och att en mix kunde skapas och returneras av API:et.

**Undersökning av hämtning av sparade mixar**

Efter att sparningen fungerade försökte jag undersöka hur de sparade mixarna kunde hämtas och visas i frontend.

När jag öppnade:

`http://localhost:5173/mixes`

visades en 404-sida. Något motsvarande fel syntes inte i Network eller Console.

Började därför undersöka frontendens routing och granskade:

- `App.tsx`
- `app/layoutGroup.ts`

Undersökningen visade att projektets routes organiseras genom olika layoutgrupper och att mixerrelaterade routes hämtas från `mixerLabRoutes`.

Nästa steg är att undersöka `src/routes/mixerLabRoutes.ts` för att kontrollera om det finns en route för att visa sparade mixar.

Felsökningen avbröts för dagen och fortsätter nästa arbetsdag.

**Git och GitHub**

Kontrollerade Git-statusen innan ändringarna skickades till GitHub.

Följande fil hade ändrats:

`src/components/MixerLab/MixerLab.tsx`

Två databassäkerhetskopior fanns också som otrackade filer:

- `studio_bass_backup_2026-12-07.dump`
- `studio_bass_backup_2026-12-08.dump`

Säkerhetskopiorna lämnades utanför Git och inkluderades inte i commiten.

Ändringen i `MixerLab.tsx` lades till och committades.

Commit:

`cc8ef33f2 Add database persistence for MixerLab mixes`

Committen pushades framgångsrikt till GitHub på branchen:

`feature/mixerlab-database-persistence-java`

Git bekräftade att branchen uppdaterades från `485013d26` till `cc8ef33f2`.

**16:40–17:00 – Dokumentation av dagens arbete och förberedelser inför morgondagen**

Dokumenterade dagens arbete, testresultat och kvarstående problem.

Sammanställde vilka delar av MixerLab som fungerar och vilka delar som behöver undersökas vidare.

Förberedde nästa arbetsdag genom att notera att arbetet med att hämta och visa sparade mixar behöver fortsätta.

### 2. Tekniker och verktyg

- Java.
- Spring Boot.
- Spring Data JPA och Hibernate.
- PostgreSQL 16.
- Flyway.
- Docker och Docker Compose.
- Infisical CLI.
- Maven.
- JUnit 5.
- React.
- TypeScript.
- REST API.
- Auth0 och JWT.
- Visual Studio Code.
- IntelliJ IDEA.
- Git och GitHub.
- PowerShell.
- Git Bash.
- npm och Vite.
- PostgreSQL-verktygen `pg_dump` och `pg_restore`.

### 3. Problem och lösningar

**Problem – Dubbla Flyway-migrationer med versionsnummer 26**

Vid uppstart av backend upptäcktes två migrationsfiler med samma versionsnummer:

- `V26__create_mixes_tables.sql`
- `V26__add_user_email_and_marketing_consent.sql`

Detta hindrade Spring Boot från att starta eftersom Flyway inte tillåter två migrationer med samma versionsnummer.

Undersökningen visade att den gamla mixmigrationen fortfarande fanns kvar i arbetskatalogen och Git, trots att den nya V29-filen redan hade skapats.

**Lösning:**

Den gamla `V26__create_mixes_tables.sql` togs bort från arbetskatalogen.

Därefter registrerades ändringen korrekt i Git som en namnändring:

`V26__create_mixes_tables.sql` → `V29__create_mixes_tables.sql`

Maven-projektet byggdes om från grunden med `clean package`. Den färdiga JAR-filen kontrollerades och innehöll endast rätt V26- och V29-migrationer.

Efter ombyggnad av Docker-imagen kunde Flyway validera samtliga 29 migrationer och backend startade korrekt.

**Problem – Testning av frontendens kommunikation med backend**

För att kunna testa MixerLab behövde både frontend och backend startas i rätt ordning och med rätt miljövariabler.

**Lösning:**

Jag följde den dokumenterade startordningen för den lokala utvecklingsmiljön. Docker Desktop startades först, därefter backend via Infisical och Docker Compose. När backend och PostgreSQL hade status `healthy` startades frontend i Visual Studio Code.

Detta gjorde det möjligt att testa sparningen av mixar från frontend mot Java-backenden.

**Problem – Hämtning och visning av sparade mixar**

Efter att sparningen fungerade försökte jag öppna sidan `/mixes` för att se de sparade mixarna. Sidan visade dock en 404-sida.

Jag började undersöka frontendens routing genom att granska `App.tsx` och `app/layoutGroup.ts`.

Undersökningen visade att routes organiseras i olika layoutgrupper och att mixerrelaterade routes hämtas från `mixerLabRoutes`.

**Status:**

Orsaken till 404-felet är ännu inte fastställd. Nästa steg är att undersöka `mixerLabRoutes.ts` och kontrollera om en route för sparade mixar behöver läggas till.

**Npm – Säkerhetsproblem i beroenden**

Vid installation av frontendens beroenden rapporterade npm 9 säkerhetsproblem, varav ett kritiskt.

**Hantering:**

Jag valde att inte köra `npm audit fix` eftersom det kan ändra beroendeversioner och påverka projektet. Säkerhetsproblemen behöver undersökas separat.

### 4. Ny kunskap

Dagens arbete gav ytterligare erfarenhet av:

- Flyways hantering av migrationsversioner och migrationshistorik.
- Hur Git identifierar och hanterar namnändringar av filer.
- Mavens `clean package` och hur gamla byggartefakter kan påverka den färdiga JAR-filen.
- Hur Docker-imagen byggs om och startas med miljövariabler från Infisical.
- Hur PostgreSQL-databaser säkerhetskopieras med `pg_dump`.
- Hur säkerhetskopior verifieras med `pg_restore`.
- Hur Flyways migrationshistorik kan kontrolleras.
- Hur en lokal utvecklingsmiljö startas med Docker Compose och Infisical.
- Hur frontendens API-klient används för att kommunicera med Java-backenden.
- Hur mixens namn, backtrack-ID och EQ-värden skickas från React till Java-backendens API.
- Hur frontendens routing är uppbyggd med React Router och separata layoutgrupper.
- Hur npm rapporterar säkerhetsproblem i projektets beroenden.

### 5. Reflektion

Dagens arbete handlade först om att lösa migrationskonflikten som uppstod under föregående arbetsdag. Efter att ha undersökt Git-statusen och migrationsfilerna kunde jag identifiera att den gamla V26-migrationen fortfarande fanns kvar i arbetskatalogen. Jag korrigerade detta genom att ta bort den gamla filen och registrera namnändringen till V29 korrekt i Git.

Efter en ren Maven-byggning passerade samtliga 358 tester. Den färdiga JAR-filen innehöll rätt migrationsfiler och Docker-backend kunde starta utan problem. Flyway validerade samtliga 29 migrationer och databasen var uppdaterad till version 29.

Jag skapade även en ny säkerhetskopia av databasen och verifierade att den innehöll rätt tabeller och migrationshistorik. Därmed har jag både den tidigare säkerhetskopian från den 7 december och en ny verifierad säkerhetskopia från den 8 december.

Under eftermiddagen kunde jag gå vidare med frontendtestningen. Jag fick igång den lokala utvecklingsmiljön och kunde testa att spara en mix från MixerLab via Java-backendens API.

Det var ett viktigt framsteg eftersom jag kunde bekräfta att mixens namn, backtrack-ID och EQ-värden skickades och returnerades korrekt.

Däremot återstår arbetet med att hämta och visa sparade mixar. När jag försökte öppna `/mixes` fick jag en 404-sida. Jag har börjat undersöka routingstrukturen men behöver fortsätta med `mixerLabRoutes.ts` nästa arbetsdag.

En annan sak som behöver undersökas är npm:s rapporterade säkerhetsproblem. Jag valde att inte automatiskt uppdatera beroendena eftersom det kan påverka projektet.

Dagens ändringar i `MixerLab.tsx` committades och pushades till GitHub. Innan arbetsdagen avslutades stoppades Docker-containrarna på ett kontrollerat sätt och Docker Desktop stängdes. Databasvolymerna och säkerhetskopiorna bevarades.

**Arbetstid:** 09:30–17:00.

- 09:30–09:45: Daily Stand-up.
- 09:45–10:05: Dokumentation av mötet och pågående arbete.
- 10:05–12:15: Rätta till Flyway-migrationerna, ren Maven-byggning och testning samt verifiering av backend och databassäkerhetskopia.
- 12:15–13:15: Lunch.
- 13:15–16:40: Start av utvecklingsmiljön, frontendinstallation, testning av MixerLab-sparning, undersökning av hämtning av mixar samt Git-commit och push.
- 16:40–17:00: Dokumentation av dagens arbete och förberedelser inför morgondagen.

**Effektiv arbetstid:** 6 timmar och 30 minuter.

### Sammanfattning av dagen

Dagen inleddes med ett Daily Stand-up-möte och dokumentation av pågående arbete.

Huvuduppgiften under förmiddagen var att lösa konflikten mellan två Flyway-migrationer med samma versionsnummer. Efter att ha undersökt Git-statusen och migrationsfilerna kunde jag korrigera namnändringen från V26 till V29.

Projektet byggdes därefter om från grunden med Maven. Samtliga 358 tester passerade utan fel. Den nya JAR-filen kontrollerades och innehöll rätt migrationsfiler.

Backend byggdes om och startades via Infisical och Docker. Flyway validerade samtliga 29 migrationer, databasen var uppdaterad till version 29 och Spring Boot startade korrekt på port 8080.

Jag skapade även en ny databassäkerhetskopia från den aktuella databasen. Den tidigare säkerhetskopian från den 7 december bevarades. Den nya säkerhetskopian från den 8 december verifierades och innehöll samtliga 29 lyckade Flyway-migrationer, inklusive V29.

Under eftermiddagen startade jag frontendmiljön i Visual Studio Code och testade MixerLabs nya sparfunktion mot Java-backenden. Testet lyckades och jag kunde spara en namngiven mix med tillhörande backtrack-ID och EQ-värden.

Jag försökte därefter undersöka hur sparade mixar kan hämtas och visas i frontend. Sidan `/mixes` visade dock en 404-sida. Jag började därför undersöka projektets routingstruktur. Detta arbete återstår att fortsätta med.

Dagens ändringar i `MixerLab.tsx` committades och pushades till GitHub med commit `cc8ef33f2` på branchen `feature/mixerlab-database-persistence-java`.

Dagens huvudsakliga framsteg är att MixerLab nu kan spara mixar via Java-backenden. Nästa arbetsmoment är att få hämtningen och visningen av sparade mixar att fungera samt fortsätta testa hela flödet.

--

### Planering för dagen

**09:30–09:45 – Daily Stand-up**

- Delta i dagens stand-up.
- Gå igenom vad som gjordes under föregående arbetsdag.
- Informera om dagens planerade arbetsuppgifter.

**09:45–10:00 – Dokumentation**

- Dokumentera föregående arbetsdag.
- Gå igenom vad som återstår i arbetet med MixerLab och databaspersistens.

**10:00–12:15 – Fortsatt arbete med MixerLab**

- Undersöka varför sidan `/mixes` visar 404.
- Granska `mixerLabRoutes.tsx` och kontrollera hur routingen är konfigurerad.
- Kontrollera att rätt komponent är kopplad till sidan för sparade mixar.
- Undersöka hur `api.mixes.getMixes()` ska användas för att hämta sparade mixar från backend.

**12:15–13:15 – Lunch**

**13:15–15:30 – Frontend och backend-integration**

- Fortsätta arbetet med att hämta sparade mixar från Java-backendens API.
- Kontrollera att frontend kan kommunicera med backend och att rätt autentisering används.
- Undersöka hur hämtade mixar ska presenteras i frontend.
- Förbereda funktionaliteten för att visa sparade mixar.

**15:30–16:30 – Testning och felsökning**

- Bygga frontendprojektet och kontrollera att ändringarna fungerar.
- Fortsätta arbetet med att testa hämtningen av sparade mixar.
- Kontrollera eventuella fel i webbläsarens Console och Network.

**16:30–17:00 – Dokumentation och sammanfattning**

- Dokumentera dagens genomförda arbetsuppgifter.
- Notera eventuella problem och lösningar.
- Sammanfatta vad som har slutförts och vad som behöver fortsätta nästa arbetsdag.

### 1. Arbetsuppgifter

**09:30–09:35 – Daily Stand-up**

Deltog i ett videomöte tillsammans med Clara Westberg, Nikola Mirosavljevic, Sakarias Eriksson och Ellinor Höijer, klasskamrater från IT-Högskolan.

**09:35–10:25 – Dokumentation och planering**

Dokumenterade mötet och det pågående arbetet. Planerade dagens arbetsuppgifter med utgångspunkt i Trello-kortet om att ändra MixerLab så att mixar sparas i en databas i stället för i webbläsaren.

**10:25–12:00 – Uppstart av utvecklingsmiljön**

Påbörjade uppstarten av utvecklingsmiljön genom att starta Docker och Infisical inför dagens fortsatta arbete med MixerLab.

Kontrollerade därefter att containrarna kördes med hjälp av `docker ps`.

Följande containrar var igång och hade status `healthy`:

- `core-platform-studio-bass-api-1` – Java-backend på port 8080.
- `cos-studio-bass-db` – PostgreSQL 16-databasen.

Detta bekräftade att backend och databasen var igång och redo för fortsatt utveckling och testning.

**Fortsatt undersökning av MixerLabs API-integration**

Konstaterade att sidan `/mixes` visar 404 eftersom det ännu inte finns någon frontend-sida för att visa sparade mixar.

Backendens API har redan stöd för POST, PUT, GET och DELETE. I frontend finns motsvarande metoder i API-klienten, men endast POST-funktionaliteten används i den befintliga användarvyn.

Det innebär att användaren kan spara nya mixar, men att funktionaliteten för att hämta, uppdatera och ta bort befintliga mixar ännu inte är färdig i användargränssnittet.

Beslutade att börja med GET-funktionaliteten och skapa en separat sida för att visa sparade mixar. En senare förbättring blir att kunna välja sparade mixar direkt från MixerLab utan att behöva lämna sidan.

**12:00–13:00 – Lunch**

**Efter lunch – Genomgång av befintlig frontendstruktur**

Gick igenom befintliga frontendfiler för att undersöka hur API-anrop och hämtning av data hanteras i projektet.

Granskade bland annat:

- `mixerLabRoutes.tsx` – befintlig routing för MixerLab.
- `MixerLab.tsx` – sidkomponenten för MixerLab.
- `useApiClient.ts` – hur frontend skapar och använder API-klienten.
- `TrackSelector.tsx` – exempel på hur projektet hämtar data från backend med hjälp av API-klienten.
- `mixes.types.ts` och `mixes.client.ts` – typer och API-metoder för sparade mixar.

Undersökningen gav en tydligare bild av hur den nya GET-funktionaliteten kan byggas upp enligt projektets befintliga struktur.

**Skapande av useSavedMixes-hook**

Skapade filen `src/hooks/useSavedMixes.ts` för att samla logiken kring hämtning av sparade mixar.

Hooken använder `useApiClient()` för att komma åt `api.mixes.getMixes()` och innehåller följande funktionalitet:

- Hämtar sparade mixar från backend.
- Lagrar de hämtade mixarna i React state.
- Hanterar olika laddningsstatusar: `loading`, `ready` och `load-error`.
- Hanterar fel som uppstår vid hämtningen.
- Innehåller funktionen `retryLoad` för att försöka hämta mixarna igen efter ett fel.
- Exponerar även `loadMixes` så att hämtningen kan anropas vid behov.

Hooken är därmed förberedd för att användas av den kommande sidan för sparade mixar.

**Byggtest av frontend**

Körde `npm run build` i frontendprojektet för att kontrollera att ändringarna kompilerades korrekt.

Bygget slutfördes med resultatet `BUILD SUCCESS` och Vite rapporterade att bygget var färdigt.

En varning visades om att en JavaScript-fil är större än 500 kB efter minifiering. Denna varning gäller filstorlek och är inte ett kompileringsfel.

Byggprocessen ändrade även `public/sitemap.xml`. Den filen inkluderades inte i den efterföljande committen eftersom den inte hörde till den aktuella kodändringen.

**Git – commit och push**

Efter att byggtestet lyckats skapades en commit för den nya hooken.

- Commit: `b348b242a`
- Commit-meddelande: `Add saved mixes loading hook`

Kontrollerade att endast `src/hooks/useSavedMixes.ts` inkluderades i committen. Ändringen bestod av en ny fil med 31 tillagda rader.

Pushade därefter ändringen till GitHub.

Pushen genomfördes utan fel till branchen `feature/mixerlab-database-persistence-java`.

### 2. Tekniker och verktyg

- React
- TypeScript
- Vite
- Java-backend
- REST API
- Docker
- PostgreSQL 16
- Infisical
- Git och GitHub
- IntelliJ IDEA
- Visual Studio Code
- npm

### 3. Problem och lösningar

**Problem: 404 på sidan `/mixes`**

Vid undersökningen konstaterades att 404-felet beror på att det ännu inte finns någon frontend-sida eller route för `/mixes`.

**Lösning:** Började förbereda GET-funktionaliteten genom att skapa en separat hook som kan hämta sparade mixar från backend. Själva sidan och routen återstår.

**Problem: GET-funktionaliteten saknades i den befintliga användarvyn**

Frontendens API-klient innehåller redan metoder för GET, POST, PUT och DELETE, men endast POST används i den befintliga MixerLab-funktionaliteten.

**Lösning:** Skapade `useSavedMixes.ts` för att hantera hämtning av sparade mixar och förbereda nästa steg i frontendutvecklingen.

**Problem: Kontroll av att ändringarna inte orsakar byggfel**

Efter att hooken skapats behövde frontendprojektet byggas för att kontrollera att ändringarna fungerade.

**Lösning:** Körde `npm run build`. Bygget slutfördes utan kompileringsfel.

### 4. Ny kunskap

- Fick bättre förståelse för hur projektets befintliga API-klient används för att hämta data från backend.
- Gick igenom hur React-hooks kan användas för att separera datahämtning och tillståndshantering från sidkomponenter.
- Arbetade med `useState`, `useEffect` och `useCallback` i en egen hook.
- Fick en tydligare bild av hur laddningsstatus och felhantering kan implementeras vid API-anrop.
- Fick ytterligare erfarenhet av att kontrollera frontendprojektet med Vites produktionsbygge.

### 5. Reflektion

Dagens arbete har framför allt handlat om att undersöka den befintliga strukturen och förbereda frontend för att kunna hämta sparade mixar från databasen.

Det blev tydligt att backendens API och frontendens API-klient redan har flera av de metoder som behövs, men att användargränssnittet ännu inte använder dem fullt ut.

Genom att skapa `useSavedMixes.ts` har jag lagt grunden för att kunna hämta och hantera sparade mixar på ett strukturerat sätt. Byggtestet genomfördes utan kompileringsfel och ändringen har även committats och pushats till GitHub.

Nästa steg blir att använda hooken på en separat sida för sparade mixar och därefter testa att GET-anropet faktiskt hämtar rätt information från backend.

**Arbetstid:** 09:30–17:00

- 09:30–09:35 – Daily Stand-up.
- 09:35–10:25 – Dokumentation och planering.
- 10:25–12:00 – Uppstart och kontroll av utvecklingsmiljön.
- 12:00–13:00 – Lunch.
- Efter lunch – Undersökning av frontendstrukturen, skapande av hook, byggtest samt Git-commit och push.

**Effektiv arbetstid:** 6 timmar och 30 minuter (exklusive lunch).

### Sammanfattning av dagen

Under dagen startades och kontrollerades utvecklingsmiljön. Docker-containrarna för Java-backend och PostgreSQL var igång och hade status `healthy`.

Arbetet med MixerLab fortsatte genom en undersökning av hur frontend ska hämta sparade mixar från backend. En ny hook, `useSavedMixes.ts`, skapades för att hantera hämtning, laddningsstatus och felhantering.

Frontendprojektet byggdes framgångsrikt med `npm run build`. Ändringen committades och pushades till GitHub på branchen `feature/mixerlab-database-persistence-java`.

**Slutfört:**

- Utvecklingsmiljön startad och kontrollerad.
- Befintlig API-integration och frontendstruktur undersökt.
- `useSavedMixes.ts` skapad.
- Frontendbygget genomfört utan kompileringsfel.
- Ändringen committad och pushad till GitHub.

**Återstår:**

- Skapa sidan för sparade mixar.
- Lägga till en route för `/mixes`.
- Använda hooken på sidan.
- Testa GET-anropet mot backend.
- Kontrollera att sparade mixar visas korrekt.
- Senare implementera uppdatering och borttagning av sparade mixar.

--
