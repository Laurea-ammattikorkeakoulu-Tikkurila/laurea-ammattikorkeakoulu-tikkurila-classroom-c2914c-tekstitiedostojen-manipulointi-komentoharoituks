# Ohjeet harjoitukseen

Tervetuloa! Tämä ohje kertoo, miten tekstitiedostojen käsittelyharjoitukset tehdään.

## Harjoittelu paikallisesti
Yritä ratkaista annetut tehtävät ensin komentoriviä käyttäen. Harjoituksissa käytettävät tiedostot löytyvät hakemistosta nimeltä `data`. Harjoitusten oikeat vastaukset saat testattua ajamalla sovelluksen jonka käyttö kuvataan alla. Sitä kannattaa ajaa esim. toisessa terminaalissa.

## Sovelluksen ajaminen

Kun avaat tämän harjoituksen GitHub Codespacessa, ohjelma **käynnistyy automaattisesti** terminaalissa.

> **Ensimmäisellä kerralla** VSCode kysyy luvan automaattisen tehtävän ajoon viestillä:
> *"This workspace has tasks (Käynnistä harjoitus) defined... Do you want to allow automatic tasks to run in all trusted workspaces?"*
> Valitse **Allow** — tämän jälkeen ohjelma käynnistyy ilman erillistä kysymystä kaikissa harjoituksissa.

Jos käynnistys ei jostain syystä onnistu, voit ajaa sen käsin:

```bash
python3 harjoitus.pyc
```

Ohjelma näyttää aluksi kattavan aloitusohjeistuksen ja antaa sitten tehtäviä yksi kerrallaan. Kirjoita Linux-komento, joka tuottaa halutun lopputuloksen — ohjelma vertaa komentosi tulostusta oikeaan vastaukseen.

Komennot:
- `skip`  — siirry seuraavaan tehtävään
- `lista` — näytä tehtävien tila
- `apua`  — näytä aloitusohjeistus uudelleen
- `exit`  — tallenna tila ja poistu

## Sallitut komennot

Perustyökalut:
- `cat`, `tac` — tiedoston tulostus ja käänteinen tulostus
- `head`, `tail` — alku- ja loppurivit
- `wc` — rivien, sanojen ja merkkien laskenta
- `sort` — lajittelu (numeerinen, käänteinen, kenttäkohtainen)
- `uniq` — duplikaattien poisto ja laskenta
- `cut` — kenttien/sarakkeiden irrottaminen
- `paste` — tiedostojen yhdistäminen rinnakkain
- `tr` — merkkien korvaus ja poisto (esim. pienet -> isot)
- `nl` — rivinumerointi
- `rev` — rivin merkkien kääntäminen
- `fold`, `fmt` — tekstin rivittäminen ja muotoilu

Putkitus (`|`) on sallittu näiden komentojen välillä.

## Tärkeää tietoa data-tiedostoista

- `data/users.csv` — erottimena puolipiste `;` (käytä `cut -d';'`)
- `data/survey.csv` — erottimena pilkku `,` (käytä `cut -d','`)
- `data/asiakastiedot.txt` — vapaamuotoinen teksti
- `data/log.txt` — järjestelmäloki
- `data/kirja.txt` — romaaniteksti

## Tärkeää — tekoälyapurit
Tekoälyapurit (GitHub Copilot, Claude, ChatGPT, Codeium ym.) **eivät ole sallittuja** tässä harjoituksessa. Tarkoitus on oppia Linux-komentorivin käyttöä itse.

## Tulosten lähettäminen

Kun olet saanut kaikki tehtävät tehtyä, ohjelma näyttää sinulle palautusohjeet automaattisesti onnitteluiden jälkeen.

## Tukea saatavilla
Jos tarvitset apua tehtävissä kysy opettajalta.

*** Onnea harjoituksiin! ***
