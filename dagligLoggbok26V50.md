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

**13:00–15:20 – Felsökning och återställning av lokal PostgreSQL-databas**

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

**15:20–15:30 – Konfiguration med Infisical och uppstart av backend**

Vid det första försöket att starta backend direkt med Docker Compose misslyckades uppstarten eftersom miljövariablerna `IDENTITY_AUTHORITY` och `IDENTITY_AUDIENCE` saknade värden.

Undersökte projektets miljökonfiguration och konstaterade att de riktiga värdena hämtas från Infisical.

Startade därefter backend med följande kommando från projektroten:

`infisical run --env=dev -- docker compose up -d --build studio-bass-api`

Infisical injicerade 56 miljövariabler. Docker byggde om och återskapade API-containern.

**15:30–15:20 – Kontroll av Flyway och backendens uppstart**

Granskade backendens loggar efter uppstarten.

Resultatet visade:

- Flyway validerade samtliga 29 migrationer utan fel.
- Databasschemat rapporterades vara på version 29.
- Flyway rapporterade att schemat var uppdaterat och att inga ytterligare migrationer behövde köras.
- Hibernate kunde ansluta till PostgreSQL.
- Tomcat startade på port 8080.
- Spring Boot rapporterade att applikationen hade startat korrekt.

Det ursprungliga checksummeproblemet för V26 är därmed löst i den nya lokala databasen.

**Återstående arbete:**

- Kontrollera migrationshistoriken direkt i PostgreSQL.
- Gå igenom `MixFlywayMigrationIT.java` och kontrollera integrationstesternas resultat.
- Fortsätta verifiera MixerLabs databasintegration.
- Dokumentera dagens slutliga resultat och återstående arbete.

### 2. Tekniker och verktyg

- Java och Spring Boot.
- PostgreSQL 16.
- Flyway.
- Docker och Docker Compose.
- Infisical CLI.
- Hibernate och Spring Data JPA.
- Git och GitHub.
- PowerShell.
- IntelliJ IDEA.
- JUnit och Testcontainers – planerade för fortsatt verifiering.

### 3. Problem och lösningar

**Problem 1 – Flyway checksum mismatch för V26**

Den lokala databasen hade en äldre registrerad V26-migration som skapade tabellerna `mixes` och `mix_tracks`.

Migrationen hade senare ändrats och flyttats till V29, samtidigt som V26–V28 användes för nya användarkolumner.

Detta orsakade en checksumme-konflikt eftersom den lokala databasen fortfarande hade den gamla V26-migrationen registrerad.

**Lösning:**

I stället för att använda `flyway repair` eller manuellt ändra migrationshistoriken beslutade jag att återställa den lokala PostgreSQL-databasen.

Den gamla Docker-volymen togs bort och en ny databas skapades. Därefter kunde Flyway validera samtliga 29 migrationer utan checksummefel.

**Problem 2 – Saknade Identity-miljövariabler**

Vid första uppstartsförsöket med Docker Compose saknades värden för:

- `IDENTITY_AUTHORITY`
- `IDENTITY_AUDIENCE`

Spring Boot kunde därför inte binda konfigurationen till `IdentityProperties` och avbröt uppstarten.

**Lösning:**

Undersökte miljökonfigurationen och konstaterade att projektet använder Infisical för att tillhandahålla miljövariablerna.

Startade backend via Infisical CLI med utvecklingsmiljön `dev`. Därefter kunde Docker Compose återskapa och starta API-containern korrekt.

### 4. Ny kunskap

- Fick ytterligare erfarenhet av hur Flyway hanterar migrationshistorik och checksummevalidering.
- Fick praktisk erfarenhet av att återställa en lokal PostgreSQL-databas genom att ta bort och återskapa en Docker-volym.
- Fördjupade förståelsen för skillnaden mellan databasens faktiska schema och Flyways registrerade migrationshistorik.
- Fick ytterligare förståelse för hur Infisical CLI injicerar miljövariabler i en Docker Compose-process.
- Bekräftade att en ny lokal databas kan byggas upp med projektets nuvarande 29 migrationer utan checksummefel.

### 5. Reflektion

Dagens huvudsakliga arbete handlade om att lösa Flyway-problemet som under en längre tid hindrat Java-backenden från att starta korrekt.

Efter flera felsökningsförsök valde jag att återställa den lokala PostgreSQL-databasen i stället för att fortsätta försöka reparera den gamla migrationshistoriken.

Det var viktigt att först säkerställa att en fungerande backup fanns innan databasen återställdes.

Efter återställningen uppstod ytterligare ett problem med saknade Identity-miljövariabler. Detta löstes genom att starta Docker Compose via Infisical.

Det positiva resultatet är att Flyway nu har validerat samtliga 29 migrationer och att Spring Boot har startat utan migrationsfel.

Det innebär att jag äntligen har en fungerande lokal databas med den nuvarande migrationsordningen. Nästa steg blir att verifiera databasschemat och fortsätta med integrationstesterna för MixerLabs databasintegration.

### Arbetstid

- 09:30–10:30 – Daily Scrum / Sprintplaneringsmöte.
- 10:30–12:00 – Dokumentation och privat ärende.
- 12:00–13:00 – Lunch.
- 13:00–15:30 – Felsökning, återställning av PostgreSQL och uppstart av backend.
- 15:30–17:00 – Planerad fortsatt verifiering, testning och dokumentation.

**Planerad arbetstid:** 09:30–17:00.  
**Effektiv arbetstid:** Fastställs vid arbetsdagens slut.

### Sammanfattning av dagen

Dagen inleddes med ett daily scrum- och sprintplaneringsmöte tillsammans med Nisse Palm, Johan Hellberg och mina kurskamrater. Vi gick igenom föregående veckas arbete och planerade den kommande veckan.

Efter mötet arbetade jag med dokumentation och sammanställde information om det pågående utvecklingsarbetet.

Efter lunch fortsatte jag felsökningen av Flyway-problemet. Eftersom den lokala databasens migrationshistorik innehöll en gammal V26-registrering som inte längre stämde överens med projektets nuvarande migrationsordning beslutade jag att återställa den lokala PostgreSQL-databasen.

Jag tog bort den gamla Docker-volymen och skapade en ny databas. Därefter uppstod ett problem med saknade Identity-miljövariabler vid uppstarten av backend. Jag löste detta genom att använda Infisical CLI för att injicera projektets utvecklingsmiljövariabler.

Det slutliga resultatet blev att Flyway kunde validera samtliga 29 migrationer och rapporterade att databasschemat var uppdaterat till version 29. Spring Boot startade därefter korrekt och API:t kördes på port 8080.

Det ursprungliga Flyway-problemet är därmed löst i den lokala utvecklingsmiljön. Fortsatt arbete kommer att fokusera på att kontrollera migrationshistoriken, köra integrationstester och verifiera MixerLabs databasintegration.

--
