Sovelluksen perusarkkitehtuuri

Sovellus koostuu web-sivustosta, joka näyttää sähkön tuntihinnat seuraavaan 24 tunnin ajaksi kello 12.00. Lisäksi se hakee Ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin. Sivusto palvelin
tallentaa keräämänsä tiedot **SQL**-pohjaiseen tietokantapalvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesti **node.js**-palvelimen
avulla. Palvelimen hintatietojen perusteella kodin sähkölaitteita voidaan ohjata **Raspberry Pi** -mikrokontrollerin avulla.

![](https://github.com/jukkaprami/SmartHome/blob/main/docs/pictures/rakenne.png)

