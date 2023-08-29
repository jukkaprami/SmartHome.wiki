# Node-asennus
Node.js asennetaan osoitteesta `nodejs.org/en/download` tuotantoympäristössä kannattaa käyttää uusinta LTS-versiota.

# Globaalit kirjastot
Sovelluskehtityksen aikana kannattaa ajaa sovellusta **nodemon**-komennon avulla.Se käynnistää palvelimen aina, kun sovelluskoodi tallennetaan. Asennus tehdään globaalisti, jolloin nodemon-komento on käytettävissä kaikissa projekteissa, eikä sitä tarvitse asentaa erikseen jokaiseen projektiin. Asennus tehdään komennolla `npm install nodemon -g`.

# Uuden projektin alkutyöt
Github-repositorioon ei tallenneta sovelluksen vaatimia asennettavia kirjastoja. Jotta muut voivat rakentaa sovelluksen oikeita kirjastoja hyödyntämällä luodaan tiedosto `package.json`, jossa on tarvittavat sovelluksen ja sen käyttämien kirjastojen tiedot. Se luodaan komennnolla `npm init`. Komento kysyy käyttäjältä tietoja sovelluksesta, kuten versionumeron ja repositorion osoitteen. Kysymyksiin voi antaa haluamansa vastauksen tai hyväksyä oletusarvot `Enter`-näppäimellä.
Jos sovellus käyttää asennettavia (ulkoisia) kirjastoja, ne asennetaan **npm**-repositoriosta komennolla `npm install kirjasto`. `install`-komennon voi lyhentää `i` -kirjaimella

## Express ja Express Handlebars
Harjoituksessa luodaan palvelin, joka käyttää **Express**-palvelinkirjastoa ja mallineiden moottorina toimii **Express Handlebars**-kirjasto. 
Ne asennetaan heti projektin alussa:
`npm install express`
`npm install express-handlebars`

Projektia varten luodaan hakemistorakenne:
* `public`-hakemisto projektin (repositorion) juurihakemistoon
* `public`-hakemiston alle hakemisto: `css`, `javascript`, `images` ja `icons```
* `views`-hakemisto projektin juurihakemistoon
* `views`-hakemiston alle layouts-hakemisto

Jos käytetään kirjastojen oletusmäärityksiä, luodaan `layouts`-hakemistoon tiedosto `main.handlebars`, johon tallennetaan sivujen yhteiset ominaisuudet(head). `Views`-hakemistoon luodaan sivut, joiden tiedostotyypiksi annetaan `.handlebars`.


