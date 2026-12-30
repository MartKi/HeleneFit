# HeleneFit: overlevering

En lille træningswebapp, "Min træning", til Helene. Den kører på hendes iPhone fra hjemmeskærmen. Målet er at gøre hende stærkere, styrke ryg, nakke, skuldre og knæ og gøre hende klar til at begynde at løbe.

## Status

- Live: https://martki.github.io/HeleneFit/ (GitHub Pages fra `main`, mappen `/ (root)`).
- Hun er lige begyndt at bruge appen. Lad hende bruge den et par uger, før der kommer store ændringer.

## Filer

| Fil | Indhold |
|---|---|
| `index.html` | Hele appen: HTML, CSS og JavaScript i én fil. Ingen build, ingen afhængigheder. |
| `helene.jpg` | Tegningen til velkomstskærmen (1008 × 1792). |
| `apple-touch-icon.png` | iOS-ikon, 180 × 180, et udsnit af tegningen (ansigt og overkrop). |
| `avatar.jpg` | Rundt hovedikon ved hilsenen på I dag, 192 × 192, udsnit af tegningen. Et eget billede valgt under Profil vises i stedet. Et tryk viser velkomsten. |
| `retter.js` | Frokostretterne (`FOOD`). Indlæses før appens script i `index.html`. |
| `.nojekyll` | Får Pages til at sende filerne ud direkte uden Jekyll. |

## Funktioner

1. **Velkomstskærm** ved hver start: tegningen, "Kom så, Helene!" og en peptalk fra `LINES` (100 korte linjer). `line()` trækker dem i blandet rækkefølge uden gentagelser, til alle er vist, og gemmer den resterende rækkefølge i `localStorage` under `tr_citat`. Den forsvinder efter 6 sekunder eller ved et tryk. Forbogstavet (`.mono`) er skjult og vises kun, hvis billedet ikke kan hentes, og `helene.jpg` hentes på forhånd (`preload`). Et billede valgt under Profil vises i stedet for `helene.jpg`. Mangler begge, vises et stort forbogstav.
2. **I dag:** foreslår næste program i rækken A, B, C og varighed på 10, 15 eller 22 minutter.
   - A: Ben og knæ. B: Ryg, nakke og skuldre. C: Hele kroppen.
   - **På arbejdet:** 4 korte pauser i kontortøj uden gulv og udstyr (`PAUSE`: navn, undertekst, øvelser, sekunder): nakke og skuldre, ryg, lynpause og op og stå. Pauserne tæller ikke i ugemålet. `S` er den gamle siddepause, så gamle logs stadig passer.
3. **Træning:** opvarmning, rund timer, pause og knapperne Lettere, Sværere, Spring over og Afslut. Hver øvelse har tre niveauer og et link til en fast YouTube-video (`V`). Mangler en video, bruges en YouTube-søgning.
   - Hjertet ved en øvelse (`efav()`, ikke ved opvarmning) gemmer den i `S.efav` (øvelsesnøgler). Med mindst 3 favoritter vises programmet "Mine favoritter" (`F`) under I dag, og "Dine favoritøvelser" viser listen med videoer. `F` tæller i ugemålet, men indgår ikke i rækken A, B, C (`next()`). Navne på programmer hentes via `pname()`.
4. **Udvikling:** ugemål, niveauskift over tid, træninger pr. måned, månedlig styrketest og en ugentlig score fra 0 til 10 for ryg/nakke, skuldre og knæ.
   - Hver styrketest har sin egen lille linjegraf (`chart()`), med egen y-akse fra 0. Tryk på grafen viser dato og tal (`tip()`), og "Vis tallene" viser alle målinger som tekst. Grafen kræver mindst to målinger.
5. **Sjip:** 8 trin med intervaller (`JUMP`: runder, sekunder sjip, sekunder pause, hvordan), fra 6 × 20 sekunder til 3 × 3 minutter. Intervaltimer med 90 sekunders opvarmning, bip de sidste 3 sekunder af hvert interval og skærmen holdt tændt (`jstart()`, `jtoggle()`, `jnext()`). En sjipning gemmes i `S.jlog`, når mindst halvdelen af runderne er gennemført. "Let" to gange i træk rykker hende et trin op, og "Hårdt" på en ufærdig sjipning rykker et trin ned. Fanen minder om en hviledag, hvis hun sjippede i går.
   - **Løb** er skjult: fjernet fra menuen i `render()`, men koden og `S.run` er bevaret. Sæt `["run","Løb"]` ind i menuen igen for at vise den.
6. **Frokost:** 57 sunde retter, der kan laves på forhånd, med ingredienser, fremgangsmåde, holdbarhed og en kort guide til opbevaring. Filtre (`FCAT`) for kylling og kalkun, kød, fisk, vegetar, kan fryses og højst 20 minutter. Knappen "Foreslå en ret" (`fpick()`) åbner en tilfældig ret inden for det valgte filter. Hjertet ved hver ret (`ffav()`) gemmer den som favorit i `S.fav` (retternes navne). Favoritter står øverst og har deres eget filter.
7. **Profil** (view `help`, fanen hed før Hjælp): tre sammenfoldede sektioner: Sikkerhed (`#sik`, smerteregel og hvornår man skal tale med en læge), Navn og billede (`#prof`) og Sikkerhedskopi (`#bkd`, kopiér og gendan).
   - **Sikkerhedskopi:** "Gem sikkerhedskopi" (`backup()`) deler en fil, `traening-ÅÅÅÅ-MM-DD.json`, via iPhones delemenu, så den kan gemmes i iCloud Drive. Uden fildeling hentes filen i stedet. "Gendan fra fil" (`restoreFile()`) spørger først og bruger `restore(txt)`. Tidspunktet for sidste kopi ligger i `localStorage` under `tr_kopi`. I dag viser "Tid til en sikkerhedskopi" (`bkDue()`), når der er gået 30 dage siden sidste kopi, eller 14 dage siden første træning, hvis der aldrig er taget en. Appen beder om beskyttet lager med `navigator.storage.persist()`.

En træning tæller i ugemålet, når mindst halvdelen af øvelserne er gennemført. Hver gennemført øvelse gemmes med det samme.

## Opbygning af koden

- `E`: øvelserne. Hver nøgle har `[navne for let/normal/svær, tip, YouTube-søgeord]`.
- `P`: de tre programmer og deres øvelser.
- `MID`: øvelser, der starter på det normale niveau i stedet for det lette (opvarmning og stræk). `lv(k)` giver det aktuelle niveau for en øvelse.
- `RUN`: trinene i løbeplanen.
- `V`: fast video pr. øvelse, `[YouTube-id, kanal]`. Videoerne er valgt ud fra titel og kanal, ikke set igennem. Tjek en video, før du skifter den ud.
- `FOOD` i `retter.js`: frokostretterne som objekter `{n, c, p, t, h, f, i, s, tip}` (navn, kategori `kylling`/`kod`/`fisk`/`veg`, portioner, minutter, holdbarhed, kan fryses, ingredienser, trin, tip). Hold holdbarheden forsigtig: kød og kylling 2 til 3 dage, fisk og æg 1 til 2 dage, vegetar 3 dage. Navnene skal være unikke.
- `S`: al tilstand, gemt som JSON i `localStorage` under nøglen `traening1`:
  `{log, lvl, goal, run, hist, tests, pain, fav, jump, jlog, efav}`. `restore()` bygger `S` op felt for felt, så nye felter skal også med der.
- `tr_navn`, `tr_billede`, `tr_citat` og `tr_kopi` ligger i `localStorage` for sig.
- `render()` tegner den aktuelle `view` (`home`, `week`, `jump`, `food`, `help`, og den skjulte `run`) i `<main id="m">`. Træningen styres af `W` og `timer`.

**Data:** Alt ligger kun på hendes telefon. Skift aldrig `KEY` eller strukturen i `S` uden en migrering, ellers mister hun sin historik. Nye felter skal have en standardværdi i `S`, så gamle data stadig kan indlæses. Adressen må ikke skifte, for `localStorage` er knyttet til den.

## Design

- Farverne er taget fra velkomsttegningen og defineret som CSS-variabler i `:root`, med et mørkt tema i `prefers-color-scheme: dark`.
  - `--acc` magenta `#d1207f` og `--acc2` lilla `#6a2c9e`: knapper og "Din uge"-kortet, som overgang.
  - `--warm` gul `#ffc20e`: timerring og fremdrift. Brug aldrig gul bag hvid tekst.
  - `--cyan` `#0b86c0`: ikonet for siddepausen.
- Skrifttype: systemskrift, overskrifter i serif (`ui-serif`, "New York").
- Store trykflader og ingen små knapper. Det skal kunne bruges med svedige fingre.
- **Statuslinjen:** iOS 26.1 og nyere viser ikke længere `black-translucent` som gennemsigtig, så tagget er fjernet. Uret ligger i en uigennemsigtig bjælke over siden og tager farve efter `theme-color` (appens baggrund i lyst og mørkt tema) eller `body`-baggrunden. Mens velkomstskærmen vises, sætter `splash()` begge til turkis `#16b3c9`, som er farven øverst i tegningen. `viewport-fit=cover` og luften til `env(safe-area-inset-*)` er bevaret, så siden stadig passer, hvis iOS ændrer opførsel igen. Ændringer i statuslinjen kræver, at appen fjernes fra hjemmeskærmen og tilføjes igen.

## Sådan arbejder du her

- **Sprog:** al tekst i appen er på dansk, kort og venlig. Brug ikke tankestreger i teksterne.
- **Test** i Chromium med Playwright, iPhone 13-emulering, både lyst og mørkt tema. Server mappen med en lille lokal HTTP-server, så `helene.jpg` kan indlæses. Tjek, at der ingen JavaScript-fejl er.
- **Udgiv:** push til `main`. Pages bygger på 1 til 3 minutter. På telefonen skal appen lukkes helt og åbnes igen.
- **Ikonet** hentes kun, når appen føjes til hjemmeskærmen. Et nyt ikon kræver, at appen fjernes og tilføjes igen.
- **Privatliv:** repoet og siden er offentlige. Læg ingen personlige oplysninger om helbred, vægt eller lignende i repoet, heller ikke i commits eller her.

## Forsigtighed med indholdet

- Programmet er lavet ud fra almindelige anbefalinger, ikke af en fysioterapeut. Ved vedvarende smerter skal hun skrue ned og få en fysioterapeut til at se på det.
- Hold løbe- og sjippeplanen trinvis. Styrke kommer før hop og løb, og der skal være en hviledag mellem sjipninger.
- Hold registreringen let. For mange målinger gør appen til en pligt.

## Idéer til senere

Først når hun har brugt appen et stykke tid, og helst ud fra hendes egen feedback:

- Påmindelser (kræver en hjemmeskærmsapp på iOS 16.4 eller nyere og en push-tjeneste).
