# NPM + Grunt ympäristön asennusohjeet

Tässä dokkarissa on asennusohjeet kuinka asennetaan node+npm ympäristö, siihen Grunt taskrunner ja Gruntiin lisätään esimerkiksi SASS ja Grunt-Watch. Käyttöjärjestelmänä Ubuntu Linux.

## Node.js ja NPM

Aloitetaan Node.js asennus näillä ohjeilla: https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions

Sen jälkeen tarkistetaan node.js ja npm versiot komennoilla:

`nodejs -v` ja `npm -v`.

## Grunt

Kun meiltä löytyy Node.js+npm ympäristö, voimme aloittaa Gruntin asennus. Tätä ennen meidän on kuitenkin hyvä "initialisoida" meidän uusi npm projektimme. Se tapahtuu komennolla:

`npm init`. 

