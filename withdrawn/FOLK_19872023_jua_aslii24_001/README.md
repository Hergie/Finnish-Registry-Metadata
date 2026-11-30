# FOLK_ASLII Asuinliitto

> ⚠️ **Withdrawn from Taika on 2026-11-30.** This dataset is no longer in Statistics Finland's current catalogue — it has typically been superseded by a newer vintage. It is kept here because FIONA projects run against the delivery frozen at permit time, so this may still be the metadata that matches your data. Confirm the vintage against the actual files in your project before relying on it.

- **Identifier:** `FOLK_19872023_jua_aslii24_001.xml`
- **DOI:** `_2017-03_2017-03-23_ain_0001`
- **Temporal coverage:** 1987-12-31 - 2024-12-31
- **Published:** 2025-12-04
- **Organisation:** Tilastokeskus
- **Variable count:** 17
- **Observation count:** —
- **Population:** Kunkin vuoden viimeisenä päivänä Suomessa vakituisesti asunut, 18 vuotta täyttänyt väestö
- **Source:** Väestötietojärjestelmä,Tilastokeskuksen perhe-, muutto-, asunnot ja asuinolot- sekä  väestötilastoaineistot.
- **Related:** <a href= "https://stat.fi/fi/tilasto/perh">perheet</a> <a href= "https://stat.fi/meta/tietosuojaselosteet/tutka_tietosuojaseloste_folk-jaksotiedot-asuinliitot.html">FOLK Asuinliitot tietosuojaseloste</a>

## Description

FOLK-henkilöaineiston asuinliitotmoduuli sisältää tietoa avioliitoista, avioeroista, yhteen- ja erikseen muutoista sekä henkilöiden ja puolisoiden kuolinpäivistä vuodesta 1987 alkaen.

<b> Valmisaineiston tarkentava nimi </b>
 
Asuinliitot väestöön kuuluvista yhdessä asuvista pareista. 

<b> Aineiston perusjoukko, koostaminen ja tietolähteet  </b> 

Perusjoukon muodostavat vuoden vaihteessa väestöön kuuluvat yhdessä asuvat parit.  

Asuinliittoaineisto on muodostettu Tilastokeskuksen perhe-, muutto-, asunnot ja asuinolot- ja väestötilastoaineistoista. Nämä perustuvat Digi- ja väestötietoviraston väestötietojärjestelmästä (VTJ) toimitettuihin tietoihin. 


<b> Huomioitavaa aineistosta ja sen käytöstä. </b> 

Asuinliittoaineiston parit muodostuvat perhetilaston määritelmien mukaisista eri sukupuolta olevista avo- ja aviopareista. Näille perhetilastoaineistosta poimituille pareille on liitetty tietoja yhteen- ja erilleen muuttamisesta henkilötilastojen muuttotilastoaineistosta. Lisäksi aineistoon sisältyy tiedot mahdollisista avioliitoista sekä puolisoiden kuolinpäivämääristä. 

Aineistoon on hyväksytty vain ne parit, joiden yhdessä asuminen on kestänyt vähintään 90 päivää. Avoparien osalta molempien puolisoiden on oltava täysi-ikäisiä, ja kummankin on täytynyt kuulua väestöön ainakin kerran aineiston vuosien viimeisenä päivänä. 

<b> Aineiston päivitysaikataulu </b> 

Tutustu valmisaineistojen <a href="https://stat.fi/fi/palvelut/palvelut-tutkijoille/tutkimusaineistot/valmisaineistot/valmisaineistojen-paivitysaikataulu">  päivitysaikatauluun</a>. 

<b> Aineiston käyttö ja tilaaminen </b> 

Aineisto on tarkoitettu käytettäväksi FIONA-etäpalvelun kautta, ja se on linkitettävissä muihin henkilövalmisaineistoihin suojatun henkilönumeron avulla.  

Valmisaineiston voi tilata tutkimuksen kohdejoukolle ja tarvittavalta ajanjaksolta. Kokonaisaineiston (kaikki muuttujat koko populaatiosta ja kaikilta saatavilla olevilta vuosilta) käyttöoikeus myönnetään vain, jos tutkimuksellinen tarve sitä erityisesti edellyttää. Lisäksi aineistosta voi tilata räätälöidyn version, joka sisältää vain osan muuttujista. 

Aineisto on FIONA-etäkäyttöjärjestelmässä jaettuina vuosikansioihin tilastovuosittain.
 
<b> Lisätietoja </b> 

Lisätietoja Tilastokeskuksen tutkijapalveluista: tutkijapalvelut@stat.fi

## Variables (17)

| Identifier | Name | Unit | Classification | Group |
|---|---|---|---|---|
| `vuosi` | Vuosi | — | — | — |
| `hid_e` | Suojattu henkilön yksilöivä tunnus | — | — | — |
| `spuhnro` | Suojattu henkilön yksilöivä tunniste puolisolle | — | — | — |
| `alku` | Tekninen alkupäivämäärä | — | — | — |
| `loppu` | Tekninen loppupäivämäärä | — | — | — |
| `pnro` | Puolison järjestysnumero | — | — | — |
| `jarnro` | Avioliiton järjestysnumero | — | — | — |
| `ymuuttopv` | Yhteenmuuttopäivä | — | — | — |
| `emuuttopv` | Erilleen muuttopäivä | — | — | — |
| `vihkipvm` | Avioliiton solmimispäivä | — | — | — |
| `asumero` | Asumuseropäivä | — | — | — |
| `aeropvm` | Avioeropäivä | — | — | — |
| `kuolpv` | Henkilön kuolinpäivä | — | — | — |
| `pu_kuolpv` | Puolison kuolinpäivä | — | — | — |
| `pu_pnro` | Puolison järjestysnumero (puoliso) | — | — | — |
| `pu_jarnro` | Avioliiton järjestysnumero (puoliso) | — | — | — |
| `laitos` | Vanhuksen laitosasuminen | — | — | — |

### Variable definitions

#### `vuosi` — Vuosi

Tilastovuosi.

#### `hid_e` — Suojattu henkilön yksilöivä tunnus

Tilastokeskuksessa muodostettu suojattu henkilön yksilöivä tunniste, joka on sama kaikissa henkilövalmisaineistoissa. Yhtenäisesti suojattu hid_e -tunnus mahdollistaa henkilöä koskevien tietojen yhdistämisen eri vuosien ja aineistojen välillä.

#### `spuhnro` — Suojattu henkilön yksilöivä tunniste puolisolle

Tilastokeskuksessa muodostettu suojattu henkilön yksilöivä tunniste, joka on sama kaikissa henkilövalmisaineistoissa. Yhtenäisesti suojattu hid_e -tunnus mahdollistaa henkilöä koskevien tietojen yhdistämisen eri vuosien ja aineistojen välillä.

#### `alku` — Tekninen alkupäivämäärä

Alku on yhteenmuuttopäivä, jos päivämäärä on tiedossa. Niillä pareilla, jotka asuivat yhdessä jo 31.12.1986, on alku tämä ko. päivä. Jos yhteenmuuttopäivä puuttuu, niin alku on asuinliiton ensimmäisen vuoden joulukuun 30. päivä.

#### `loppu` — Tekninen loppupäivämäärä

Jos asuinliitto on päättynyt erilleen muuttoon tai kuolemaan, on loppu tämä päivämäärä, mikäli tieto on saatavilla. Jos päättyneestä asuinliitosta ei ole päivämäärä-tietoa, niin loppu on viimeistä asuinliittovuotta seuraavan tammikuun 1. päivä. Jos asuinliitto ei ole päättynyt aineiston viimeisenä tilastovuonna, niin loppu on tämän vuoden viimeinen päivä.

#### `pnro` — Puolison järjestysnumero

Järjestysnumero laskettu vain asuinliittoaineistossa olevista puolisoista.

#### `jarnro` — Avioliiton järjestysnumero

Avioliiton järjestysnumero -tiedot Väestörekisterikeskuksen väestötietojärjestelmästä.

#### `ymuuttopv` — Yhteenmuuttopäivä

Yhteenmuuttopäivä-tiedon lähteenä henkilötilastojen tietovaraston muuttotilastoaineisto.

#### `emuuttopv` — Erilleen muuttopäivä

Erilleen muuttopäivä-tiedon lähteenä henkilötilastojen tietovaraston muuttotilastoaineisto.

#### `vihkipvm` — Avioliiton solmimispäivä

Vihkipäivä-tiedot Väestörekisterikeskuksen väestötietojärjestelmästä. Jos sama pari avioeron jälkeen avioituu uudestaan, niin parilla on aineistossa vain ensimmäiset tiedot vihkipäivästä ja avioeropäivästä.

#### `asumero` — Asumuseropäivä

Asumuseropäivä-tiedot Väestörekisterikeskuksen väestötietojärjestelmästä.

#### `aeropvm` — Avioeropäivä

Avioeropäivä-tiedot Väestörekisterikeskuksen väestötietojärjestelmästä. Kullakin parilla on vain yksi päivämäärätieto, vaikka pari olisi avioitunut ja eronnut useamman kerran.

#### `kuolpv` — Henkilön kuolinpäivä

Kuolinpäivä-tiedot Väestörekisterikeskuksen väestötietojärjestelmästä.

#### `pu_kuolpv` — Puolison kuolinpäivä

Kuolinpäivä-tiedot Väestörekisterikeskuksen väestötietojärjestelmästä.

#### `pu_pnro` — Puolison järjestysnumero (puoliso)

Järjestysnumero laskettu vain asuinliittoaineistossa olevista puolisoista.

#### `pu_jarnro` — Avioliiton järjestysnumero (puoliso)

Avioliiton järjestysnumero -tiedot Väestörekisterikeskuksen väestötietojärjestelmästä.

#### `laitos` — Vanhuksen laitosasuminen

Jos asuinliittoparista jompikumpi puoliso erilleen muuton jälkeen asuu laitoksessa tai huoltolaitosrakennuksessa tulee Vanhuksen laitosasuminen -tiedon arvoksi ’1’. Tieto koskee vain 70 vuotta täyttäneitä.

---

[← Back to catalogue](../../README.md)
