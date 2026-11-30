# StudyOutlaws – kattava sovellusanalyysi

**Kohde:** https://studyoutlaws.com
**Analyysipäivä:** 2026-11-30
**Menetelmä:** julkinen web-scrape (30 sivua), SPA-JS-bundlejen staattinen analyysi (72 chunkia, ~2 MB), julkisten REST-endpointtien luku, HTTP-header-analyysi.
**Tekijä:** OpenHands-agentti

---

## 0. Tärkeä huomio kirjautumisesta

Kirjautumista yritettiin annetuilla tunnuksilla kolme kertaa (selain + suora API-kutsu):

```
POST /api/v1/auth/login  {"login":"<email>","password":"<salasana>"}
→ 401 {"success":false,"error":{"code":"UNAUTHORIZED","message":"Invalid credentials"}}
```

Palvelin vastasi **"Invalid credentials"**. Syy on jokin näistä:

1. salasana on väärä / vaihtunut,
2. tili on luotu **"Continue with Google"** -napilla, jolloin erillistä salasanaa ei ole,
3. tiliä ei ole olemassa tällä sähköpostilla.

Salasanaa ei ole tallennettu tähän repoon eikä sitä toisteta missään tiedostossa.
Kirjautumisen jälkeen tehtävä "sisältä" -analyysi (dashboard, asetukset, laskutus, tukichat)
jäi siis tekemättä. Tämä analyysi kattaa **koko julkisen sovelluksen**: kaikki markkinointi-,
tuote-, dokumentaatio- ja oikeudelliset sivut, koko frontend-koodin sekä julkisen API-pinnan.
Dashboardin sisäinen UI on päätelty bundle-koodista (reitit, endpointit, datamallit, tilat).

> Huom: pyydettyä `rea`-työkalua ei ole tässä ympäristössä (ei työkaluna, ei MCP:nä, ei skillinä).
> Analyysi on tehty selaimella, curlilla ja bundle-analyysillä.

---

## 1. Yhteenveto (TL;DR)

- **Mikä:** Kaupallinen "homework automation" -palvelu, joka myy vastauksia ja automaatiota
  19 koulualustalle (Kahoot, Blooket, Membean, IXL, DeltaMath, Canvas, Google Forms, …).
- **Tuote:** kaksi pintaa – (a) selaindashboard, jossa ajetaan "runnereita" ja ajastuksia,
  (b) Chrome-laajennus, joka näyttää/vastaa kysymyksiä suoraan alustan sivulla.
- **Liiketoimintamalli:** tilaus (Free / Pro 3,99 $/kk / Ultimate 7,99–11,99 $/kk) +
  credit-järjestelmä + group plans (2–20 paikkaa) + referral- ja video-palkinnot.
- **Teknologia:** React SPA (Vite/Rolldown + Tailwind v4), REST `/api/v1`, nginx + Cloudflare,
  Stripe, hCaptcha, Argon2id + AES-256-GCM, TOTP-2FA, AI-fallback (oletuksena Groq).
- **Mittakaava:** omien lukujensa mukaan 90 000+ käyttäjää, 4,6 arvosana. Viikon
  vastausmäärät: Blooket 300 000+, Membean 370 000+, Kahoot 1 700+.
- **Aiempi nimi:** privacy-policyn mukaan palvelulla on **"legacy Wembean"** -tausta →
  tuote on lähtenyt liikkeelle Membean-spesifistä ja laajentunut alustataloksi.

---

## 2. Mikä StudyOutlaws on

Palvelu kuvaa itsensä näin: *"Complete assignments, find answers, and schedule homework
across Membean, DeltaMath, IXL, Blooket, and more."*

Kolme ydinkyvykkyyttä:

| Kyvykkyys | Kuvaus |
|---|---|
| **Answer lookup** | Anna pelin PIN, linkki tai ID → saat listan kysymyksistä ja vastauksista. |
| **Bots / flooders** | Botti liittyy live-peliin ja pelaa puolestasi; flooder lisää 1–50 nimimerkkiä lobbyyn. |
| **Account runners** | Linkität oman koulutunnuksesi → palvelin suorittaa tehtäviä puolestasi (Membean training, IXL, DeltaMath, Edpuzzle, Pear Assessment, Google Classroom), myös ajastettuna. |

Lisäksi **Chrome-laajennus** toimii alustan sivulla: korostaa oikean vaihtoehdon,
täyttää vastauksen ja Pro-tilauksella "autosolve" painaa nappia käyttäjän puolesta.

Palvelu korostaa, ettei se ole sidoksissa mihinkään alustaan ja että vastuu on käyttäjällä
(ToS vaatii 18 vuoden iän ja kieltää vilpin – ristiriita markkinoinnin kanssa on ilmeinen,
ks. luku 12).

---

## 3. Tuotearkkitehtuuri

```
┌────────────────────┐        ┌──────────────────────────┐
│  React SPA          │        │  Chrome extension (MV3)   │
│  studyoutlaws.com   │        │  popup + side panel       │
│  /dashboard, /docs  │        │  content script alustoilla│
└─────────┬──────────┘        └────────────┬─────────────┘
          │  fetch, credentials: same-origin│
          ▼                                 ▼
   ┌──────────────────────────────────────────────┐
   │  REST API  /api/v1/...  (JSON envelope)       │
   │  session-cookie auth + TOTP-2FA               │
   └───────┬───────────┬────────────┬─────────────┘
           │           │            │
      ┌────▼───┐  ┌────▼────┐  ┌────▼──────────────┐
      │ Stripe │  │ Postgres│  │ Provider-adapterit│
      │billing │  │ + cache │  │ Kahoot/Blooket/…  │
      └────────┘  └─────────┘  │ + AI-fallback     │
                               │   (Groq)          │
                               └───────────────────┘
```

Kerrokset bundle-koodista pääteltynä:

- **Dashboard** (`dashboard-*`, `management-*`, `settings-*` chunkit): alustaraide, työkalutabit,
  run-kortti, credit-mittari, job-tilat, tulokset, laskutus.
- **Runner-malli:** jokaisella työkalulla on `fields` (syötteet), `creditCost`, `requiredPlan`,
  `accountConnection`-lippu ja `guide`-linkki → generoituu datasta, ei kovakoodattuna UI:hin.
- **Job-tilat:** `completed / partial / empty / failed / canceled / in_progress` +
  "stop reason" -koodit (esim. "question limit", "wrong game PIN").
- **Ajastukset:** `once / daily / weekly / chosen weekdays`, pause/resume/update/delete.
- **Laajennus ja dashboard jakavat saman backendin** – laajennus hakee vastaukset palvelimelta
  (0,5 creditiä / vastaus), ei generoi niitä paikallisesti.

---

## 4. Alustat ja työkalut

### 4.1 Julkaistut (19 kpl, `status: released`)

| Alusta | Työkalut | Plaani | Credit |
|---|---|---|---|
| **Membean** | Normal Session (5–60 min, accuracy 75–90 %), Assessment Session (3 moodia) | Ultimate | 0 |
| **Kahoot** | Answer Solver (PIN/linkki/quiz-ID), Game Joiner Bot, Flooder (1–50) | Free / Pro | 5 / 10 |
| **Blooket** | Answer Solver, Game Joiner Bot, XP + Coins Scheduler (500 tokenia / 300 XP pv), Flooder | Free / Pro / Ultimate | 5 / 10 |
| **Wayground (Quizizz)** | Answer Solver (Classic/Team/Test/Mastery) | Free | 10 |
| **DeltaMath** | Latest Answer (verified first, AI fallback) | Ultimate | 0 |
| **Edpuzzle** | Video Question runner | Ultimate | 0 |
| **Pear Assessment (Edulastic)** | Assessment Solver | Ultimate | 0 |
| **Google Classroom** | Coursework Solver (Google OAuth) | Pro | 2 / tehtävä |
| **IXL** | Work Solver (teacher / recommendations / assessments) | Ultimate | 0 |
| **Edmentum** | Courseware-kysymysten skannaus | Free | 0 |
| **Gimkit** | Kysymyksen korostus + autosolve | Free / Pro | 0,5 / peli |
| **Khan Academy** | Korostus + autosolve + Check | Free / Pro | 0,5 / tehtävä |
| **Quizlet Live** | Tiilen korostus, tiimikaverin vastaus paneelissa | Free / Pro | 0,5 |
| **Google Forms** | Vastausten merkintä, Pro täyttää (ei koskaan lähetä) | Free / Pro | 0,5 |
| **NoRedInk** | Korostus, Pro autosolve + submit | Free / Pro | 0,5 |
| **AP Classroom** | Monivalintavastaukset (AI-vastaukset merkitään) | Free / Pro | 0,5 |
| **Savvas Realize** | Näyttää oikean vastauksen, ei valitse | Free | 0,5 / kysymys |
| **Amplify** | Oppitunnin ruutukohtaiset vastaukset | Free | 0,5 / oppitunti |
| **Canvas** | New Quizzes -korostus + autosolve + valinnainen auto-submit | Free / Pro | 0,5 |

### 4.2 Suunnitteilla (6 kpl, `status: planned`)

Apex Learning, LiveWorksheets, Education Perfect, Nearpod, Wordwall, Pear Deck, Quizlet, LearningApps
(katalogi sisältää 6 `planned` + 2 `hidden` -merkintää; osa näistä on jo listattu julkisilla sivuilla).

### 4.3 Laajennuksen erikoisuudet

- Google Docs **Auto Typer** (Pro): kirjoittaa liitetyn tekstin kursorin kohdalle.
- Lexia PowerUp -tuki (dokumentoitu, ei features-listalla).
- Teema: light / dark / system, "pause by tab".
- Asetukset: target accuracy, answer delay, writing speed.

---

## 5. Hinnoittelu ja credit-malli

| Plaani | Hinta | Creditit | Keskeiset edut |
|---|---|---|---|
| **Free** | 0 $ | 15 / viikko (≈30 laajennusvastausta) | 19 alustaa, answer lookupit, korostus, Edmentum-skannaus |
| **Pro** | 3,99 $/kk | 100 / päivä (≈200 vastausta) | Autosolve, Auto Typer, Classroom + live-pelityökalut, AI-apu |
| **Ultimate** | 11,99 $/kk (tarjous 7,99 $, −33 %) | Rajaton | Kaikki runnerit: Membean, IXL, DeltaMath, Edpuzzle, Pear, ajastukset |

- Vuosihinta: "säästä jopa 43,8 %".
- Kokeilut: **Pro 7 vrk**, **Ultimate 3 vrk**; yksi kokeilu per maksukortti, ei group-pläneille.
- **Group plans:** 2–20 paikkaa, alennus 20–40 %, yksi jaettu dashboard.
- **Referral:** ilmaisia Pro/Ultimate-päiviä; **videopalkinto:** 30 vrk ilmaiseksi TikTok/Reels/Shorts-videosta.
- Hinnoittelukoodi bundleissa (kova data, ei markkinointitekstiä):

```js
// plan-allowances chunk
{ free:     { limit: 15, period: "weekly"    },
  pro:      { limit: 100, period: "daily"    },
  ultimate: { limit: -1,  period: "unlimited" } }
```

- Laskutuslogiikka: credit veloitetaan **vasta onnistuneesta lookupista**, mutta botit/flooderit
  veloitetaan **käynnistyksestä** riippumatta siitä, pääsikö botti peliin.

---

## 6. Tekninen stack

### 6.1 Frontend

- **React** SPA, käännetty **Vite + Rolldown** -putkella (`rolldown-runtime-*.js`,
  hashatut chunk-nimet, `modulepreload`).
- **Tailwind CSS v4** (`--tw-rotate-x/y/z` -muuttujat, `@layer`) – yksi 160 kB CSS-tiedosto.
- Ikoni- ja validointikirjastot bundlessa (`icons-*`, `zod`-tyyppinen validointi).
- **Prerender/SSR SEO-sivut**: jokainen markkinointi- ja docs-sivu tulee HTML:nä
  (esim. etusivu 154 kB, /features 75 kB, /docs 56 kB), React hydratoi päälle.
- **i18n:** en / es / de / pt (hreflang + omat polut `/es`, `/de`, `/pt`), 278 URLia sitemapissa.
- **JSON-LD** structured data (Organization, WebSite, WebPage) jokaisella sivulla.

### 6.2 Backend / API

- REST, versioitu polku **`/api/v1/...`**, JSON-vastauskirjekuori:

```json
{ "success": true,  "data": { ... } }
{ "success": false, "error": { "code": "UNAUTHORIZED", "message": "Authentication required" } }
```

- Virhekoodit: `VALIDATION_ERROR`, `UNAUTHORIZED`, `NOT_FOUND`, `RATE_LIMITED`-tyyppinen malli.
- **Auth:** session-cookie (`credentials: same-origin`, `HttpOnly`, `Secure`),
  lisäksi **TOTP-2FA** (setup/confirm/disable) ja istuntojen hallinta
  (revoke-others, revoke-extensions).
- **Rate limit:** header `x-ratelimit-limit: 8`, `x-ratelimit-remaining`, `x-ratelimit-reset`
  kirjautumisendpointissa (8 yritystä / 60 s).
- **Infra:** Cloudflare edessä, takana **nginx/1.24.0 (Ubuntu)** (näkyy 405-sivun oletusvirheestä),
  erillinen API-kerros (Express/Fastify-tyylinen header-profiili: `x-dns-prefetch-control`,
  `origin-agent-cluster`, `cross-origin-opener-policy`).
- **Tietokanta + cache** privacy-policyn mukaan ("infrastructure, database, cache, security and
  hosting providers").

### 6.3 Maksut

- **Stripe** kautta: Checkout, Billing, Customer Portal, invoices, plan changes, cancellations.
- Backend-endpointit: `/billing/checkout`, `/billing/checkout/verify`, `/billing/portal`,
  `/billing/change-plan`, `/billing/invoices`, `/billing/payment-method`, `/billing/refresh`,
  `/billing/cancellation/{feedback,offer,portal}`.
- Erillinen admin-näkymä Stripe-snapshotille (`/management/stripe/snapshot`).

### 6.4 AI

- "Verified first, AI fallback" -malli: ensin tietokantahaku (välimuisti/kuratoidut vastaukset),
  vasta sen jälkeen AI.
- AI-kutsut menevät **OpenAI-yhteensopivaan endpointtiin, oletuksena Groq**; lähetetään
  alusta, rajattu kontekstiteksti, kysymys, vastausvaihtoehdot ja kuvat/kuva-URL:t.
- AI-vastaukset merkitään UI:ssa erikseen ("AI answers are labeled").

### 6.5 Turvallisuus

- Salasanat: **Argon2id**; legacy-tilit voivat säilyttää bcrypt/scrypt/PBKDF2-hashin kunnes
  seuraava onnistunut kirjautuminen päivittää sen.
- Auth- ja recovery-tokenit tallennetaan hashina.
- Linkitetyt alustatunnukset ja tokenit: **AES-256-GCM** levossa (ei end-to-end).
- **hCaptcha** kirjautumisessa/rekisteröinnissä.
- Tiukka CSP, HSTS, X-Frame-Options DENY, nosniff, referrer-policy.
- Tilin poisto on **soft delete**: email/username/hash korvataan, 2FA tyhjennetään, sessiot
  revokataan, mutta mm. laskutus-, tuki- ja audit-tietueet jäävät.

### 6.6 Analytiikka

- **Cookie-ton** oma mittausjärjestelmä (ei localStoragea, ei fingerprinttiä, ei cross-site
  trackingia). Nimettömät päiväsummat + kirjautuneille tiliin sidotut tapahtumat
  (signup-vaiheet, task outcome, checkout).
- **Global Privacy Control** -signaali huomioidaan.
- Erillinen `/api/v1/telemetry/web-vitals` (Core Web Vitals).

---

## 7. API-pinta (bundleista louhittu + testattu)

### 7.1 Testatut, julkiset

| Endpoint | Vastaus |
|---|---|
| `GET /api/v1/health` | `{"ok":true}` |
| `GET /api/v1/public/usage-stats` | viikon käyttöluvut per alusta |
| `GET /api/v1/policies/current` | ToS + privacy -dokumentit JSON-muodossa |
| `POST /api/v1/auth/login` | 400 / 401 / 200 (rate limit 8/min) |
| `GET /api/v1/settings`, `/dashboard/preload`, `/billing/trial-eligibility`, `/creator-rewards`, `/support/bootstrap` | `401 Authentication required` |

### 7.2 Koko kirjautunut pinta (bundleista)

```
auth:       /auth/profile (PATCH), /auth/password/change, /auth/2fa/totp/{setup,confirm,disable}
            /auth/sessions/revoke-others, /auth/sessions/revoke-extensions
account:    /account/delete
billing:    /billing/{checkout,checkout/verify,checkout/resume,portal,refresh,invoices,
            open-invoice,payment-method,change-plan,change-plan/cancel-scheduled,
            trial-eligibility,cancellation/{feedback,offer,portal}}
dashboard:  /dashboard/preload, /dashboard/events
            /dashboard/membean/{assessments,quiz-solver/mirror,quiz-solver/status}
            /dashboard/ixl/{assignments,clever-login}
            /dashboard/deltamath/{assessments,latest-question/selection}
            /dashboard/edpuzzle/assessments, /dashboard/edulastic/assessments
            /dashboard/liveworksheets/assignments
            /dashboard/google-classroom/{assignments,oauth/start}
free:       /free-lookup/{allowance,:id}
growth:     /growth/{events,extension-store,handoff-email,identify,preferences,referral-invitation}
support:    /support/{bootstrap,events,tickets,tickets/:id}
creator:    /creator-rewards
feedback:   /feedback
settings:   /settings
telemetry:  /telemetry/web-vitals
management: /management/{auth/login,auth/logout,auth/2fa,auth/2fa/setup,auth/2fa/setup/confirm}
            /management/{overview,statistics,users,logs,support/events,stripe/snapshot,
            stripe/snapshot/refresh}
```

Huomionarvoista: `/management/*` on **erillinen admin-kirjautuminen** omalla
`/management/auth/login`-endpointillaan (ei sama sessio kuin käyttäjän login) → sisäinen
back office -sovellus samassa bundle-avaruudessa.

`/dashboard/ixl/clever-login` paljastaa **Clever**-integraation (koulujen SSO).

---

## 8. Datamalli (päätelty katalogi-koodista)

```ts
Platform { id, name, path, slug, status: "released"|"planned"|"hidden",
           dashboardTools: Tool[] }
Tool     { id, title, description, fields[], creditCost?, requiredPlan?,
           accountConnection?, accountOnly?, featureTags[], guide }
Plan     { free: 15/week, pro: 100/day, ultimate: unlimited }
Job      { state: completed|partial|empty|failed|canceled|in_progress,
           stopReason?, resultSummary, creditsCharged }
Schedule { kind: once|daily|weekly|weekdays, paused, nextRunAt }
```

Työkalut generoituvat datasta: `capability-catalog` yhdistää `task-intent` + `release-content`
+ `dashboard-data` → UI-kortit, suodattaa pois tekniset tagit ("Account linking", "Linked account",
"Google OAuth") ja lisää `requiresConnection`-lipun automaattisesti, jos kentissä on `password`-tyyppi.
Tämä on siisti, data-driven tapa hallita 19 alustan × usean työkalun matriisia.

---

## 9. UX- ja tuotehavainnot

1. **"Choose → run → review → confirm"** -nelivaiheinen kehys toistuu läpi sivuston; jokainen
   työkalu lupaa eksplisiittisesti, mitä se tekee ja mitä ei ("never submits", "you press Submit").
2. **Credit-näkyvyys** on jatkuvasti esillä (0,5 / 2 / 5 / 10 creditiä per toiminto) – hinnoittelu
   on sidottu suoraan toimintaan, ei istuimiin.
3. **"Mitä opettaja näkee"** -dokumenttisarja (Canvas, AP Classroom, Google Forms, Khan Academy)
   rakentaa luottamusta ja samalla normalisoi käyttöä.
4. **Beta-merkinnät** ovat näkyviä (Membean assessment, DeltaMath, Edpuzzle, Pear, Classroom, IXL).
5. **Laajennus on siirtymässä pääkanavaksi**: "beta is the next step toward our main extension",
   vanhat Membean/Blooket-laajennukset pidetään rinnalla.
6. **Trial- ja referral-koukut** on rakennettu agressiivisesti (7 vrk / 3 vrk, video = 30 vrk).
7. **Rekisteröitymisen kitka** on minimoitu: Google-login ensisijainen, hCaptcha, sähköpostivahvistus.

---

## 10. SEO- ja sisältöstrategia

- **278 URLia** sitemapissa, 4 kieltä, jokaisella alustalla oma "hack"-landing page
  (`/membean`, `/kahoot`, …) + `/docs/<platform>-guide`.
- Sivut ovat **prerenderöityjä** ja sisältävät JSON-LD:n → hakukoneet näkevät koko sisällön.
- Avainsanat: "*platform* hack", "*platform* answers", "*platform* bot", "can *platform* detect cheating".
- Dokumentaatio on poikkeuksellisen laaja (40+ opasta, 4–7 min lukuaika, päivämäärät
  "published/updated" näkyvissä).
- Luottamuselementit: "How we test" -sivu, avoimet käyttöluvut (`/stats`), Chrome Web Storen
  linkit, Discord-yhteisö.

---

## 11. Tietoturva- ja yksityisyyshavainnot (ei hyökkäysohjeita)

Positiivista:

- Argon2id + AES-256-GCM + hashatut tokenit + TOTP-2FA + session revoke.
- Tiukka CSP, HSTS, `frame-ancestors 'none'`, `X-Frame-Options: DENY`.
- Rate limit auth-endpointissa, JSON-virheet eivät vuoda stack traceja.
- Tietosuojaseloste on poikkeuksellisen yksityiskohtainen (retentio, soft delete, GPC, AI-kutsut).

Huomioitavaa:

- **Kolmannen osapuolen tunnukset** (koulualustat) ovat palvelimella palautettavassa muodossa –
  tämä on toiminnallinen vaatimus, mutta samalla suurin riskikeskittymä.
- **AI-fallback lähettää kysymystekstit ja kuvat ulkoiselle mallille** (Groq) – koulusisältöä
  siirtyy kolmannelle osapuolelle.
- **Soft delete** jättää osan datasta (laskutus, audit, tuki, salatut tunnukset) → GDPR-poisto
  vaatii erillisen pyynnön.
- Admin-kirjautuminen (`/management/*`) on samassa julkisessa bundle-avaruudessa; sen pinta on
  laaja (users, logs, stripe-snapshot, support events) → hyvä kohde turvallisuusauditille.
- nginx-versio (1.24.0) paljastuu virhesivulta.

---

## 12. Riskit, rajoitteet ja eettinen konteksti

- **Tuote on rakennettu akateemisen vilpin ympärille.** ToS kieltää vilpin ja vaatii 18 vuoden
  iän, mutta markkinointi ("Automate Your Homework", "Kahoot hack", "so I don't have to study
  any of the words") osoittaa suoraan kouluikäisille. Tämä on ristiriita, joka altistaa palvelun
  sekä alustojen oikeudellisille toimille että maineriskille.
- **Alustariippuvuus:** mikä tahansa alustamuutos voi rikkoa työkalun; palvelu suojaa itseään
  laajoilla vastuuvapauslausekkeilla ("not guaranteed", "as is").
- **Vastuun yläraja** ToS:ssa: suurempi 12 kk:n maksuista tai 100 $.
- **Analyysin rajat:** dashboardin sisältöä, laskutusta, tukea ja oikeita ajoja ei päästy
  näkemään kirjautumisen epäonnistuttua. Kaikki luvut ovat palvelun omia ilmoituksia.

---

## 13. Mitä tästä voi oppia (teknisiä ideoita)

1. **Data-driven työkalukatalogi**: `platform → tool → fields/credits/plan/guide` -malli
   generoi sekä markkinointisivut että dashboardin UI:n yhdestä lähteestä.
2. **Selkeä credit-semantiikka**: veloitus vain onnistumisesta (lookup) vs. käynnistyksestä (bot)
   – käyttäjälle reilu ja teknisesti yksinkertainen toteuttaa.
3. **"Verified first, AI fallback"** on hyvä kaava mille tahansa Q&A-tuotteelle: halpa haku
   ensin, kallis malli vasta tarvittaessa.
4. **Prerender + SPA**: sama koodipohja tuottaa sekä SEO-sivut että sovelluksen.
5. **Soft delete + audit-erottelu** on realistinen kompromissi GDPR:n ja liiketoiminnan välillä –
   mutta vaatii eksplisiittisen poistopyyntöprosessin.

---

## 14. Lähteet

Kaikki haettu 2026-11-30 julkisesti, ilman kirjautumista.

- https://studyoutlaws.com/ – etusivu, hinnoittelu, arvostelut
- https://studyoutlaws.com/features – työkalumatriisi
- https://studyoutlaws.com/docs – 40+ opasta
- https://studyoutlaws.com/extension – laajennuksen kuvaus
- https://studyoutlaws.com/stats – käyttöluvut
- https://studyoutlaws.com/faq, /about, /update, /school-hacks
- https://studyoutlaws.com/membean, /kahoot, /blooket, /wayground, /deltamath, /edpuzzle,
  /edulastic, /google-classroom, /ixl, /edmentum, /gimkit, /khan-academy, /quizlet-live,
  /google-forms, /noredink, /ap-classroom, /savvas, /amplify, /canvas
- https://studyoutlaws.com/tos, /privacy
- https://studyoutlaws.com/sitemap.xml, /robots.txt
- https://studyoutlaws.com/api/v1/{health,public/usage-stats,policies/current}
- Frontend-bundlet: `/assets/app-*.js` + 72 chunkia (`/assets/*.js`), `/assets/app-*.css`
- HTTP-headerit: Cloudflare, nginx/1.24.0, CSP, HSTS, rate-limit-headerit

---

*Tässä tiedostossa ei ole tallennettu käyttäjätunnuksia eikä salasanoja.*
