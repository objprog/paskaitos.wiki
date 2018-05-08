# Vector (aka `std::vector`) kūrimas

## Turinys

- [Užduoties formuluotė](#formuluote)
- [Eksperimentinis tyrimas](#tyrimas)

<a name="formuluote"/>

## Užduoties formuluotė

Realizuokite pilnavertę alternatyvą [std::vector](http://en.cppreference.com/w/cpp/container/vector) konteineriui.

<a name="tyrimas"/>

## Eksperimentinis tyrimas

- Atlikite efektyvumo/spartos analizę: originalusis `std::vector` vs Jūsų `Vector`. 
  - Palyginkite (pateikite `README` faile lentėles pavidale) kiek laiko užtrunka `std::vector` tipo ir Jūsų `Vector` tipo tuščius vektorius užpildyti: 10000, 100000, 1000000, 10000000 ir 100000000 `int` elementų naudojant `push_back` funkciją:

```cpp
// Pradėti v1 užpildymo laiko matavimą
std::vector<int> v1;
for (int i = 1; i <= 10000; ++i)
  v1.push_back(i);
// Baigti v1 užpildymo laiko matavimą

// Pradėti v2 užpildymo laiko matavimą
Vector<int> v2;
std::vector<int> v1;
for (int i = 1; i <= 10000; ++i)
  v2.push_back(i);
// Baigti v2 užpildymo laiko matavimą
```

  - Palyginkite kiek kartų įvyksta konteinerių atminties perskirstymo, kuris įvyksta kai `capacity() == size()`.
- Jūsų trečiojo darbo programoje vietoje `std::vector` panaudokite sukurtą `Vector` ir vėl atlikite spartos analizę.