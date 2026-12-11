# MUHURAT SUTRAS – Intelligent Vedic Time Selection

by **ASTROSUTRAS** · Conceptualized by **Anoopam Shukla**

A browser app in **English · हिन्दी · ગુજરાતી**. The Panchang is calculated in your browser from an astronomical
ephemeris. There is no server, no account, no tracking and no request to any third-party site; your chosen place and
language stay on your own device.

## What works today

| Part | Status |
|---|---|
| Panchang for any date and place: Tithi, Nakshatra, Yoga, Karana, Vara, lunar month, Rahu/Yamaganda/Gulika, Abhijit, Choghadiya, sunrise/sunset/moonrise/moonset | Calculated, with its own automated tests; cross-checked against three online almanacs for one date. **Not yet compared against a printed Panjika.** |
| Faults of the day: Durmuhurta, Varjyam, Dagdha tithi and nakshatra, Yamaghanta, Disha Shoola, the Kulika group, Ardhayama, bana, vedha, planetary war | Calculated from the tables of the *Muhurta Chintamani*; the daytime Durmuhurtas, Disha Shoola, the Kulika group and Varjyam agree with two online almanacs for one month at New Delhi. **A Jyotishi can review and customise them with their own rulebook, a feature built into the app** |
| Place picker (Country → State/Province → City) with latitude, longitude and time zone filled in; DST and manual UTC offset | Working |
| **Marriage Muhurat** (search a date range; ranked windows with a reason for every score point; D1/D9 charts in North Indian style (South Indian on a tab); Tara/Chandra Bala and Ashtakoota if you enter the couple's birth Moon or their date, time and place of birth; from birth details, a natal card per partner with D1/D9, birth-time sensitivity and the Manglik fact; a *Rulebook* field runs either the page's own rules (default) or the draft built from the seven books) | **Draft.** The Panchang rules follow Drik Panchang's published method and match its 2027 New Delhi marriage list on 363 of 365 days with the default Asta method (visibility at this place; its thresholds were inferred from Drik's own published Asta times, so that part is a fit to one almanac), 358 with the optional classical orbs; run unchanged on Ahmedabad they matched 364 of 365 days in 2027 and 365 of 366 in 2028 (359 and 364 with the classical orbs). A "Check a time you already have" panel evaluates any date and time with the same rules, and optional planning preferences (ceremony length, weekdays, time of day) limit which times are offered (they are not Muhurta rules). The lagna/house rules are common practice, which **a Jyotishi can review and customise with their own rulebook, a feature built into the app**, and the score weights are **uncalibrated proposals**. Natal charts have not yet been compared with another program or a printed kundli, and Manglik is shown as a fact only (not scored, no cancellation). All of these rules and weights are kept in one rulebook file that you can download from the page, edit, and load back (kept in that page only; nothing is uploaded). Use the ranking as an ordering aid, not a verdict |
| **Muhurat Finder** (60 activities: 48 searchable with a rulebook built from the books, Marriage among them, whose own rulebook also runs on the Marriage page; 12 with no Muhurat offered yet; ranked candidate times with a reason for every point, a day timeline, D1/D9 charts, every rejected time with its rule, and the exception analysis; reports as CSV, Excel (.xlsx) and a printable page you can save as PDF) | **Draft.** The 48 activity rulebooks were built from seven classical Muhurta books, with Intellisense resolutions where the books disagree; **a Jyotishi can review and customise them with their own rulebook, a feature built into the app** (the Rulebook Studio). Every result, report and export says so and names the exact rulebook (version and fingerprint). Use it as a study aid for a Jyotishi, not as a final Muhurat |
| **Rulebook Studio** (view and edit any rulebook: rules, conditions, points, sources, settings; live validation; differences from the built-in version; run the test cases; write another tradition's reading of a rule; save a new version, download it or load a file) | Working. Edits stay in your browser only (nothing is uploaded; clearing the browser's data for this site deletes saved versions, so download any you want to keep); the Finder can search with an edited version and labels its results with that version's own fingerprint. A tradition's reading is applied only when you choose that tradition in the Finder; no built-in rulebook has one yet |
| **Daily Gochar** (the nine grahas at any date and time: sign and degree, nakshatra and pada, navamsha, speed, retrograde, combustion, dignity, planetary war; a transit chart and houses counted from any Moon sign or Lagna; each planet's house from all 12 signs; house lords; sign aspects, with Rahu's and Ketu's aspects as you choose (none by default, 7th only, or 5th, 7th and 9th) and the special aspects of Mars (4, 8), Jupiter (5, 9) and Saturn (3, 10) each on or off; the Moon's day; 1 to 30 days of events with filters; CSV and Excel downloads, in English; and a draft Moon-sign Gochara from four Muhurta books for each of the 12 Moon signs, with vedha on as the books apply it or off for study) | **The facts are calculated; the Gochara card is a draft** — built from the books with choices settled by Intellisense; a Jyotishi can review it, but customising the Gochara with their own rulebook is not yet built into the app; not compared with any published Gochara reading (decision 52). Sign changes and stations of 2027 match one online almanac (Prokerala, New Delhi: all 237 sign changes and its 12 stations). Combustion is verified: every start and end of 2025–2028 published by two web almanacs is found and no other, and the distance of each planet from the Sun agrees with NASA JPL Horizons to within 10″ (Venus near inferior conjunction 18″), which moves a start or end by at most about 5 minutes. Nakshatra, pada and navamsha changes, conjunctions, aspects and planetary wars have **not** been compared with an almanac. Whether a planet is a benefic or malefic for a Lagna is left unclassified until a Jyotishi reviews what the books say |
| **Reports** (Panchang, Muhurat, Gochar and Transits reports from filters you choose, updated as you change them; your letterhead with name, credentials, contacts, logo and signature, and your client's details; saved reports you can open, change, duplicate and delete, with a backup file; download as Word or print / save as PDF) | Working. Saved reports and your details stay in this browser only; download a backup to keep them. A Muhurat report is as draft as the rulebook it uses, and says so |
| **Add a Muhurta** (name an activity the list of 60 does not have, search the 8,290 rules stored from the seven Muhurta books, tick the rules that speak of it, and the app drafts its rulebook with the same weighing of the books that drafted the 48; the Finder and the Reports page then search it) | **Draft.** Every rulebook made here is drafted from the rules you chose, and a Jyotishi can review and customise it on the same page, a feature built into the app; the Finder and reports say it is a draft. Kept in this browser only (a rulebook can be downloaded; there is no import yet) |
| **About** and the **disclaimer** (the developer's card, also at the foot of the home page; a disclaimer when the app opens and in every footer) | Working; the disclaimer's wording is a draft for the owner to approve |
| **Install the app** (Install button at the top in Chrome and Edge on a computer and on Android; Share → Add to Home Screen in Safari on iPhone and iPad; the installed app has its own icon and window and opens without internet once it has been opened with it) | Working on a computer (Microsoft Edge); **not yet tried on a phone**. Needs the site to be served over https, as GitHub Pages is. See *About → Install the app* |
| Hindi and Gujarati wording | First draft, needs review by a native speaker |

The *Validation & Status* page inside the app lists every check that was run and its result.

## Put it on GitHub Pages

1. On github.com create a new repository (for example `muhurat-sutras`).
2. **Add file → Upload files**, then drag in the **15 files** from this folder (the files themselves, not the folder).
   Commit them to the `main` branch.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
4. After about a minute the app is live at `https://<your-user-name>.github.io/<repository-name>/`.
5. To check that the live site is the build you uploaded, open `/version.json` on the site and compare it with the
   `version.json` in this folder.

## The 15 files

| File | Purpose |
|---|---|
| `index.html` | The page |
| `app.js` | The application and the calculation engine (one bundled script) |
| `styles.css` | Appearance (dark and light themes) |
| `favicon.svg` | Icon |
| `places.json` | Countries, states and cities (GeoNames, about 2.7 MB; loaded on demand) |
| `manifest.webmanifest` | Lets a phone or browser install the app (name, colours, icons) |
| `sw.js` | Keeps a copy of the app on the device so the installed app opens without internet |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | The installed app's icons (the last one also for iPhone and iPad) |
| `404.html` | Friendly page for a wrong address |
| `robots.txt` | Search-engine hint |
| `THIRD_PARTY_NOTICES.txt` | Licences and attribution that must accompany the app |
| `version.json` | Build stamp and a SHA-256 of every other file |
| `README.md` | This file |

## Accuracy notes

- Sun and Moon positions come from the open-source *astronomy-engine* library (about 1 arc-minute for the Moon).
- Future time-zone rules and ΔT (Earth-rotation correction) are predictions; governments change DST rules at short notice.
- Durmuhurta, Varjyam and the other faults of the day follow the *Muhurta Chintamani*'s tables. The Kulika group is counted in sixteenths of the daytime, the book's own unit (some almanacs count fifteenths); the page says so.
- Marriage Muhurat applies no classical exception or cancellation, and Ashtakoota shows raw table scores (some tables differ between published sources; each result lists them). Rule explanations are in English.
- The Muhurat Finder applies an exception only if you choose to, and then only one marked as reviewed by a Jyotishi or specified by the owner. Its rule texts and explanations are in English; the page itself is in all three languages.

## Credits

Places: GeoNames (CC BY 4.0). See `THIRD_PARTY_NOTICES.txt` for all third-party licences.
