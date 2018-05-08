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
  - Palyginkite (pateikite `README` faile lentėles pavidale) kiek **vidutiniškai** laiko užtrunka `std::vector` tipo ir Jūsų `Vector` tipo tuščius vektorius užpildyti: 10000, 100000, 1000000, 10000000 ir 100000000 `int` elementų naudojant `push_back` funkciją:

```cpp
// Pradėti v1 užpildymo laiko matavimą
std::vector<int> v1;
for (int i = 1; i <= 10000; ++i)
  v1.push_back(i);
// Baigti v1 užpildymo laiko matavimą

// Pradėti v2 užpildymo laiko matavimą
Vector<int> v2;
for (int i = 1; i <= 10000; ++i)
  v2.push_back(i);
// Baigti v2 užpildymo laiko matavimą
```

- Eksperimentą pakartokite naudojant kompiliatorių optimizavimo flag'us: o1, o2, o3.  
- Palyginkite kiek kartų įvyksta konteinerių (vektorių) atminties perskirstymai. Perskirstymas įvyksta kai yra patenkinama sąlyga: `capacity() == size()`, t.y. kai nelieka vietos `capacity()`naujiems elementams. 
- Jūsų trečiojo darbo programoje vietoje `std::vector` panaudokite sukurtą `Vector` ir vėl atlikite spartos analizę, t.y. naudojant skirtingus failų dydžius palyginkite kiek laiko užtrunka programa naudojant `std::vector` ir `Vector` realizacijas.