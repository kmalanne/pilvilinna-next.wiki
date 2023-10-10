# Contentful ja sivun hallinta

Contentful on sisällönhallintajärjestelmä, jolla voi hallita sivun sisältöä (tekstejä, kuvia yms.).

## Yleisnäkymä

Tilin luomisen ja sisäänkirjautumisen jälkeen näkymä on seuraavanlainen:

<img width="1675" alt="Screenshot 2023-10-10 at 7 19 19" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/8d7af34c-2a1e-4dc8-a5a4-92d9afab59cd">

1. Content listaa kaiken sisällön esimääritettyjä sisältötyyppejä (content type) hyödyntäen. Jos haluaa muokata näitä tyyppejä sisällyttäen uusia tietokenttiä yms. sivuille, ne on tehtävä lisäkehityksellä koodin puolella. Olemassa olevat mahdollistavat sivujen nykyisten sisältöjen muokkaamisen.

2. Nämä sivut edustavat nettisivujen neljää pääsivua ja niillä näkyvää sisältöä. Tyyppejä **Home**, **Assortment**, **Ordering** ja **Contact** ei tule lisätä enempää kuin jo näkyvät.

3. **Service item** on etusivulla näkyvän valikoiman yksittäinen elementti, joita voi olla yksi tai useampi. Näitä voi tarvittaessa lisätä uusia kohdan 6. valikon avulla ja ne näkyvät dynaamisesti sivulla tai muokata olemassa olevia.

4. **Product** on valikoimasivulla näkyvä yksittäinen tuotejoukko, jolla hinta ja selitejoita voi olla yksi tai useampi. Näitä voi tarvittaessa lisätä uusia kohdan 6. valikon avulla ja ne näkyvät dynaamisesti sivulla tai muokata olemassa olevia.

5. **Testimonial item** on etusivulla näkyvät asiakaspalautteet, joita voi olla yksi tai useampi. Näitä voi tarvittaessa lisätä uusia kohdan 6. valikon avulla ja ne näkyvät dynaamisesti sivulla tai muokata olemassa olevia.

6. **Add entry* valikon avulla voidaan lisätä uusia tietueita
<img width="221" alt="Screenshot 2023-10-10 at 7 08 30" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/24d657fc-218b-48a5-b83d-d793e09031db">

## Muokkaaminen

Helpoiten sivujen muokkaus käy kohdan 2. sivujen kautta. Näin pystyy hallinnoimaan koko sivun datasisältöä ja yksittäisten elementtien lisääminen ja poistaminen käy näppärästi sitä kautta.

Esimerkiksi **Home** avaamalla saadaan näkyviin sen koko sisältö:

<img width="1673" alt="Screenshot 2023-10-10 at 7 32 30" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/df4e9eb7-c5ae-40a9-bbf1-87de5a1bbe92">
<img width="1674" alt="Screenshot 2023-10-10 at 7 32 45" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/b4ff649c-8f0b-486f-b9d6-1a0825ffefe0">

Täällä jokaista tietuetta voidaan muokata ja/tai lisätä/poistaa. Tekstikentät ovat s
ellaisenaan muokattavia suoraan pääsivulta. Kuvien muokkausta varten, kuvaa on klikattava, jolloin saadaan siihen liittyvä editointinäkymä auki

<img width="1608" alt="Screenshot 2023-10-10 at 7 35 06" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/965654d9-3a93-479e-93b2-68d6d1eef30c">

Jos kuvan haluaa vaihtaa, se täytyy ensin poistaa, sitten valita uusi kuva tilalle ja lisätä sille oikeat selitteet jne.

Muita tietotyyppejä muokatessa esim. **Service item** voidaan niitä joko muokata klikkaamalla olemassaoleva auki tai lisätä valikosta kokonaan uusi tai olemassa oleva, jos sellaisen oli lisännyt Content-näkymässä ylävalikon kautta.

<img width="592" alt="Screenshot 2023-10-10 at 7 34 15" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/d95d8980-da16-4013-bb33-862ac268f539">

Klikkaus avaa kyseisen tyypin muokkausnäkymän, joka toimii samalla tavalla.
<img width="1613" alt="Screenshot 2023-10-10 at 7 35 34" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/537ea133-59d0-4106-a0c7-8907067499bf">

Kun tarvittavat muokkaukset tietueille, oli sitten yksittäinen tietue tai koko sivu, on tehty, ne voidaan julkaista painamalla yläoikealla vihreää painiketta "Publish changes". Tämä käynnistää sivujen uudelleen generoinnin ja jonkun ajan kuluttua muutokset näkyvät julkaistuna varsinaisilla sivuilla.

**HUOM!**
_Esikatselu-toiminnallisuutta ei ole vielä tehty. Tulee kun sellaisen jaksan toteuttaa._

## Kuvien hallinta

Jos ja kun eri sivujen kuvia halutaan muokata tai lisätä uusia, sitä varten kuvatiedostot tarvitsee lisätä Media-näkymän kautta.

<img width="1669" alt="Screenshot 2023-10-10 at 7 47 29" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/de698ecd-5d4a-410c-b07f-9a0364f02391">

**Add asset** kautta kuvia voidaan lisätä yksi tai useampi kerrallaan.

<img width="169" alt="Screenshot 2023-10-10 at 7 47 37" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/73730a62-9c70-4d0e-aa40-c17db8136399">

<img width="1669" alt="Screenshot 2023-10-10 at 7 54 35" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/047281e0-5814-42fd-a9d9-db66de149159">

Vaikka kuvien optimointia tapahtuu automaattisesti, olisi hyvä kuitenkin lisätä .jpg/.jpeg -kuvia, koska ne on useammin tiedostokooltaan pienempiä ja näin ollen parempia näytettäväksi nettisivuilla.

**Service item** ja **Banner** -tyyppisten kuvien olisi parhaan skaalauksen saavuttamiseksi hyvä noudattaa about samoja kuvasuhteita kuin olemassa olevat kuvat.

<img width="577" alt="Screenshot 2023-10-10 at 7 53 34" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/440d32d1-7821-4ef5-b8f8-e1cafb22f040">
<img width="586" alt="Screenshot 2023-10-10 at 7 53 29" src="https://github.com/kmalanne/pilvilinna-next/assets/16552478/5ee84aec-57d1-4bf6-a4b4-4e112f78caf1">

Muilla kuvilla koolla ei ole juurikaan väliä. Kokeilemalla selviää.

Kuvien lisäämisen jälkeen sama kuin muulla sisällöllä eli "Publish changes".