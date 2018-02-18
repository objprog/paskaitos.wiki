# 1-oji praktinė užduotis: įrėmintas pasisveikinimas

## Užduoties formuluotė

Programa turi nuskaityti vartotojo **vardą** (pvz. Remigijus) ir **atspausdinti** _įrėmintą pasisveikinimą_:

```console
***********************
*                     *
* Sveikas, Remigijus! *
*                     *
***********************
```

# Reikalavimai versijai `(v0.1)`

 - __Pirmoje eilutėje__ prasideda _rėmelis_, kuris yra seka * simbolių, ir kurio plotis priklauso nuo vartotojo vardo, pasisveikinimo "Sveikas, ", tarpo ir * simbolių pradžioje ir pabaigoje.
 - __Antroji eilutė__ prasideda ir baigiasi * simboliu, o vidus užpildytas reikiamu skaičiumi tarpo simbolių.
 - __Trečioji eilutė__ susideda iš *, tarpo, pasisveikinimo, tarpo ir *.
 - __Kervirta ir penkta__ eilutės bus analogiškos __antrąjai__ ir __pirmąjąi__.

---

## Reikalavimai versijoms `(v0.2)` ir `(v1.0)`

 - `(v0.2)` Modifikuokite programą (`v0.1`) taip, kad jeigu vartotojas yra moteris, tuomet vietoj __"Sveikas, "__ rašytų __"Sveika, "__.

 - `(v1.0)` Modifikuokite programą taip, kad nereiktų kiekvienos eilutės saugoti atskirame kintamajame, t.y., tik pasisveikinimo tekstas tūri būti saugomas jam skirtame kintamajame.

---

## Realizacijos pavyzdys `(v0.1)`

```cpp
#include <iostream>
#include <string>
int main() {
  std::cout << "Koks Jūsų vardas: ";
  std::string vardas;
  std::cin >> vardas;  
  const std::string sveikinimas = "Sveikas, " + vardas + "!";
  const std::string tarpai(sveikinimas.size(), ' ');
  const std::string antra = "* " + tarpai + " *";
  const std::string pirma(antra.size(), '*');
  std::cout << std::endl;
  std::cout << pirma << std::endl;
  std::cout << antra << std::endl;
  std::cout << "* " << sveikinimas << " *" << std::endl;
  std::cout << antra << std::endl;  // Ketvirta sutampa su antra
  std::cout << pirma << std::endl;  // Penkta sutampa su pirma
  return 0;
}
```
---

## Komentarai

- Daugelis `C++` priemonių, pvz., įvesties ir išvesties valdymas (__input-output__), yra standartinės bibliotekos (__standard library__), o ne pagrindinės kalbos (__core language__) dalis
- Šis skirtumas yra svarbus, nes pagrindinė kalba yra visada prieinama, tačiau turime paprašyti (naudojant `#include`) standartinės bibliotekos dalių, kurias norite naudoti:

```cpp
    #include <iostream>
    #include <string>
```

 - `<iostream>` pavadinimas `#include` direktyvoje kreipiasi į standartinės bibliotekos antraštę (__standard header__).

 - Pirmasis reiškinys, esantis pagrindinėje `main()` funkcijoje: 

```cpp
    std::cout << "Koks Jūsų vardas: ";
```

 - Šis reiškinys naudoja standartinės bibliotekos išvesties operatorių `<<`, tam kad parašyti __"Koks Jūsų vardas: "__ į standartinę išvestį. 
 - `std::` kintamojo vardo pradžioje pažymi, kad naudojamas vardas (`cout`) yra deklaruotas `iostream` header’yje, vardų srityje (__namespace__), pavadintoje `std`.
 - Galiausiai `std::cout` reiškia standartinį išvesties srautą. Tai `C++` realizacija, kurios pagalba išvedame informaciją į išorinį šaltinį (pvz. monitorių).

__Kaip manote: koks yra kintamojo `std::cout` tipas?__

---

## Realizacijos pavyzdys (`v0.2`)

Vienintelis skirtumas palyginus su `v0.1` yra vietoj reiškinio:

```cpp
    const std::string sveikinimas = "Sveikas, " + vardas + "!";
```

turime reiškinį, kuris atpažįsta lytį pagal paskutinę raidę:

```cpp
    std::string sveikinimas;
    if (vardas.back() == 's') {  // .back() nuo C++11
      sveikinimas = "Sveikas, " + vardas + "!";
    } else {
      sveikinimas = "Sveika, " + vardas + "!";
    }
```

---

## Realizacijos pavyzdys (`v1.0`)
