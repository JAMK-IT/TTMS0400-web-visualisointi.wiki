# NPM + Grunt ympäristön asennusohjeet

Tässä dokkarissa on asennusohjeet kuinka asennetaan node+npm ympäristö, siihen Grunt taskrunner ja Gruntiin lisätään esimerkiksi SASS ja Grunt-Watch. Käyttöjärjestelmänä Ubuntu Linux.

Kun asennukset on tehty, Grunt kuuntelee projektikansion tiedostoja ja ajaa automaattisesti sille asetetut taskit, eli meidän tapauksessa kääntää SCSS -> CSS. Gruntiin on myöhemmin helppo lisätä muitakin taskeja, esim. CSS:n minimointi, JSLint yms...

## Node.js ja NPM

Aloitetaan Node.js asennus näillä ohjeilla: https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions

Olisi hyvä että meillä on suht uudet versiot, tarkistetaan node.js ja npm versiot komennoilla:

`nodejs -v` ja `npm -v`

Nyt kun meiltä löytyy Node.js sekä npm, meidän kannattaa alustaa meidän uusi npm-projektimme. Alustuksessa npm:lle syötetään tietoja projektistamme ja tämän jälkeen npm luo meille package.json tiedoston jota tarvitsemme myöhemmin. Tämä tapahtuu komennolla:

`npm init`

## Grunt

Gruntin käyttöön löytyy hyvät ohjeet täältä: 

Seuraavaksi lähdetään asentamaan Grunt. Tämä hoituu kätevästi npm:n avulla. Katso ohjeet täältä: https://gruntjs.com/installing-grunt

Myöhemmin meidän tarvitsee luoda `Gruntfile.js` josta Grunt kuuntelee mitä taskeja sen kuuluu ajaa.

### Grunt-sass

Asennetaan seuraavaksi SASS komennolla `npm install grunt-sass`. Täältä löytyy hyvät ohjeet josta voimme ottaa pohjan Gruntfileksi! https://github.com/sindresorhus/grunt-sass

Mikäli otamme tuolta pohjan Gruntfileemme, meiltä puuttuu eräs oleellinen asia; nimittäin Gruntin "main looppi"!

`module.exports = function(grunt) { kaikki tänne }`

Tarvitaan myös "loadNpmTasks" funktio:

`grunt.loadNpmTasks('grunt-sass');`

### Grunt-watch

On mukava, että Gruntia ei tarvitse ajaa itse vaan se ajaa itsensä automaattisesti kun muutoksia tapahtuu projektissa. Asennetaan siis Grunt-watch!

Ohjeet grunt-watchin sekä sen asetuksiin löydät täältä: https://github.com/gruntjs/grunt-contrib-watch

Asetukset on määriteltävä `Gruntfile.js` tiedostossa!

### Toimiva Gruntfile.js

Tässä vaiheessa meidän toimiva Gruntfilemme kuuluisi näyttää tältä:



## Muita ohjeita

- Gruntin käyttöön löytyy hyvät ohjeet täältä: https://gruntjs.com/getting-started



