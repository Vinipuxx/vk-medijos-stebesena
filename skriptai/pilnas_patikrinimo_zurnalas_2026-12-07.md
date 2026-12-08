# Patikrinimo žurnalas — 2026-12-07 (savaitinis suplanuotas paleidimas)

## ✅ Atnaujinimas 2026-12-08: projektas atkurtas, duomenys importuoti

- Naudotojas atkūrė Supabase projektą (tas pats ID/URL — `.env` keisti nereikėjo).
  Duomenys išliko: 15 problemų, 96 stebimi šaltiniai, `last_run_date` = 2026-09-03.
- Supabase dabar atmeta SECRET raktą su naršykliniu `User-Agent` — užklausos siųstos su
  `vk-medijos-stebesena-agent/1.0` (pastaba įrašyta į `AGENTO_INSTRUKCIJOS.md` §4).
- Pasikartojimų patikra atlikta su esamomis 15 problemų:
  - **Naujos problemos (3):** `valstybes-kontrole-biudzeto-pajamu-tvarumas-auganti-skola`,
    `stt-korupcijos-rizikos-savivaldybiu-imoniu-valdybose`,
    `raudondvario-dvaro-nekonkursiniai-pirkimai` (+ po 1 `occurrences` įrašą).
  - **Pasikartojimas (1):** LRT 2026-08-27 straipsnis apie gynybos pirkimų derinimą — tas
    pats VK auditas kaip esama problema `valstyb-s-kontrol-ginkluot-s-pirkim-sistema-nesp-ja-atliepti-kariuomen-s-poreiki`
    → pridėtas `occurrences` įrašas, `article_date` = 2026-08-27, `description` papildytas
    citatomis; `first_seen` (2026-07-31) nepakeistas.
- `meta` atnaujinta: `last_run_date` = 2026-12-08, `sources_checked` = 3, `problems_found` = 18,
  `run_type` = weekly-scheduled.
- Excel: `ataskaitos/VK_zin_apzvalga_2026-12-08.xlsx` (18 eilučių).

Žemiau — originalus 2026-12-07 įrašas (kai DB buvo nepasiekiama).

## ⚠️ Svarbiausia: Supabase nepasiekiama — duomenys NEĮRAŠYTI

- `SUPABASE_URL` hostas `umffyalovfqbajzrrdgu.supabase.co` vietiniame DNS grąžina
  **„DNS name does not exist" (NXDOMAIN)**; kartota po `Clear-DnsClientCache` — tas pats.
  Kiti hostai (github.com, google.com, supabase.co) pasiekiami — tai ne bendro tinklo gedimas.
- Labiausiai tikėtina priežastis: Supabase projektas **pristabdytas (paused) dėl neaktyvumo**
  arba ištrintas (paskutinis sėkmingas rašymas / commit — 2026-09-03; nemokamo plano
  projektai stabdomi po neaktyvumo laikotarpio).
- Pasekmės šiam paleidimui:
  - nepavyko perskaityti `problems`, `meta` (`last_run_date`), `sources` — naudota prielaida,
    kad `last_run_date` = **2026-09-03** (paskutinis git commit'as / žurnalas);
  - **jokių POST/PATCH į `problems`, `occurrences`, `meta` neatlikta**;
  - `Build-ApzvalgaJson.ps1` nepaleistas (skaito iš Supabase) — naujas Excel nesugeneruotas;
  - pasikartojimų patikra su esamomis problemomis NEATLIKTA (nėra prieigos prie duomenų).
- **Reikalingas žmogaus veiksmas:** prisijungti prie supabase.com → projektas
  `umffyalovfqbajzrrdgu` → „Restore project" (jei pristabdytas). Atkūrus — žemiau esančius
  kandidatus importuoti rankiniu ar kito paleidimo metu (prieš tai patikrinti pasikartojimus).
  Taip pat verta patikrinti, ar ankstesni savaitiniai paleidimai (rugsėjis–lapkritis) iš viso
  vyko — repozitorijoje jų pėdsakų nėra.

## Patikrinta (ribota apimtis)

Šaltinių sąrašas iš `sources` lentelės neperskaitytas, todėl tikrinta prioritetine tvarka per
WebSearch/WebFetch: Valstybės kontrolė (valstybeskontrole.lt), STT (stt.lt), LRT (lrt.lt,
BNS publikacijos). Iš viso **3 šaltiniai**, 6 paieškos užklausos, 4 straipsniai perskaityti.
Paieška nerado VK/STT publikacijų, datuotų 2026 m. lapkričio–gruodžio mėn. — gali būti, kad
paieškos indeksas atsilieka; kitame paleidime tikrinti VK/STT naujienų puslapius tiesiogiai.

## Kandidatinės problemos (nuo 2026-09-03), paruoštos importui

Citatos — žodis į žodį iš LRT/BNS straipsnių (ištrauktos fragmentais).

### 1. Valstybės biudžeto pajamų tvarumas ir augantis deficitas / skola
- **Sritis:** 15. Viešieji finansai ir oficialioji statistika
- **Potemė:** Biudžeto tvarumas ir skolinimasis (prieš importą sulyginti su esamomis potemėmis)
- **Šaltinis:** LRT (BNS), 2026-10-20 —
  https://www.lrt.lt/naujienos/verslas/4/3088188/valstybes-kontrole-butini-sprendimai-uztikrinantys-tvarias-biudzeto-pajamas
- **Faktai:**
  - „Biudžeto projekte numatoma, kad valdžios sektoriaus deficitas kitąmet sieks 3,8 proc. BVP"
  - „Valdžios sektoriaus skola šiemet sieks apie 44 proc. BVP, kitąmet ji turėtų augti iki 48,2 proc.,"
  - „Tuo metu palūkanų išlaidos gali išaugti nuo maždaug 1 mlrd. eurų šiemet iki beveik 2 mlrd. eurų 2029 metais."
  - „nes išlaidų augimas lenkia pajamų didėjimą."
  - „Augant gynybos poreikiams ir kartu išlaikant socialinius įsipareigojimus reikės sprendimų"
- Pastaba: VK planavo biudžeto projekto vertinimą paskelbti lapkričio pradžioje — paties
  vertinimo paieška nerado; patikrinti valstybeskontrole.lt.

### 2. Korupcijos rizikos savivaldybių įmonių valdybų atrankoje
- **Sritis:** 14. Viešasis valdymas, regioninė politika ir viešasis administravimas
- **Potemė:** Savivaldybių įmonių valdysena
- **Šaltinis:** LRT (BNS), 2026-10-20 —
  https://www.lrt.lt/naujienos/lietuvoje/2/3088229/stt-16-savivaldybiu-imoniu-valdybose-nustatyta-korupcijos-rizikos-veiksniu
- **Faktai:**
  - „Kandidatų į savivaldybių valdomų įmonių valdybas atranka ne visada yra pakankamai objektyvi ir skaidri"
  - „merams suteikiama itin plati laisvė sprendžiant dėl komisijų sudarymo ir kandidatų parinkimo"
  - „Druskininkų savivaldybės deleguojamų valdybos narių atrankos komisijos apskritai nebuvo sudaromos"
  - „Kretingos savivaldybėje penkių įmonių valdybų atrankos komisijose buvo tie patys trys asmenys"
  - „devynių įmonių valdybų narių, priklaususių politinėms partijoms ar komitetams, buvo nuo 33 proc. iki 50 proc."
  - „Tarnyba pabrėžia, kad nustatyti ryšiai savaime nereiškia neteisėtų veiksmų"

### 3. Raudondvario dvaro (VšĮ) nekonkursiniai pirkimai
- **Sritis:** 5. Kultūra ir visuomenės informavimas (alternatyva: 15 — viešieji pirkimai)
- **Potemė:** Viešieji pirkimai kultūros įstaigose
- **Šaltinis:** LRT (BNS), 2026-09-19 —
  https://www.lrt.lt/naujienos/lietuvoje/2/3057067/vpt-nevertins-raudondvario-dvaro-pirkimu-stt-spres-del-ikiteisminio-tyrimo
- **Faktai:**
  - „Atlikusi pirminę dokumentų peržiūrą tarnyba nusprendė nepradėti VšĮ „Raudondvario dvaras" pirkimų vertinimo"
  - „didžioji dalis pirkimų yra nedidelės vertės, kurie gali būti atlikti žodžiu"
  - „Procesinio sprendimo priėmimo terminas yra rugsėjo 24 diena"
  - „29 nekonkursines viešųjų pirkimų sutartis, kurių bendra vertė viršijo 71 tūkst. eurų" (politiko, ne institucijos skaičiavimas)
- Pastaba: signalas silpnesnis — patikrinti STT sprendimą dėl ikiteisminio tyrimo.

### (Prieš `last_run_date`, galimai praleista) Gynybos pirkimų derinimo trukmė
- **Sritis:** 12. Valstybės saugumas ir gynyba · **Potemė:** Gynybos pirkimai
- **Šaltinis:** LRT (BNS), 2026-08-27 (VK auditas) —
  https://www.lrt.lt/naujienos/lietuvoje/2/3034040/auditas-42-proc-gynybos-pirkimu-derinimas-uztrunka-nuo-menesio-iki-ilgiau-nei-metu
- **Faktai:**
  - „derinimai su ministerijos padaliniais, patariamosiomis grupėmis ir kitomis institucijomis truko nuo 30 iki 374 dienų"
  - „Šios patariamosios institucijos teisiškai neturi sprendimų priėmimo įgaliojimų"
  - „53 proc. atvejų procedūrose dalyvavę asmenys jokia forma nenurodė savo faktinio dalyvavimo konkrečiame pirkime"
  - „2023–2025 metais GRA ginkluotės pirkimai pagal išimtis sudarė 40 proc. visų sutarčių vertės ir siekė 3,4 mlrd. eurų."
- Pastaba: publikuota iki 2026-09-03 — atkūrus DB patikrinti, ar jau yra `problems` lentelėje.

## Santrauka
- Šaltinių patikrinta: 3 (VK, STT, LRT) iš ~96 registre
- Naujų kandidatinių problemų: 3 (+1 galimai praleista iš rugpjūčio)
- Pasikartojimų užfiksuota: 0 (patikra neįmanoma be DB)
- Supabase rašymai: **neatlikti** (hostas nepasiekiamas)
- Excel: **nesugeneruotas**
