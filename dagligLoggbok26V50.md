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

**10:05–cirka 11:30 – Felsökning och korrigering av Flyway-migrationer**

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

**Cirka 11:30–11:45 – Uppstart och verifiering av backend**

Byggde om Docker-imagen och startade backend via Infisical med följande kommando:

`infisical run --env=dev -- docker compose up -d --build studio-bass-api`

Kontrollerade därefter backend-loggarna.

Resultatet visade:
- Flyway validerade samtliga 29 migrationer.
- Databasen hade aktuell migrationsversion 29.
- Ingen ytterligare migration behövde köras.
- Hibernate och JPA startade korrekt.
- Tomcat startade på port 8080.
- Spring Boot startade utan migrationsfel.

**Cirka 11:45–12:00 – Git-commit och push**

Registrerade namnändringen från V26 till V29 som en separat Git-commit.

Commit:

`485013d26 Rename mix tables migration to V29`

Ändringen pushades framgångsrikt till GitHub på branchen:

`feature/mixerlab-database-persistence-java`

Den tidigare säkerhetsändringen i `SecurityConfigDev.java`, med commit `e69e74061`, ligger också kvar på branchen.

**Cirka 12:00–12:10 – Skapande och verifiering av ny databassäkerhetskopia**

Efter att backend startat korrekt skapades en ny säkerhetskopia av den aktuella PostgreSQL-databasen.

Den tidigare säkerhetskopian bytte namn från:

`studio_bass_backup.dump`

till:

`studio_bass_backup_2026-12-07.dump`

En ny säkerhetskopia skapades:

`studio_bass_backup_2026-12-08.dump`

Den nya säkerhetskopian kontrollerades med `pg_restore --list`.

Verifieringen visade att den innehåller bland annat:
- `mixes`
- `mix_tracks`
- `flyway_schema_history`
- `users`
- `profiles`
- `user_roles`

Jag läste även migrationshistoriken direkt från säkerhetskopian.

**Bekräftat resultat:**
- V26 – `add_user_email_and_marketing_consent`
- V27 – `add_user_first_name`
- V28 – `add_user_mailerlite_optout_pending`
- V29 – `create_mixes_tables`

Samtliga 29 migrationer var registrerade med lyckad status (`success = true`).

**12:00–13:00 – Lunch**

**13:00–17:00 – Planerad fortsatt utveckling och verifiering av MixerLab**

Följande arbete återstår att genomföra:
- Kontrollera Git-status och säkerställa att säkerhetskopiorna inte inkluderas i Git.
- Testa frontendens funktioner för att spara och hämta mixar.
- Testa uppdatering och borttagning av mixar.
- Verifiera att JWT-autentisering fungerar för samtliga Mixer-endpoints.
- Dokumentera eventuella problem och slutresultat.

### 2. Tekniker och verktyg

- Java och Spring Boot.
- PostgreSQL 16.
- Flyway.
- Docker och Docker Compose.
- Infisical CLI.
- Hibernate och Spring Data JPA.
- Spring Security och JWT.
- React och TypeScript.
- Git och GitHub.
- PowerShell.
- IntelliJ IDEA.
- Maven och JUnit 5.
- PostgreSQL-verktygen `pg_dump` och `pg_restore`.

### 3. Problem och lösningar

**Problem – Dubbla Flyway-migrationer med versionsnummer 26**

Vid uppstart av backend den 7 december upptäcktes två migrationsfiler med samma versionsnummer:

- `V26__create_mixes_tables.sql`
- `V26__add_user_email_and_marketing_consent.sql`

Detta hindrade Spring Boot från att starta eftersom Flyway inte tillåter två migrationer med samma versionsnummer.

Undersökningen visade att den gamla mixmigrationen fortfarande var registrerad i Git och fanns kvar i arbetskatalogen, trots att den nya V29-filen redan hade skapats.

**Lösning:**

Den gamla `V26__create_mixes_tables.sql` togs bort från arbetskatalogen.

Därefter registrerades ändringen korrekt i Git som en namnändring:

`V26__create_mixes_tables.sql` → `V29__create_mixes_tables.sql`

Maven-projektet byggdes om från grunden med `clean package`, vilket säkerställde att gamla byggartefakter inte följde med.

Den färdiga JAR-filen kontrollerades och innehöll endast rätt V26- och V29-migrationer.

Efter ombyggnad av Docker-imagen kunde Flyway validera samtliga 29 migrationer och backend startade korrekt.

**Problem – Hantering av Git och migrationsändringen**

Vid den tidigare committen den 7 december separerades säkerhetsändringen från migrationsändringen. Det ledde till att namnändringen inte blev inkluderad i den commit som pushades.

**Lösning:**

Migrationsändringen registrerades separat och Git identifierade den som en namnändring på 100 %.

Commit `485013d26` skapades och pushades till GitHub.

**Databassäkerhetskopiering**

För att bevara både den tidigare och den aktuella databasversionen bytte den äldre säkerhetskopian namn till `studio_bass_backup_2026-12-07.dump`.

En ny säkerhetskopia skapades efter att databasen hade uppdaterats till Flyway version 29.

Den nya säkerhetskopian verifierades genom att kontrollera både databasobjekten och Flyways migrationshistorik.

### 4. Ny kunskap

Dagens arbete gav ytterligare erfarenhet av:

- Flyways hantering av migrationsversioner och migrationshistorik.
- Hur Git identifierar och hanterar namnändringar av filer.
- Hur felaktigt hanterade Git-staging-ändringar kan påverka det lokala arbetsläget.
- Mavens `clean package` och hur gamla byggartefakter kan påverka den färdiga JAR-filen.
- Hur man kontrollerar innehållet i en Spring Boot JAR-fil med `jar tf`.
- Hur Docker-imagen byggs om och startas med miljövariabler från Infisical.
- Hur PostgreSQL-databaser säkerhetskopieras med `pg_dump`.
- Hur säkerhetskopior verifieras med `pg_restore`.
- Hur Flyways migrationshistorik kan läsas direkt från en säkerhetskopia utan att återställa databasen.

### 5. Reflektion

Dagens arbete handlade till stor del om att lösa migrationskonflikten som uppstod under föregående arbetsdag.

Efter att ha undersökt Git-statusen och migrationsfilerna kunde jag identifiera att den gamla V26-migrationen fortfarande fanns kvar i arbetskatalogen. Jag korrigerade detta genom att ta bort den gamla filen och registrera namnändringen till V29 korrekt i Git.

Efter en ren Maven-byggning passerade samtliga 358 tester. Den färdiga JAR-filen innehöll rätt migrationsfiler och Docker-backend kunde starta utan problem.

Flyway validerade samtliga 29 migrationer och databasen var uppdaterad till version 29.

Jag skapade även en ny säkerhetskopia av databasen och verifierade att den innehöll rätt tabeller och migrationshistorik. Därmed har jag både den tidigare säkerhetskopian från den 7 december och en ny verifierad säkerhetskopia från den 8 december.

Det känns bra att äntligen ha löst problemet och fått backend att starta korrekt igen.

Nästa mål är att gå vidare med testning av hela MixerLab-flödet från frontend till backend. Jag behöver verifiera att användare kan spara, hämta, uppdatera och radera sina mixar samt att JWT-autentiseringen fungerar som förväntat.

### Arbetstid

- 09:30–09:45 – Daily Stand-up.
- 09:45–10:05 – Dokumentation av mötet och pågående arbete.
- 10:05–cirka 11:30 – Felsökning och korrigering av Flyway-migrationer samt ren Maven-byggning och testning.
- Cirka 11:30–11:45 – Docker-uppbyggnad och verifiering av backend.
- Cirka 11:45–12:00 – Git-commit och push.
- Cirka 12:00–12:10 – Skapande och verifiering av ny databassäkerhetskopia.
- 12:00–13:00 – Lunch.
- 13:00–17:00 – Planerad fortsatt utveckling och testning.

**Planerad arbetstid:** 09:30–17:00.  
**Effektiv arbetstid:** Fastställs vid arbetsdagens slut.

### Sammanfattning av dagen

Dagen inleddes med ett Daily Stand-up-möte och dokumentation av pågående arbete.

Huvuduppgiften var att lösa konflikten mellan två Flyway-migrationer med samma versionsnummer. Efter att ha undersökt Git-statusen och migrationsfilerna kunde jag korrigera namnändringen från V26 till V29.

Projektet byggdes därefter om från grunden med Maven. Samtliga 358 tester passerade utan fel. Den nya JAR-filen kontrollerades och innehöll rätt migrationsfiler.

Backend byggdes om och startades via Infisical och Docker. Flyway validerade samtliga 29 migrationer, databasen var uppdaterad till version 29 och Spring Boot startade korrekt på port 8080.

Migrationsändringen committades och pushades till GitHub med commit `485013d26`.

Jag skapade även en ny databassäkerhetskopia från den aktuella databasen. Den tidigare säkerhetskopian från den 7 december bevarades under ett nytt filnamn. Den nya säkerhetskopian från den 8 december verifierades och innehöll samtliga 29 lyckade Flyway-migrationer, inklusive V29.

Dagens huvudsakliga problem är därmed löst. Nästa arbetsmoment är att fortsätta med frontendtestning och verifiera MixerLabs funktioner för att spara, hämta, uppdatera och radera mixar med JWT-autentisering.
--
