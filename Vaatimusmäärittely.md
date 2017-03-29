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
* [Testaus ja laadunvarmistus]()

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

[Mockup proto](https://www.fluidui.com/editor/live/preview/p_THPWWqiudu77ZlA8eLUQAROCKuu5ctt7.1490757191817)

![](http://i.imgur.com/TSuXIN6.jpg)

## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti |
|:-:|:-:|
| [Opinnäytetyön lisääminen](https://github.com/JanneLaukkanen/TTOS0100/wiki/Ominaisuus---Opinnäytetyön-Lisääminen) | Korkea |
| [Salasanan vaihto](https://github.com/JanneLaukkanen/TTOS0100/wiki/Ominaisuus-Salasanan-vaihto) | Korkea |
| [Opinnäytetyön arviointi](https://github.com/JanneLaukkanen/TTOS0100/wiki/Ominaisuus-Opinnäytetyön-arviointi) | Korkea |


## Testitapaukset 

[Testitapaus 1](https://github.com/JanneLaukkanen/TTOS0100/wiki/Testitapaus-1-Unohtunut-salasana)

[Testitapaus 2](https://github.com/JanneLaukkanen/TTOS0100/wiki/Testitapaus-2-lisääminen)

[Testitapaus 3](https://github.com/JanneLaukkanen/TTOS0100/wiki/Testitapaus-3-Arviointi)

[Testitapaus 4](https://github.com/JanneLaukkanen/TTOS0100/wiki/Testitapaus-4-Opparin-tulostus)

[Testitapaus 5](https://github.com/JanneLaukkanen/TTOS0100/wiki/Testitapaus-5-Palvelun-kaatuminen)






