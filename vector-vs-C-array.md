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

```
Pradžioje:    coll = { 1 2 3 },     size() = 3, capacity() = 3
Po resize(5): coll = { 1 2 3 0 0 }, size() = 5, capacity() = 6
Po resize(2): coll = { 1 2 },       size() = 2, capacity() = 6
```