# Mersul trenurilor din România, 1914–2026

Orarele trenurilor de călători din România în nouă ani: 1914, 1934, 1954, 1974, 1994, 2003, 2014, 2024 și 2026. Pentru 1914 sunt incluse și trenurile de marfă tipărite în carte, cu rangul `M`. Fiecare tren apare cu toate opririle, orele de sosire și plecare, distanța și rangul. Gările au un identificator comun pentru toți anii și coordonate.

Datele stau la baza instrumentului [Același drum cu trenul](https://nicolaeurs.ro/trenul/), din proiectul [România Interactivă](https://romaniainteractiva.ro/).

*English summary at the end.*

## Ce conține

| Dosar | Fișier | Ce e |
|---|---|---|
| `<an>/` | `trenuri.csv` | un rând pe tren: numărul, rangul, prima și ultima gară, orele, durata, distanța, viteza medie, paginile din carte |
| `<an>/` | `opriri.csv` | un rând pe oprire: trenul, ordinea, gara, sosirea, plecarea, ziua, kilometrul |
| `<an>/` | `citire_bruta.csv` | doar 1914–2003: ce s-a citit din carte, pagină cu pagină, înainte de legarea trenurilor și de unificarea gărilor |
| `gari/` | `gari.csv` | gările, cu identificator, nume, coordonate și precizia lor (licență ODbL, vezi mai jos) |
| `gari/` | `nume_gari.csv` | fiecare nume de gară așa cum e scris în mers, pe ani, și gara la care a fost potrivit |

| An | Trenuri | Sursa |
|---:|---:|---|
| 1914 | 343 (+ 275 de marfă) | carte scanată |
| 1934 | 1.393 | carte scanată |
| 1954 | 1.969 | carte scanată |
| 1974 | 2.514 | carte scanată |
| 1994 | 2.118 | carte scanată |
| 2003 | 1.879 | carte scanată |
| 2014 | 1.788 | date deschise (XML) |
| 2024 | 1.947 | date deschise (XML) |
| 2026 | 1.950 | date deschise (XML) |

## Coloanele

**`trenuri.csv`**
- `tren_id`: identificator în setul de date (`<an>-<număr de ordine>`), nu numărul trenului;
- `numar`: numărul trenului, așa cum e tipărit (uneori două numere, ex. `43/42`);
- `rang`: `M` = tren de marfă (doar 1914: marfă, petrol, lignit și „mare iuțeală”, adică marfă expediată rapid; nu sunt folosite în instrumentul de pe site), `P` = trenuri care opresc peste tot (personal, cursă, mixt, Regio), `A` = accelerat, InterRegio, `R` = rapid, expres, InterCity; automotoarele, trenurile de noapte și etichetele neclare sunt încadrate după numărul de kilometri pe oprire;
- `eticheta`: rangul așa cum e scris în mers (ex. `P`, `Acc`, `IR`, `R-E`);
- `operator`: doar 2014–2026;
- `de_la`, `pana_la` (+ `_id`), `plecare`, `sosire`: prima și ultima gară; orele sunt `HH:MM`;
- `zile_peste_miezul_noptii`: de câte ori trece trenul de miezul nopții până la sosire;
- `durata_min`, `km`, `viteza_medie_kmh`: durata include opririle;
- `sursa_pagini`: paginile PDF și tabelele din carte din care s-a refăcut trenul (ex. `8/tab.100 32/tab.109`);
- `titlu_tabel`: titlul primului tabel.

**`opriri.csv`**: `zi` arată în a câta zi față de plecarea trenului e sosirea în gară (0 = aceeași zi); `km_de_la_plecare` e distanța cumulată.

**`gari.csv`**
- `gara_id`: prefixul arată de unde vine gara: `cfr:` (lista stațiilor CFR), `osm:` (OpenStreetMap), `tl:` (trainline-eu/stations), `loc:` (centrul localității), `est:` (gară pentru care nu am găsit punctul; poziție estimată între gările vecine);
- `precizie`: `statie` (punctul gării), `localitate` sau `estimat`;
- `regiune_istorica`: unde era gara în 1914 sau după 1940, dacă nu în România de atunci (Austro-Ungaria, Basarabia, Bucovina de Nord, străinătate);
- `ani`: anii în care gara apare în mers.

## Cum s-au făcut

1. **Citirea cărților (1914–2003).** Cărțile scanate ale mersului trenurilor au fost citite automat, pagină cu pagină, cu modele de inteligență artificială (Claude, GPT). Rezultatul e în `citire_bruta.csv`, cu modelul folosit pentru fiecare pagină. Paginile semnalate de verificări automate (trenuri care se rup în mijlocul tabelului, ore care merg înapoi, număr de trenuri diferit de numărătoarea separată a coloanelor) au fost verificate pe imagine și corectate sau recitite.
2. **Legarea trenurilor.** În cărți, un tren e rupt pe mai multe tabele și pagini. Bucățile aceluiași număr de tren sunt legate când una continuă alta (aceeași gară, cu plecarea la 0–90 de minute după sosire) sau când tabelul continuă pe pagina următoare. Copiile aceluiași tren tipărite în alt tabel sunt scoase. Un lanț cu o viteză imposibilă între două gări se rupe acolo. În 1974, cifrele 3 și 8 se confundă des la tipar; la legare sunt tratate ca aceeași cifră.
3. **Unificarea gărilor.** Numele din fiecare an sunt potrivite cu o listă comună de gări (vezi `nume_gari.csv`, cu metoda pentru fiecare nume), verificând și poziția față de gările vecine.
4. **2014–2026** vin din mersul trenurilor publicat ca date deschise (XML) de Informatica Feroviară pe data.gov.ro, pentru toți operatorii.

## Limite

- Sunt **orele din mersul trenurilor, nu cele reale**. Trenurile au adesea întârzieri.
- Datele 1914–2003 sunt **preliminare**: au fost citite automat. Pe unele pagini, coloane întregi nu s-au putut citi (scanare ștearsă sau tăiată la margine), iar unele trenuri lungi sunt încă rupte în mai multe bucăți.
- Distanțele vin din kilometrii tipăriți în tabele; unde lipsesc, s-a folosit linia dreaptă × 1,25.
- 1914 acoperă doar România de atunci: Transilvania, Banatul, Crișana, Maramureșul și Bucovina erau în Austro-Ungaria, iar Basarabia în Imperiul Rus.
- 756 de gări au poziția estimată, iar 312 au centrul localității în locul punctului gării.

Corecturile sunt binevenite, ca issue sau pull request.

## Licențe

- **Orarele** (`<an>/trenuri.csv`, `<an>/opriri.csv`, `<an>/citire_bruta.csv`) și `gari/nume_gari.csv`: [Creative Commons Atribuire 4.0 Internațional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.ro). Textul licenței e în `LICENSE`.
- **Coordonatele gărilor** (`gari/gari.csv`): [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), pentru că o parte vin din OpenStreetMap și din trainline-eu/stations, care sunt sub ODbL. Textul licenței e în `gari/LICENSE-ODbL.txt`.

**Cum se citează:** Nicolae Urs, *Mersul trenurilor din România, 1914–2026*, România Interactivă, 2026, <https://github.com/nicolaeurs/mersul-trenurilor-romania>.

## Surse

- Mersurile 1914–2003: arhiva de cărți scanate publicată de utilizatorul „cristi CFR” pe [forumul trenuletz](https://trenuletz.forumgratuit.ro/t5149-arhiva-mersul-trenurilor).
- Mersurile 2014, 2024 și 2026: Informatica Feroviară / CFR Călători și ceilalți operatori, date deschise pe [data.gov.ro](https://data.gov.ro/).
- Coordonatele: © contribuitorii [OpenStreetMap](https://www.openstreetmap.org/copyright); [trainline-eu/stations](https://github.com/trainline-eu/stations); [baza de date a localităților din România](https://github.com/catalin87/baza-de-date-localitati-romania).

---

## English summary

Passenger train timetables for Romania in nine years (1914, 1934, 1954, 1974, 1994, 2003, 2014, 2024, 2026), plus the 275 freight trains printed in the 1914 book (rank `M`): one row per train (`trenuri.csv`) and one row per stop (`opriri.csv`), with a common station identifier across years (`gari/gari.csv`). The 1914–2003 data were read automatically from scanned timetable books with AI models and are preliminary; `citire_bruta.csv` keeps the raw reading. 2014–2026 come from the open XML timetables on data.gov.ro. Times are scheduled, not actual. Timetables are licensed CC BY 4.0; station coordinates are ODbL 1.0 because they partly derive from OpenStreetMap.
