# Kurssitöiden palautusohjeistus

Kurssilla palautetaan yhteiset harjoitustyöt, henkilökohtainen harjoitustyö ja sen raportti. Kaikkien tulee olla Github-repositoriossa tai repositorioissa ja repoissa kuuluu olla `gh-pages` branch että opettaja voi ne tarkistaa!

Jos tulee aivan ylitsepääsemättömiä ongelmia gh-pagesin kanssa, voidaan käyttää myös studentin S-palvelinta. Tällöin opettaja ei voi tarkistaa onko GIT hallussa, joten vaikuttaa kurssiarvosanaan.

## Mitä kaikkea kuuluu palauttaa?

- W37: [Kertaus-tutoriaali](https://github.com/JAMK-IT/TTMS0400-web-visualisointi/wiki/harkat-w37#tutoriaali)
- W39: [Responsiivinen toteutus](https://github.com/JAMK-IT/TTMS0400-web-visualisointi/wiki/harkat-w39#responsiivinen-toteutus)
- W40
   - W40-1: [CSS-kirjastojen tutkiminen](https://github.com/JAMK-IT/TTMS0400-web-visualisointi/wiki/harkat-w40#css-kirjastofw-harkka)
   - W40-2: [Mockup-harkka](https://github.com/JAMK-IT/TTMS0400-web-visualisointi/wiki/harkat-w40#mockup-prototyyppi)
- W41
   - W41-1: [Bootstrap vakiotyylit](https://github.com/JAMK-IT/TTMS0400-web-visualisointi/wiki/harkat-w41#harjoitus-bootstrap-vakiotyylit)
   - W41-2: [Bootstrap teeman käyttöönotto](https://github.com/JAMK-IT/TTMS0400-web-visualisointi/wiki/harkat-w41#harjoitus-bootstrap-teeman-k%C3%A4ytt%C3%B6%C3%B6notto)
- W44
   - W44-1: [CSS-transition harkka](https://github.com/JAMK-IT/TTMS0400-web-visualisointi/wiki/harkat-w44#transition-harkka)
   - W44-2: [CSS-animation harkka](https://github.com/JAMK-IT/TTMS0400-web-visualisointi/wiki/harkat-w44#animation-harkka)
- W45: [Bezier-tool harkka](https://github.com/JAMK-IT/TTMS0400-web-visualisointi/wiki/Harkat-w45#bezier-toolin-harjoittelu)
- Henkilökohtainen lopputyö
- Lopputyön raportti

## Gh-pages?

Että opettaja pystyy tarkistamaan kurssityöt, pitää ne saada verkkoon näkyviin! Tässä meitä auttaa gh-pahes. (jos tulee ihan totaalisia ongelmia niin studentin S-kansio käy myös, kunhan linkit löytyy opettajalta)

Gh-pages on Githubin ominaisuus toimia yksinkertaisena webbipalvelimena jolla voi tehdä yksinkertaisia verkkosivuja omille repositorioilleen. Gh-pages ominaisuudet pitää aktivoita.

Ensiksi luodaan itselle oma github.io-osoite, eli luodaan repositorio nimellä *tunnus*.github.io ja enabloidaan github pages ominaisuus asetuksista. Katso tarkemmat ohjeet tähän vaiheeseen täältä: https://guides.github.com/features/pages/

Sen jälkeen kun sinulla on omatunnus.github.io landing page olemassa, pystyt joka ikiselle repollesi tekemään oman verkkosivun luomalla niihin branchin `gh-pages`. Tämä branch luodaan gitissä komennolla `git branch gh-pages`. Vielä tarvitsee siirtyä kyseiseen branchiin komennolla `git checkout gh-pages`. Nyt jos kirjoitat `git status`, pitäisi gitin kertoa että työskentelet gh-pages branchissa! Näihin sivuihin pääsee sitten käsiksi osoitteesta: omatunnus.github.io/repon_nimi.

**HUOM:** Muista jatkossa työskennellä AINA gh-pages branchissa! Tarkista kirjottamalla `git status`
**HUOM:** Jatkossa puske gittiin komennolla `git push origin gh-pages`!