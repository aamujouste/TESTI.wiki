# Järjestelmädokumenttien luominen
### Tämä on testi, älä naura
Järjestelmädokumenttien tarkoitus on kertoa toiselle ammattilaiselle, miten järjestelmiä voidaan tarvittaessa asentaa uudelleen. Se ei ole yksityiskohtainen asennusohje: oletetaan, että ammattilainen osaa perusasiat. Tärkeää on kertoa oletusasetuksista poikkeavat asetukset.

![image](https://github.com/aamujouste/TESTI/assets/142008834/64f9fe18-21a2-4879-bbe0-882249d6ba3e)

Joskus on tarpeen tehdä yksityiskohtaisia käyttöohjeita, joissa kaikki työvaiheet kuvataan. Niissä voi käyttää kuvaruutukaappauksia. Niiden huono puoli on kuitenkin se, ettei niiden perusteella voi tehdä hakuja laajasta dokumentista.

| Asetus | Arvo |
|---|---|
RAM | 4 GB
FDD | 60 GB
CPU Core | 4

```powershell
$Tiedosto = "C:\Users\ADM\Documents\newusers.csv
$UudetKäyttäjät = Get-ADUser -filter *
```