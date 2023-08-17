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





