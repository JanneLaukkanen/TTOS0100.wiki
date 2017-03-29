# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Karo Saharinen haluaisi siirtää paperiset opinnäytetyöt ja niiden arvioinnin digiaikaan, mahdollistaen opinnäytetöiden palautuksen ja arvioinnin digitaalisen palvelun kautta.


### Palvelukuvaus

Palvelu jolla pystytään palauttamaan ja arvioimaan opiskelijan opinnäytetyön.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen 

### Vaatimusmäärittelyn toimittaja

Janne Laukkanen, ensimmäisen vuoden tieto- ja viestintätekniikan opiskelija.

## Asiakastarina

Asiakastarina opiskelijan näkökulmasta.

Opiskelija on päässyt opinnoissaan siihen pisteeseen että on aika alkaa työstämään opinnäytetyötä. Hän löytää toimeksiantajan ja aiheen opinnäytetyölle. Opiskelija esittää opinnäytetyön aiheen koulutusvastaavalle. Tämän jälkeen opiskelija tekee suunnitelman opinnäytetyön etenemisestä ja laittaa sen saataville opinnäytetyöarviointi-palveluun jossa koulutusvastaava ja ohjaava opettaja hyväksyvät sen. Opiskelija ryhtyy työstämään opinnäytetyötään.

Kun opiskelija on saanut opinnäytetyön valmiiksi, hän laittaa sen saataville arviointi-palveluun. Itsearvioinnin opiskelija pystyy täyttämään palvelussa heti ja kaikki muut arvioijat (työnantaja, KV, ohjaaja ja vertainen) saavat ilmoituksen sähköpostiin siitä että kyseisen opiskelijan opinnäytetyö on valmis arvioitavaksi. Opiskelija näkee arvioinnit palvelusta kun arvioinnit ovat valmiit.

## Profiilikuvaukset (Profile descriptions)

[Profiili1](https://github.com/JanneLaukkanen/TTOS0100/wiki/Profiili1)

[Profiili2](https://github.com/JanneLaukkanen/TTOS0100/wiki/Profiili2)

[Profiili3](https://github.com/JanneLaukkanen/TTOS0100/wiki/Profiili3)

[Profiili4](https://github.com/JanneLaukkanen/TTOS0100/wiki/Profiili4)

[Profiili5](https://github.com/JanneLaukkanen/TTOS0100/wiki/Profiili5)

[Profiili6](https://github.com/JanneLaukkanen/TTOS0100/wiki/Profiili6)

## Sidosryhmäkuva (Stakeholder map)

![](https://i.imgur.com/LeIUN6u.png)

## Asiakaspolku (Customer Journey)

![](http://i.imgur.com/twvYpRz.png)

## Tarttumapinta kuva (Touchpoint diagram)

![](http://i.imgur.com/UpU3lHt.png)


## Yleiset käyttötapaukset (General Use Cases)

[Käyttötapaus 1 - Työn Arviointi](https://github.com/JanneLaukkanen/TTOS0100/wiki/Käyttötapaus-1---Arviointi)

[Käyttötapaus 2 - Työn Lisääminen](https://github.com/JanneLaukkanen/TTOS0100/wiki/Käyttötapaus-2---Lisääminen)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| REQ001 | Kirjautuminen sisään | Tunnistus |
| REQ002 | Kirjautuminen ulos | Tunnistus |
| REQ003 | Opinnäytetyön lisääminen | Käytettävyys |
| REQ004 | Opinnäytetyön lukeminen | Käytettävyys | 
| REQ005 | Ilmoitus opinnäytetyöstä arvioijille | Ilmoitus |
| REQ006 | Ilmoitus arvioidusta työstä opiskelijalle | Ilmoitus |
| REQ007 | Unohtuneen salasanan palauttaminen | Tunnistus |
| REQ008 | Arvioinnin jatkaminen myöhemmin | Käytettävyys |
| REQ009 | Opinnäytetyön tulostaminen | Käytettävyys |
| REQ010 | Arvioijien lisääminen | Käytettävyys |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| NREQ001 | Mobiilituki | Käytettävyys |
| NREQ002 | Toimivuus yleisimmillä selaimilla | Käytettävyys |
| NREQ003 | Kielivaihtoehdot | Käytettävyys |
| NREQ004 | Ilmoitukset opiskelijalle yksittäisistä arvioinneista | Ilmoitus |
| NREQ005 | Istunnon aikakatkaisu | käytettävyys |

### Suorituskyky (Performance)

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| REQP001 | Sivun latausaika max 0.5-1 sec | Suorituskyky |
| REQP002 | Palvelu ei saa kaatua 100 samanaikaisen käyttäjän kuormituksesta | Suorituskyky | 

### Tietoturva (Security)

| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| REQS001 | Salasanan salaus | Tietoturva |
| REQS002 | Salasanan resetointi spostin kautta | Tietoturva |

## Palvelu MockUp-prototyyppi

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)

## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti |
|:-:|:-:|
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | Korkea |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | Korkea|
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | Korkea |


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 




