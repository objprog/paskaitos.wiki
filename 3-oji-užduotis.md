# Vartotojų sukurti tipai (Preliminarus terminas: 2018-04-17) 

## Turinys

- [Naujos git repozicijos kūrimas senosios pagrindu](#nauja-git-repozicija)
- [Užduoties formuluotė (ir motyvacija)](#formuluote)

<a name="nauja-git-repozicija"/>

## Naujos git repozicijos kūrimas senosios pagrindu


1. Nusikloninate (__clone__) Jūsų pačių antrojo darbo repoziciją __su pilna git istorija__ į PC:                                         
   - `git clone https://github.com/USERNAME/FIRST-REPOSITORY.git`
   - Nusikopijuojate katalogą (folder'į) kuriame buvo atliekamas antrasis darbas su Git repozicija į naują katalogą. 
2. Susikuriate [github.com](github.com) trečiąjam darbui skirtą __naują tuščią__ repoziciją: `https://github.com/USERNAME/SECOND-REPOSITORY`
3. Susiejate __1-ąjame žingsnyje__ nusiklonintą/nusikopijuotą 2-ojo darbo repoziciją su __2-ąjame žingsnyje__ susikurta nauja repozicija, t.y. pakeičiame github adresą į naują repoziciją:                                  `git remote set-url origin https://github.com/USERNAME/SECOND-REPOSITORY.git`

Išsamiau dėl 3-ojo žingsnio galite paskaityti: https://help.github.com/articles/changing-a-remote-s-url/

<a name="formuluote"/>

## Užduoties formuluotė (ir motyvacija)

Patobulinkite 2-ojo darbo realizaciją, t.y.:

1. Vietoj `Studentas` (`StudentoInfo`) ar dar kaip Jūsų pavadintos `struct`ūros:

```cpp
struct Studentas {
    std::string vardas;
    std::string pavarde;
    double egzaminas;
    std::vector<double> nd;
};
```

atsižvelgdami į Jūsų pačių atliktą antrą užduotį susikurkite `Studentas` (`StudentoInfo`) `class`'ę, kurios header `Studentas.h` failas atrodytų pvz. :

```cpp
// Reikia includinti visas priklausomybes: <iostream>, <string>, <vector>, "mediana.h"
class Studentas {
// realizacija
private:
  std::string vardas_;
  std::string pavarde_;
  double egzaminas_;
  std::vector<double> nd_;
// interfeisas
public:
  Studentas() : egzaminas_(0) { }  // default konstruktorius
  Studentas(std::istream& is);
  std::string vardas() const { return vardas_; }  // get'eriai, inline
  std::string pavarde() const { return pavarde_; }  // get'eriai, inline
  double galBalas(double (*) (vector<double>) = mediana) const;  // get'eriai
  std::istream& readStudent(std::istream&);  // set'eriai
};

bool compare(const Studentas&, const Studentas&);
bool comparePagalPavarde(const Studentas&, const Studentas&);
bool comparePagalEgza(const Studentas&, const Studentas&);

```

Tuomet `Studentas.cpp`:

```cpp
Studentas::Studentas(std::istream& is) { 
  readStudent(is); 
}
std::istream& Studentas::readStudent(std::istream&) {
  // Realizacija ...
}
.
.
.
```


### Motyvacija

Klasės panaudojimo tikslas yra išvengti bent kelių akivaizdžių problemų/nepatogumų, kurias turėjo Jūsų ankstesnės realizacijos:
   - Ankstesnėje realizacijoje susikūrus `Studentas` tipo objektą, buvo __būtina nuskaityti duomenis (iš failo/terminalo) į šį objektą__. Priešingu atveju, jo naudojimas reikštų neapibrėžtumus (undefined behaviour) ar programos neveikimą.
   - Nuskaičius duomenis iš failo, bent jau dalis jų neturėtų keistis (būti modifikuojamos), kaip pvz. studento Vardas, Pavardė, ar namų darbų rezultatai. Deja, bet Jūsų naudotos struct'ūros to negarantuodavo!
   - Interfeisas visų funkcijų skirtų darbui su `Studentas` tipo objektais greičiausiai yra išsibarstęs per kelis header failus, o tas nėra patogu nei Jums, nei tuo labiau tiems, kas norėtų naudotis Jūsų realizacija.
