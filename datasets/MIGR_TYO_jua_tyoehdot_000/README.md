# MIGR_TYO Oleskelulupaa hakeneiden työskentelytiedot - työehdot

- **Identifier:** `MIGR_TYO_jua_tyoehdot_000.xml`
- **DOI:** `std_2025-05_2025-05-19_ain_0001`
- **Temporal coverage:** 2011-01-01 - 2025-12-31
- **Published:** 2026-04-22
- **Organisation:** Tilastokeskus
- **Variable count:** 31
- **Observation count:** —
- **Population:** Oleskelulupaa ja kv suojelua hakeneet

## Description

<h3>MIGR_TYO Oleskelulupaa hakeneiden työskentelytiedot (työehdot) </h3>

Maahanmuuttoviraston koostaman oleskelulupatietoja sisältävän aineiston rekisterinpitäjyys on siirtynyt Tilastokeskukselle, mikä tarkoittaa sitä, että aineistoa luvittaa tutkimuskäyttöön sekä tilastollisiin selvityksiin jatkossa Tilastokeskuksen tutkijapalvelut. Kyseisistä tiedoista on muodostettu viisi valmisaineistoa: MIGR_OLESK, MIGR_OPISK, MIGR_PERHE, MIGR_TYO ja MIGR_VOPAL, joiden kuvaukset löytyvät Taika-katalogista.

<b>MIGR_TYO -valmisaineisto koostuu tauluista työehdot ja osapäätökset. Tällä sivulla on aineistokuvaus taululle työehdot. </b>

<b>Työehdot</b>-taulussa on muuttuja, joka kertoo ammattialan (occupation_field_name), ja tämä muuttuja käyttää omaa luokitustaan, mikä tarkoittaa, että ammattialan koodit eivät linkkaannu muista aineistoista löytyviin ammattiluokituksiin.  

Aineistosta on suojattu yksilöivät tunnisteet ja poistettu suoran tunnistamisen mahdollisuus. Taulut linkittyvät toisiinsa pseudonymisoiduilla tunnisteilla. Tietojen laatu on vaihtelevaa, ja pyrimme kuvaamaan esiin nousseet puutteet aineiston käytön helpottamiseksi. Valmisaineiston sisältö on arkaluonteista, ja se luvitetaan tutkimuskäyttöön tai tilastollisiin selvityksiin vain hyvin perustein. Kaikilta MIGR-aineistoja käyttöönsä hakevilta vaaditaan DPIA eli tietosuojan vaikutusten arviointi. 

Aineiston päivämäärämuuttujat on karkeistettu kuukausitasolle, mutta tarpeen vaatiessa tarkemmat päivämäärät on mahdollista saada räätälöitynä. Valmisaineiston päivityssykli pyritään saamaan jopa kuukausitasolle, kunhan tietojen toimitusprosessi vakiintuu. Aineistoissa käytettäville id-muuttujille löytyy suomenkieliset luokitukset Fionan metatiedoista.

Valmisaineistossa on nyt tietoja vuodesta 2011 alkaen, ja tätä vanhempia tietoja on tarkoitus lisätä aineistoon vuonna 2026. Aikasarja katkeaa vuosien 2010 ja 2011 vaihteessa, sillä aiemmat tiedot ovat peräisin eri järjestelmästä kuin UMA:sta, ja mahdollisesti heikkolaatuisempia kuin vuodesta 2011 alkaen. Hankkeille luvitetaan tietoja vain niiltä vuosilta, joille hankkeella on tarvetta. Käytännössä MIGR-valmisaineistoissa vuosijaottelua ei ole mahdollista toteuttaa täydellisesti, vaan tiedot on jaoteltu vuotta 2011 edeltävään ja vuodesta 2011 alkavaan jaksoon. 

Oleskelulupa-aineisto on uutta Tilastokeskuksella, ja vasta kartutamme substanssiosaamistamme kyseiseen aiheeseen. Tästä syystä valmisaineistoihin voi tulla vielä käytettävyyttä parantavia muutoksia. Otamme mieluusti palautetta vastaan.

Viralliset oleskelulupahakemuksien ja -päätöksien tilastot laatii edelleen Maahanmuuttovirasto. Aihepiirin tilastoja voi tarkastella <a href="https://tilastot.migri.fi/" > Migrin tilastointipalvelusta</a>. 
Aiheeseen ja terminologiaan voi tutustua tarkemmin <a href="https://migri.fi/oleskelulupa" > Maahanmuuttoviraston sivuilla</a>.

Kysymykset valmisaineistosta ja koko tietosisällöstä voi osoittaa Tilastokeskuksen tutkijapalveluihin tutkijapalvelut@stat.fi.

## Variables (31)

| Identifier | Name | Unit | Classification | Group |
|---|---|---|---|---|
| `hid_e` | Suojattu henkilön yksilöivä tunniste | — | — | — |
| `MEASURE_ID_S` | Tyoehdot toimenpiteen suojattu ID | — | — | — |
| `CASE_ID_s` | Suojattu asianumero | — | — | — |
| `CUSTOMER_ID_s` | Suojattu asiakasnumero | — | — | — |
| `WORK_CONDITIONS_ID_s` | Suojattu tyoehtoihin liittyvän tyonantajan yksiloiva id | — | — | — |
| `EMPLOYER_ID_s` | Suojattu tyonantaja koodi | — | — | — |
| `PRINCIPAL_EMPLOYER_ID` | Toimeksiantaja koodi | — | — | — |
| `company_yrtun_s` | Tyonantajan suojattu Y-tunnus | — | — | — |
| `principal_company_yrtun_s` | Toimeksiantajan suojattu Y-tunnus | — | — | — |
| `TILASTOVUOSI` | — | — | — | — |
| `TILASTOKUUKAUSI` | — | — | — | — |
| `IS_RELEVANT_TO_CASE_PROCESSING` | Oleellinen asian käsittelyssä | — | — | — |
| `MUNICIPALITY` | Paikkakunta | — | — | — |
| `SALARY_TRIM` | Palkka trim | — | — | — |
| `SALARY_MONTHLY_TRIM` | Kuukausipalkka | — | — | — |
| `OCCUPATION_FIELD_ID` | Tyoehtoihin rekisteroity ammattiala koodi | — | — | — |
| `IS_WORKING_HOURS_REGULAR` | Tyoajan saannollisyys | — | — | — |
| `WORKING_HOURS_H` | Työaika tuntia | — | — | — |
| `WORKING_HOURS_M` | Tyoaika minuuttia | — | — | — |
| `WORKING_HOURS_CODE` | Tyoajan tyyppi koodi | — | — | — |
| `IS_WORK_PERMANENT` | Tyosuhteen maaraaikaisuus | — | — | — |
| `TEMPORARINESS_GROUNDS_CODE` | Tyaajan maaraytymisen peruste koodi | — | — | — |
| `COLLECTIVE_AGREEMENT_CODE` | Työehtosopimus koodi | — | — | — |
| `IS_TRIAL_PERIOD` | Koeaika | — | — | — |
| `TRIAL_PERIOD_DURATION` | Koeajan kesto | — | — | — |
| `TERM_OF_NOTICE_CODE` | Irtisanomisaika koodi | — | — | — |
| `ANNUAL_VACATION_CODE` | Vuosiloma koodi | — | — | — |
| `arrival_month_work_conditions` | Työehtojen ajankohta kuukausitasolla | — | — | — |
| `SALARY_EUR_PER_CODE` | Palkan tyyppi | — | — | — |
| `WORK_BEGINNING_ON` | Työsuhteen alkuajankohdan kuukausi | — | — | — |
| `WORK_ENDING_ON` | Työsuhteen loppuajankohdan kuukausi | — | — | — |

### Variable definitions

#### `hid_e` — Suojattu henkilön yksilöivä tunniste

#### `MEASURE_ID_S` — Tyoehdot toimenpiteen suojattu ID

Työehdot toimenpiteen (lomake) ID

#### `CASE_ID_s` — Suojattu asianumero

#### `CUSTOMER_ID_s` — Suojattu asiakasnumero

#### `WORK_CONDITIONS_ID_s` — Suojattu tyoehtoihin liittyvän tyonantajan yksiloiva id

Jos useampi työnantaja, niin DIM_WORK_CONDITIONS_ID on eri, mutta toimenpide id (lomake id) sama

#### `EMPLOYER_ID_s` — Suojattu tyonantaja koodi

#### `PRINCIPAL_EMPLOYER_ID` — Toimeksiantaja koodi

#### `company_yrtun_s` — Tyonantajan suojattu Y-tunnus

#### `principal_company_yrtun_s` — Toimeksiantajan suojattu Y-tunnus

#### `TILASTOVUOSI`

Tilastovuosi = vuosi, jolloin työehdot saapuneet Migriin. Ks. muuttuja arrival_month_work_conditions.

#### `TILASTOKUUKAUSI`

Tilastokuukausi = kuukausi, jolloin työehdot saapuneet Migriin. Ks. muuttuja arrival_month_work_conditions.

#### `IS_RELEVANT_TO_CASE_PROCESSING` — Oleellinen asian käsittelyssä

Asian käsittelyn kannalta olennainen työehto (0/1).  Tietoja syötetty 9/2023 alkaen.

#### `MUNICIPALITY` — Paikkakunta

Työehdoissa ilmoitettu paikkakunta

#### `SALARY_TRIM` — Palkka trim

Palkka. Tämä muuttuja on muodostettu vapaakentän arvosta muokkaamalla niin, että syötetyt arvot ovat lukuja. Regexp ohessa.

#### `SALARY_MONTHLY_TRIM` — Kuukausipalkka

Muutettu palkan tyyppi ja määrä kuukausipalkaksi, jos työ olisi kokopäiväistä. Tässä voi olla virheitä, jos palkan laji on ilmoitettu väärin esim. syötetty tuntipalkka, mutta valittu tyypiksi joku muu kuin tuntipalkka.

#### `OCCUPATION_FIELD_ID` — Tyoehtoihin rekisteroity ammattiala koodi

Työehtoihin lisätty ammattiala. Tätä tietoa ei syötetä kovin kattavasti, eli ei löydy kaikille. Selitykset koodeille löytyy metatiedoista taulusta OCCUPATION_FIELD_ID_TO_NAME. Huom. tämä ammattialakoodi on Migrin aineistosta löytyvä luokitus, eli ei linkity muihin ammattialakoodiluokituksiin.

#### `IS_WORKING_HOURS_REGULAR` — Tyoajan saannollisyys

Saa arvon 1 jos säännöllinen työaika, arvon 0 jos epäsäännöllinen

#### `WORKING_HOURS_H` — Työaika tuntia

Työaika ilmoitetaan muodossa HH:MM

#### `WORKING_HOURS_M` — Tyoaika minuuttia

Työaika ilmoitetaan muodossa HH:MM

#### `WORKING_HOURS_CODE` — Tyoajan tyyppi koodi

Työajan kausi, saa seuraavia arvoja:

17946	Päivä
17947	Viikko
17955	2 viikkoa
17956	Kolme viikkoa
17957	6 viikkoa
18058	Kuukausi
200080	Poistettu
455495	Muu

#### `IS_WORK_PERMANENT` — Tyosuhteen maaraaikaisuus

Jos työsuhde on määräaikanen saa arvon 0, jos toistaiseksi voimassaoleva saa arvon 1

#### `TEMPORARINESS_GROUNDS_CODE` — Tyaajan maaraytymisen peruste koodi

10000939   Muu määräaikaisuus

10002104   Tuntematon

17917   Kausityö

17918   Sijaisuus

17919   Projektityö

17954   Lähetetty

#### `COLLECTIVE_AGREEMENT_CODE` — Työehtosopimus koodi

Työehtosopimus jota käytetään, esimerkiksi Maa- ja vesirakennusalan tes, Kiinteistöpalv.alan toimihlö koskeva tes.
Koodien selitykset löytyvät metatiedoista taulusta COLLECTIVE_AGR_CODE_TO_NAME.

#### `IS_TRIAL_PERIOD` — Koeaika

Saa arvon 1 jos koeaika käytössä, 0 jos ei koeaikaa

#### `TRIAL_PERIOD_DURATION` — Koeajan kesto

Ilmoitettu kuukausissa

#### `TERM_OF_NOTICE_CODE` — Irtisanomisaika koodi

10000934	TES:n mukainen
10002106	Tuntematon
17465	Toteamispäätös, ei ole Suomen kansalainen
17817	14 pv
17818	1 kk
17819	2 kk
17820	4 kk
17821	6 kk
17822	Muu
200134	Muu

#### `ANNUAL_VACATION_CODE` — Vuosiloma koodi

17920	Vuosilomalaki
17921	Työehtosopimus

#### `arrival_month_work_conditions` — Työehtojen ajankohta kuukausitasolla

Milloin työehdot saapuneet Migriin. Tästä voidaan päätellä, että kuuluvatkot työehdot esimerkiksi ensimmäiseen Migrin päätökseen (pvm ennen päätöstä) vai valitusvaiheen jälkeiseen. Jos saapumispäivä on tyhjä, käytetään työehtojen lisäysajankohtaa. Työehdot-taulussa käytetty tilastopäivämäärä.

#### `SALARY_EUR_PER_CODE` — Palkan tyyppi

1="Kausi- tai urakkapalkka"
2= "Kuukausipalkka"
3="Tuntipalkka"
4="Muu"

#### `WORK_BEGINNING_ON` — Työsuhteen alkuajankohdan kuukausi

#### `WORK_ENDING_ON` — Työsuhteen loppuajankohdan kuukausi

---

[← Back to catalogue](../../README.md)
