# Grinčo trukdis Nr. 7: Sumaišytos šukės

Grinčas rado senelio Jono saldainių dėžutę su 1976 m. sudužusio stiklinio burbulo šukėmis ir pripylė į ją netikrų šukių.

## Užduotis

- Spausk šukę, kad ją paimtum.
- **Tikra šukė** nuskrenda į savo vietą burbule.
- **Netikra šukė** pavirsta anglimi, o šalia atsiranda **raštelis** su užuomina apie tai, kas nutiko prieš 50 metų (1976 m.).
- Sudėk visas 6 tikras šukes, kad burbulas vėl būtų sveikas.

## Kaip atskirti tikras šukes

Taisykles žaidėjas sužino iš raštelių:

| Požymis | Tikra | Netikra |
|---|---|---|
| Juostelė | auksinė | nėra arba sidabrinė |
| Žvaigždutė | balta | nėra |
| Spalva | ryškiai mėlyna | žalsva arba pilkšva |
| Žibėjimas (atsiranda po 6-ojo raštelio) | žiba užvedus pelę | nežiba |

## Rezultatas

Kuo mažiau anglių, tuo daugiau žvaigždučių: 0–1 anglis ★★★, 2–3 anglys ★★☆, daugiau ★☆☆.

## Paleidimas

Atidaryk `index.html` naršyklėje. Nereikia jokių bibliotekų. Veikia su pele ir liečiamu ekranu.

GitHub Pages: Settings → Pages → Branch `main` / root.

## Kodas

- `NOTES`: raštelių tekstai (istorija ir užuominos). Juos lengva pakeisti.
- `FAKE_FLAWS`: netikrų šukių trūkumai (`stripe: 'none' | 'silver'`, `star: false`, `hue: 'green' | 'grey'`).
- Paspaudus netikrą šukę: `state = 'burning'` → po 0,9 s `'coal'` → `spawnNote()` padeda raštelį šalia anglies.
- Paspaudus tikrą šukę: `state = 'toSlot'` → šukė nuskrenda į burbulą → `'placed'`.
