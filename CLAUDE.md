# CLAUDE.md — roadchanger.com

Šis fails ir obligāti jāizlasa katras sesijas sākumā. Te ir projekta noteikumi un konteksts.

## Valoda un komunikācija

- Atbildi latviski. Lietotājs raksta latviski, bieži bez garumzīmēm — tas ir normāli.
- Ja lietotājs saka **"nekode"** — tikai analizē / atbildi, NEMAINI kodu.
- Lietotājs bieži sūta screenshotus — vispirms uzmanīgi apskati tos, tad apraksti, ko redzi, un tikai tad labo.
- Nekad neizdomā un nepievieno tekstus, kurus lietotājs nav teicis. Lapas tekstus maina TIKAI ar viņa precīzo formulējumu.
- Strādā mazos, konkrētos soļos — viena izmaiņa, parādi rezultātu, gaidi apstiprinājumu.

## Repo struktūra

- Viss lapas saturs dzīvo repo apakšmapē **`roadchanger/`** (t.i., `roadchanger/index.html`, `roadchanger/dj/index.html` utt.). Repo sakne satur tikai šo mapi un CLAUDE.md.
- Lokālais klons: `/Users/emilsasmanis/Documents/roadchanger`. GitHub: `siamumbai/roadchanger` (branch `main`).

## Svētie dizaina noteikumi

1. **Fluid dizains.** Visi teksti, rindkopas, paddingi un izkārtojums saglabājas VIZUĀLI IDENTISKI jebkurā ekrāna izmērā un jebkurā zoom līmenī. Līdzekļi: `clamp()`, `rem`, `vw`, `aspect-ratio`, procenti. Jebkura izmaiņa nedrīkst salauzt šo principu.
2. **"Pārkārto secībā: 1, 2, 3"** nozīmē: katra bilde pārvietojas KOPĀ ar savu numuru un savu izmēru (nevis tikai numuri/labels mainās vietām). Bilžu kopējās kolāžas izmērs paliek nemainīgs.
3. **Katrs fails vienmēr saucas `index.html`** un dzīvo savā mapē (sakne, `dj/`, `fire/`, `rider/`, `lights/`, `video/`, `thanks/`). URL bez `.html`.
4. **Mobile labojumi tikai media query iekšienē** — desktop skats paliek neskarts, ja nav teikts citādi.
5. Kad labo "Get in touch" formu vai jebko ar to saistītu — to pašu izmaiņu veic VISĀS lapās, kur forma ir (main, dj, fire, arfa, rozes).

## Dizaina sistēma

- Fonti: **Libre Baskerville** (virsraksti, serif) + **Lato** (pamatteksts, sans), Google Fonts.
- Krāsas:
  - Fons (krēms): `#FFFBF5`
  - Alternatīvais gaišais fons (dzeltenīgs): `#FDF5E6` (arī `#FEF9F2`)
  - Tumšā sadaļa (booking) un tumšais teksts: `#2C2416`
  - Brūnais akcents (links, pogas, izcēlumi): `#B07320`
  - Brūnā svītra (divider): `#C4A06A` — galvenajā lapā tai jāiet NO MALAS LĪDZ MALAI bez atstarpēm; tā atdala balto fonu (augšā) no dzeltenīgā "The artist" fona (apakšā)
  - Apmales: `#E0CCA4`, headera apakšlīnija `#EAD9B8`
  - Pieklusinātais teksts: `#6B5035`, `#7A5C38`
  - Footer fons: `#1E1810`, footer augšlīnija `#3D3020`
- Sekciju paddings desktopā: `5rem 3rem`. Get in touch sadaļa (visās lapās ar formu): `padding: 5rem 2rem`, iekšējais `max-width: 1158px` (2026-11-16, lai sakrīt ar /rozes/ kolāžas malu). Footer: `padding: 2rem 3rem; margin: 0` (tieši pēc booking sadaļas, bez baltas atstarpes apakšā).
- Lapām ir `zoom: 0.9` (vienāds visās lapās — main, dj, fire, arfa, rozes).
- Kartiņu stils: noapaļoti stūri (8–12px), `border: 0.5px solid #E0CCA4`, viegla ēna `rgba(44,36,22,~0.07)`.
- Media query lūzumpunkti: `768px` (un vietām `480px`).

## Lapu struktūra (stāvoklis 2026-08)

- `/` — galvenā lapa. Hero ("DJ. Saxophone. One performance.", hero.jpg, "Riga, Latvia") → **Seven experiences** (DJ with live saxophone → WATCH VIDEO uz /dj/; Roadchanger Fire Show → /fire/; Live Harp; Piano lounge) → **My Creative Collaborators** (Live Roses; Live Eyes; Live Painting; kartiņām ciparu nav, tagi datorā piespiesti pie apakšas; Live Harp un Live Roses bez tagiem, ar SEE MORE pogu: Live Harp → /arfa/, Live Roses → /rozes/) → **Need Sound and Lights?** (SEE MORE → /lights/) → brūnā svītra → **The artist** (Emīls Ašmanis aka DJ Roadchanger, about.jpg) → **Get in touch** (tumšā sadaļa) → footer.
- `/arfa/` — Live Harp lapa: augšā "Live Performance" + virsraksts kā /dj/, tad 7 bilžu kolāža (`arfa1`–`arfa4`, `arfa6`–`arfa8`; tas pats `.rz-grid` kā /rozes/), zem bildēm virsraksts, apraksts un "Tech Rider" poga → /rider/, sava Get in touch sadaļa, ir sitemap un `llms.txt`.
- `/rozes/` — Live Roses lapa: augšā plata bilde `rozes14.jpg` (tumšs fons, bilde pabīdīta pa labi) ar "LIVE / ROSES" divās rindās kreisajā pusē (h1), kolāža uzreiz zem tās; tad 13 bilžu kolāža (`rozes1.jpg`–`rozes13.jpg`; CSS grid `.rz-grid`, telefonam savs izkārtojums), zem bildēm virsraksts un apraksts, sava Get in touch sadaļa. Ir sitemap un `llms.txt`.
- `/dj/` — DJ lapa ("DJ Set with Saxophone", video, "Tech Rider" poga → /rider/, sava Get in touch sadaļa).
- `/fire/` — fire show lapa (6 bilžu režģis + lielā bilde `bigfire1.jpg`, Get in touch).
- `/rider/` — "Technical Rider": headeris tikai ar Roadchanger logo (→ /), virsraksts, bilde `rider1.jpg`, zem bildes centrēts "If you have any questions please call +371 20031578" (zvanāms `tel:` links).
- `/lights/` — aparatūras lapa (Sound System, lights, smoke machines, DJ table, wireless microphones).
- `/video/` — video portfolio (2 YouTube kartiņas: "Monk Echo" un "Iron Haya 3x3", iegultie atskaņotāji ar youtube-nocookie, headeris/footeris kā /rider/). **SLĒPTA lapa pēc lietotāja lēmuma (2026-08-26): nav linka navigācijā, `noindex` meta, izslēgta no sitemap, aizliegta robots.txt.** Lietotājs to sūta klientiem pats kā privātu portfolio — nekad nelikt navigācijā un neindeksēt.
- `/review/` — **īsā saite atsauksmēm.** Pāradresē uz Google atsauksmes formu ar **HTTP 307** (`roadchanger/vercel.json`). `review/index.html` paliek kā rezerves slānis (meta refresh + poga + JS), ja konfigurācija kādreiz pazustu — Vercel redirects nostrādā pirms failiem, tāpēc parasti to nemaz nepasniedz. `noindex`, nav sitemap. Šo saiti lietotājs sūta klientiem pēc pasākuma.
- `/reviews/` — atlasītas Google atsauksmes kā **statisks HTML** + poga uz pilno Google profilu + poga uz `/review/`.
- `/projects/` — projektu saraksts; katrs projekts savā mapē `/projects/<slug>/index.html`.
- `/kalendars/` — **privāts kalendārs sadarbības māksliniekiem** (uzlikts 2026-10-02). `noindex`, robots.txt aizliegts, nav sitemap, nav navigācijā. Sk. sadaļu "Kalendārs" zemāk.
- `/scenarijs/` — **privāti pasākumu scenāriji klientiem** (uzlikts 2026-10-02/03: paroles logs, Admin, scenārija tabula ar karti un kategorijām; PDF vēl nav). `noindex`, robots.txt aizliegts, nav sitemap, nav navigācijā. Sk. sadaļu "Scenārijs" zemāk.
- `/bookings/` — **privāts cenu kalkulators klientiem** (uzlikts 2026-12-10). `noindex`, robots.txt aizliegts, nav sitemap, nav navigācijā. Sk. sadaļu "Bookings" zemāk.
- `/thanks` — pateicības lapa pēc formas nosūtīšanas ("Thanks! The form was submitted successfully..." + Go back poga uz galveno lapu).

## Navigācija (galvenā lapa)

Logo "Roadchanger" → `/` · DJ sets → `/dj/` · Fire show → `/fire/` · About → `#about` · Book now → `#booking`. Apakšlapās relatīvie ceļi (`../#services` utt.).

## Get in touch forma

- Formspree: `https://formspree.io/f/mnjwzwrq`, `method="POST"`, forma `id="booking-form"`.
- Sūtīšana caur JS `submitForm(event)` fetch ar `Accept: application/json`; pēc veiksmes redirect uz `https://roadchanger.com/thanks`.
- Lauki: vārds, e-pasts, "Type of event" (Wedding / Corporate event / Private party / Club / Other), ziņa; poga "Send enquiry".

## Kontakti un rekvizīti

- Emīls Ašmanis aka DJ Roadchanger, Rīga, Latvija
- bookings@roadchanger.com · +371 20031578
- Footer: `SIA Mumbai · PVN Nr: LV40203627024 · Reģ. Nr: 40203627024`

## Bildes (`roadchanger/images/` mape)

hero.jpg · ddj1.jpg · m-ddj1.1.jpg · m-ddj1.2.jpg · ddj2.jpg · fire1.jpg · fire3.jpg · piano1.jpg · piano2.jpg · characters1.jpg · characters2.jpg · eyes1.jpg · eyes2.jpg · paint1.jpg · paint2.jpg · harp1.jpg · harp2.jpg · rozes1.jpg–rozes14.jpg · arfa1.jpg–arfa8.jpg · sax.ceremonija.jpg · about.jpg · rider1.jpg · bigfire1.jpg
Jaunām bildēm nosaukumus dod lietotājs — vienmēr pajautā vai apstiprini precīzu faila nosaukumu.

## SEO un AI redzamība (uzlikts 2026-08-26)

- Katrai lapai `<head>` daļā: pilnvērtīgs `<title>`, canonical, Open Graph tagi; galvenajai lapai arī JSON-LD (`LocalBusiness`). Redzamo dizainu un tekstus tas nemaina.
- Saknē: `robots.txt` (atļauj visus rāpuļus + atsevišķs nosaukts bloks AI rāpuļiem — GPTBot, ClaudeBot, PerplexityBot u.c.; aizliedz /video/ un /thanks), `sitemap.xml` (visas lapas bez /video/ un /thanks), `llms.txt` (faktu kopsavilkums AI rīkiem).
- `/video/` un `/thanks` ir `noindex` — tā tam jāpaliek.
- Google Search Console verifikācijas meta tags ir galvenajā, /dj/ un /fire/ lapā.

## Atsauksmes un projekti (uzlikts 2026-08-28)

**Princips: vākt Google, rādīt savā lapā.** Visas oriģinālās atsauksmes dzīvo Google
Business Profile. roadchanger.com tās tikai atkārto, lai Google, ChatGPT, Claude un
Perplexity tās var izlasīt.

- **NEKAD neizmantot iegultus Google/Trustpilot widgetus.** Tie ielādējas caur JS iframe,
  un AI rāpuļi tos neredz. Atsauksmju teksts vienmēr ir tiešs HTML `/reviews/index.html` failā.
- Atsauksmes tekstu kopē no Google **burtiski** — nelabot, nesaīsināt, netulkot.
- Vecā `reviews.html` (Firebase + Google sign-in + izdomātas demo atsauksmes) ir **izdzēsta**
  2026-08-28. Neatjaunot — pašbūvēta atsauksmju sistēma AI acīs sver mazāk nekā viena
  īsta Google atsauksme, un izdomātas atsauksmes dzīvajā lapā ir risks.

### Google saites (atrisinātas 2026-08-28)

| Kur | Saite |
|---|---|
| Atsauksmes forma | `https://g.page/r/CZjQXSVaRA0PEBM/review` — **4 vietas:** `roadchanger/vercel.json` (307, galvenais ceļš) + `review/index.html` 3 vietas (meta refresh, poga, JS — rezerves slānis). Mainot saiti, jāmaina visas 4. |
| Profils | `https://www.google.com/maps?cid=1084598239230808216` — `reviews/index.html` 3 vietas (JSON-LD `sameAs`, atsauksmes šablona avota links, CTA poga) un `llms.txt`. |

Place ID (ftid): `0x683462df9b5d4397:0xf0d445a255dd098` → CID decimālā: `1084598239230808216`.

Profila saitei lieto `maps?cid=` formu, nevis `share.google/...` īsinājumu: `cid` ir kanonisks
un pastāvīgs, īsinājums ir redirect. Abi noved uz to pašu profilu.

### Kā pievienot atsauksmi

1. `roadchanger/reviews/index.html` → atrast komentāru "ATSAUKSMJU SARAKSTS", nokopēt šablonu,
   aizpildīt (vārds, amats/uzņēmums, pasākums, zvaigznes, teksts, datums).
2. Izņemt `<p class="reviews-empty">…</p>`, kad ir vismaz viena atsauksme.
3. Tajā pašā failā `<head>` JSON-LD blokā pievienot `review` ierakstu un atjaunot
   `aggregateRating` (ratingValue + reviewCount) **atbilstoši īstajam Google profilam**.

### Kā pievienot projektu

1. `mkdir roadchanger/projects/<slug>` un nokopēt tur `_project-template.html` kā `index.html`
   (šablons ir **repo saknē**, netiek publicēts — pārbaudīts, Vercel publicē tikai `roadchanger/`).
2. Aizvietot visas `<...>` vietas ar īsto saturu. Tekstus dod lietotājs — neizdomāt.
3. Atjaunot 4 vietas: `projects/index.html` (kartiņa + ItemList JSON-LD), `sitemap.xml`, `llms.txt`.

## Kalendārs `/kalendars/` (uzlikts 2026-10-02)

- Viens fails `roadchanger/kalendars/index.html` (HTML + JS, Firebase JS SDK no gstatic CDN).
- **Firebase projekts `roadchanger-kalendars`** (atsevišķs no skanudarbnica), Firestore `eur3`, bezmaksas Spark plāns.
  Repo saknē (netiek publicēts): `firebase.json`, `.firebaserc`, `firestore.rules`, `firestore.indexes.json`.
  Noteikumu publicēšana: `npx firebase-tools deploy --only firestore:rules` (no repo saknes).
- Pieteikšanās: Google vai e-pasta saite (bez parolēm). Admin = tikai `e.asmanis@gmail.com` — pārbaude **Firestore noteikumos**, ne tikai UI.
- Dati:
  - `users/{e-pasts mazajiem burtiem}`: `name`, `view[]` (kalendāri, ko redz), `edit[]` (kuros raksta). Bez `view` = "Gaida".
  - `calendars/{id}`: `name`, `color`, `order`. Sākuma 6: Uguns šovs, Dzīvie tēli, Arfa, DJ, Darbnīca, Skaņa/Gaisma. Jaunus pievieno Admin sadaļā.
  - `calendars/{id}/events/{eventId}`: pasākums ar vairākiem kalendāriem = **kopija katra kalendāra mapē ar vienu ID** (`cals[]` lauks). Tā noteikumi piekļuvi pārbauda pēc mapes ceļa.
  - Statusi: `interese`, `rezervets` (oranži), `apstiprinats` (zaļš).
  - Dzēšana ir "mīkstā" (`deleted: true`); Admin sadaļā "Dzēstie" var atjaunot 30 dienas, vecākos Admin atverot izdzēš pavisam.
- Labot pasākumu var tikai tas, kam ir "rakstīt" tiesības **visos** tā kalendāros; citiem forma ir tikai lasāma.
- Lietotājam bez rakstīšanas tiesībām tukšas dienas klikšķis rāda "Lūdz atļauju pievienot pasākumu." (lietotāja teksts).
- Kalendāra skats: **mēneši viens zem otra, ritināmi** (ritinot pievienojas vēl). Katrs mēnesis ar savu virsrakstu un TIKAI savām dienām — tukšās vietas pirms 1. datuma bez līnijām, nākamā mēneša dienas nerāda. Augšā sticky josla ar ‹ mēnesis › un "Šodien".
- Admin: ķekši bloķēti, kamēr rindā nav nospiests **"Labot"** (tad poga = "Gatavs"). Dzēst e-pastu: klikšķis uz e-pasta → parādās **"Izdzēst"**. "Dzēstie (30 dienas)" salocīti ar ķeksi.
- Piekļuves noņemšana neko neizdzēš — ieraksti glabājas kalendārā, ne pie cilvēka; atdodot piekļuvi, viss atkal redzams.
- (2026-10-03) Izkārtojums 3 kolonnās: **kreisajā** kalendāru filtri vertikāli + "Nākošie pasākumi" (līdz 15, no šodienas); **vidū** mēneši; **labajā** vienmēr rezervēta vieta formai. Augšā mēnešu pogas no šī mēneša uz priekšu — tik, cik ietilpst rindā līdz malai (telefonā ritina uz sāniem). Bultas, mēneša nosaukums un "Šodien" noņemti. Kalendāru ķekši filtros visi melni kā "Visi" ("Aizņemts" sarkans).
- Šodiena tikai iekrāsota (bez kvadrāta); pagājušās dienas viegli pārsvītrotas pa diagonāli.
- Pasākumam var būt vairākas dienas: lauks `dateEnd` (tukšs = viena diena). Formā "Datums no – līdz"; kalendāri un statuss divās kolonnās.
- Pasākumu krāsas kalendārā (bez punktiņiem): **dzeltens** (`#F5D90A`, bāls fons 22 %) = Interesējas, **oranžs** = Rezervēts, **zaļš** = Apstiprināts (oranžs un zaļš — pilnā krāsā ar baltiem burtiem), **sarkans** = Aizņemts. Ja atzīmēts tikai "Aizņemts", statusa kolonna paslēpta (saglabā kā `apstiprinats`).
- Formas secība: Kalendāri | Statuss → Datums no – līdz → Laiks → Vieta (`place`) → **Adrese** (`address`) → **Apraksts** (`notes`). Lauki tukši, bez parauga teksta. "Nosaukums" (`title`) noņemts 2026-10-04 (vecās vērtības saglabājas datos).
- **Mēģinājums** (2026-10-08): ja formā atzīmēta Arfa, zem statusa sadaļa "Mēģinājums" ar **Maybe** (dzeltens) / Apstiprināts (zaļš) → statusi `meg_interese` / `meg_apstiprinats`. Mēģinājumam viens datums (bez "līdz"); laiks ar pogām: stunda **08–23** trīs rindās (08–12, 13–17, 18–23), "Minūtes" (uzraksts virs) **:00 :15 :30 :45** → tikai sākums `from` (ilguma pogas noņemtas). Formā virsraksts tad ir "Datums" (nevis "no – līdz"), un blakus datumam lodziņš ar datuma lauka kontūru un virsrakstu "Laiks" (apakšējais "Laiks" virs pogām paslēpts): "-", izvēloties laiku → "18:15" viss **zaļš** (teksts + kontūra). Kalendārā mēģinājums ar **caurspīdīgu fonu un krāsainu kontūru**, uzraksts "Mēģinājums 18:30". No statusa + mēģinājuma izvēlas tikai vienu. Mēģinājumam paslēpta Vieta un Adrese. Kalendārā un "Nākošajos" rādās uzraksts "Mēģinājums" attiecīgajā krāsā.
- **Copy / Paste** (2026-10-05): atvērtā pasākumā "Copy" (vai Cmd/Ctrl+C, ja nav fokusa teksta laukā) atceras kalendārus, statusu, vietu, adresi, aprakstu — **ne datumu un laiku** (`localStorage` `rcCopied`). Jauna datuma formā blakus "Saglabāt" parādās "Paste" (vai Cmd/Ctrl+V) — aizpilda formu.
- Pieteikšanās un "Gaida apstiprinājumu" ekrānā augšā labajā stūrī **LAT / ENG** (atceras `localStorage` `rcLang`; Firebase pieteikšanās e-pasts arī izvēlētajā valodā). Pati kalendāra lapa pagaidām tikai latviski.
- Labās puses forma (datorā) sniedzas līdz ekrāna apakšai bez iekšējās ritināšanas: augstums `--panelh` aprēķināts JS (`measureSticky`, ņem vērā `zoom`), "Piezīmes" aizpilda atlikušo vietu; "Pievienoja/Labots" rindiņa zem virsraksta.
- Telefonā (2026-10-04): secība "Nākošie pasākumi" → kalendārs → "Aizņemts" + kalendāri (vertikāls saraksts). Kalendārs rāda **vienu mēnesi**, pārslēdz ar bultām ‹ Mēnesis Gads ›; neritinās. Mēnesim vienmēr 6 rindas fiksētā augstumā, lai saraksts zem tā nelēkā. Klikšķis "Nākošajos pasākumos" neatver formu — aizved uz kalendāru un iekrāso datumu (`hlDate`); formu atver klikšķis uz pasākuma kalendārā.
- Logo "Roadchanger" kalendāra lapā ved uz `/kalendars/` (Kalendārs cilne, šis mēnesis), nevis uz galveno lapu.
- "Aizņemts" rindā poga "Labot" pa labi, treknā rakstā; ieslēgtā režīmā "Gatavs" sarkans un visa rinda viegli sarkana.
- Filtrs (2026-10-03): var izvēlēties **tikai vienu** kalendāru; atkārtots klikšķis vai "Visi" → redzami visi.
- **"Aizņemts" ir personīgs katram e-pastam** (2026-10-04): `busy/{e-pasts}/days/{YYYY-MM-DD}` (`{date, at}`). Redz un maina tikai pats; admins var lasīt. Filtros virs svītras, ieslēgts pēc noklusējuma, rādās kopā ar jebkuru kalendāru — **tikai sarkans dienas fons**, bez joslas; "Nākošajos pasākumos" nav. Pogu **"Labot"** (tad "Gatavs") — klikšķis uz dienas atzīmē/atbrīvo; šajā režīmā citus pasākumus pievienot nevar. Vecais kopīgais "Aizņemts" kalendārs (`c3ctw0kt2yPFC9hqyzMC`) pārnests uz personīgajiem un izdzēsts.
- **E-pastu izvēle (2026-10-05): nolaižamais saraksts virs "Aizņemts"** (sarkana poga ar **tikai vārdu uzvārdu** — ja nav ierakstīts, e-pasts — + ▾; kamēr saraksts atvērts, pārējais kreisajā pusē bāls); labās puses saraksts noņemts. Sākumā — pieteiktais e-pasts. Admins redz visus e-pastus un izvēloties redz kalendāru tieši tā, kā to redz šis e-pasts (viņa kalendāri + viņa "Aizņemts", bez "Labot"). Parasts lietotājs redz sevi + atļautos (`seeBusy`).
- **Citu aizņemtie datumi (2026-10-05):** Admin tabulā pie katra e-pasta poga **"Pievienot"** atver visu reģistrēto e-pastu ķekšus → `users/{e-pasts}.seeBusy[]` (+ `seeNames{}` vārdiem). Šim e-pastam labajā pusē (telefonā zem kalendāriem) parādās saraksts "Aizņemts": viņš pats + atļautie; klikšķis rāda **tikai** tā cilvēka aizņemtos datumus — savu kalendāru pasākumi paslēpti, ķekši paliek vietā ļoti bāli un neaktīvi (lai "Nākošie pasākumi" nepārvietojas), izvēlētais e-pasts sarkans, "Labot" paslēpts; "Nākošie pasākumi" nemainās. Klikšķis uz sevis atgriež parasto skatu. Noteikumi: `busy` lasīt drīkst arī, ja īpašnieks ir lasītāja `seeBusy`. Labās puses sarakstā: **vārds uzvārds** (no Admin) un zem tā e-pasts. Admin tabulas augšā rinda tev pašam (tikai vārds → `users/e.asmanis@gmail.com.name`). Mainot vārdu, tas automātiski atjaunojas visu `seeNames`. Kreisajā pusē **virs "Aizņemts" ir vārds uzvārds** tam, kura aizņemtie datumi rādīti: sākumā pieteiktā e-pasta vārds, izvēloties citu labajā pusē — viņējais (bez vārda — e-pasts).

## Scenārijs `/scenarijs/` (uzlikts 2026-10-02)

- Viens fails `roadchanger/scenarijs/index.html`, tas pats Firebase projekts `roadchanger-kalendars`.
- Ieeja tikai ar paroli (Firebase **anonīmā** pieteikšanās + Firestore noteikumi). Paroles nav reģistrjutīgas.
- **Admin parole: `pasmaidi`.** Noteikumos glabājas tikai tās SHA-256 (repo ir publisks). Mainot: jauns hash `firestore.rules` → `scnAdmins` + deploy.
- Katram projektam 2 pamata paroles: `rw` lasīt/rakstīt, `ro` tikai lasīt (redzamas kartiņā) + pēc izvēles **parole katrai kategorijai**
  (zem "Labot"): lasīt visu + rakstīt tikai rindas ar šo kategoriju. Parolēm jābūt unikālām visos projektos.
- **Vēsture:** projektus nedzēš — "Labot" → "Pārnest uz vēsturi" (paroļu rādītāji izdzēsti, klienti izmesti, redz tikai admins);
  no vēstures "Pārnest uz aktuālajiem" paroles atjauno. Dzēšanas pogas projektiem nav.
- Jaunam scenārijam uzreiz 4 tukšas rindas. Laiku izvēlas ar klikšķiem (stundas 00–23, minūtes ik pa 5), bez rakstīšanas.
- Dati: `scenarios/{sid}` (name, lang, place, address, lat, lng, cats[]), `scenarios/{sid}/keys/main` ({rw, ro, cats:{catId: parole}}, lasa tikai admins),
  `scenarios/{sid}/members/{uid}` (kas ar kuru paroli ienācis), `scenarios/{sid}/rows/{rid}`, `scnIndex/{sha256('scn:'+parole)}` → {sid, role: rw|ro|cat, cat?}, `scnAdmins/{uid}`.
- Scenārija skats: kreisajā kolonnā virsraksts (`title`, piem. "Printful Event"), Vieta (`place`, bez uzraksta — "Vieta" tikai kā pelēks teksts tukšā laukā), Apraksts (`desc`),
  "Viesi ierodas" `guests` – `end` (divi laiki ar svītru, beigām sava uzraksta nav);
  labajā kolonnā Pilsēta (`city`), Adrese virs kartes ("Atrast kartē" meklē "adrese, pilsēta") (Leaflet + OpenStreetMap, adreses meklēšana caur Nominatim, vai klikšķis kartē). Karte VIENMĒR atveras ar visu Latviju — pietuvina paši,
  tabula Laiks | Notikums | Komentārs (rindas `order` secībā, labojas reālā laikā), labajā pusē kategorijas.
  Uzspiežot kategoriju: tās rindas oranžas, pārējās blāvas; rakstītāji ar apli rindas sākumā atzīmē/noņem.
  "Labot" atklāj rindu un kategoriju dzēšanu (×, vienmēr ar "Izdzēst? Jā / Nē"). "+" rindas labajā pusē ieliek tukšu rindu zem tās.
  **Izvēloties kategoriju:** virs tabulas tās "Ierašanās laiks" + komentārs (`catinfo/{catId}`), tabulā papildu kolonna
  "Komentārs · <kategorija>" (`rows.catNotes.<catId>`), un jebkuru šūnu var iekrāsot ar kvadrātiņu tās stūrī (`rows.marks.<catId>`,
  rinda pati tiek pievienota kategorijai). Rinda kategorijā = oranža svītra kreisajā malā (nevis pilns fons).
  Kategorijas parole: ienākot sava kategorija jau izvēlēta; drīkst rakstīt savu ierašanās laiku un savu komentāru kolonnu jebkurā rindā.
  Laika logā tukšai rindai iekrāsots (gaiši oranžs) iepriekšējās rindas laiks un tas ir noklusējums.
  Scenārija teksti (LV/EN) — `T` objekts failā; kategoriju sākuma nosaukumi pēc projekta valodas.
- **Sadaļas** (cilnes virs tabulas): `scenarios.sections` [{id,name}], sākumā Uzbūve · Scenārijs (EN Setup · Scenario).
- **Backstage** NAV cilne: tā ir labajā pusē zem kategorijām (poga, atverot kompakta tabula laiks + teksts; rindas ar `sec: 'backstage'`).
  Kamēr Backstage atvērts, labā puse nav "sticky" (citādi garas tabulas apakša nav sasniedzama).
- "Labot" režīmā rindām ↑ ↓ (pārvieto, samainot `order` ar kaimiņu) — gan tabulā, gan Backstage.
- Karte: **Esri World Light Gray** (Base + Reference slānis), bez API atslēgas. CARTO Positron NEDER — kopš 2026-10 prasa API atslēgu ("API KEY REQUIRED"). Punkts oranžs.
  Katrai sava tabula (`rows.sec`; rindas bez `sec` = `scenarijs`). Atverot vienmēr aktīvs **Scenārijs**, to dzēst nevar.
  "+" pievieno sadaļu; "Labot" režīmā × dzēš sadaļu kopā ar tās rindām (ar apstiprinājumu). Tukšai sadaļai, atverot rakstītājam, izveidojas 4 rindas.
- Mainot paroli, Admin izmet visus, kas ienāca ar veco. Valodu (`lang`) maina tikai admins.
- Lietotāja lēmumi: iekrāsošana pagaidām oranža visiem; rindai var būt vairākas kategorijas; kategorijas var pievienot/dzēst (dzēst — paslēpts aiz "Labot");
  PDF: galvenais + 1 kategorija; valoda katram projektam, maina tikai admins.

## Bookings `/bookings/` (uzlikts 2026-12-10)

- Viens fails `roadchanger/bookings/index.html`, tas pats Firebase projekts `roadchanger-kalendars`, anonīmā pieteikšanās kā `/scenarijs/`.
- Mērķis: klients, kurš prasa "cik maksā", saņem saiti un pats atķeksē pozīcijas — cenas mainās, apakšā "Kopā".
- **Admin parole tā pati, kas /scenarijs/** (lapā `ADMIN_HASH` = tas pats SHA-256, kas `firestore.rules` → `scnAdmins`). Mainot admin paroli, jāmaina abās vietās.
- **Profili kā /scenarijs/ projekti (2026-12-10): profils = parole, katram profilam SAVAS cenas.** Klients ar paroli redz tikai sava profila piedāvājumu.
- Admin → **Profili** (kartiņas: parole, piezīme, saite, "Atvērts · N ierīcēs · pēdējoreiz …"; pogas Dublēt / Kopēt saiti / Atvērt) + augšā "Parole + Piezīme + **+ Jauns profils**".
- **Ķeksis "Nosūtīts" (2026-12-16):** katras profila kartiņas augšā pa labi; lietotājs to ieķeksē pats, kad saite aizsūtīta klientam → kartiņa **zaļa** (`.prof.sent`, `sentBox()`). Attiecas tikai uz šo paroli: dublikāts (`kazas2`) un profils ar nomainītu paroli sākas bez ķekša, balts. **Nosūtītās kartiņas stāv atsevišķi pie ekrāna labās malas, viena zem otras — pēdējā ieķeksētā augšā, vecākās uz leju** (`#profiles-sent`); izņemot ķeksi, kartiņa atgriežas pie pārējām (tās alfabētiski, vietā kā agrāk). ≤1000px (arī telefonā) nosūtītās ir zem pārējām. Dati: `bkKeys/{h}.sent`, `sentAt` (kad ieķeksēts).
- Atvērts profils: Parole (mainot parādās "Mainīt" — profils pārceļas uz jauno paroli, vecā saite vairs nestrādā), Piezīme, Kopēt saiti, Dublēt;
  **Cenas** (grupas ar virsrakstu, rindas: nosaukums, pamatcena, ķeksis "Tikai, ja atzīmēts vēl kas" (`withOther`, var atķeksēt tikai, ja atķeksēta vismaz viena cita pozīcija; vecajos datos pēc noklusējuma ieslēgts Skaņai un gaismām `sg`), ↑ ↓, × ar "Izdzēst? Jā / Nē"; saglabājas automātiski, statuss "Saglabāts"), apakšā "Izdzēst profilu"; labajā pusē "Klients redz".
- **Cena pēc atķeksēšanas SECĪBAS (lietotāja lēmums 2026-12-10, apstiprināts vēlreiz 2026-12-11 — "var būt dažādas atlaides, ņemot vērā secību"; 2026-12-11 īslaicīgi bija "pārim lielākā atlaide", atcelts):** pirmā atķeksētā pozīcija maksā pamatcenu; katrai nākamajai — tās atlaide, ja tā otra pozīcija atķeksēta PIRMS tās (vairākām — lielākā atlaide). Tāpēc tā pati izvēle dažādā secībā var maksāt dažādi — tas ir pieņemts. Kartē 0 saglabājas un ir redzama. Saites abos virzienos atļautas, atlaide nekad divreiz. Piem. DJ pirmais 600 → Sax 200; Sax pirmais 500 → DJ 300 (abos gadījumos 800).
- **Karte** (Admin, zem Cenām): tabula — rindā pozīcija, kolonnā "Ja pirms tam atķeksēts:" cita pozīcija, šūnā **atlaide** (`off[citsId]`, no 2026-12-11; agrāk gala cena), tukša šūna = bez atlaides (bez parauga cipara). Piem. Uguns šovs pirmais → DJ 600−200, ceremonija 500−200 = Uguns šova kolonnā ieraksta 200 un 200.
- **Paskaidrojums "Kopā ar …" NOŅEMTS pēc lietotāja lūguma (2026-12-10)** — klients redz tikai pārsvītroto PAMATCENU un jauno cenu (piem. ~~700 €~~ 400 €; 2026-12-11 īsi bija pārsvītrota atlaide — lietotājs atcēla). Neatjaunot.
- **Profila izkārtojums (2026-12-10):** 3 kolonnas visā ekrāna platumā — Profils šaurs kreisajā (16–22rem), Cenas + Karte platas vidū, "Klients redz" pie labās malas (20–26rem, sticky). ≤1250px: Profils + Cenas kreisajā, Klients redz labajā; ≤1000px: viss vienā kolonnā.
- **Dublēšana:** parolei klāt cipars — `kazas` → `kazas2`; vēlreiz → `kazas3`; ja `kazas2` pārdēvēts, nākamais atkal `kazas2` (pirmais brīvais). Kopē cenas un piezīmi.
- **Klienta lapa atjaunojas tiešraidē (2026-12-11):** `bkOffers/h` caur `onSnapshot` — mainot cenas/karti Admin logā, atvērtā klienta lapa (arī citā cilnē/ierīcē) mainās uzreiz, atzīmes paliek.
- **Klienta lapā (2026-12-11): tālrunis un e-pasts NOŅEMTI**; zem cenām "Vai vēlaties ko jautāt vai noprecizēt?" (no 2026-12-11 bez "kaut") (textarea; "vēlaties", ne "vēlieties"; zvanam no 2026-12-11 "Vai vēlaties sazvanīties?" — lietotājs rakstīja "vēlieties", likts gramatiski pareizais "vēlaties") → "Vai vēlaties sazvanīties?" tikai poga "Jā" (2026-12-11, "Nē" noņemts; Jā → lauks "Tālruņa numurs", vēlreiz Jā — atceļ) → apakšā pa labi brūna poga "Saglabāt" (no 2026-12-13 — **"Rezervēt"**) (bez teksta "Saglabāts": pēc saglabāšanas poga bāla/neaktīva, mainot ko — atkal brūna). Rakstot saglabājas automātiski (melnraksts), "Saglabāt" nofiksē versiju; nākamā izmaiņa = jauna versija. Atverot vēlreiz, laukos pēdējā versija. Versijā saglabājas arī atķeksētās pozīcijas (`sel` [{id, name, price}] secībā + `total`) — "Saglabāt" var nospiest arī tikai ar vienu ķeksi; atverot vēlreiz, ķekši atjaunojas. Ja saglabāts bija ķeksis/teksts, var visu atķeksēt/izdzēst un saglabāt **tukšu** versiju (lai pirms sūtīšanas klientam viss būtu tīrs, 2026-12-11); tukšu bez iepriekšēja satura saglabāt nevar. Atverot lapu poga vienmēr bāla, līdz klienta pirmajai darbībai (ķeksis, teksts, numurs). Pēc "Saglabāt" poga nedaudz izbāl (opacity 0.55), paliek savā vietā, un pa labi no tās parādās "Došu ziņu 😉" (absolūti pozicionēts; telefonā vietas nav — pa kreisi no pogas) (pazūd pie nākamās izmaiņas). Admin versijā redz izvēli ar cenām un "Kopā". Dati: `bkNotes/{h}/versions/{vid}` = { text, call: ''|'ja'|'ne', phone, sel, total, uid, at, saved }. Admin profilā — sk. "Darbības" un "Rezervācijas" zemāk. Paroles maiņa versijas pārceļ, profila dzēšana — izdzēš. Noteikumi: lasa/raksta profila dalībnieks (labot tikai savu melnrakstu), dzēst — admins.
- **Pogas "Darbības" un "Rezervācijas" (2026-12-16):** Admin profilā zem "Klients redz" (virsraksts "Vai vēlaties ko jautāt vai noprecizēt?" un melnrakstu kartītes tur noņemti — neatjaunot). Atverot profilu, abas aizvērtas; atvērta ir viena vai neviena, vēlreiz — aizver (`openPanel()`, `paintTabs()`).
  - **Rezervācijas** — bāla un nespiežama, līdz klients vismaz vienreiz nospiedis "Rezervēt", tad brūna; iekšā tikai rezervācijas (`saved: true`), jaunākā augšā, ar laiku.
  - **Darbības** — visas atvēršanas reizes (jaunākā augšā, tiešraidē), katra savā kartītē: datums, telefonā/datorā, "šis pārlūks" (= paša Admin pārlūks), tad rindas "laiks + darbība": ieķeksēts = brūns ķeksis, izņemts = tukšs četrstūris (kā cenu lapā), ierakstītais teksts, izdzēstais pārsvītrots + "izdzēsts", "Uzzināt vairāk", "Rezervēt · summa". Starpstāvokļus rakstot nerāda (`tidyActs()`).
  - Dati: `bkLog/{h}/events/{id}` = { t, v, s (viena atvēršanas reize), n (secība), m (telefons), uid, at }; klients tikai pievieno (`bkLogOk`), lasa tikai admins. Žurnāla kļūda klientu netraucē. Priekšskatījums (`?skats`) neko nepieraksta. Pirms 2026-12-16 glabājās tikai katras ierīces pēdējā atvēršana (`bkMembers`) — zem "Agrāk". Paroles maiņa žurnālu pārceļ, profila dzēšana izdzēš (`moveLog`). Kods: `logAct()`, `startLog()`, `logFields()`, `renderActs()`, `actBody()`.
- **Saglabāšana klienta lapā (2026-12-16):** ķeksis, datums un "Jā" saglabājas uzreiz; teksts — 0,8 s pēc pēdējā burta vai uzreiz, izejot no lauka / pārslēdzot cilni / aizverot lapu (`noteChanged(typing)`, `flushNote()`). Agrāk viss gaidīja 1,5 s — aizverot ātrāk, noņemts ķeksis palika datubāzē un piedāvājums klientam atvērās ieķeksēts.
- **"Dzēst visas darbības" (2026-12-16):** Admin → "Darbības" augšā pa labi, ar "Jā / Nē". Izdzēš žurnālu un melnrakstus (nerezervētos ķekšus un tekstus, lai piedāvājums atkal atveras tukšs); **rezervācijas paliek**. Kartiņā un profilā "Atvērts · N ierīcēs …" vietā ir **"-"** (tāpat jaunam, vēl neatvērtam profilam; agrāk "Vēl nav atvērts"), līdz kāds atver no jauna. `bkMembers` NEDZĒŠ — tie ir klienta piekļuve, un ar vaļā esošu lapu "Rezervēt" vairs nestrādātu; tā vietā `bkKeys/{h}.clearedAt`, un skaita tikai atvēršanas pēc tā (`openedOf()`, `clearActs()`). **"Dzēst visas rezervācijas"** (2026-12-16) tāpat pie "Rezervācijas": izdzēš visas versijas ar nospiestu "Rezervēt" (`clearRes()`), poga atkal bāla; darbības un melnraksti paliek. Lai piedāvājums klientam būtu pilnīgi tukšs — nospiest abas. Kopīgs `delAllButton()`.
- **Info logs (2026-12-13, aizstāj ↗ bultiņas):** datorā klienta lapā **cenas lapas vidū**, info logs labajā (kolonnas 27 : 40 : 27 fr — proporcijas vienādas jebkurā platumā). Logā: vispirms bilde 16:10, tad pozīcijas nosaukums, info teksts, "Uzzināt vairāk ↗" (jaunā cilnē). **Atverot lapu / pēc paroles logs neredzams; pēc pirmā hover uz pozīcijas (vai pats pēc 5 s bez hover — pirmais piedāvājums) 2 s laikā parādās (opacity + viegla pacelšanās) un paliek līdz lapas pārlādei**. Parādās tikai pēc ĪSTAS peles kustības (`ptrMoved`: mainās screenX/Y, vai klikšķis / Tab) — pēc "Ieiet" kursors paliek virs kādas cenu rindas, un pārlūks pats izsauc mouseenter bez kustības (2026-12-13 kļūda); saturs mainās uzreiz uz pozīciju ar peli, aizbraucot paliek pēdējā. Logs vismaz cenu kartītes augstumā (`.info-slot` ar `contain: size`), garāks teksts lapu nebīda. **Telefonā (≤768px) info loga NAV** — tur tās pašas kartītes viena zem otras zem "Rezervēt" (sk. nākamo punktu). Admin → katrai pozīcijai rindā tikai nosaukums, cena un poga **"Info"** (2026-12-13, ↑ ↓ × vietā); "Info" atver: **Info** (teksts), **Bilde**, **Uzzināt vairāk** (saite; tukša = bez saites) un ↑ ↓ × (pārvietot/dzēst) — **tieši zem pogas "Info"**, ķekša "Tikai, ja atzīmēts vēl kas" rindā pa labi. Atvērtais paliek atvērts arī pēc ↑ ↓; ķeksis "Tikai, ja atzīmēts vēl kas" redzams vienmēr; grupām ↑ ↓ × kā agrāk. Dati pozīcijā: `info`, `img`, `link`. **Bilde:** `img` "" = "Kā pirmajā lapā" — bilde pēc nosaukuma (`cardImg`): DJ → **`dj16.jpg`** (Drift Arena, DJ tuvāk, smaida, labajā pusē mikrofons + flauta + saksofons; lietotāja oriģinālbilde 2026-12-14, kadrējums `center 30%`; agrāk dj9.jpg — Drift Arena tālāks kadrs, vēl agrāk ddj1.jpg). Lietotājs NEGRIB rediģētu (salīmētu) bildes versiju — 2026-12-14 mēģinājums ielikt saksofonu mikrofona vietā bija "pretīgs, nedabisks"; lieto tikai oriģinālbildes, ceremonija/saksofons → **`sax.ceremonija.jpg`** (lietotāja bilde 2026-12-13, saksofonists ar cepuri dārzā; kadrējums `center 48%` — galva un saksofons centrā), Skaņa un gaismas → **`sl-video` — tas pats video, kas /lights/ lapā** (bunny.net `play_720p.mp4`, bez skaņas, atkārtojas, poster `thumbnail_1.jpg`; lietotāja izvēle 2026-12-13, agrāk īsi lights2.jpg — paliek izvēlama), **Uguns → `fire-video` — tas pats video, kas /fire/ lapā** (tur bunny.net iframe, šeit tiešais `play_720p.mp4` tam pašam video, poster `thumbnail_5dff390d.jpg`; 2026-12-13; `card-fire` paliek izvēlama), **Arfa → `arfa-sax` — tikai pirmās lapas kartītes LABĀ bilde `harp1.jpg` (arfa + saksofons)** (2026-12-13; kadrējums `center 27%` + scale 1.15 — saksofonista kurpes tieši kadra apakšā; agrāk `card-arfa` ar abām bildēm — paliek izvēlama). **Visiem piedāvājumiem bildes/video daļa viena izmēra — 16:10** (arī divu bilžu kartītēm `.info-media.two`, katra bilde puse no 16:10 rāmja, 4px atstarpe; `PRESETS`) (+ piano1, characters1, eyes1, paint1); `none` = bez bildes; citādi faila nosaukums no `IMAGES` saraksta (jaunas bildes jāpieliek tam). Kadrējums `IMG_POS`. Rindas, ko nevar atķeksēt (`.row.off`): bāls tikai saturs, hover fons kā citām rindām. Vecajos datos bez `link` — pēc nosaukuma (`pageFor`: ceremonij → nekas / uguns → `/fire/` / arf → `/arfa/` / skaņ|gaism → `/lights/` / dj → `/dj/`); jaunai rindai saite tukša. "Klients redz" Admin logā info loga nav, bet blakus virsrakstam poga **"Atvērt"** (2026-12-13) — jaunā cilnē `/bookings/?skats#parole`: tieši tas, ko klients redz pēc paroles (ar info logu pēc hover, cenas mainās tiešraidē), bet **nekas netiek ierakstīts** (nav `bkMembers` → "Atvērts · N ierīcēs" nemainās; ķekši/teksts/"Rezervēt" netiek saglabāti klienta versijās). Priekšskatījums strādā tikai, ja pārlūkā ir admins (`scnAdmins/uid`); citādi `?skats` ignorē un tā ir parasta klienta ieeja. Adrese ar `#paroli` priekšskatījumā paliek, lai var pārlādēt. Mainot ekrānu (`show`): fokuss noņemts, `settleTop` 1,5 s laikā vairākkārt ritina uz augšu (+ `visualViewport` resize), līdz cilvēks pieskaras/ritina; `history.scrollRestoration = 'manual'` — iPhone pēc paroles ievades atstāja lapu nobīdītu ("Cenas" zem headera, 2026-12-11; ar vienu ritināšanu pēc 350 ms nepietika, 2026-12-16). **Telefonā klienta lapas headeris NAV pielīmēts** (`#client nav { position: static }`), lai nekad neaizsedz "Cenas"; datorā un Admin — sticky kā agrāk. Telefonā ievades lauki 18px (ar `zoom: 0.9` mazāki par 16px liek iPhone pietuvināt lapu, un tā paliek pietuvināta). "Klients redz" Admin logā bultiņu nav.
- **Info loga bildes/video — ielādējas VIENREIZ (2026-12-16, lietotāja prasība: "smuki pāriet no viena uz otru, bez aizķeres"):** katrai bildei/video datora info logā savs pastāvīgs slānis (`.info-layer`, `layerOf()` / `showLayer()`), mainot pozīciju slāņi un teksts pārplūst **0,2 s** (lietotāja izvēle 2026-12-16; agrāk 0,45 / 0,35 s); nekad neveidot img/video no jauna pie hover. **Video datorā fonā ielādējas un gaida pirmajā kadrā; sākas no paša sākuma, kad uz tā piedāvājuma pirmo reizi uzbrauc, un pēc tam iet visu laiku (loop), arī neredzami** (lietotāja lēmums 2026-12-16, precizēts tajā pašā dienā — īsi sākās jau fonā; `warmVideo()`, `c._go`). Telefona kartītēs iet tikai, kamēr redzams. **Ielāde fonā, kamēr info logs vēl nav redzams** (`preloadInfo()`, pēc lapas atvēršanas): vispirms visas bildes, tad video pa vienam (uz mirkli palaiž un aptin uz sākumu, lai pirmais kadrs gatavs). **Ja datorā 5 s pēc lapas atvēršanas nav hover, info logā pats parādās pirmais piedāvājums** ar tādu pašu 2 s parādīšanos, un tā rinda iezīmēta kā ar hover (`.row.auto`), līdz pele uzbrauc uz kādas rindas — `autoReveal()` / `revealFirst()` (2026-12-16). `loadMedia()` = telefons + dators. Telefona kartītes lieto tās pašas šūnas (`picCell`, `addVideo`).
- **Zem pogas "Rezervēt" (2026-12-16, lietotāja apstiprināts teksts):** "Rezervācija vēl nav apstiprinājums. Pēc tās sazvanīsimies un visu pārrunāsim." — `.c-note-hint`, pieklusināts, pa labi zem pogas; telefonā katrs teikums savā rindā.
- **Telefonā "Vairāk par piedāvājumiem:" (2026-12-16, lietotāja teksts ar kolu):** zem "Rezervēt" visu piedāvājumu info kartītes viena zem otras, cenu saraksta secībā, saturs tāds pats kā datora info logā (bilde/video 16:10, nosaukums, info, ilgums, "Uzzināt vairāk"); bez bildes UN bez info teksta — kartītes nav. `#m-info`, `renderPhoneInfo()` / `phoneCard()`. Kartītes izceltas, lai nesaplūst ar fonu: kontūra `1px #C4A06A`, ēna uz leju `0 12px 22px -8px rgba(44,36,22,.28)`, atstarpe 2rem (tikai telefonā). **Ielādes secība (lietotāja prasība): vispirms atveras lapa ar cenām, tad bildes, un tikai pēc visām bildēm — video** (telefonā `play_480p.mp4`, datorā 720p; ja 480p nav — 720p). Video iet tikai, kamēr redzams ekrānā; bilde virs video izgaist, kad tas tiešām sāk iet (ja iPhone automātisko atskaņošanu bloķē, paliek bilde). Telefonā bildes pirms lapas atvēršanas vairs nelādē. Admin izmaiņas nāk tiešraidē; mainoties tikai cenai, kartītes nepārzīmē. Bunny.net video ielādējas tikai no roadchanger.com (lokāli 403).
- **Ilgums (2026-12-14):** Admin → pozīcijas "Info" → pirmā rinda ķeksis **"Ilgums:"**; ieķeksējot parādās laiki **no** / **līdz** (`type=time`) un aiz tiem teksta lauks "piem. 1h" (`durText`, ≤40 zīmes — ilgums ar vārdiem, piem. 1h, 2h; 2026-12-14) → kartītē "Ilgums: 1h"; ja ir arī laiki — "Ilgums: 18.00 līdz 01.00, 1h". Klienta info kartītē "Ilgums: 18.00 līdz 01.00" (2026-12-14: bez "no", laiks ar punktu, "Ilgums" NEizcelts — viss parastā rakstā; tikai sākums → "Ilgums: 18.00", tikai beigas → "Ilgums: līdz 01.00") smalkā rāmītī (satura platumā, `1px #E0CCA4`, fons `#FEF9F2`, stūri 8px — "nav pārāk uzkrītošs, bet skaidri saredzams") **kartītes apakšā vienā rindā: pa kreisi ilgums, pa labi "Uzzināt vairāk"** — `.info-foot`, `space-between` (2026-12-14, lietotājs: "vispirms ilgums un tad uzzināt vairāk"; agrāk īsi bija otrādi un vēl agrāk zem nosaukuma). "Uzzināt vairāk" VIENMĒR pa labi, arī ja ilguma nav (Uguns šovs, Arfa; 2026-12-15); tikai ilgums — pa kreisi; ja nav neviena — rindas nav (lietotāja teksts). Bez ķekša vai bez laikiem rindas nav (piem. Skaņai un gaismām lietotājs to neieslēdz). Dati pozīcijā: `durOn`, `durFrom`, `durTo`, `durText`; saglabājas arī arhīvā. Telefonā tāpat — kartītēs zem "Rezervēt".
- **Kāzu vieta / Kāzu datums (2026-12-13):** klienta lapā zem cenām, virs "Vai vēlaties ko jautāt…" — divas rindas: uzraksts ar kolu un lauks uzreiz pa labi (`.c-facts` grid, lauki sākas vienā līnijā; lietotāja teksti "Kāzu vieta:" un "Kāzu datums:"). "Kāzu datums:" — klikšķis (uz uzraksta vai lauka) atver mēneša kalendāru (‹ Mēnesis Gads ›, P O T C Pk S Sv, pagājušās dienas neaktīvas, atpakaļ ne agrāk par šo mēnesi); izvēlētais datums parādās laukā `dd.mm.gggg`, atkārtots klikšķis uz tā paša datuma to noņem; kad datums izvēlēts, lauka labajā malā **×** (2026-12-14, `#c-date-x`) — noņem datumu, lauks paliek tukšs; aizveras ar klikšķi ārpusē / Esc. Telefonā kalendārs pie lauka labās malas. Versijā `venue` (≤300) un `date` (`YYYY-MM-DD`, ≤10) — abi atļauti `bkNoteOk`; Admin versijās "Kāzu vieta: …", "Kāzu datums: …".
- **Arhīvs (2026-12-13):** Admin → atvērts "Info" → poga **"Saglabāt arhīvā"** — pozīcija (nosaukums, cena, info, bilde, saite, "Tikai, ja atzīmēts vēl kas"; BEZ kartes atlaidēm) saglabājas `bkArchive/{id}` (kopīgs visiem profiliem, tikai admins). Ja arhīvā jau ir tāds pats nosaukums — pārraksta to. **"+ Rinda"** vispirms atver sarakstu: arhīva pozīcijas ar ķekšiem (alfabētiski, × ar "Izdzēst? Jā / Nē" izdzēš no arhīva) → "Pievienot" pievieno atķeksētās kā jaunas rindas (arī, ja profilā tāda jau ir — lietotāja lēmums); zem saraksta "+ Jauna rinda" — tukša rinda.
- **Admin pieeja kopīga visām cilnēm** (arī /scenarijs/, tas pats anonīmais lietotājs). "Iziet" vienā cilnē (izdzēš `scnAdmins/uid` + signOut) atņem Admin tiesības arī pārējām → agrāk "Neizdevās saglabāt" bez paskaidrojuma. Kopš 2026-12-11: kļūdai rāda kodu, pie `permission-denied` vai pieteikšanās maiņas citā cilnē parādās logs "Admin pieeja ir beigusies…" ar admin paroli; pēc ieejas nesaglabātais saglabājas un lapa pārlādējas ar to pašu profilu (`sessionStorage bkOpen`). Firestore `ignoreUndefinedProperties: true`.
- **Saite ar paroli:** `roadchanger.com/bookings#parole` atver kalkulatoru uzreiz. Parole pēc ieejas tiek noņemta no adreses joslas. **Klienta ieeja netiek atcerēta (2026-12-11):** `/bookings/` bez `#paroles` vienmēr rāda paroles logu; atcerēts tiek tikai admins. Paroles nav reģistrjutīgas.
- Dati (h = sha256('bk:'+parole)): `bkKeys/{h}` = { pw, note, at, sent?, sentAt?, clearedAt? } (tikai admins); `bkOffers/{h}` = { groups: [{ id, title, items: [{ id, name, price, off: { citsId: atlaide }, withOther }] }], updatedAt };
  Vecie dati ar `with: { citsId: gala cena }` tiek pārrēķināti (`offOf`: cena − gala cena) un pie saglabāšanas pārrakstīti kā `off`.
  `bkMembers/{uid}_{h}` = { h, uid, at } (no 2026-12-11 — viens pārlūks var būt vairāku profilu dalībnieks; vecie `bkMembers/{uid}` = { h, at } joprojām derīgi). Noteikumi (`bkMemberOf(h)`): `bkOffers/h` un `bkNotes/h` lasa/raksta tikai profila dalībnieks, kamēr `bkKeys/h` eksistē. Iepriekš viena pārlūka otrā klienta saite "atņēma" pirmajai tiesības → "Neizdevās saglabāt". Mainot adreses joslā tikai #paroli, lapa pārlādējas (`hashchange`).
  `bkConfig/main` — pirmās versijas kopīgās cenas, tagad tikai paraugs jauniem profiliem (tikai admins).
- Sākuma cenas jaunam profilam (no lietotāja 2026-12-10, ja nav `bkConfig/main`): DJ vakaram (līdz 1.00) 600; Ceremonijā Sax 500, ar DJ vakaru 200; Skaņa un gaismas 500; grupa "Papildus (ņemot vērā pieejamību)": Uguns šovs 700, Arfa 600. Tālāk tās maina lietotājs pats Admin logā.
- Pagaidām tikai latviski. Teksti "Cenas" un "Kopā" — no Claude chat melnraksta, lietotājs var lūgt mainīt.

## Favikons (uzlikts 2026-08-28)

Avots: `~/Desktop/Google Business bildes/diskobumba.jpg` — spoguļbumba, ChatGPT ģenerēta,
PNG ar caurspīdīgu fonu (neskatoties uz `.jpg` nosaukumu). Oriģināls repo netiek glabāts.

Saknē: `favicon.ico` (16+32+48), `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` (180).
Visās HTML lapās `<head>` pēc viewport meta ir trīs `<link>` tagi.

Ģenerēšanas nianses, ja kādreiz jāpārtaisa:
- Attēls apgriezts tieši uz bumbas malu, tad uzlikta **cieta apļa alfa maska** — oriģināla
  mala ir mīksta un mazajos izmēros izplūst.
- Izmēriem ≤48 px kontrasts palielināts ×1.45; bez tā 32 px kļūst par pelēku plankumu.
- `apple-touch-icon` ir ar **necaurspīdīgu `#2C2416` fonu** un 14 px rezervi — iOS caurspīdīgumu
  pārvērš melnā, tāpēc fons jāuzliek apzināti.
- 16 px izskatās vāji jebkurā variantā; tas ir pieņemts apzināti, jo retina ekrāni ņem 32 px avotu.
- `site.webmanifest` NAV likts apzināti — `theme_color` un `display` mainītu redzamo uzvedību
  Android pārlūkā. Ikonas strādā arī bez tā.

## Hostings un publicēšana

- **Vercel** ar custom domēnu `roadchanger.com` (apex bez www; `www` pāradresējas caur `cname.vercel-dns.com`). Pārbaudīts 2026-08-13 — lapa VAIRS NAV GitHub Pages.
- Vercel automātiski publicē no GitHub repo `siamumbai/roadchanger` `main` branch (saturs — `roadchanger/` apakšmapē).
- Tātad publicēšana = `git push` uz `main`. Nekādu papildu deploy soļu nav.
- **`vercel.json` dzīvo `roadchanger/vercel.json`, NE repo saknē.** Vercel Root Directory ir
  `roadchanger/` — saknē liktu failu Vercel vienkārši neredzētu (pārbaudīts: roadchanger.com/CLAUDE.md → 404).
- Tajā ir tikai `redirects` (nekādu `cleanUrls`/`trailingSlash` — tie mainītu esošo URL uzvedību).
- Atsauksmju pāradresācija ir **307**, nevis 301/308. Pastāvīgu pāradresāciju pārlūki kešo ilgi:
  ja Google saite kādreiz mainītos, klienti ar iekešotu 301 uz jauno vairs netiktu.

## Darba rutīna katrai sesijai

1. Sesijas sākumā izlasi šo failu un pēdējo piezīmi Obsidian vault mapē `roadchanger.com/`.
2. Pēc apstiprinātām izmaiņām Claude Code PATS izpilda: `git add` → `git commit` (īss apraksts latviski) → `git push`. Lietotājam GitHub nav jāaiztiek.
3. Sesijas beigās ieraksti piezīmi Obsidian vault `roadchanger.com/` mapē: datums, kas mainīts, kādi lēmumi pieņemti, kas palika nepabeigts.
   VAULT_CEĻŠ: `/Users/emilsasmanis/Documents/skanudarbnica/skanudarbnica/roadchanger.com/`

## Atvērtie darbi

**Aktuālais saraksts dzīvo Obsidian vault, jaunākajā piezīmē** — šobrīd
`2026-09-07 Booking forma, pasts un DNS.md`. Šeit tikai tas, kas skar kodu:

- [ ] `roadchanger/api/booking` funkcija (Vercel + Resend), lai forma neietu caur Formspree.
      Formspree NEIZSLĒGT, kamēr jaunais nav pārbaudīts dzīvajā.
- [ ] Navigācijas linki uz `/reviews/` un `/projects/` — REDZAMA izmaiņa visās lapās,
      vajag lietotāja apstiprinājumu. Bez tiem abas lapas ir nesasniedzamas.
- [ ] Atsauksmju teksti `/reviews/` lapā + JSON-LD `review` / `aggregateRating`.
- [ ] Projektu lapas `/projects/<slug>/` no `_project-template.html`.
- [ ] Attēlu optimizācija: WebP, cache headers (sens, neapstiprināts).

**Forma STRĀDĀ** — Formspree Reply-To ir pareizs, pārbaudīts ar īstu klientu 2026-08-31.
Problēma bija tikai paziņojuma vēstules izskats, nevis funkcionalitāte. Nesākt to "labot".
