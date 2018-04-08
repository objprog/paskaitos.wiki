# Naujų duomenų tipų kūrimas

# Turinys

- [Naujos git repozicijos kūrimas senosios pagrindu](#nauja-git-repozicija)
- [Užduoties formuluotė](#formuluote)

<a name="nauja-git-repozicija"/>

## Naujos git repozicijos kūrimas senosios pagrindu


1. Nusikloninate (__clone__) Jūsų pačių antrojo darbo repoziciją __su pilna git istorija__ į PC:                                         
   - `git clone https://github.com/USERNAME/FIRST-REPOSITORY.git`
   - Nusikopijuojate katalogą (folder'į) kuriame buvo atliekamas antrasis darbas su Git repozicija į naują katalogą. 
2. Susikuriate [github.com](github.com) trečiąjam darbui skirtą __naują tuščią__ repoziciją, pavadinkime fiktyviai: `https://github.com/USERNAME/SECOND-REPOSITORY`
3. Susiejate __1-ąjame žingsnyje__ nusiklonintą/nusikopijuotą 2-ojo darbo repoziciją su __2-ąjame žingsnyje__ susikurta nauja repozicija, t.y. pakeičiame github adresą į naują repoziciją:                                  `git remote set-url origin https://github.com/USERNAME/SECOND-REPOSITORY.git`

Išsamiau dėl 3-ojo žingsnio galite paskaityti: https://help.github.com/articles/changing-a-remote-s-url/

<a name="formuluote"/>

## Užduoties formuluotė

Patobulinkite 2-ojo darbo realizaciją, t.y.:

1. Vietoj `Studentas` (`StudentoInfo`) ar dar kaip Jūsų pavadintos `struct`ūros, naudokite class'ę. Klasės panaudojimo tikslas išvengti bent kelių akivaizdžių problemų/nepatogumų, kurias turėjo Jūsų ankstesnės realizacijos:
   - Ankstesnėje realizacijoje susikūrus `Studentas` tipo objektą, buvo __būtina nuskaityti duomenis (iš failo/terminalo) į šį objektą__. Priešingu atveju, jo naudojimas reikštų neapibrėžtumus (undefined behaviour) ar programos neveikimą.
   - Nuskaičius duomenis iš failo, bent jau dalis jų neturėtų keistis (būti modifikuojamos), kaip pvz. studento Vardas, Pavardė, ar namų darbų rezultatai. Deja, bet Jūsų naudotos struct'ūros to negarantuodavo!
   - Interfeisas visų funkcijų skirtų darbui su `Studentas` tipo objektais greičiausiai yra išsibarstęs per kelis header failus, o tas nėra patogu nei Jums, nei tuo labiau tiems, kas norėtų naudotis Jūsų realizacija.
