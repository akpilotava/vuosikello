# CRM-vuosikello: asennusohje IT:lle

## Mikä tämä on

CRM-vuosikello on CRM-tiimin työkalu CRM-kehityksen vuosisuunnitteluun. Se on staattinen verkkosivu: ei palvelinkoodia eikä omaa tietokantaa.

- Käyttäjä kirjautuu Avaimen Microsoft-tunnuksella (Entra ID).
- Tiedot tallentuvat yhteen JSON-tiedostoon SharePointiin.
- Liitteet tallentuvat SharePointiin kehitystoivekohtaisiin kansioihin.
- Sivu käyttää Microsoft Graphia käyttäjän omilla oikeuksilla. Käyttäjä näkee ja muuttaa vain sitä, mihin hänellä on SharePoint-oikeus.

Arvioitu työmäärä: noin 1–2 tuntia.

## Paketin tiedostot

| Tiedosto | Käyttö |
|---|---|
| index.html | Sivu. Asetukset tiedoston alussa (VK_CONFIG). |
| msal-browser.min.js | Microsoftin kirjautumiskirjasto (@azure/msal-browser 4.30.0, MIT-lisenssi). Samaan kansioon kuin index.html. |
| msal-browser-LICENSE.txt | Kirjaston lisenssi. |
| vuosikello-data.json | Nykyiset tiedot. Viedään SharePointiin. Ei ole GitHubissa, koska se sisältää sisäisiä tietoja: tiedosto saadaan CRM-tiimiltä. |
| ASENNUSOHJE.md | Tämä ohje. |

Esikatselu ennen asennusta: avaa index.html selaimessa. Kun asetukset ovat tyhjät, sivu toimii esikatselutilassa ja tallentaa vain kyseiseen selaimeen.

## 1. SharePoint

1. Valitse sivusto, esim. CRM-tiimin sivusto.
2. Luo sivuston oletusasiakirjakirjastoon (Asiakirjat) kansio **CRM-vuosikello**.
3. Lataa kansioon tiedosto **vuosikello-data.json**.
4. Luo kansioon alikansio **Liitteet**.
5. Aseta oikeudet:

| Ryhmä | Kansio | Oikeus |
|---|---|---|
| CRM-tiimi | CRM-vuosikello | Muokkaa |
| Yksiköiden päälliköt ja muut seuraajat | CRM-vuosikello | Lue |
| Yksiköiden päälliköt (jos lisäävät liitteitä) | CRM-vuosikello/Liitteet | Muokkaa |

Versiohistoria kannattaa pitää päällä kirjastossa. Se toimii tietojen varmuuskopiona.

## 2. Sivun julkaisu

Sivu tarvitsee HTTPS-osoitteen. Mikä tahansa staattisen sivun palvelu käy, esimerkiksi:

- GitHub Pages (sivun osoite muotoa https://KÄYTTÄJÄ.github.io/crm-vuosikello/)
- Azure Static Web Apps (Free-taso)
- Azure Storage, staattinen verkkosivusto
- Avaimen oma verkkopalvelin

Vie **index.html** ja **msal-browser.min.js** samaan kansioon. Kirjaa sivun lopullinen osoite, esim. `https://vuosikello.example.fi/`.

Jos palvelussa on sisältösuojauskäytäntö (CSP), salli yhteydet näihin:

- login.microsoftonline.com
- graph.microsoft.com
- *.sharepoint.com
- fonts.googleapis.com ja fonts.gstatic.com (fontit, valinnainen)

## 3. Entra ID -sovellusrekisteröinti

1. Microsoft Entra -hallintakeskus > Sovellusrekisteröinnit (App registrations) > Uusi rekisteröinti.
   - Nimi: CRM-vuosikello
   - Tilityypit: vain tämän organisaation tilit (Single tenant)
2. Todennus (Authentication) > Lisää käyttöympäristö > Yhden sivun sovellus (Single-page application).
   - Uudelleenohjaus-URI: sivun osoite täsmälleen sellaisena kuin käyttäjät sen avaavat, esim. `https://vuosikello.example.fi/`.
   - Jos sivua avataan myös muodossa `.../index.html`, lisää sekin, tai aseta asetukseen redirectUri yksi kanoninen osoite.
3. API-käyttöoikeudet (API permissions) > Lisää käyttöoikeus > Microsoft Graph > Delegoidut käyttöoikeudet:
   - User.Read
   - Sites.ReadWrite.All
   - GroupMember.Read.All (vain jos editorGroupId otetaan käyttöön, ks. kohta 4)
4. Myönnä järjestelmänvalvojan hyväksyntä (Grant admin consent).

Huom. Delegoitu Sites.ReadWrite.All toimii aina kirjautuneen käyttäjän omilla SharePoint-oikeuksilla. Sovellus ei näe mitään, mihin käyttäjällä ei ole oikeutta. Tiukempi vaihtoehto on Sites.Selected, jolloin sovellukselle annetaan pääsy vain tähän yhteen sivustoon.

Sovellus ei tarvitse salaisuutta eikä varmennetta (julkinen asiakas, PKCE).

## 4. Asetukset

Avaa index.html tekstieditorissa ja täytä tiedoston alussa oleva VK_CONFIG:

| Asetus | Arvo |
|---|---|
| tenantId | Hakemiston (vuokraajan) tunnus |
| clientId | Sovelluksen (asiakkaan) tunnus kohdasta 3 |
| siteUrl | SharePoint-sivuston osoite, esim. `https://avain.sharepoint.com/sites/CRM` |
| folder | Kansio asiakirjakirjastossa, oletus `CRM-vuosikello` |
| editorGroupId | Valinnainen. Entra-ryhmän objektitunnus (esim. CRM-tiimi). Vain ryhmän jäsenet näkevät muokkaustoiminnot. Tyhjänä kaikki näkevät ne, ja SharePoint-oikeus ratkaisee, tallentuuko muutos. |
| redirectUri | Valinnainen. Käytä, jos uudelleenohjaus-URI poikkeaa sivun osoitteesta. |

tenantId ja clientId eivät ole salaisuuksia. Julkaise päivitetty index.html.

## 5. Testaus

1. Avaa sivu ja kirjaudu. Oikeassa yläkulmassa näkyy käyttäjän nimi.
2. Kehityskohteet-välilehdellä näkyvät nykyiset kehitystoiveet.
3. CRM-tiimin jäsen muuttaa jotain Asetuksissa. Alareunan palkissa lukee "Kaikki muutokset tallennettu", ja vuosikello-data.json päivittyy SharePointissa.
4. Avaa kehitystoive ja lisää liite. Tiedosto ilmestyy kansioon CRM-vuosikello/Liitteet/KT-xxxxx.
5. Lukuoikeudella kirjautunut käyttäjä näkee tiedot, mutta muutokset eivät tallennu.

## Ylläpito

- Kaikki tiedot ovat tiedostossa vuosikello-data.json. Älä muokkaa sitä käsin.
- Edellisen version voi palauttaa SharePointin versiohistoriasta.
- Sivun päivitys: korvaa index.html uudella versiolla ja kopioi VK_CONFIG-asetukset vanhasta.
- Sivu tarkistaa muutokset minuutin välein ja kun välilehti aktivoituu. Jos kaksi käyttäjää tallentaa samaan aikaan, jälkimmäinen saa ilmoituksen ja näkymä päivittyy.

## Tekninen yhteenveto

| Toiminto | Microsoft Graph -kutsu |
|---|---|
| Sivuston ja kirjaston haku | GET /sites/{host}:/{polku}, GET /sites/{id}/drive |
| Tietojen luku | GET /drives/{id}/root:/{kansio}/vuosikello-data.json (ja @microsoft.graph.downloadUrl) |
| Tietojen tallennus | PUT /drives/{id}/items/{id}/content, If-Match-otsake |
| Liitteiden listaus | GET /drives/{id}/root:/{kansio}/Liitteet/{tunnus}:/children |
| Liitteen lataus | PUT .../Liitteet/{tunnus}/{nimi}:/content, yli 4 Mt: createUploadSession |
| Liitteen poisto | DELETE /drives/{id}/items/{id} |
| Muokkaajaryhmän tarkistus (valinnainen) | POST /me/checkMemberGroups |
