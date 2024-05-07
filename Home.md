# Käyttöjärjestelmä

Käyttöjärjestelmäksi on otettu kaksi vaihtoehtoa:

Käyttöjärjestelmä A on 64-bittinen Windows 10 Enterprise 22H2 (`"I:\ms\KJ\EN\SW_DVD9_Win_Pro_10_22H2_64BIT_English_Pro_Ent_EDU_N_MLF_X23-20019.ISO"`).
I-asema on verkkojako `//10.66.0.162/image`.

Käyttöjärjestelmä B on 64-bittinen Windows 11 Enterprise 23H2 (`"I:\ms\KJ\EN\SW_DVD9_Win_Pro_11_23H2_64BIT_English_Pro_Ent_EDU_N_MLF_X23-59562.ISO"`).

# USB-asennusmedian valmistaminen

Käyttöjärjestelmä asennetaan USB-laitteelta ja se saadaan käynnistäväksi laitteeksi erillisellä ohjelmalla. Vaihtoehtoina ovat esimerkiksi: 
* Windows Media Creation tool, https://www.microsoft.com/fi-fi/software-download/windows10 
* Rufus, https://rufus.ie/fi/ 
* Balena Etcher, https://etcher.balena.io/ 

Oppilaitoksen koneissa käynnistäminen USB-laitteelta on estetty BIOS-asetuksissa. Asennuksen mahdollistamiseksi on muutettava käynnistysasetuksia. 

Lenovo ThinkCentre M270 -koneessa BIOS-asetuksiin päästään seuraavasti:
* Kun kone käynnistyy paina `F1`-näppäintä.

HP Elite Desk 800 F4 TWR -koneessa BIOS-asetuksia voi muuttaa seuraavalla tavalla:
* Kun kone käynnistyy paina `F10`-näppäintä.

Käynnistysjärjestyksen avulla määritellään, miltä laitteelta tietokone käynnistyy. Oletuksena on yleensä käynnistys kiintolevyltä ja sen jälkeen verkosta saatavalla käynnistystiedostolla. USB-laitteelta ja DVD-asemalta käynnistys on yleensä tietoturvasyistä estetty. Jos kiintolevy on tyhjä, voidaan käyttää järjestystä kiintolevy - USB-laite - verkkokortti. Jos kiintolevyllä on ennestään käyttöjärjestelmä, USB-laite pitää määritellä ensimmäiseksi käynnistyslaitteeksi:

![Käynnistysjärjestys drawio](https://github.com/ElinaSa/A251Workstation/assets/156064412/45bab037-afc4-4115-9700-f70d4e4d6e0f)
