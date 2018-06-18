# Vartotojų sukurti tipai 

## Turinys

- [Užduoties formuluotė (ir motyvacija)](#formuluote)
- [Reikalavimai versijai (v0.1)](#reik-versijai-0.1)
- [Reikalavimai versijai (v0.2)](#reik-versijai-0.2)
- [Reikalavimai versijai (v1.0)](#reik-versijai-1.0)
- [Reikalavimai versijai (v2.0)](#reik-versijai-2.0)

<a name="formuluote"/>

## Užduoties formuluotė (ir motyvacija)

Patobulinkite 2-ojo darbo realizaciją, t.y.:

Vietoj `Studentas` (`StudentoInfo`) ar dar kaip Jūsų pavadintos `struct`ūros:

```cpp
struct Studentas {
    std::string vardas;
    std::string pavarde;
    double egzaminas;
    std::vector<double> nd;
};
```

atsižvelgdami į Jūsų pačių atliktą antrąją užduotį sukurkite `Studentas` (`StudentoInfo`) `class`'ę, kurios header `Studentas.h` (ar `Studentas.hpp`) failas atrodytų pvz. :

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
  inline std::string vardas() const { return vardas_; }    // get'eriai, inline
  inline std::string pavarde() const { return pavarde_; }  // get'eriai, inline
  double galBalas(double (*) (vector<double>) = mediana) const;  // get'eriai
  std::istream& readStudent(std::istream&);  // set'eriai
};

bool compare(const Studentas&, const Studentas&);
bool comparePagalPavarde(const Studentas&, const Studentas&);
bool comparePagalEgza(const Studentas&, const Studentas&);

```

Tuomet `Studentas.cpp` failas:

```cpp
#include "Studentas.h"

// konstruktoriaus realizacija
Studentas::Studentas(std::istream& is) { 
  // kreipiasi į Studentas::readStudent;
  readStudent(is);  
}

// Studentas::galBalas realizacija
double Studentas::galBalas(double (*) (vector<double>) = mediana) const {
  // ...
}

// Studentas::readStudent realizacija
std::istream& Studentas::readStudent(std::istream&) {
  // Member funkcijos realizacija paremta ankstesniojo 2-ojo darbo funkcija: 
  // std::istream& readStudent(std::istream&, Studentas&)
}

// Ne Studentas member funkcija, bet dirba su Studentas objektais, todėl realizacija čia
bool compare(const Studentas&, const Studentas&) {
  // realizacija 
}

/* Realizacija likusių (member) funkcijų
 .
 .
 .
*/
```

__Motyvacija viso šito:__

Klasės panaudojimo tikslas yra išvengti bent kelių akivaizdžių problemų/nepatogumų, kurias turėjo Jūsų ankstesnės realizacijos:
   - Ankstesnėje realizacijoje susikūrus `Studentas` tipo objektą, buvo __būtina nuskaityti duomenis (iš failo/terminalo) į šį objektą__. Priešingu atveju, jo naudojimas reikštų neapibrėžtumus (undefined behaviour) ar programos neveikimą.
   - Nuskaičius duomenis iš failo, bent jau dalis jų neturėtų keistis (būti modifikuojamos), kaip pvz. studento Vardas, Pavardė, ar namų darbų rezultatai. Deja, bet Jūsų naudotos struct'ūros to negarantuodavo!
   - Interfeisas visų funkcijų skirtų darbui su `Studentas` tipo objektais greičiausiai yra išsibarstęs per kelis header failus, o tas nėra patogu nei Jums, nei tuo labiau tiems, kas norėtų naudotis Jūsų realizacija.

<a name="reik-versijai-0.1"/>

## Reikalavimai versijai (v0.1) (__Terminas__: 2018-04-24)

1. Realizuokite programą (`develop` branch'e) pagal aprašymą viršuje, bei palyginkite abiejų Jūsų programų: naudojančios `struct` iš ankstesniojo darbos ir naudojančios `class` tipo Studentus iš dabartinės realizacijos spartą (veikimo laiką) priklausomai nuo failo dydžio. Gautus rezultatus aprašykite `README.md` faile.
2. Atlikite eksperimentinę analizę priklausomai nuo kompiliatoriaus optimizavimo lygio, nurodomo per flag'us: `O1, O2, O3` ir papildykite `README.md` failą gautais rezultatais su optimizavimo flag'ais.
3. Galutinę versiją įliekite (__merge__) į `master` branch'ą ir push'inkite į GitHub'ą abu branchus: `master` ir `develop`.
4. Padarykite `v0.1` releasą pagal ankstesnių darbo reikalavimus. 

<a name="reik-versijai-0.2"/>

## Reikalavimai versijai (v0.2) (__Terminas__: 2018-05-08)

5. Realizuokite visus logiškus (ir tik juos!) operatorius Jūsų `Studentas` klasei. Nebūtinai visi realizuoti operatoriai turi būti panaudoti Jūsų programoje - juk Jūs kuriate/kursite programas ne tik sau, todėl įvertinkite ko gali prireikti ateities vartotojams!
6. Sukurkite dokumentaciją panaudojant [Doxygen](http://www.stack.nl/~dimitri/doxygen/). Įkelkite dokumentaciją (kaip atskirą `doxygen` katalogą) į repoziciją.
7. Jeigu atliekant [2-ojo darbo 14-ą užduotį](https://github.com/objprog/praktika/wiki/2-oji-u%C5%BEduotis#reik-versijai-0.5) nenaudojote `std::partition` ar `std::stable_partition` tuomet Jūsų turimą studentų dalijimo į dvi grupes realizaciją __būtina__ patobulinti.

<a name="reik-versijai-1.0"/>

## Reikalavimai versijai (v1.0) (__Terminas__: 2018-05-31)

8. Realizuokite **Unit Testus** naudodami Jums labiausiai patinkantį [C++ Unit testų framework'ą](https://github.com/objprog/praktika/wiki/Unit-testing). Užtenka pademonstruoti, kad supratote, kam jie reikalingi, t.y. užtenka kelių testų.
9. Galutinėje versijoje turi būti pateikta:
   - Tvarkinga github repozicija, kurioje būtų tik Jūsų kurti (source) failai, t.y. jokių naudojamo IDE "šiukšlių".
   - README.md faile aprašyti visi releasai, bei pakomentuoti gauti rezultatai.
   - Parengta naudojimosi instrukcija, t.y. pagrindiniai žingsniai aprašyti tame pačiame README.md faile.
   - Parengta įdiegimo instrukcija, t.y. paruoštas make Makefile (Unix OS atveju) arba cmake CMakeLists.txt (bet kokiai OS).

<a name="reik-versijai-2.0"/>

## Reikalavimai versijai (v2.0) : Egzamino užduotys

10. Vietoje Jūsų turimos vienos `Studentas` (ar kažkaip kitaip pavadintos) klasės sukurkite dvi: __bazinę__ klasę, skirtą bendrai aprašyti _žmogų_ ir tuomet iš jos išvestinę (__derived__) klasę - `Studentas`.
11. Padarykite, kad žmogui skirta klasė __bazinė__ klasė būtų abstrakčioji klasė, t.y. nebūtų galima sukurti žmogaus tipo objektų, o tik objektus gautus iš jos išvestinių klasių.

