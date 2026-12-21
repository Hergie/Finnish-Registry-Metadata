# FIRM_DEMOG Yritysten demografiatiedot

- **Identifier:** `FIRM_20022021_jua_demog_001.xml`
- **DOI:** `yty_201300_vaa_demografia_001`
- **Temporal coverage:** 2002-01-01 - 2023-12-31
- **Published:** 2026-11-30
- **Organisation:** Tilastokeskus
- **Variable count:** 13
- **Observation count:** —
- **Population:** YTY-tuotantokannan yrityksiä
- **Source:** Tilastokeskuksen YTY-tietokannat
- **Keywords:** Yritykset

## Description

Yritysten demografiatiedot –aineisto sisältää yritysten demografiatietoja, kuten aloitus, lopetus, edeltäjät ja seuraajat. 

<b>Valmisaineiston tarkentava nimi </b> 

Yritystietovaraston yritysten demografiatietoja, sisältäen aloitus- ja lopetustietoja sekä edeltäjä- ja seuraajayrityksen tietoja 

<b> Aineiston koostaminen, tietolähteet ja perusjoukko </b> 

Yritystietovaraston demografiataulun tiedot on suojattu tutkimuskäyttöön. Aineisto sisältää yritysten demografiatietoja vuodesta 2002. Vanhempien vuosien tiedot on konvertoitu vanhasta yritysrekisterijärjestelmästä (-2012 asti). Laatu paranee tietojärjestelmäuudistuksen myötä vuodesta 2013 lähtien. Tiedot voivat päivittyä myös takautuvasti tietojen vuosipäivityksen yhteydessä. 

<b> Huomioitavaa aineistosta ja sen käytöstä </b> 

Aloitusten ja lopetusten aitouksia tarkistava prosessi käy karkeaa päättelyä soveltaen läpi kaikki yritystietovaraston yksiköt. Myös julkisen sektorin yksiköt ovat mukana. Automaattisen tarkistuksen lisäksi noin 100 aloitusta ja lopetusta yhteensä on tarkistettu vuosittain käsin. Viime vuosina noin yli 20 henkilön aloitukset on tarkistettu käsin. Tarvittaessa tarkistuksessa käytetään hallinnollisia lähteitä apuna, esim. VILMTK-verohallinnon vuosi-ilmoitusaineistoa. 
 
Huom. aloituspäivämäärät vuosilla 2002 ja 2003 voivat olla virheellisiä laskentatavan vuoksi. 
 
<b> Aineiston päivitysaikataulu </b> 

Tutustu valmisaineistojen <a href="https://stat.fi/fi/palvelut/palvelut-tutkijoille/tutkimusaineistot/valmisaineistot/valmisaineistojen-paivitysaikataulu">  päivitysaikatauluun</a>. 

<b> Aineiston käyttö ja tilaaminen </b> 

Aineisto on tarkoitettu käytettäväksi FIONA-etäpalvelun kautta, ja se on linkitettävissä suojatuilla tunnuksilla muihin valmisaineistoihin. Käyttölupaa aineistoon haetaan Tilastokeskuksesta <a href="https://stat.fi/fi/palvelut/palvelut-tutkijoille/ohjeet-tutkijoille/miten-saat-aineistot-kayttoosi"> Tilastokeskuksesta</a>.


<b> Lisätietoja </b> 

Kysymykset valmisaineistosta ja koko tietosisällöstä voi osoittaa Tilastokeskuksen tutkijapalveluihin tutkijapalvelut@stat.fi.

## Variables (13)

| Identifier | Name | Unit | Classification | Group |
|---|---|---|---|---|
| `DemAlpvm` | Demografinen aloituspvm | — | — | — |
| `DemAloitusAito` | Aloituksen aitouskoodi, kyllä/ei | — | vast_vaihtoehdo_69_2012_01_01 | luokitus |
| `DemLopPvm` | Demografinen lopetuspvm | — | — | — |
| `DemLopetusAito` | Lopetuksen aitouskoodi, kyllä/ei | — | vast_vaihtoehdo_69_2012_01_01 | luokitus |
| `tilaDemografia` | Demografiatiedon tila -koodi | — | demogtila_2_2012_01_01 | luokitus |
| `lopEnnakollinen` | Lopetuksen ennakollisuuskoodi (kyllä/ei -ennakko) | — | vast_vaihtoehdo_69_2012_01_01 | luokitus |
| `versioID` | VersioID | — | — | tunnistetiedot, ohjaustiedot |
| `yritysid_s` | Suojattu yritys-ID, yrityksen tunnus | — | — | tunnus |
| `yrtun_s` | Suojattu yritystunnus | — | — | — |
| `demseuraaja_s` | Seuraajayrityksen suojattu yritysID | — | — | tunnus |
| `demedeltaja_s` | Edeltäjäyrityksen suojattu yritysID | — | — | tunnus |
| `demseuyrtun_s` | Suojattu seuraajan yritystunnus | — | — | — |
| `demedyrtun_s` | Suojattu edeltäjän yritystunnus | — | — | — |

### Variable definitions

#### `DemAlpvm` — Demografinen aloituspvm

Demografinen aloituspäivämäärä on se päivämäärä, jolloin yrityksen on aidosti katsottu aloittaneen toimintansa. Liikevaihtoon huomoidaan kaikki lähteet. Yrityksellä ei katsota olleen henkilöstöä, jos se pyöristyy alle arvon 0.1. Aloitusvuotta edeltää vähintään kaksi tilastovuotta, jolloin yrityksellä ei ole ollut liikevaihtoa tai henkilöstöä. Aloituspäivämäärä on sen vuoden ensimmäinen päivä, jolloin yrityksellä on liikevaihtoa ja / tai henkilöstöä ensimmäistä kertaa vähintään kahteen vuoteen.

#### `DemAloitusAito` — Aloituksen aitouskoodi, kyllä/ei

**Classification:** vast_vaihtoehdo_69_2012_01_01 · **Group:** luokitus

Aloituksen aitouskoodi, kyllä/ei. Luokitus ei täsmällisesti vastaa kuvauksessa esitettyä.

Tyhjä arvo viittaa aloitukseen, joka ei ole yhdistynyt automaattisessa aitouksien tarkistuksissa muihin yrityksiin, joten niitä voi pitää aitoina aloituksina.

Arvo 0 viittaa epäaitoon aloitukseen. Mikäli yritys yhdistyy potentiaaliseen edeltäjään, on muuttujassa demedeltaja_s tämän yrityksen yritysID. Mikäli demedeltaja_s on tyhjä, potentiaalisia edeltäjiä on useita (esim. fuusiotilanne), aloitusmuoto on väärä tai aloittaneella yrityksellä on voimassa konsernisuhde aloitusvuonna.

Arvo 1 viittaa aitoon aloitukseen, joka on automaattisessa tai manuaalisessa tarkistuksessa todettu aidoksi. Automaattisessa tarkistuksessa yritys on yhdistynyt toisiin yksiköihin, mutta aloitus on katsottu aidoksi.

#### `DemLopPvm` — Demografinen lopetuspvm

Demografinen lopetuspvm. Liikevaihtoon huomoidaan kaikki lähteet. Yrityksellä ei katsota olleen henkilöstöä, jos se pyöristyy alle arvon 0.1. Lopetuspäivämäärä on sen tilastovuoden viimeinen päivä, jota seuraa vähintään kaksi tilastovuotta, joiden aikana yrityksellä ei ole ollut henkilöstöä tai liikevaihtoa.

#### `DemLopetusAito` — Lopetuksen aitouskoodi, kyllä/ei

**Classification:** vast_vaihtoehdo_69_2012_01_01 · **Group:** luokitus

Lopetuksen aitouskoodi, kyllä/ei. 

Tyhjä arvo viittaa aitoon lopetukseen, jossa yritys aidosti lopettaa, eikä yhdisty automaattisessa tarkistuksessa muihin yksiköihin.

Arvo 0 viittaa epäaitoon lopetukseen, jossa yritys ei aidosti lopeta toimintaansa tuotannontekijöiden yhdistelmänä, vaan liiketoiminta jatkuu oletettavasti jossakin muussa yrityksessä. Mikäli demseuraaja_s - muuttuja on tyhjä, potentiaalisia seuraajia on useita eikä seuraajaa voida määrittää. Mikäli demseuraaja_s - muuttuja ei ole tyhjä, potentiaalinen seuraaja on tunnistettu.

Arvo 1 viittaa aitoon lopetukseen, jossa yritys lopettaa toimintansa. Lopetuksen aitous on tarkistettu automaattisesti tai manuaalisesti, mutta lopetus on todettu aidoksi.

#### `tilaDemografia` — Demografiatiedon tila -koodi

**Classification:** demogtila_2_2012_01_01 · **Group:** luokitus

Demografiatiedon tila -koodi. Luokitus ei välttämättä ole aina aineistossa tässä kuvatun kaltainen. 

0 Tarkistamaton
1 Automaattisesti hyväksytty
2 Tarkistettava manuaalisesti
3 Manuaalisesti hyväksytty

#### `lopEnnakollinen` — Lopetuksen ennakollisuuskoodi (kyllä/ei -ennakko)

**Classification:** vast_vaihtoehdo_69_2012_01_01 · **Group:** luokitus

Lopetuksen ennakollisuuskoodi (kyllä 1/ei 0 -ennakko). Luokitus ei välttämättä ole aina aineistossa tässä kuvatun kaltainen.

#### `versioID` — VersioID

**Group:** tunnistetiedot, ohjaustiedot

YTY-tietovaraston demografia-taulun versioID.

#### `yritysid_s` — Suojattu yritys-ID, yrityksen tunnus

**Group:** tunnus

Suojattu yritys-ID, yrityksen tunnus, generoitu / annettu Tilastokeskuksessa, käytössä muissa yritysaineistoissa vuodesta 2013 lähtien.

#### `yrtun_s` — Suojattu yritystunnus

Yritystunnus puuttuu kunnallisilta liikelaitoksilta.

#### `demseuraaja_s` — Seuraajayrityksen suojattu yritysID

**Group:** tunnus

Seuraajayrityksen suojattu yritysID, mikäli lopettaneelle yritykselle on pystytty tunnistamaan yksi yritysID joka on potentiaalinen jatkaja. Potentiaalisia seuraajia ei saa olla useita. Seuraajaksi valitaan ensisijaisesti hallinnollisesta aineistosta löydetty yritys. Mikäli yritys yhdistyy osoitteen ja toimialan perusteella toiseen yritykseen, saa samassa osoitteessa olla korkeintaan kolme yritystä, jotta kyseessä voi olla edeltäjä - jatkaja -pari.

#### `demedeltaja_s` — Edeltäjäyrityksen suojattu yritysID

**Group:** tunnus

Edeltäjäyrityksen suojattu yritysID. Potentiaalisia edeltäjiä ei saa olla useita. Edeltäjäksi valitaan ensisijaisesti hallinnollisesta aineistosta löydetty yritys. Mikäli yritys yhdistyy osoitteen ja toimialan perusteella toiseen yritykseen, saa samassa osoitteessa olla korkeintaan kolme yritystä, jotta kyseessä voi olla edeltäjä - jatkaja -pari. Yritykset, joilla on voimassa oleva konsernisuhde aloitusvuonna, merkitään epäaidoiksi aloituksiksi ilman edeltäjää. Vastaavasti toimitaan määrättyjen oikeudellisten yksiköiden hallinnollisten aloitusmuotojen kanssa.

#### `demseuyrtun_s` — Suojattu seuraajan yritystunnus

Ks. demseuraaja_s-muuttujan kuvaus

#### `demedyrtun_s` — Suojattu edeltäjän yritystunnus

ks. demedeltaja_s-muuttujan kuvaus

---

[← Back to catalogue](../../README.md)
