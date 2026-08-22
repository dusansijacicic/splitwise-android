# SplitWiser — Android app (TWA)

Ovo NIJE prepisan kod aplikacije — ovo je tanka Android "ljuska" (Trusted Web
Activity, skraćeno TWA) koja otvara tvoj postojeći sajt
(`https://splitwiserchoco.vercel.app`) preko Chrome-a, ali bez adresne trake i
bez browser dugmadi. Za korisnika izgleda i oseća se kao prava instalirana
aplikacija. Sve funkcije (registracija, grupe, troškovi, CSV import, balans,
statistika...) rade identično kao na sajtu, jer *jesu* isti sajt — nema
duplirane logike za održavanje.

## Kako je ovo povezano sa sajtom

- `https://splitwiserchoco.vercel.app/public/manifest.json` — PWA manifest
  (ime app-a, ikonice, boje)
- `https://splitwiserchoco.vercel.app/.well-known/assetlinks.json` — "digitalni
  potpis" koji dokazuje Android-u da ti (vlasnik sajta) stojiš iza ove app
  ljuske, pa Android ukloni adresnu traku. Sadrži SHA-256 otisak potpisnog
  ključa ispod.

Ako ikad promeniš domen sajta, moraš ažurirati `launchUrl`/`hostName` u
`app/src/main/res/values/strings.xml` i ponovo buildovati.

## Potpisni ključ (keystore) — VAŽNO, PROČITAJ

U `keystore/splitwiser-release.keystore` je generisan ključ kojim se app
potpisuje. Lozinka: `SplitWiser2026!` (alias: `splitwiser`).

**Taj fajl NIKAD nije push-ovan na GitHub** (u `.gitignore` je) — Google
zahteva da SVAKI budući update aplikacije bude potpisan ISTIM ključem, inače
Play Store odbija upload. Ako ovaj fajl izgubiš i nemaš ga negde
backup-ovanog, **nikad više nećeš moći da ažuriraš ovu aplikaciju** — morao bi
da objaviš potpuno novu app sa novim imenom paketa.

**Uradi odmah:** Iskopiraj ceo `keystore/` folder na sigurno mesto (npr.
Google Drive, eksterni disk) — van ovog projekta.

## Testiranje pre Play Store-a (debug APK)

Build se dešava u oblaku (GitHub Actions), ne lokalno — tvoj disk ima malo
slobodnog prostora pa smo to izbegli.

1. Push-uj ovaj folder na GitHub (uputstvo ispod).
2. Idi na **GitHub repo → Actions** tab — automatski će se pokrenuti build.
3. Kad se završi (par minuta), klikni na taj workflow run → dole u
   "Artifacts" sekciji je `splitwiser-debug-apk`.
4. Skini ga, prebaci na telefon (npr. preko mejla sebi ili Google Drive-a),
   otvori fajl na telefonu → "Instaliraj" (moraš dozvoliti "Install from
   unknown sources" prvi put — Android će te sam pitati).
5. Otvori app — trebalo bi da se pokrene tvoj sajt bez adresne trake. Ako
   VIDIŠ adresnu traku, znači `assetlinks.json` još nije live na sajtu ili se
   otisak ključa ne poklapa — vidi "Rešavanje problema" ispod.

## Priprema za Play Store (signed AAB)

Za pravi Play Store upload treba **signed .aab** fajl, ne debug APK. Da bi
GitHub Actions mogao da ga potpiše, treba mu keystore + lozinka kao **GitHub
Secrets** (nikad kao obična push-ovana vrednost):

1. Idi na GitHub repo → **Settings → Secrets and variables → Actions → New
   repository secret**
2. Dodaj dva secret-a:
   - `KEYSTORE_BASE64` — base64-enkodovan sadržaj `keystore/splitwiser-release.keystore`
     fajla (daću ti tačnu vrednost u chatu)
   - `KEYSTORE_PASSWORD` — `SplitWiser2026!`
3. Ponovo pokreni workflow (Actions tab → poslednji run → "Re-run all jobs",
   ili samo pusti novi push) — sad će se pojaviti i `splitwiser-release-aab`
   artifact, spreman za upload na Play Store.

## Objavljivanje na Play Store — korak po korak

Ovo MORAŠ ti lično (nalog, plaćanje, identifikacija — ja ne mogu umesto tebe):

1. **Napravi Google Play Developer nalog** — [play.google.com/console/signup](https://play.google.com/console/signup),
   jednokratna naknada **25$**, treba lična karta/pasoš za verifikaciju
   identiteta (Google to sada traži od svih novih naloga).
2. **Kreiraj novu aplikaciju** u Play Console → "Create app" → unesi ime
   ("SplitWiser"), jezik, tip (App), besplatna/plaćena (besplatna).
3. **Popuni "Store listing"**:
   - Kratak opis (do 80 karaktera) i pun opis (do 4000)
   - Screenshotovi (min. 2, App treba da ih napraviš snimanjem ekrana na
     telefonu/emulatoru dok koristiš app)
   - Ikonica app-a (512×512 — ista ona koju smo generisali, nalazi se i u
     `app/src/main/res/mipmap-xxxhdpi/ic_launcher.png`, samo je uvećaj)
   - Feature graphic (1024×500 banner)
   - Kategorija (npr. "Finance" ili "Productivity")
4. **Privacy Policy URL** — već postoji na sajtu:
   `https://splitwiserchoco.vercel.app/privacy` — samo nalepi taj link.
5. **Data safety forma** — Google pita šta app prikuplja. Za ovu app: email
   (za prijavu), ime, i podatke o troškovima koje sam korisnik unese. Nema
   deljenja sa trećim stranama, nema reklama.
6. **Content rating upitnik** — niz da/ne pitanja o sadržaju (nasilje,
   sadržaj za odrasle itd.) — za ovu app skoro sve je "ne", dobićeš najnižu
   (svima dostupnu) ocenu.
7. **Upload AAB fajla** — Play Console → "Production" (ili prvo "Internal
   testing" da testiraš pre javnog objavljivanja, preporučeno) → "Create new
   release" → otpremi `.aab` iz GitHub Actions artifact-a.
8. **Pošalji na review** — Google pregleda app (obično par sati do 1-2 dana za
   nov nalog/prvi put).

## Ako kasnije menjaš aplikaciju

Svaki sledeći put kad hoćeš update na Play Store: podigni `versionCode` i
`versionName` u `app/build.gradle`, push-uj, skini novi `.aab` iz Actions,
upload-uj kao novi "release" u Play Console. Keystore ostaje isti — mora.

## Rešavanje problema

- **Vidim adresnu traku u app-u umesto pune app ljuske** — proveri da je
  `https://splitwiserchoco.vercel.app/.well-known/assetlinks.json` stvarno
  dostupan (otvori taj link u browseru) i da se `sha256_cert_fingerprints`
  tačno poklapa sa otiskom iz keystore-a. Android ume da kešira staru proveru
  par sati — deinstaliraj pa ponovo instaliraj app da forsiraš re-proveru.
- **Build puca u GitHub Actions** — otvori taj run, crveni korak pokazuje
  tačnu grešku; najčešće je greška u tipfeleru u XML fajlovima ili
  nedostajući secret.
