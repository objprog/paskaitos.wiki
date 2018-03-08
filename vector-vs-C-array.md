# vector vs C-array

__Tikslas__: efektyviau naudoti `STL` konteinerius: `std::vector`, `std::array` ir `std::string` tradicinių C-array darbų kontekste.

## Dinaminė atmintis su new ir delete

 - Naudodami `new`, prisiimate šias atsakomybes:
 	- Vėliau atlaisvinsite išskirtą atmintį (su `delete`) arba įvyks išteklių švaistymas.
 	- Teisinga `delete` forma yra naudojama. Jeigu buvo išskirta vietos vienam objektui - `delete`, o jeigu grupei (masyvui) -  `delete []`. 
- Neteisingos `delete` formos naudojimas lems neapibrėžtą (__undefined__) rezultatą.
- Būti tikriems, kad `delete` naudojamas __tik vieną kartą__. Jei panaudosite daugiau nei vieną kartą, rezultatas bus neapibrėžtas.

Todėl, kai tik ruošiatės dinamiškai išskirti atmintį (`new T [...]`), (beveik) visuomet reiktų rinktis vektorių (`vector`) ar eilutę (`string`).

## Automatinis STL konteinerių augimas

Vienas iš nuostabiausių dalykų apie STL konteinerius yra tai, kad jie automatiškai auga iki jų maksimalaus dydžio `max_size()`:

```cpp
#include <iostream>
#include <vector>
int main() {
    std::vector<int> v;
    std::cout << "Maksimalus 'vector' dydis: " << v.max_size() << "\n";
}
```
Output'as:
```
Maksimalus 'vector' dydis: 4611686018427387903
```

### Konteinerių automatinis augimas apima:

1. Naujo atminties bloko, kuris yra nuo 1.5 iki 2 kartų didesnis už ankstesnį, išskyrimas.
2. Visų elementų iš senosios atminties talpyklos kopijavimas į naują atmintį (talpyklą).
3. Senoje atmintyje esančių elementų sunaikinimas.
4. Senos atminties atlaisvinimas.

Šie 4 žingsniai (allocation, copying, deallocation, ir destruction) yra __"brangūs"__. Dar daugiau, kiekvieną kartą, kai šie veiksmai įvyksta, visi iteratoriai (`iterator`), rodyklės (`pointer`) ir nuorodos (`reference`) į vektorių (ar eilutę) tampa neteisingi! Būtina žinoti strategijas, kaip to išvengti.

## Keturios STL konteinerių funkcijos

### size() funkcija

`size()` nurodo, kiek elementų yra konteineryje, tačiau nenurodo, kiek atminties išskirta jiems.

```cpp
#include <vector>
#include <iostream>
int main() { 
    std::vector<int> vi {1, 3, 5, 7, 9};
    std::cout << "vi turi " << vi.size() << " elementus.\n";
}
```
Output'as:
```
Rezultatas:
vi turi 5 elementus.
```

### capacity() funkcija

`capacity()` nurodo, konteinerio talpą, t.y., kiek elementų telpa išskirtame atminties bloke.
- Norit gauti, kiek laisvos atminties turi vektorius/eilutė, reikia:  `capacity()` - `size()`.
- Jei `capacity()` == `size()`, konteineryje nėra tuščios vietos ir kitas įterpimas (`push_back()`, `insert()`) reikalaus atminties perskirstymo.

```cpp
#include <vector>
#include <iostream>
int main() { 
    std::vector<int> vi {1, 3, 5, 7, 9};
    std::cout << "vi talpa yra " << vi.capacity() << " elementai.\n";
    vi.push_back(11);
    std::cout << "vi talpa po push_back() yra " << vi.capacity() << " elementai.\n";
}
```
Output'as:
```
vi talpa yra 5 elementai.
vi talpa po push_back() yra 10 elementai
```

### resize() funkcija

 `resize(Container::size_type n)` konteinerio dydis tampa _n_ elementų, t.y., `size() = n`.
 - Jei _n_ mažesnis negu dabartinis konteinerio dydis, __pabaigos elementai bus sunaikinti__.
 - Jei _n_ didesnis nei dabartinis dydis, nauji elementai bus įtraukti į konteinerio pabaigą.
 - Jei _n_ didesnis už talpą, __atminties perskirstymas įvyks__ prieš įtraukiant elementus.

Kad būtų patogiau, susikuriame pagalbinį header failas: `mano_funkcijos.h`:

```cpp
#ifndef MANO_FUNKCIJOS_H
#define MANO_FUNKCIJOS_H

#include <iostream>
#include <vector>
using std::cout; using std::endl; using std::vector;
// Atspausdinti konteinerio (coll) elementus
void printElements(const vector<int>& coll) {
	cout << "coll = { ";
 	for (const auto& elem : coll) {
 		cout << elem << " ";
 	}
 	cout << "}\n";
}
// Atspausdinti konteinerio statistika
void printStats(const vector<int>& coll) {
	cout << "size() = " 	 << coll.size()     << " \n";
	cout << "capacity() = " << coll.capacity() << " \n"; 
} 
#endif
```
Tuomet:
```cpp
#include "mano_funkcijos.h"
int main() {
    std::vector<int> c = {1, 2, 3};
    printElements(c);
    printStats(c);
    c.resize(5);
    std::cout << "Po resize() iki 5: \n";
    printElements(c);
    printStats(c);
    c.resize(2);
    std::cout << "Po resize() iki 2: \n";
    printElements(c);
    printStats(c);
}
```
Outuput'as:
```
Pradžioje:    coll = { 1 2 3 },     size() = 3, capacity() = 3
Po resize(5): coll = { 1 2 3 0 0 }, size() = 5, capacity() = 6
Po resize(2): coll = { 1 2 },       size() = 2, capacity() = 6
```

### reserve() funkcija

`reserve(Container::size_type n)` padidina konteinerio talpą iki _n_, kai `n > capacity()`.
 - Jei `n < capacity()`, `vector` tai ignoruoja, bet `string` gali sumažinti talpą iki `max{size(), n}`, tačiau paties `string` dydis nesikeičia.
 - `reserve()` niekada nekeičia elementų konteineryje skaičiaus (`size()`).

```cpp
#include "mano_funkcijos.h"
int main() {
    std::vector<int> c = {1, 2, 3};
    printElements(c);
    printStats(c);
    c.reserve(5);
    std::cout << "Po reserve() iki 5: \n";
    printElements(c);
    printStats(c);
    c.reserve(2);
    std::cout << "Po reserve() iki 2: \n";
    printElements(c);
    printStats(c);
}
```
Output'as:
```
Pradžioje:     coll = { 1 2 3 }, size() = 3, capacity() = 3
Po reserve(5): coll = { 1 2 3 }, size() = 3, capacity() = 5
Po reserve(2): coll = { 1 2 3 }, size() = 3, capacity() = 5
```

#### Svarbus skirtumas tarp resize() ir reserve()

- `resize()` - inicializuoja vektoriaus elementus:

```cpp
std::vector vi;
vi.resize(4);
vi[0] = 10; // Viskas OK
```
- `reserve()` - išskiria vietos, be inicializavimo:

```cpp
std::vector vi;
vi.reserve(4);
vi[0] = 10; // Undefined rezultatas
```

### reserve() - sparta!

- Reikia visada naudoti `reserve()` kai elementų skaičius žinomas iš anksto. Neefektyvu:

```cpp
vector<int> v;
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
```

Nes jei `capacity()` auga dvigubai: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024 - tai šio ciklo metu atmintis perskirstoma 11 kartų! 

Tačiau naudojant `reserve()`:

```cpp
vector<int> v;
v.reserve(1000);
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
```

__atminties perskirstymas neatliekamas ne karto!__

Jei iš anksto nežinome elementų skaičiaus, rezervuojame "_pakankamai daug_" talpos: 

```cpp
vector<int> v;
v.reserve(2000);
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
printStats(v);
```
Output'as:
```
size() = 1000
capacity() = 2000
```

Kai visi elementai buvo įtraukti, atlaisviname perteklių su `shrink_to_fit()`:

```cpp
vector<int> v;
v.reserve(2000);
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
v.shrink_to_fit();  // Nuo C++11
printStats(v);
```

Output'as:
```
size() = 1000
capacity() = 1000
```

Norint pasiekti analogišką rezultatą `C++03/C++98` priemonėmis, galime panaudoti `swap()` triuką:

```cpp
vector<int> v;
v.reserve(2000);
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
vector<int>(v.begin(), v.end()).swap(v);  // C++03 `versija` shrink_to_fit
printStats(v);
```

Output'as:
```
size() = 1000
capacity() = 1000
```

### C++ konteinerių naudojimas funkcijose parašytoje naudojant C API

 - Kai `vector<int> v;` tai `v[0]` - nulinio elemento nuoroda (__reference__), o `&v[0]` - rodyklė (__pointer__) į tą elementą. 
 - Vektoriaus elementai saugomi vientisame atminties bloke (kaip ir masyvo), todėl norint perduoti vektorių į `C API` funkciją, pvz.:

 ```cpp
 void oldFunc(const int* pInt, size_t nEl);
 ```


 - Į ją kreipiamės tokiu būdu:

```cpp
oldFunc(&v[0], v.size());
```

 - Vienintelė problema jei __v__ tuščias (`v.size()` = 0). Tuomet `&v[0]` yra rodyklę į tai kas neegzistuoja! - neapibrėžtas (__undefined__) rezultatas. Tokiu atveju reiktų:

```cpp
if (!v.empty()) { oldFunc(&v[0], v.size()); }
```


 - Tačiau šis būdas netinka vietoj `vector` naudojant `string`, nes:
   - nėra garantijos, kad `string` elementai yra saugomi vientisame atminties bloke.
    - nėra garantijos, kad `string` užsibaigia `null` ('\0') simboliu.
 - Todėl `.c_str()` grąžina `const char*` tipo rodyklę, kuri rodo į C-stiliaus eilutę.

Todėl jei C stiliaus kontekste:

```cpp
std::string s = "Tekstas";
void oldFunc(const char* pString);
```

Tuomet į `oldFunc()` `string` turinį perduodame:

```cpp
oldFunc(s.c_str());
```

Tai veikia, nei jei `string` yra nulinio dydžio!


Dar kartą pažiūrėkime į deklaracijas:

```cpp
void oldFunc(const int *pInt, size_t nEl);
void oldFunc(const char *pString);
```

- Abiem atvejais perduodamos rodyklės į `const` rodykles. Tokiu atveju vektoriaus ar eilutės duomenys bus tik skaitomi - tai yra saugu!.

__Kas nutiktų jei leistume modifikuoti__?