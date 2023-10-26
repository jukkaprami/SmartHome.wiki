# Sivujen dynaaminen data

Eri sivujen dynaaminen data luodaan `app.js`-tiedsoton reikityslohkoissa. Tietojen hakemiseen on luoto erilliset moduulit, jotta työt voidaan jakaa
useamman sovelluskehittäjän kesken siten, että kukin koodaa omaa tiedostoaan. Tällöin vältytään yhdistämisvirheiltä (merge conflict). Seuraavissa kaavioissa on kuvattu, mitä tiedostoja, handlebars-paikkamerkkejä ja näkymiä tai tauluja tietojen tuottamiseen tarvitaan.

## Kotisivu

Kotisivun `index.handlebars` dynaaminen data tuotetaan alla olevan kaavion mukaisesti:

![](https://github.com/jukkaprami/SmartHome/blob/main/docs/pictures/index_app_db.png)


Kotisivun renderöintiin tarvittavan datan hakemisessa tarvittava SQL-lause on määritelty tiedostossa `getHomePriceData.js`

Kotisivun dynaaminen data renderöidään `app.js`tiedostossa seuraavasti:

```javascript
// Route to home page 
app.get('/', (req, res) => {

   
    // Handlebars needs a key to show data on a page, json is a good way to send it
    let homePageData = {
        'price': 0,
        'wind': 0,
        'temperature': 0,
    };

    cprice.getCurrentPrice().then((resultset) => {
        
        // Set the price value according to the query
        homePageData.price = resultset.rows[0]['price']
           // Render index.handlebars and send dynamic data to the page
    res.render('index', homePageData)

    }) 

````

## Sähkön hinta tunneittain -sivu

Tämän sivun data saadaan samasta lähteestä ja lähes samalla funktiolla kuin kotisivunkin data

Kyselyn tulosjoukkoon otetaan mukaan aikaleima ja luetaan kaikki rivit ja renderöidään ne html-taulukoksi.


![](https://github.com/jukkaprami/SmartHome/blob/main/docs/pictures/hourly_prices.png)






