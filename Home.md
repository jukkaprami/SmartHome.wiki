## Sovelluksen perusarkkitehtuuri

Sovellus koostuu web-sivustosta, joka näyttää sähkön tuntihinnat seuraavaan 24 tunnin ajaksi kello 12.00. Lisäksi se hakee Ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin. Sivusto palvelin
tallentaa keräämänsä tiedot **SQL**-pohjaiseen tietokantapalvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesti **node.js**-palvelimen
avulla. Palvelimen hintatietojen perusteella kodin sähkölaitteita voidaan ohjata **Raspberry Pi** -mikrokontrollerin avulla.

![](https://github.com/jukkaprami/SmartHome/blob/main/docs/pictures/rakenne.png)

## Web-palvelin
Palvelin toteutetaan Node.js-kirjaston toimintojen avulla. Seuraavassa taulukossa on joitakin linkkejä vanhoihin Node.js-harjoituksiin ja
internetin tietolähteisiin.

| Linkki | Sisältö |
|----|----|
| https://github.com/MikaVainio/PostgreSQL-WEB-API | Perustietoja Node-pohjaisen API:n rakentamiseen |
| https://github.com/MikaVainio/Huoltotietokanta | Wikisivuilla hyödyllisiä linkkejä |
| https://www.tutorialspoint.com/nodejs/index.htm | Tutoriaali express-kirjaston käyttämisestä Node.js-palvelimessa |
| https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction | Node.js ja Express-kirjastojen esittely MDN:n sivustolla |
| https://www.w3schools.com/nodejs/nodejs_events.asp | Event Loop harjoituksia |


## Tietokantapelvelin
Asiakas käyttää ennestään PostgreSQL-palvelinta, joten sovelluksen tietokannaksi tulee PostgreSQL 14. 

| Linkki | Sisältö |
| ----| ----|

## Välityspalvelin
Asiakkaalla on käytössä Linux-pohjainen NGINX-palvelin, joka toimii reverse proxy -tilassa ja välittää varsinaisen web-palvelimen tiedot
asiakasohjelmistolle.

| Linkki | Sisältö |
| ----| ----|


# Asiakasvaatimukset
Asiakas haluaa, että sovelluksella on seuraavat perusominaisuudet:
1. Sovellusta voidaan käyttää erilaisilla laitteilla. Sää- ja sähkön hintatietoja tutkitaan useimmin älypuhelimen näytöltä. Myöhemmin
on tarkoitus lanseerata tabletilta käytettävä älykotisovellus. Satunnaisesti sovellusta käytetään myös tietokoneella.
Varsinaisesta kotiautomaatiosta huolehditaan Raspberry Pi- mikro-ohjaimen avulla. 
2. Sovelluksen pitää näyttää sähkön hinta seuraavalle 24 h jaksolle. Tiedot julkaistaan päivittäin klo 12.00
3. Sovelluksen pitää näyttää paikkakunnan sääennuste seuraavalle 5:lle vuorokaudelle.
4. Käyttäjän on voitava määritellä itse sähkönhinnan "kipuraja", jonka ylimenevien tuntien pitää erottua selkeästi 
5. Sovelluksen pitää kerätä historiatiedot lämpötilasta, tuulesta ja sähkön tuntihinnasta ja niitä pitää voida selata.
6. Sovelluksen kohderyhmään kuuluvat eri ikäiset käyttäjät. Sitä ei ole lähtökohtaisesti suunniteltu diginatiiveille, vaan oletetaan, että käyttäjät eivät esim. tunne älylaitteissa käytettäviä eleitä. Niille voidaan rakentaa tuki, mutta sovellusta on voitava käyttää myös pelkkien
painikkeiden avulla.

# Resursseja

| Linkki| Sisältö|
| ---- | ----|
| https://www.figma.com | Figma web-luonnosten ja prototyyppien tekemiseen tarkoitettu työkalu | 
| https://peda.net/alueet/paijathame/svl/tm/materiaalipankki2/ilmaiset-kuvapankit | Linkkejä ilmaisiin kuvapankkeihin |
| https://pixabay.com/fi/ | Pixabay kuvapankki |
| https://www.pexels.com/fi-fi/ | Pexels kuvapankki |

| Linkki | Sisältö |
| ---- | ---- |
| https://api.porssisahko.net/v1/latest-prices.json | Uusimmat hinnat |


## Sovelluksen toiminta periaate

![](https://github.com/jukkaprami/SmartHome/blob/main/sovelluksen%20toiminta%20periaate.png)

## Datan valmistelu

Joskus joudutaan muokkaamaan dataa sopivaan muotoon, jotta se voidaan järkevästi tallentaa tietokantaan. Eräs yleisimmistä muodoista on **CSV** (Comma Separated Values). Ongelmana tässä tiedostomuodossa on eri maissa käytössä olevat desimaalierottimet. Suomessa ja Brasiliassa käytetään desimaalipilkkua, jolloin sarakkeiden välisenä erottimena ei voida käyttää pilkkua `,`, vaan tilalla on puolipiste `;`. SQL-kielessä taas käytetään desimaalierottimena pistettä. Tästä syystä joudutaan usein tekemään korvauksia, joiden suorittamiseen Excel tai muu taulukkolaskentasovellus on erinomainen työkalu. Lisäksi saatetaan joutua muokkaamaan päivämäärä- ja kellonaikamuotoja. Suomessa käytetään tuntien, minuuttien ja sekuntinen välillä pistettä `.` ja useimmissa muissa maissa kaksoispistettä `:`. Seuraavassa Excel-ohjelmassa tehtyjä muunnoksia:

[csv tiedosto joka muuttettu ensin Excelillä ja sitten vielä muokattu notepadilla](https://github.com/jukkaprami/SmartHome/blob/main/HinnatPisteell%C3%A4ilman.txt)

Muokkauksessa on tärkeää että luotavien sarakkeiden tietotyypiksi määritellään teksti, ei yleinen. Tämän jälkeen sarakkeet yhdistetään katenointioperaattorilla `&` aikaleimaksi, jossa on `T` päivän ja kellonajan välissä `Z` UTC-ajan tunnisteena. Desimaalipilkku on vaihdettu desimaalipisteeksi `VAIHDA()/SUBSITUTE()` funktion avulla. Muunnosten jälkeen  tiedot kopioitu ja liitetty arvoina toiseen laskentataulukkoon, joka tallennetaan sarkain erotelluksi tekstitiedostoksi (`*.txt`).