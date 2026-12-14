# Daglig loggbok – LIA

**Datum:** Måndag 14 december 2026  
**Arbetsplats:** Chain Of Sounds

### 1. Arbetsuppgifter

**09:30–10:20 – Videomöte**

Deltog i ett videomöte tillsammans med:

- Johan Hellberg, projektledare
- Nikola Mirosavljevic
- Sakarias Eriksson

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

### 2. Tekniker och verktyg

- Git och GitHub
- Git revert
- Git stash
- Git status och Git log
- Dokumentation av pågående utvecklingsarbete

### 3. Problem och lösningar

**Problem:** En merge av `dev` till feature-branchen ledde till att tidigare utvecklad MixerLab-funktionalitet återställdes.

**Lösning:** Identifierade revert-mergen i Git-historiken och ångrade den med `git revert -m 1`. Skapade och pushade en ny commit.

Lokala ändringar och två databasbackuper skyddades med Git Stash och återfördes efter återställningen.

### 4. Ny kunskap

Fick ytterligare erfarenhet av att hantera revert av merge-commits i Git, använda Git Stash för att skydda lokala ändringar och återställa funktionalitet utan att skriva om Git-historiken.

### 5. Reflektion

Förmiddagen blev mer stressig än planerat på grund av problemen med mergen. Arbetet krävde felsökning och försiktighet för att säkerställa att tidigare utveckling, lokala ändringar och databasbackuper inte gick förlorade.

Återställningen är nu genomförd och pushad till GitHub. Jag behöver nu skapa en tydligare planering för resten av arbetsdagen.

### Arbetstid

- 09:30–10:20 – Videomöte.
- 10:20–10:50 – Återställning av feature-branchen.
- 10:50–12:00 – Dokumentation och planering.
- 12:00–13:00 – Planerad lunch.

### Sammanfattning av dagen

Förmiddagen ägnades åt ett videomöte, återställning av feature-branchen efter en merge med `dev` samt dokumentation av det pågående arbetet.

MixerLab-funktionaliteten från PR #265 har återställts och pushats till GitHub genom commit `54a4b2897`. Tidigare lokala ändringar och databasbackuper har bevarats.

**Status:** Arbetet med Git-återställningen är genomfört. Planeringen för resterande arbetsdag återstår.

--
