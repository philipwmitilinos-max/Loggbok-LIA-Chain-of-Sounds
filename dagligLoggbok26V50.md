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

**13:00–13:30 – Genomgång av MixerLabs user story och planering**

Planerat arbete:

- Gå igenom user storyn för att spara MixerLab-mixes i en databas i stället för i webbläsarens `localStorage`.
- Gå igenom acceptanskriterierna.
- Kontrollera vad som redan är implementerat och vad som återstår.
- Gå igenom föregående veckas dokumentation om Flyway-problemet.

**13:30–15:00 – Fortsatt felsökning av Flyway**

Planerat arbete:

- Fortsätta undersöka checksummefelet för migration V26.
- Jämföra databasens migrationshistorik med migrationsfilerna i den aktuella feature-branchen och `origin/dev`.
- Undersöka hur migrationsordningen ska hanteras efter att mix-migreringen flyttats från V26 till V29.
- Kontrollera att lösningen inte påverkar befintliga databastabeller eller användardata.

**15:00–16:00 – Kontroll av backend och integrationstester**

Planerat arbete:

- Försöka få Java-backenden att starta korrekt i Docker.
- Kontrollera backendens loggar efter eventuella Flyway-fel.
- Gå igenom `MixFlywayMigrationIT.java` och kontrollera dess antaganden om migrationsversionerna.
- Undersöka vilka tester som behöver köras när backendens uppstart fungerar.

**16:00–17:00 – Dokumentation och sammanställning**

Planerat arbete:

- Dokumentera dagens felsökning och eventuella lösningar.
- Uppdatera statusen för MixerLabs user story.
- Sammanställa vad som är genomfört, påbörjat och återstår.
- Planera nästa steg för databasintegrationen.

### 2. Tekniker och verktyg

Planerade tekniker och verktyg:

- Java och Spring Boot.
- React och TypeScript.
- PostgreSQL.
- Flyway.
- Docker och Docker Compose.
- Testcontainers.
- JUnit och Maven Wrapper.
- Git och GitHub.
- IntelliJ IDEA.
- Visual Studio Code.

### 3. Problem och lösningar

**Kvarstående problem från föregående vecka – Flyway checksum mismatch**

Backendens uppstart blockeras fortfarande av ett checksummefel för migration V26.

Den tidigare konflikten med dubbla migrationsversioner har åtgärdats lokalt genom att mix-migreringen flyttats till V29.

**Planerad åtgärd:**

Fortsätta jämföra databasens migrationshistorik med migrationsfilerna i Git och undersöka hur problemet kan lösas utan att påverka befintlig information.

Ingen `flyway repair` eller ändring av databasens migrationshistorik ska genomföras utan att migrationsproblemet först har utretts.

### 4. Ny kunskap

Kompletteras efter dagens arbete utifrån vilka problem som har undersökts och vilka lösningar som eventuellt har genomförts.

### 5. Reflektion

Dagen inleddes med ett längre scrum- och sprintplaneringsmöte där vi gick igenom föregående veckas arbete och planerade den kommande veckan.

Mitt huvudsakliga fokus den här veckan är att fortsätta arbetet med MixerLabs databasintegration.

En viktig förutsättning för att kunna testa frontendens sparfunktion är att Java-backenden kan starta korrekt och kommunicera med PostgreSQL-databasen.

Därför planerar jag att prioritera Flyway-problemet och därefter fortsätta med integrationstesterna.

### Arbetstid

- 09:30–10:30 – Daily Scrum / Sprintplaneringsmöte.
- 10:30–12:00 – Dokumentation av mötet och pågående arbete samt ett privat ärende.
- 12:00–13:00 – Lunch.
- 13:00–13:30 – Genomgång av user story och acceptanskriterier.
- 13:30–15:00 – Planerad felsökning av Flyway.
- 15:00–16:00 – Planerad kontroll av backend och integrationstester.
- 16:00–17:00 – Planerad dokumentation och sammanställning.

**Planerad arbetstid:** 09:30–17:00.

**Effektiv arbetstid:** Fastställs vid arbetsdagens slut.

### Sammanfattning av dagen

Dagen började med ett daily scrum- och sprintplaneringsmöte tillsammans med Nisse Palm, Johan Hellberg och mina kurskamrater. Vi gick igenom föregående veckas arbete och planerade vad som ska genomföras under den kommande veckan.

Efter mötet arbetade jag med dokumentation och sammanställde information om det pågående utvecklingsarbetet.

Efter lunch är planen att fortsätta arbetet med MixerLabs databasintegration. Det första steget är att gå igenom user storyns acceptanskriterier och därefter fortsätta felsökningen av Flyway-problemet som hindrar Java-backenden från att starta korrekt.

Dagens planerade arbete avslutas med dokumentation och sammanställning av vad som har genomförts och vad som återstår.

--
