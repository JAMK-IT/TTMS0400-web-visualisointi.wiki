# SVG ja Inkscape

Tällä kerralla opettelemme mitä hyötyjä vektorigrafiikasta on, kuinka se toimii webbiselaimessa ja kuinka voimme tehdä yksinkertaista vektorigrafiikkaa Inkscapella.

## SVG

SVG (Scalable Vector Graphics) grafiikka on nimensä mukaisesti skaalautuvaa vektorigrafiikkaa. Se perustuu XML:ään, ja sitä voidaan hallita CSS:llä (esim. animaatiot ja media queryt). Nykyselaimet tukevat SVG:tä jo hyvin, joten ei ole paljoa syitä olla käyttämättä SVG-grafiikkaa silloin kun se tarkoitukseen sopii.

Vektori- ja rasterigrafiikka (opettaja saattaa sanoa pikseligrafiikka) eroaa toisistaan siten, että vektorigrafiikka on skaalattavissa postimerkistä kerrostalon seinälle - kun taas rasterigrafiikka ei. Jos otat 400x400 kokoisen jpg-kuvan netistä ja venytät sen koko näytön kokoiseksi, tulee kuvasta epäselvää muhjua ja ääriviivat katoavat.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/6/6b/Bitmap_VS_SVG.svg/512px-Bitmap_VS_SVG.svg.png) *   

Vektorigrafiikka toimii kun esitettävä asia on yksinkertaisia ja suht teräviä muotoja (esim. logot, nappulat, kuviot yms) kun taas rasterigrafiikkaa joudutaan käyttämään esimerkiksi valokuvissa.

Koska SVG grafiikka perustuu XML-formaattiin, eli tekstiin, sen saa pakkaamalla erittäin pieneksi. Tälle tuskin on kuitenkaan tarvetta sillä SVG-kuvat ovat tyypillisesti rasterikuvia pienempiä.

Eräs erittäin oleellinen seikka verrattuna rasterigrafiikkaan on se että koska SVG on tekstipohjaista, SVG:tä voidaan myös kirjoittaa "käsin" tai koodin avulla. Tämä voi olla hyödyllistä esimerkiksi käyttöliittymäelementtien piirrossa ja interaktiivisissa sovelluksissa.

Tästä on hyvä video:
https://www.youtube.com/watch?v=af4ZQJ14yu8

**By Yug, modifications by 3247 - Unknown, CC BY-SA 2.5, https://commons.wikimedia.org/w/index.php?curid=1183592*

## Inkscape

Inkscape on vapaan lähdekoodin ohjelma vektorigrafiikan tekoon. Se on vapaan lähdekoodin ohjelmaksi yllättävän tehokas verraten esim. Adobe Illustratoriin! Se on ilmaiseksi asennettavissa useille eri alustoille.

Inkscapessa (ja esim. Illustratorissa) hienoa on se, että yhden työkalun opittua toimii samat periaatteet kaikkiin muihinkin työkaluihin. Ehdottomasti hyödyllisin työkalu jota vektorigrafiikan teossa käytetään on Bezier Tool jolla piirretään muotoja joita voidaan muokata jälkeenpäin.

Meidän yhteisessä Inkscape-harkassa käydään käyttöliittymä nopeasti läpi ja lähdetään harjoittelemaan suoraan Bezier Toolin ja Path Editor työkalun käyttöä. Erittäin hyvä tapa on myös muistaa Groupata ja tehdä paljon kopioita työstään!

Alla video jossa käydään läpi Inkscapen perus käyttöliittymäelementit ja pari työkalua:
https://youtu.be/zUIOEXssTSE

Inkscapen huono puoli on, että raa'an SVG-datan ulos saanti on hieman mutkikasta verrattuna Illustratoriin. Meidän on paras käyttää inline-svg:tä webissä, varsinkin jos halutaan tehdä muutoksia dynaamisesti. Täällä on ohjeita siihen: http://tavmjong.free.fr/INKSCAPE/MANUAL/html/Web-Inkscape.html

## Linkkejä itseopiskeluun

- https://www.w3schools.com/graphics/svg_intro.asp
- https://developer.mozilla.org/en-US/docs/Web/SVG
- https://en.wikipedia.org/wiki/Scalable_Vector_Graphics
- http://www.2dgameartguru.com/