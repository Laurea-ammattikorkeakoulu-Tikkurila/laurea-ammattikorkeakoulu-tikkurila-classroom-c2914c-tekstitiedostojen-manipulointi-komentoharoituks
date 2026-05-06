# LinuxCLI — Tekstitiedostojen manipulointi

Projekti harjoituksia Linux-komentoriviltä käyttäen tekstinkäsittelytyökaluja.

## Sallitut komennot

`cat`, `head`, `tail`, `wc`, `sort`, `uniq`, `cut`, `paste`, `tr`, `nl`, `rev`, `tac`, `fold`, `fmt`

## Hakemistorakenne

- `data/` - lähdeaineistot
- `data/tasks/` - tehtävätiedostot (salattu)
- `configs/` - tallennettu tila (esim. `tila.json`)
- `output/` - generoituja tuloksia (esim. `results.json`)
- `harjoitus.pyc` - CLI/harjoitusohjelma (kompiloidtu)

## Data-tiedostot

| Tiedosto | Kuvaus | Erotin |
|----------|--------|--------|
| `data/users.csv` | 19 käyttäjää (nimi, osoite, maa, puhelin, sähköposti, siviilisääty) | puolipiste `;` |
| `data/survey.csv` | 7 vastaajan kyselytulokset | pilkku `,` |
| `data/asiakastiedot.txt` | 9 asiakasta (vapaamuotoinen teksti) | - |
| `data/log.txt` | 27 rivin järjestelmäloki | - |
| `data/kirja.txt` | Romaaniteksti (3367 riviä) | - |
