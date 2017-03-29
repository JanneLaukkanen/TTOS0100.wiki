## Testitapaus 5 Palvelun kaatuminen

* Testitapauksen suunnittelija : Janne
* Testitapauksen hyväksyjä : Janne
* Luontipvm : 29.3.2017

## Päivityshistoria

* versio 0.1 - 29.3.2017 - testitapaus luotu

## Testin kuvaus

* Palvelun kaatumis testi

## Testin tavoite

* Palvelu pyörii sujuvasti vaikka olisikin 100 käyttäjää kerralla

## Linkit

* Vaatimus: REQP002 - Palvelu ei saa kaatua 100 samanaikaisen käyttäjän kuormituksesta

## Alkutilanne

* Aloittaa kirjautumisruudusta

## Testiaskeleet

| Testiaskel | Odotettu tulos |
|:-:|:-:|
| 1. kirjautuu 100 käyttäjällä samanaikaisesti | Palvelun pitäisi pyöriä sujuvasti |
| 2. lukee oppareita 100 käyttäjällä samanaikaisesti | Palvelun pitäisi pyöriä sujuvasti |
| 3. kokeilee edellä olevia testejä isommalla kuormituksella | Seuraa missä kohtaa palvelu alkaa tökkimään |

## Testin lopputilanne

* 100 saman aikaisen käyttäjän kanssa palvelu toimii sujuvasti

## Testin tulos

Kaikki toimi odotetusti