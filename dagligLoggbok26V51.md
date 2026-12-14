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

Återställningen genomfördes framgångsrikt.

**10:50–12:00 – Dokumentation och planering**

Dokumenterade det pågående arbetet och gick igenom dagens situation efter Git-återställningen.

Ingen färdig planering för resten av arbetsdagen har ännu gjorts.

**12:00–13:00 – Lunch**

Planerad lunch.

### 2. Tekniker och verktyg

- Git och GitHub
- Git revert
- Git stash
- Git status och Git log
- React och TypeScript (planerade UI-ändringar)
- Dokumentation av pågående utvecklingsarbete

### 3. Problem och lösningar

**Problem:** En merge av `dev` till feature-branchen ledde till att tidigare utvecklad MixerLab-funktionalitet återställdes.

**Lösning:** Identifierade revert-mergen i Git-historiken och ångrade den med `git revert -m 1`. Skapade och pushade en ny commit.

Lokala ändringar och två databasbackuper skyddades med Git Stash och återfördes efter återställningen.

### 4. Ny kunskap

Fick ytterligare erfarenhet av att hantera revert av merge-commits i Git, använda Git Stash för att skydda lokala ändringar och återställa funktionalitet utan att skriva om Git-historiken.

### 5. Reflektion

Förmiddagen blev mer stressig än planerat på grund av problemen med mergen. Arbetet krävde felsökning och försiktighet för att säkerställa att tidigare utveckling, lokala ändringar och databasbackuper inte gick förlorade.

Återställningen är nu genomförd och pushad till GitHub.

Mötet resulterade också i flera förslag på förbättringar av MixerLab. Dessa behöver tas med i planeringen av det fortsatta arbetet.

### Arbetstid

- 09:30–10:20 – Videomöte.
- 10:20–10:50 – Återställning av feature-branchen.
- 10:50–12:00 – Dokumentation och planering.
- 12:00–13:00 – Planerad lunch.

### Sammanfattning av dagen

Förmiddagen ägnades åt ett videomöte, återställning av feature-branchen efter en merge med `dev` samt dokumentation av det pågående arbetet.

MixerLab-funktionaliteten från PR #265 har återställts och pushats till GitHub genom commit `54a4b2897`. Tidigare lokala ändringar och databasbackuper har bevarats.

Fyra förslag på UI- och funktionsförbättringar i MixerLab har dokumenterats inför fortsatt planering.

**Status:** Git-återställningen är genomförd. Johans förslag är dokumenterade men ännu inte genomförda.

--
