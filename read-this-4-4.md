# Maanantai 4.4.

**Tänään ei kontaktia!**  

Yritän tarkastella loput tehtävät tänään/alkuviikon aikana. Niistä voi päätellä oman arvosanansa. Jos tehtäviä on palautettu  alle 50% niin on mahdollista tehdä rästitehtävät ensi viikon maanantaiksi.

Ensi viikolla tunneille rästitehtävän tehneet ja ne joilla on sanottavaa esim omaan arvosanaansa liittyen. Kurssipalautelomake tulee Asioon ja se pitää olla annettuna ennenkä saa arvosanan kurssista.

## Rästitehtävät

Rästitehtävät palautetaan ensi maanantaiksi Optimaan. Ole valmis kertomaan koodistasi ja perustelemaan ratkaisujasi sillä haastattelen maanantaina jokaisen rästit tehneen. Valmistaudu myös esittelemään aiemmin palautettuja tehtäviä.

Jos tehtävänannossa on epäselkeyttä niin käykää kysymässä minulta tarkennusta D555 tai sähköpostilla.

### Rästi 1

Tee funktio joka ottaa parametreiksi merkkijonon sekä listan numeroita. Funktio etsii listan pienimmän ja listan isoimman luvun ja sen jälkeen:

- Jos merkkijono on "plus" niin se summaa luvut, jos "miinus" niin se laskee erotuksen
- Jos merkkijono on "kertaa" niin se kertaa luvut
- Jos merkkijono on "jako" niin se jakaa luvut
 - Jakolaskusta pitää tulokseksi tulla murtoluku (float)
 - Ohjelmaan pitää tehdä virheenkäsittely siltä varalta että käyttäjä jakaa nollalla.
- Jos annetussa merkkijonossa on kirjoitusvirhe, kysyy ohjelma käyttäjältä että kirjoittiko se varmasti oikein

### Rästi 2

Tee scripti joka lukee tiedoston ja luo uuden tiedoston johon kirjoittaa luetun tiedoston sisällön

- Ohjelma pyytää käyttäjää kirjoittamaan luettavan sekä luotavan tiedoston nimet
- Ohjelmassa on virheenkäsittely sen varalta että luettavaa tiedostoa ei ole olemassa
 - Ohjelma pysäytetään heti jos kyseinen virhe tulee (tarvitset importata tata varten erään paketin)
- Lopuksi ohjelma tulostaa että "tiedosto2.txt on nyt luotu!", tai mikä tahansa uuden tiedoston nimi onkaan

### Rästi 3

Tee luokka nimelta Ostoskori

- Luokassa kuuluu olla muuttujat:
 - asiakas
 - sisalto
 - hinta
- Luokassa kuuluu olla tulostusmetodit jokaiselle muuttujalle, jotka palauttavat muuttujan
- Luokassa kuuluu olla metodi joka ottaa parametriksi tuotteen ja joka lisää sen ostoskorin sisältöön
- Luokassa kuuluu olla metodi laske_alennus joka ottaa parametriksi alennusprosentin ja laskee ja palauttaa uuden alennetun hinnan alennusprosentin mukaan

Taman jalkeen tee uusi olio jolle annat:
- asiakkaan nimen merkkijonona
- ostoskorin sisallon listana
- ostosten hinnan liukulukuna

Testaa lopuksi lisätä tuotteenlisäysmetodilla tuote, aja ostoskorin sisällön tulostusmetodi, sekä alennusmetodi haluamallasi alennusprosentilla