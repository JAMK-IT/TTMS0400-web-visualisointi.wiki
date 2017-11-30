# Kurssikuvaus ja arvostelu

## Kuvaus

[ASIO-kuvaus](https://asio.jamk.fi/pls/asio/asio_ectskuv1.kurssin_ks?ktun=TTMS0400&knro=&noclose=%20&lan=f)

Kurssin alkupään kontaktitunneilla käydään läpi käytettävää teknologiaa ja koodaillaan yhdessä erilaisia harjoitustöitä oppien myös versionhallinan alkeet. Loppuosa kurssista on oman isomman harjoitustyön työstöä. Opettajalta saa apua joko tunneilla tai Slackin kautta.

## Arvostelu

Kurssilla palautetaan yhteiset harkat, oma harjoitustyö sekä loppuraportti. Harjoitustyö on jonkinlainen verkkosivusto/palvelu, joka tuotetaan Githubin gh-pagesin päälle. Dokumentaatio tulee olla Github-repositorion wikissä tai .md tiedostona. Raportissa tulee pohtia seuraavia asioita:

- Resursointi (ajankäyttö)
- Teknologiavalinnat
- Yleisiä mietteitä työn kulusta ja mitä tuli opittua
- Arvosana-ehdotus itselle

Kurssilla minimivaatimus on ottaa käyttöön jokin CSS-kirjasto ja toteuttaa responsiivinen verkkosivu käyttäen GIT versiohallintaa. Sivuston tulee löytyä Github-repositoriosta jolla on gh-pages branch, jotta se on nähtävissä suoraan verkosta. Vitosen työssä tarvii verkkosivuston olla jo kattava, toteutuksen oltava visuaalisesti näyttävä ja sisältää edistyneitä teknologioita.

**Arvioinnissa katsotaan erityisesti:**
- Kirjastojen/frameworkkien järkevää käyttöä
   - Onko kirjaston elementit ollut kehityksessä alusta asti, vai onko kirjasto lyöty sivuston päälle ja otettu nopeasti pari elementtiä käyttöön
   - Teknologinen haastavuus
- Responsiivista toteutusta
   - Opettaja katsoo kuinka sivusto venyy ja paukkuu eri selaimilla, myös IE:llä emuloiden vanhempia IE versioita!
   - Muista mobile first periaate!
- Sivuston performancea
   - Tähän vaikuttaa esim. grafiikan optimointi. Voidaan tutkia esim: https://developers.google.com/speed/pagespeed/ tai  inspectorin network välilehden kautta 

| Arvosana | Tavoitteet | Esimerkkitekniikoita |
|:---------|------------|-----------|
| 5 | Haastava toteutus joka on näyttävä ja skaalautuu hyvin eri alustoille. Toteutus sisältää staattisen visualisoinnin lisäksi myös animaatiota. Käyttöliittymä on intuitiivinen. Opiskelija on käyttänyt CSS-esiprosessoria. Esiprosessorin käyttö on edistynyttä (modulaarisuus, muuttujat..). Hyvä selaintuki. Raportoinnissa opiskelija osaa vertailla ja perustella valintojansa. | Verkkokauppasivusto, Bootstrap/Foundation, Flexbox, NodeJS + NPM, taskrunner (gulp, grunt, webpack), SASS/LESS, Google Material Design, GIT, etc. |
| 4 | Näyttävä toteutus joka skaalautuu hyvin eri alustoille. Toteutus sisältää staattisen visualisoinnin lisäksi myös animaatiota ja käyttöliittymääkin on mietitty. Hyvä selaintuki. Opiskelija on käyttänyt CSS-esiprosessoria. Raportoinnissa opiskelija osaa vertailla ja perustella valintojansa. | Verkkokauppasivusto, Flexbox, Bootstrap/Foundation, SASS/LESS, GIT |
| 3 | Näyttävä toteutus joka skaalautuu hyvin eri alustoille. | Portfoliosivu, Bootstrap/Foundation, Flexbox, GIT, etc. |
| 2 | Yksinkertainen toteutus jossa on visuaalisuutta jo mietitty. Skaalautuu välttävästi. Tukee yleisimpiä selaimia hyvin. | Yksinkertainen portfoliosivu, css-kirjaston elementtejä muokattu omanlaiseksi, GIT |
| 1 | Yksinkertainen toteutus, jossa käytetty valmiita elementtä copy-pastella. Skaalautuu välttävästi. Huono selaintuki. | CSS-kirjaston vakioelementit muokkaamatta, GIT |

Taulukon arvostelu suuntaa-antava. Opettajalta saa kysyessä arvion mihin suuntaan työ on kehittymässä.