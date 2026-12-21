# INFRA_SIJAINTI_TARKKA Sijaintitiedot tarkka

- **Identifier:** `INFRA_19872025_jua_sijaintitarkka_001.xml`
- **DOI:** `work_2026-07_2026-07-20_ain_0001`
- **Temporal coverage:** 1987-12-31 - 2025-12-31
- **Published:** 2026-07-20
- **Organisation:** Tilastokeskus
- **Variable count:** 11
- **Observation count:** —
- **Population:** Kunkin vuoden viimeisenä päivänä Suomessa vakituisesti asuva väestö
- **Source:** Digi- ja väestöviraston väestötietojärjestelmä. Koostettu henkilötietovaraston henkilö-vuosi- ja rakennus-tauluista.

## Description

INFRA_SIJAINTI_TARKKA-valmisaineisto sisältää sijaintitietoja muun muassa kunnan, postinumeroalueen sekä 1 km x 1 km ja 250 x 250 metrin ruutujen mukaan.

<b> Valmisaineiston tarkentava nimi </b> 
Sijaintitiedot henkilötietovarannossa olevista asuinrakennuksista yhdistettynä väestöön kuuluviin asukkaisiin (INFRA_SIJAINTI_TARKKA)

<b> Aineiston koostaminen, tietolähteet ja perusjoukko </b> 
Aineisto sisältää Tilastokeskuksen henkilötietovarastossa olevien rakennusten sijaintitiedot yhdistettynä asukkaaseen, eli kunkin vuoden viimeisenä päivänä Suomessa vakituisesti asuneeseen väestöön. Tiedot ovat peräisin Digi- ja väestötietoviraston väestötietojärjestelmästä.

<b> Huomioitavaa aineistosta ja sen käytöstä </b> 
Aineisto on saatavilla tutkimuskäyttöön kahtena eri versiona. Tämä tarkempi versio sisältää karkeamman (1 km x 1 km) aineistossa olevien muuttujien lisäksi 250 m x 250 m ruututunnukset yli kolmen asukkaan ruuduille sekä suojatut rapputunnukset yli kolme asuttua huoneistoa sisältävien rivi- ja kerrostalojen huoneistoille sekä vähintään kolme vakituisessa asuinkäytössä olevaa huoneistoa sisältävien rivi- ja kerrostalojen koordinaatit. Omakotitalojen sekä alle kolmen asuntokunnan rivi- ja kerrostalojen koordinaatit on suojattu. 

Käyttölupa tämän tarkemman tason versioon edellyttää vahvoja tutkimuksellisia perusteluja. 

Rakennusten koordinaattitietoja ei saa koskaan ottaa ulos etäkäyttöjärjestelmästä. Ruututasolle tai muulle aluetasolle aggregoituja tietoja voidaan antaa ulos etäkäyttöjärjestelmästä vain silloin, kun alueella on vähintään 10 henkilöä. Kokonaista ruutuaineistoa ei saa julkaista. Ruutuihin tai muihin maantieteellisiin alueisiin perustuvia tietoja voidaan julkaista silloin, kun yksittäisiä henkilöitä tai asuntokuntia ei voi tunnistaa. Julkaistavien tietojen tulee olla aggregoituja suuremmalle aluetasolle, suhteutettuja, tai muulla tavalla käsiteltyjä siten, että suora ja epäsuora tunnistaminen on estetty.

INFRA-moduuli on tarkoitettu asumiseen liittyvän paikkatiedon tarkasteluun. On kuitenkin huomioitava, että rakennusten tarkkojen sijaintitietojen perusteella myös rakennuksissa sijaitsevien yritysten ja toimipaikkojen sijainti voi tarkentua. Tämän vuoksi INFRA-moduuliin voidaan yhdistää yrityksistä ja toimipaikoista ainoastaan tilastolain 18 §:ssä lueteltuja julkisia tietoja. 

Laitosväestö sisältyy aineistoon niiltä osin, kun laitoksen sijainti on tiedossa. Tämä voi aiheuttaa muutoksia ruutujen väestömäärissä vuosien välillä.

Tilastovuoden 2025 päivityksen yhteydessä on tehty takautuvia muutoksia päivittämällä suojausta ja lisäämällä pysyvä rakennustunnus -muuttuja (prt).

<b> Aineiston päivitysaikataulu </b> 
Tutustu valmisaineistojen <a href="https://stat.fi/fi/palvelut/palvelut-tutkijoille/tutkimusaineistot/valmisaineistot/valmisaineistojen-paivitysaikataulu">  päivitysaikatauluun</a>. 

<b> Aineiston käyttö ja tilaaminen </b> 
Aineistoa voi käyttää vain FIONA-etäpalvelun kautta. Tiedot ovat linkitettävissä muihin henkilövalmisaineistoihin suojatun henkilönumeron avulla.

Valmisaineiston voi tilata tutkimuksen kohdejoukolle ja tietylle ajanjaksolle.  Kokonaisaineistoon (sisältää kaikki muuttujat koko populaatiolle ja kaikilta saatavissa olevilta vuosilta) myönnetään käyttöoikeus ainoastaan silloin, kun tutkimuksellinen tarve sitä erityisesti edellyttää. Aineiston muuttujia voi tilata myös räätälöitynä tutkimusaineistona, joka sisältää vain osan valmisaineiston muuttujista. 

<b> Lisätietoja </b> 
Lisätietoja Tilastokeskuksen Tutkijapalveluista: tutkijapalvelut@stat.fi

## Variables (11)

| Identifier | Name | Unit | Classification | Group |
|---|---|---|---|---|
| `vuosi` | Vuosi | — | — | — |
| `hid_e` | Suojattu henkilön yksiöivä tunniste | — | — | — |
| `kunta` | Kunta | — | — | Vaestorakenne |
| `euref_1000` | 1 km -ruudun tunniste (euref) | — | — | Spatiaalisettiedot |
| `euref_250` | 250 m -ruudun tunniste (euref) | — | — | spatiaalisettiedot |
| `posti_alue` | Rakennuksen tilastollinen postinumeroalue | — | — | Spatiaalisettiedot |
| `rnro_s` | Suojattu rakennusnumero | — | — | — |
| `prt_s` | Suojattu pysyvä rakennustunnus | — | — | — |
| `rappu_s` | Suojattu rappukäytävän tunnus | — | — | — |
| `euref_x` | Rakennuksen x-koordinaatti | — | — | — |
| `euref_y` | Rakennuksen y-koordinaatti | — | — | — |

### Variable definitions

#### `vuosi` — Vuosi

Tilastovuosi

#### `hid_e` — Suojattu henkilön yksiöivä tunniste

Tilastokeskuksessa muodostettu suojattu henkilön yksilöivä tunniste, joka on sama kaikissa henkilövalmisaineistoissa. Yhtenäisesti suojattu hid_e -tunnus mahdollistaa henkilöä koskevien tietojen yhdistämisen eri vuosien ja aineistojen välillä.

#### `kunta` — Kunta

**Group:** Vaestorakenne

Henkilön asuinkunta vuoden viimeisenä päivänä. Alueluokitus on 1.1. tilastovuosi + 1 vuodesta 1999 lähtien. Tätä ennen aluejako on ollut 1.1. tilastovuosi. Kuntanumero 3 merkkiä.

#### `euref_1000` — 1 km -ruudun tunniste (euref)

**Group:** Spatiaalisettiedot

1 neliökilometriruudun (hilaruudukko) tunnus EUREF-FIN-koordinaatistossa (ETRS89-TM35FIN). Vastaa avoimen Tilastoruudukko 1 km x 1 km -paikkatietoaineiston muuttujaa 'nro'.

#### `euref_250` — 250 m -ruudun tunniste (euref)

**Group:** spatiaalisettiedot

250 m ruudun (hilaruudukko) tunnus EUREF-FIN-koordinaatistossa (ERTS89-TM35FIN).

#### `posti_alue` — Rakennuksen tilastollinen postinumeroalue

**Group:** Spatiaalisettiedot

Tilastollinen postinumeroaluetieto on spatiaalisesti määritelty käyttäen Tilastokeskuksessa ylläpidettävää tilastolliset postinumeroalueet kartta-aineistoa. Tuntematon arvo on merkitty koodilla 99999.

#### `rnro_s` — Suojattu rakennusnumero

Suojattu rakennusnumero korvaa kullekin rakennukselle tietokantaan lisäyksen yhteydessä annetun yksilöivän numeron.

#### `prt_s` — Suojattu pysyvä rakennustunnus

Pysyvä rakennustunnus yksilöi rakennuksen ja se säilyy rakennuksella koko rakennuksen elinkaaren ajan. Pysyvä rakennustunnus on otettu käyttöön VTJ-tietojärjestelmässä 10.11.2014. Tätä aiemmat tiedot on täydennetty henkilötietovaraston rnro:n mukaisesti.

#### `rappu_s` — Suojattu rappukäytävän tunnus

Rakennuskohtainen suojattu rapputunnus on vain asutuilla kerros- ja rivitalohuoneistoilla vuodesta 2005 alkaen. Tieto puuttuu, jos rakennuksessa on vähemmän kuin kolme asuttua huoneistoa.

#### `euref_x` — Rakennuksen x-koordinaatti

Vähintään kolme vakituisessa asuinkäytössä olevaa huoneistoa sisältävän rakennuksen x-koordinaatti.

#### `euref_y` — Rakennuksen y-koordinaatti

Vähintään kolme vakituisessa asuinkäytössä olevaa huoneistoa sisältävän rakennuksen y-koordinaatti.

---

[← Back to catalogue](../../README.md)
