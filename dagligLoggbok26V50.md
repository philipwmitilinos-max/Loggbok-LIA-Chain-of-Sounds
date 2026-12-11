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

**Datum:** Onsdag 9 december 2026  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–09:35 – Daily Stand-up**

Deltog i ett videomöte tillsammans med Clara Westberg, Nikola Mirosavljevic, Sakarias Eriksson och Ellinor Höijer, klasskamrater från IT-Högskolan.

**09:35–10:25 – Dokumentation och planering**

Dokumenterade mötet och det pågående arbetet. Planerade dagens arbetsuppgifter med utgångspunkt i Trello-kortet om att ändra MixerLab så att mixar sparas i en databas i stället för i webbläsarens localStorage.

**10:25–12:00 – Uppstart av utvecklingsmiljön**

Startade Docker och Infisical inför dagens fortsatta arbete med MixerLab.

Kontrollerade därefter att containrarna kördes med hjälp av kommandot `docker ps`.

Följande containrar var igång och hade status `healthy`:

- `core-platform-studio-bass-api-1` – Java-backend på port 8080.
- `cos-studio-bass-db` – PostgreSQL 16-databasen.

Detta bekräftade att backend och databasen var igång och redo för fortsatt utveckling och testning.

**Fortsatt undersökning av MixerLabs API-integration**

Fortsatte undersöka varför sidan `/mixes` visade 404. Konstaterade att det saknades en frontend-sida och en route för att visa sparade mixar.

Backendens API har redan stöd för POST, PUT, GET och DELETE. Motsvarande metoder finns även i frontendens API-klient, men tidigare användes endast POST-funktionaliteten i den befintliga användarvyn.

Beslutade att börja med GET-funktionaliteten genom att skapa en separat sida för att visa sparade mixar. En senare förbättring blir att kunna välja sparade mixar direkt från MixerLab utan att behöva lämna sidan.

**12:00–13:00 – Lunch**

**13:00–16:30 – Fortsatt frontendutveckling och integration med backend**

**Genomgång av befintlig frontendstruktur**

Gick igenom projektets frontendstruktur för att undersöka hur API-anrop, routing och datahämtning hanteras.

Granskade bland annat:

- `mixerLabRoutes.tsx` – routing för MixerLab.
- `MixerLab.tsx` – sidkomponenten för MixerLab.
- `useApiClient.ts` – hur frontend skapar och använder API-klienten.
- `TrackSelector.tsx` – exempel på hur projektet hämtar data från backend.
- `mixes.types.ts` och `mixes.client.ts` – typer och API-metoder för sparade mixar.

Genomgången gav en tydligare bild av hur den nya funktionaliteten kunde byggas enligt projektets befintliga struktur.

**Utveckling av useSavedMixes-hook**

Skapade och färdigställde `src/hooks/useSavedMixes.ts` för att samla logiken kring hämtning av sparade mixar.

Hooken använder `useApiClient()` för att komma åt `api.mixes.getMixes()` och innehåller funktionalitet för att:

- Hämta sparade mixar från backend.
- Lagra hämtade mixar i React state.
- Hantera laddningsstatusarna `loading`, `ready` och `load-error`.
- Hantera fel som uppstår vid hämtningen.
- Försöka hämta mixarna igen med funktionen `retryLoad`.
- Anropa hämtningen på nytt vid behov genom `loadMixes`.

**Skapande av sidan för sparade mixar**

Skapade sidkomponenten `src/pages/Mixes.tsx`.

Sidan använder `useSavedMixes` för att hämta sparade mixar och presenterar resultatet med hjälp av komponenten `SavedMixesList`.

Sidan hanterar även de olika tillstånden för hämtningen, så att användaren får återkoppling medan mixarna laddas, om ett fel uppstår eller om det inte finns några sparade mixar.

**Uppdatering av routing**

Uppdaterade `src/routes/mixerLabRoutes.tsx` med en ny route för `/mixes`.

Kopplade routen till komponenten `Mixes` och behöll samma autentiseringsinställningar som för den befintliga MixerLab-sidan.

Detta löste problemet med att `/mixes` tidigare visade 404 eftersom routen och sidan saknades.

**Skapande av SavedMixesList**

Skapade komponenten `src/components/SavedMixesList.tsx` för att visa de mixar som hämtas från backend.

Komponenten presenterar varje sparad mix med:

- Mixens namn.
- Antalet sparade spår.
- Ett anpassat meddelande när det inte finns några sparade mixar.
- Ett laddningsmeddelande medan data hämtas.
- Ett felmeddelande och en knapp för att försöka igen om hämtningen misslyckas.

Skapade även `SavedMixesList.css` för att utforma listan och dess olika tillstånd.

**Anpassning av sidans layout**

Skapade `Mixes.css` för att anpassa sidans layout och avstånd.

Vid kontroll av sidan upptäcktes att det fasta sidhuvudet överlappade innehållet på sidan. Justerade därför sidans padding för att innehållet skulle visas korrekt på både större skärmar och mobila enheter.

Kontrollerade layouten i webbläsaren och gjorde ytterligare justeringar för att få en fungerande presentation på båda skärmstorlekarna.

**Testning av GET-anropet**

Startade frontend med `npm run dev` och öppnade `/mixes` i webbläsaren.

Kontrollerade webbläsarens Network-flik och verifierade att frontend skickade ett GET-anrop till `/mixes`.

Backend returnerade två sparade mixar med information om bland annat:

- ID.
- Namn.
- Backtrack-ID.
- EQ-inställningar.
- Sparade track-ID:n.

Kontrollerade att de två mixarna visades korrekt på sidan och att laddningen slutfördes. Webbläsarens Console visade inga fel.

**Byggtest av frontend**

Körde `npm run build` i frontendprojektet efter ändringarna.

Bygget slutfördes utan kompileringsfel. Vite rapporterade att bygget var färdigt.

En varning visades om att en JavaScript-fil är större än 500 kB efter minifiering. Detta är en varning om filstorlek och inte ett kompileringsfel.

Byggprocessen ändrade även `public/sitemap.xml`. Filen inkluderades inte i committen eftersom den inte hörde till dagens aktuella kodändringar.

**Git – commit och push**

Commiterade dagens ändringar och pushade dem till branchen `feature/mixerlab-database-persistence-java`.

Följande commits skapades under arbetet:

- `8d49761a5` – `Add useSavedMixes hook scaffold`
- `b348b242a` – `Add saved mixes loading hook`
- `c35b2a904` – `Add saved mixes page and route`
- `537874427` – `Add saved mixes list component and styling`

Den senaste pushen genomfördes utan fel. Ändringarna finns därmed på GitHub.

Kontrollerade att orelaterade ändringar inte inkluderades. Bland annat lämnades `public/sitemap.xml` och databasbackupfilerna utanför committen.

**16:30–17:00 – Dokumentation och förberedelser inför nästa arbetsdag**

Dokumenterade dagens genomförda arbete, vilka problem som uppstod och hur de löstes.

Sammanställde även vad som har slutförts och vilka delar av arbetet med MixerLab och databaspersistens som återstår.

### 2. Tekniker och verktyg

- React
- TypeScript
- Vite
- React Hooks (`useState`, `useEffect`, `useCallback`)
- Java-backend
- REST API
- Docker
- PostgreSQL 16
- Infisical
- Git och GitHub
- IntelliJ IDEA
- Visual Studio Code
- npm
- Webbläsarens Developer Tools (Console och Network)

### 3. Problem och lösningar

**Problem: 404 på sidan `/mixes`**

Vid dagens inledande undersökning konstaterades att 404-felet berodde på att det saknades en frontend-sida och en route för `/mixes`.

**Lösning:** Skapade sidkomponenten `Mixes.tsx` och lade till en route i `mixerLabRoutes.tsx`. Efter ändringarna kunde sidan öppnas utan 404-felet.

**Problem: GET-funktionaliteten saknades i den befintliga användarvyn**

Frontendens API-klient innehöll redan metoder för GET, POST, PUT och DELETE, men endast POST användes i den befintliga MixerLab-funktionaliteten.

**Lösning:** Skapade `useSavedMixes.ts` för att hantera hämtning av sparade mixar. Kopplade därefter hooken till den nya sidan för sparade mixar.

**Problem: Behov av att hantera olika tillstånd vid datahämtning**

Sidan behöver kunna visa relevant information medan mixarna hämtas, om hämtningen misslyckas eller om användaren inte har några sparade mixar.

**Lösning:** Implementerade tillståndshantering i `useSavedMixes` och kopplade dessa till `SavedMixesList`. Komponenten visar olika meddelanden beroende på resultatet av API-anropet och erbjuder möjlighet att försöka igen vid fel.

**Problem: Sidhuvudet överlappade innehållet**

Vid kontroll av den nya sidan upptäcktes att det fasta sidhuvudet överlappade innehållet.

**Lösning:** Skapade `Mixes.css` och justerade sidans avstånd från sidhuvudet. Kontrollerade därefter layouten på både större skärmar och mobila enheter.

**Problem: Kontroll av att GET-anropet fungerade korrekt**

Efter att sidan och hooken skapats behövde det verifieras att frontend kunde kommunicera med backend och hämta sparade mixar.

**Lösning:** Testade sidan i webbläsaren och kontrollerade GET-anropet i Network-fliken. Backend returnerade två sparade mixar och båda visades korrekt på sidan. Inga fel visades i Console.

**Problem: Kontroll av att ändringarna inte orsakar byggfel**

Efter utvecklingsarbetet behövde frontendprojektet byggas för att kontrollera att ändringarna kompilerades korrekt.

**Lösning:** Körde `npm run build`. Bygget slutfördes utan kompileringsfel. Varningen om en JavaScript-fil över 500 kB kvarstod, men påverkade inte resultatet.

### 4. Ny kunskap

- Fick bättre förståelse för hur routing fungerar i projektet och hur nya sidor kopplas till befintliga layoutgrupper.
- Arbetade vidare med hur React-hooks kan användas för att separera datahämtning och tillståndshantering från sidkomponenter.
- Fick praktisk erfarenhet av att använda `useState`, `useEffect` och `useCallback` tillsammans vid API-anrop.
- Fick bättre förståelse för hur laddningsstatus, felhantering och möjligheten att försöka igen kan implementeras i en frontend.
- Arbetade med att skapa återanvändbara React-komponenter för presentation av hämtad data.
- Fick mer erfarenhet av att felsöka API-anrop med hjälp av webbläsarens Network- och Console-flikar.
- Fick bättre förståelse för hur frontendens API-klient kommunicerar med Java-backendens REST API.
- Arbetade med responsiv CSS för att anpassa en ny sida till både större skärmar och mobila enheter.
- Fick ytterligare erfarenhet av Git genom att dela upp arbetet i flera commits och pusha ändringarna till rätt branch.

### 5. Reflektion

Dagens arbete innebar ett tydligt framsteg i arbetet med att flytta MixerLabs sparade mixar från localStorage till databaspersistens.

Arbetet började med att undersöka varför `/mixes` visade 404. Det visade sig att det saknades både en sida och en route i frontend. Genom att skapa dessa delar kunde jag bygga upp en separat sida för att visa sparade mixar.

Jag arbetade även med att dela upp funktionaliteten i mindre delar genom att skapa hooken `useSavedMixes` och komponenten `SavedMixesList`. Det gör att datahämtningen och presentationen av mixarna hålls separerade.

En viktig del av dagen var att testa att GET-anropet faktiskt fungerade mot backend. Network-fliken visade att två sparade mixar returnerades, och jag kunde verifiera att de visades korrekt på sidan. Det innebär att GET-funktionaliteten nu fungerar i den nya användarvyn.

Jag kontrollerade också layouten på både större skärmar och mobila enheter samt körde ett nytt byggtest. Bygget genomfördes utan kompileringsfel och dagens ändringar committades och pushades till GitHub.

Nästa steg blir att fortsätta utveckla funktionaliteten för sparade mixar. Det återstår bland annat att kunna ta bort och uppdatera mixar från användargränssnittet. På längre sikt är målet även att kunna välja sparade mixar direkt från MixerLab utan att behöva lämna sidan.

**Arbetstid:** 09:30–17:00

- 09:30–09:35 – Daily Stand-up.
- 09:35–10:25 – Dokumentation och planering.
- 10:25–12:00 – Uppstart och kontroll av utvecklingsmiljön.
- 12:00–13:00 – Lunch.
- 13:00–16:30 – Frontendutveckling, API-integration, testning, felsökning samt Git-commit och push.
- 16:30–17:00 – Dokumentation och förberedelser inför nästa arbetsdag.

**Effektiv arbetstid:** 6 timmar och 30 minuter (exklusive lunch).

### Sammanfattning av dagen

Under dagen fortsatte arbetet med att implementera databaspersistens för MixerLab. Utvecklingsmiljön startades och kontrollerades, och Docker-containrarna för Java-backend och PostgreSQL var igång med status `healthy`.

Den tidigare 404-sidan `/mixes` åtgärdades genom att skapa en ny frontend-sida och lägga till en route. Hooken `useSavedMixes` färdigställdes och kopplades till sidan. Komponenten `SavedMixesList` skapades för att visa hämtade mixar och hantera laddnings-, fel- och tomma tillstånd.

GET-anropet testades i webbläsarens Network-flik. Backend returnerade två sparade mixar och dessa visades korrekt på sidan. Layouten anpassades även för både större skärmar och mobila enheter.

Frontendprojektet byggdes framgångsrikt med `npm run build`, utan kompileringsfel. Dagens ändringar committades och pushades till GitHub på branchen `feature/mixerlab-database-persistence-java`.

**Slutfört:**

- Utvecklingsmiljön startad och kontrollerad.
- Befintlig frontendstruktur, routing och API-integration undersökt.
- `useSavedMixes.ts` skapad och färdigställd.
- Sidan `Mixes.tsx` skapad.
- Route för `/mixes` tillagd.
- `SavedMixesList.tsx` skapad.
- CSS för listan och sidan skapad och anpassad för olika skärmstorlekar.
- GET-anropet mot backend testat och verifierat.
- Två sparade mixar hämtades och visades korrekt.
- Frontendbygget genomfört utan kompileringsfel.
- Ändringarna committade och pushade till GitHub.

**Återstår:**

- Implementera DELETE-funktionaliteten i användargränssnittet så att sparade mixar kan tas bort.
- Implementera PUT-funktionaliteten så att sparade mixar kan uppdateras.
- Testa att borttagning och uppdatering fungerar korrekt mot backend.
- Utveckla möjligheten att välja sparade mixar direkt från MixerLab.
- Fortsätta anpassa MixerLab så att sparade mixar hanteras via databasen i stället för localStorage.

--

# Daglig loggbok – LIA

**Datum:** Torsdag 10 december 2026  
**Veckodag:** Torsdag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–10:10 – Daily Sprint/Scrum**

Deltog i ett videomöte tillsammans med:

- Nisse Palm – chef för Chain Of Sounds.
- Johan Hellberg – projektledare.
- Clara Westberg
- Sakarias Eriksson
- Ellinor Höijer – kurskamrat från IT-Högskolan.

Under mötet tog jag upp frågan om var knappen för att hämta användarens sparade mixar i MixerLab ska placeras.

Jag ville få en bättre förståelse för hur funktionen är tänkt att användas och var den passar in i användargränssnittet.

Det noterades även att Clara Westberg gör sin sista vecka hos Chain Of Sounds, där hon genomför sin LIA som arbetsledare.

**10:10–10:35 – Dokumentation och planering**

- Dokumenterade information från morgonens möte.
- Gick igenom det pågående arbetet med MixerLab och databaspersistens.
- Planerade dagens fortsatta utvecklingsarbete.
- Identifierade vilka funktioner som återstod för att få CRUD-flödet för sparade mixar att fungera.

**10:35–12:00 – Undersökning av MixerLab och förberedelser**

Fortsatte undersöka hur användaren ska kunna hantera sina sparade mixar.

- Gick igenom den befintliga MixerLab-sidan och dess komponentstruktur.
- Undersökte möjligheten att hämta och välja sparade mixar direkt från MixerLab.
- Gick igenom den befintliga GET-funktionaliteten och sidan `/mixes`.
- Undersökte hur navigeringen mellan MixerLab och sidan med sparade mixar skulle kunna fungera.

Under förmiddagen märkte jag även att datorn arbetade långsamt. Jag behövde därför starta om datorn för att få en bättre arbetsmiljö.

**12:00–13:00 – Lunch**

**13:00–cirka 14:15 – Återställning av utvecklingsmiljön**

Efter omstarten behövde jag starta upp utvecklingsmiljön igen.

- Loggade in på Infisical CLI.
- Kontrollerade att projektets miljövariabler och secrets kunde hämtas.
- Försökte starta Docker Compose-miljön.
- Upptäckte att databaskontainern `cos-mixer-db` startade om eftersom den saknade tillgång till nödvändiga miljövariabler.
- Undersökte hur Docker Compose hämtar miljövariabler från Infisical.

Jag upptäckte att Docker Compose behövde startas genom Infisical för att få tillgång till projektets secrets.

Använde därför kommandot:

`infisical run -- docker compose up -d`

Efter detta startade backend- och databaskontainrarna korrekt. Jag kontrollerade att följande tjänster var igång:

- `studio-bass-api`
- `mixer-api`
- `cos-studio-bass-db`
- `cos-mixer-db`

Därefter startade jag frontend med `npm run dev` och kunde öppna applikationen utan problem.

**Cirka 14:15–15:00 – Implementering av DELETE för sparade mixar**

Efter att utvecklingsmiljön fungerade återupptog jag arbetet med sparade mixar.

Jag valde att prioritera DELETE och PUT framför att fortsätta undersöka placeringen av navigeringsknappen.

Arbetet med DELETE omfattade:

- Kompletterade `useSavedMixes.ts` med funktionen `deleteMix`.
- Använde `api.mixes.deleteMix(mixId)` för att skicka DELETE-anropet till Java-backenden.
- Uppdaterade listans state efter en lyckad borttagning.
- Lade till felhantering om API-anropet misslyckas.
- Skickade borttagningsfunktionen vidare från `Mixes.tsx` till `SavedMixesList.tsx`.
- Lade till en Delete-knapp för varje sparad mix.

**Testresultat:**

- DELETE-anropet fungerade.
- Rätt mix togs bort från databasen.
- Den borttagna mixen försvann från listan.

**Cirka 15:00–16:15 – Implementering av PUT och redigeringsfunktion**

Fortsatte med möjligheten att redigera redan sparade mixar.

Jag valde att använda en Edit-knapp på varje mix på sidan `/mixes`. När användaren klickar på Edit skickas den valda mixen vidare till MixerLab.

Arbetet omfattade:

- Lade till en `onEdit`-callback i `SavedMixesList.tsx`.
- Använde `useNavigate` från React Router i `Mixes.tsx`.
- Skickade det valda mixobjektet till `/mixer-lab` genom navigation state.
- Använde `useLocation` i `MixerLab.tsx` för att ta emot mixen.
- Lade till state-variabeln `editingMixId` för att hålla reda på vilken mix som redigeras.
- Skapade `mapMixEqToEqValues()` för att konvertera backendens `MixEq` till frontendens `EQValues`.
- Implementerade inläsning av mixens namn och EQ-inställningar.
- Implementerade inläsning av vald backtrack och sparade spår.
- Anpassade `handleConfirmSaveMix()` så att den väljer mellan POST och PUT beroende på om en befintlig mix redigeras eller om en ny mix skapas.

**Testresultat:**

- Edit-knappen öppnade MixerLab med den valda mixen.
- Mixens namn och EQ-inställningar laddades in.
- Rätt backtrack och sparade spår återställdes.
- PUT-anropet uppdaterade den befintliga mixen i databasen.

**Cirka 16:15–16:45 – Testning och korrigering av redigeringsfunktionen**

Under testningen upptäckte jag att mixens namn tömdes när sparfönstret öppnades för en befintlig mix.

Problemet berodde på att `handleSaveMix()` alltid körde `setMixName("")`.

Jag ändrade funktionen så att namnet endast töms när användaren skapar en ny mix. Vid redigering behålls det befintliga namnet.

Därefter genomfördes ytterligare tester:

- Ändrade mixens namn.
- Ändrade EQ-inställningar.
- Ändrade backtrack.
- Ändrade valda spår.
- Sparade ändringarna med PUT.
- Öppnade mixen igen och kontrollerade att ändringarna hade sparats korrekt.

**Testresultat:** Samtliga ändringar återställdes korrekt när mixen öppnades igen.

**Cirka 16:45–17:00 – Git-commit och push**

När funktionaliteten hade testats och fungerade granskade jag ändringarna i Git.

Jag valde ut de fem frontendfiler som hörde till dagens utvecklingsarbete:

- `src/components/MixerLab/MixerLab.tsx`
- `src/components/SavedMixesList.tsx`
- `src/hooks/useSavedMixes.ts`
- `src/pages/MixerLab.tsx`
- `src/pages/Mixes.tsx`

Jag lämnade `public/sitemap.xml` och databasbackuperna utanför committen.

Skapade följande commit:

`6d53ff8c6 – Implement saved mixes update and delete functionality`

Pushade därefter ändringarna till GitHub på branchen:

`feature/mixerlab-database-persistence-java`

**Resultat:** Commit och push genomfördes framgångsrikt.

### 2. Tekniker och verktyg

- React.
- TypeScript.
- React Hooks (`useState`, `useEffect`, `useCallback`).
- React Router (`useNavigate`, `useLocation`).
- Vite.
- REST API.
- HTTP-metoderna GET, POST, PUT och DELETE.
- Java-backend.
- Spring Boot.
- PostgreSQL.
- Docker och Docker Compose.
- Infisical CLI.
- Git och GitHub.
- PowerShell.
- Visual Studio Code.
- Webbläsarens Developer Tools och Network-flik.

### 3. Problem och lösningar

**Problem – Docker Compose saknade miljövariabler**

Efter omstarten av datorn startade inte `cos-mixer-db` korrekt. Undersökningen visade att Docker Compose inte fick tillgång till de miljövariabler som hanteras av Infisical.

**Lösning:**

Startade Docker Compose genom Infisical med:

`infisical run -- docker compose up -d`

Därefter startade databaserna och backendtjänsterna korrekt.

**Problem – Navigation till sparade mixar**

Under undersökningen av möjligheten att navigera mellan `/mixer-lab` och `/mixes` upptäckte jag att ett navigeringselement inte gick att klicka på som förväntat.

Jag undersökte problemet men valde att inte lägga mer tid på detta eftersom det inte var dagens viktigaste arbetsuppgift.

**Åtgärd:** Arbetet med navigeringsproblemet pausades till förmån för att färdigställa DELETE och PUT.

**Problem – Redigeringsläget behövde identifiera rätt mix**

För att uppdatera en befintlig mix behövde MixerLab veta vilken databaspost som skulle ändras.

**Lösning:**

Använde React Routers navigation state för att skicka hela mixobjektet från `/mixes` till MixerLab och lade till `editingMixId` för att hålla reda på mixens ID.

**Problem – Olika EQ-strukturer i frontend och backend**

Frontendens `EQValues` och backendens `MixEq` har olika egenskaper och struktur.

**Lösning:**

Skapade `mapMixEqToEqValues()` som konverterar backendens EQ-struktur till frontendens format. Den kompletterar den befintliga funktionen `mapEqValuesToMixEq()` som används vid sparande.

**Problem – Mixens namn tömdes vid redigering**

Vid öppning av sparfönstret tömdes namnfältet även när en befintlig mix redigerades.

**Lösning:**

Ändrade `handleSaveMix()` så att namnet endast återställs när `editingMixId` är `null`. Vid redigering behålls det befintliga namnet.

### 4. Ny kunskap

- Fått bättre förståelse för hur Infisical kan användas tillsammans med Docker Compose för att tillhandahålla miljövariabler och secrets vid uppstart.
- Fått mer erfarenhet av att använda React Routers navigation state för att skicka data mellan sidor.
- Fördjupat kunskapen om hur `useNavigate` och `useLocation` kan användas för att skapa ett redigeringsflöde.
- Fått bättre förståelse för hur en React-hook kan hantera API-anrop och samtidigt uppdatera lokalt state.
- Lärt mig mer om hur frontendens och backendens datatyper kan skilja sig åt och hur separata konverteringsfunktioner kan användas för att hantera detta.
- Fått praktisk erfarenhet av att använda samma sparfunktion för både POST och PUT beroende på om en mix skapas eller uppdateras.
- Fördjupat förståelsen för hur CRUD-funktioner kan kopplas ihop mellan frontend, API-klient och backend.
- Fått mer erfarenhet av att testa HTTP-anrop i webbläsarens Network-flik och verifiera att rätt databaspost uppdateras eller tas bort.

### 5. Reflektion

Dagen började med ett Daily Sprint/Scrum-möte där jag tog upp frågan om var användaren ska kunna hitta funktionen för att hämta sina sparade mixar i MixerLab.

Under förmiddagen fortsatte jag undersöka hur detta skulle kunna implementeras. Efter lunch behövde jag först återställa utvecklingsmiljön eftersom datorn hade varit långsam och Docker inte startade korrekt efter omstarten. Genom att använda Infisical tillsammans med Docker Compose kunde jag lösa problemet och återuppta utvecklingsarbetet.

Under eftermiddagen valde jag att prioritera DELETE och PUT i stället för att fortsätta felsöka navigeringsproblemet.

Det blev ett omfattande arbete där jag både implementerade borttagning av sparade mixar och byggde vidare på redigeringsflödet. En viktig del var att få MixerLab att ta emot en vald mix och återställa dess namn, EQ-inställningar, backtrack och spår.

Jag upptäckte även ett problem med att mixens namn tömdes när sparfönstret öppnades. Efter att ha korrigerat `handleSaveMix()` fungerade även detta som förväntat.

Dagens tester visade att GET, DELETE och PUT fungerar. Den befintliga POST-funktionen finns kvar och används när en ny mix skapas, medan PUT används när en befintlig mix redigeras.

Avslutningsvis granskade jag ändringarna, skapade commit `6d53ff8c6` och pushade arbetet till GitHub.

Det känns bra att ha kommit så långt att hela CRUD-flödet för sparade mixar är implementerat och att uppdatering och borttagning har verifierats. Nästa steg blir att fortsätta förbättra användargränssnittet och återkomma till den planerade placeringen av funktionen för att hämta sparade mixar direkt i MixerLab.

## Arbetstid

- 09:30–10:10 – Daily Sprint/Scrum.
- 10:10–10:35 – Dokumentation och planering.
- 10:35–12:00 – Undersökning av MixerLab och förberedelser.
- 12:00–13:00 – Lunch.
- 13:00–cirka 14:15 – Återställning av utvecklingsmiljön och uppstart av Docker och frontend.
- Cirka 14:15–15:00 – Implementering och testning av DELETE.
- Cirka 15:00–16:15 – Implementering av PUT och redigeringsfunktionen.
- Cirka 16:15–16:45 – Testning och korrigering av redigeringsfunktionen.
- Cirka 16:45–17:00 – Git-commit och push till GitHub.

**Effektiv arbetstid:** Cirka 6 timmar och 30 minuter (exklusive lunch).

### Sammanfattning av dagen

Dagen inleddes med ett Daily Sprint/Scrum-möte där jag tog upp frågan om var funktionen för att hämta användarens sparade mixar ska placeras i MixerLab.

Efter mötet fortsatte jag undersöka den befintliga frontendstrukturen. Efter lunch återställde jag utvecklingsmiljön och löste ett problem med Docker Compose genom att starta miljön via Infisical.

Huvuddelen av eftermiddagen ägnades åt att färdigställa DELETE och PUT för sparade mixar.

Jag implementerade borttagning av mixar via DELETE och byggde ett redigeringsflöde där användaren kan välja en sparad mix på `/mixes`, öppna den i MixerLab, ändra dess inställningar och spara ändringarna med PUT.

Redigeringsfunktionen återställer mixens namn, EQ-inställningar, backtrack och spår. Jag korrigerade även ett problem där mixens namn tömdes när sparfönstret öppnades vid redigering.

Testerna visade att uppdatering och borttagning fungerar och att ändringarna sparas korrekt i databasen.

Dagens kodändringar registrerades i commit `6d53ff8c6` och pushades framgångsrikt till GitHub på branchen `feature/mixerlab-database-persistence-java`.

Dagens huvudsakliga utvecklingsmål är därmed genomfört. CRUD-funktionaliteten för sparade MixerLab-mixar är implementerad och verifierad. Arbetet med att förbättra placeringen och användningen av funktionen för att hämta sparade mixar direkt i MixerLab återstår.

--

# Daglig loggbok – LIA

**Datum:** 11 december 2026  
**Veckodag:** Fredag  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**10:30–11:00 – Dokumentation och planering**

Arbetsdagen började senare än planerat eftersom jag försov mig och missade morgonens videomöte.

Jag började arbetsdagen med att dokumentera och planera dagens arbete. Fokus låg på att starta utvecklingsmiljön och fortsätta verifiera MixerLabs databasintegration.

**11:00–12:00 – Uppstart av utvecklingsmiljön och inledande tester**

Började med att starta och kontrollera projektets utvecklingsmiljö.

Genomförda moment:

- Loggade in på Infisical med `infisical login`.
- Startade Docker Compose via Infisical med `infisical run -- docker compose up -d`.
- Kontrollerade containrarnas status med `docker ps`.
- Verifierade att `studio-bass-api` hade statusen `healthy`.
- Kontrollerade att `mixer-api` var igång.
- Verifierade att både Mixer- och Studio Bass-databaserna hade statusen `healthy`.
- Startade frontend med `npm run dev`.
- Öppnade MixerLab och kontrollerade att sidan laddades.

**12:00–13:00 – Lunch**

**13:00–16:30 – CRUD-testning av MixerLabs databasintegration**

Fortsatte verifieringen av att MixerLab kan kommunicera med Java-backenden och hantera sparade mixar.

Testade de olika CRUD-funktionerna genom API-anrop.

**POST – Skapa en mix**

Skickade en POST-förfrågan till `/mixes`.

Resultat:

- API:t returnerade `201 Created`.
- En ny mix med namnet `Test5_All_the_things_big_band` skapades.
- Den nya mixen fick ID 4.

**GET – Hämta sparade mixar**

Skickade en GET-förfrågan till `/mixes`.

Resultat:

- API:t returnerade tre sparade mixar.
- Mixarna hade ID 3, 1 och 4.
- Svaret innehöll bland annat namn, backtrack-ID, EQ-inställningar och track-ID:n.

Öppnade därefter mix med ID 4 i MixerLab och verifierade att följande information återställdes:

- Mixens namn.
- Vald backtrack.
- EQ-inställningar.
- Valda spår.

**PUT – Uppdatera en mix**

Skickade en PUT-förfrågan till `/mixes/4`.

Ändrade värdet för `highFrequency` från 100 till 94.

Resultat:

- API:t returnerade `200 OK`.
- En efterföljande GET-förfrågan visade att det nya värdet 94 hade sparats.

**DELETE – Ta bort en mix**

Skickade en DELETE-förfrågan till `/mixes/4`.

Resultat:

- API:t returnerade `204 No Content`.
- Kontrollerade därefter frontendens lista över sparade mixar.
- Mixen hade försvunnit från listan.

**Verifiering av autentisering och CORS**

Testade även användarendpointen `/api/users/me`.

Resultat:

- GET-anropet returnerade `200 OK`.
- OPTIONS-anropet för preflight returnerade `200 OK`.
- CORS fungerade för den testade endpointen.

Testade även att öppna `http://localhost:8080/mixes` direkt i webbläsarens adressfält.

Resultatet blev `401 Unauthorized`. Detta berodde på att det direkta anropet inte skickade med någon JWT-token. Det är förväntat eftersom Mixer-endpointsen kräver autentisering.

**Genomgång av acceptanskriterier i Trello**

Gick igenom de fem acceptanskriterierna för arbetet med MixerLabs databasintegration.

Kontrollerade bland annat att:

- Användaren kan spara flera mixar.
- Mixar kan sparas från MixerLab.
- Mixarna hämtas från databasen.
- Sparade mixar kan återställas efter att sidan laddats om.
- Funktionerna för att hantera mixar fungerar tillsammans med den nya lösningen.

Samtliga fem kriterier bedömdes vara uppfyllda utifrån den genomförda verifieringen. De första fyra markerades som klara i Trello. Det sista kriteriet bedömdes också som uppfyllt.

Trello-status:

Kriterium 1–4: Markerade som klara.

Kriterium 5: Bedömdes som uppfyllt, men statusen hade ännu inte markerats som klar i Trello.

**16:30–17:00 – Dokumentation och avslutning**

Dokumenterade dagens arbete, testresultat och verifierade funktioner.

Förberedde anteckningar om det fortsatta arbetet med MixerLab.

### 2. Tekniker och verktyg

- Java och Spring Boot.
- PostgreSQL.
- Flyway.
- Docker och Docker Compose.
- Infisical CLI.
- Hibernate och Spring Data JPA.
- Spring Security och JWT-autentisering.
- REST API.
- React och TypeScript.
- Git och GitHub.
- Trello.
- PowerShell.
- IntelliJ IDEA.
- Visual Studio Code.

### 3. Problem och lösningar

**Problem 1 – Direktanrop till Mixer-endpoint utan autentisering**

När jag öppnade `http://localhost:8080/mixes` direkt i webbläsarens adressfält returnerade API:t `401 Unauthorized`.

**Förklaring:**

Det direkta anropet skickade inte med någon JWT-token. Eftersom Mixer-endpointsen kräver autentisering kunde API:t inte godkänna förfrågan.

**Resultat:**

Detta bedömdes vara förväntat beteende och inte ett fel i implementationen. Autentiseringen fungerade enligt den avsedda säkerhetskonfigurationen.

**Problem 2 – Verifiering av att uppdateringar sparas korrekt**

Det var viktigt att kontrollera att en ändring som skickades via PUT verkligen sparades i databasen och inte bara visades tillfälligt i svaret.

**Lösning:**

Efter PUT-anropet skickade jag en ny GET-förfrågan och kontrollerade att `highFrequency` hade ändrats från 100 till 94.

Resultatet bekräftade att uppdateringen hade sparats.

### 4. Ny kunskap

- Fick ytterligare praktisk erfarenhet av att verifiera CRUD-funktioner genom REST API-anrop.
- Fick erfarenhet av att kontrollera svarskoderna `201 Created`, `200 OK`, `204 No Content` och `401 Unauthorized`.
- Fördjupade förståelsen för hur frontendens MixerLab hämtar och återställer sparade mixar från Java-backenden.
- Fick ytterligare erfarenhet av att verifiera att uppdateringar verkligen sparas genom att läsa tillbaka informationen med GET.
- Bekräftade hur JWT-autentisering påverkar direkta API-anrop från webbläsaren.
- Fick ytterligare erfarenhet av att starta utvecklingsmiljön med Infisical och Docker Compose.
- Fick erfarenhet av att gå igenom och verifiera acceptanskriterier i Trello.

### 5. Reflektion

Dagens arbete fokuserade framför allt på att verifiera att MixerLabs databasintegration fungerar från frontend till Java-backend.

Efter att ha startat utvecklingsmiljön kunde jag genomföra tester av samtliga grundläggande CRUD-funktioner. Jag kunde skapa en ny mix, hämta sparade mixar, uppdatera en befintlig mix och ta bort den igen.

Det var särskilt viktigt att kontrollera att informationen återställdes korrekt när jag öppnade en sparad mix i MixerLab. Jag verifierade även att en uppdatering av EQ-inställningarna verkligen sparades genom att hämta mixen på nytt efter PUT-anropet.

Jag testade också autentiseringen och CORS för användarendpointen. Att ett direktanrop till `/mixes` returnerade `401 Unauthorized` var förväntat eftersom anropet saknade JWT-token.

Efter dagens tester kunde jag gå igenom acceptanskriterierna i Trello. Samtliga fem bedömdes vara uppfyllda, och de första fyra markerades som klara.

Dagens arbete visar att de grundläggande funktionerna för att spara och hantera flera mixar fungerar i den nya lösningen.

Nästa steg blir att fortsätta granska och testa användarflödet i MixerLab, bland annat navigeringen mellan MixerLab och listan över sparade mixar.

### Arbetstid

- 10:30–11:00 – Dokumentation och planering.
- 11:00–12:00 – Uppstart av utvecklingsmiljön och inledande tester.
- 12:00–13:00 – Lunch.
- 13:00–16:30 – CRUD-testning, autentisering, CORS och genomgång av acceptanskriterier.
- 16:30–17:00 – Dokumentation och avslutning.

**Planerad arbetstid:** 10:30–17:00.  
**Arbetstid exklusive lunch:** 5 timmar och 30 minuter.

### Sammanfattning av dagen

Arbetsdagen började klockan 10:30 eftersom jag försov mig och missade morgonens videomöte. Jag började med dokumentation och planering innan jag startade utvecklingsmiljön med Infisical och Docker Compose.

Efter att ha kontrollerat att backend, databaser och frontend var igång fortsatte jag med att verifiera MixerLabs databasintegration.

Jag genomförde tester av samtliga CRUD-funktioner. En ny mix skapades med POST och returnerade `201 Created`. Med GET kunde jag hämta de sparade mixarna och verifiera att informationen återställdes korrekt i MixerLab.

Jag testade även uppdatering med PUT. EQ-värdet `highFrequency` ändrades från 100 till 94, och en efterföljande GET-förfrågan bekräftade att ändringen hade sparats.

Därefter testade jag DELETE och fick `204 No Content`. Jag kontrollerade även att mixen hade försvunnit från frontendens lista.

Jag verifierade dessutom användarendpointen `/api/users/me`, där både GET och OPTIONS fungerade med svarskoderna `200 OK`. Ett direktanrop till `/mixes` utan JWT returnerade `401 Unauthorized`, vilket var förväntat.

Avslutningsvis gick jag igenom de fem acceptanskriterierna i Trello. Samtliga bedömdes vara uppfyllda och de första fyra markerades som klara.

Dagens tester bekräftar att de grundläggande funktionerna för att skapa, hämta, uppdatera och ta bort sparade mixar fungerar.

Nästa steg är att fortsätta verifiera användarflödet i MixerLab och undersöka navigeringen mellan MixerLab och sidan med sparade mixar.

--
