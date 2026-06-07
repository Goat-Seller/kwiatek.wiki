# Logika aplikacji

## 1. Architektura Systemu i Pamięci

System opiera się na architekturze wielowarstwowej, separującej model danych od interfejsu.

1. **Backend (Biblioteka Statyczna `.lib`):** Kompilowany niezależnie moduł zawierający strukturę grafu obiektów, logikę biznesową oraz mechanizmy persystencji.
2. **Frontend CLI (`main.cpp`):** Warstwa widoku i kontrolera zdarzeń. Posiada bezpośredni dostęp tylko do wyeksponowanego API klasy `BazaRoslin`.

### Paradygmat Relacyjny w RAM
Zamiast duplikować informacje, system działa jako sieć powiązanych wskaźników (Pointers). Tworzy to kierunkowy graf w pamięci operacyjnej. Kiedy roślina jest przenoszona między pokojami, system nie kopiuje całego obiektu (co zajęłoby cykle procesora i pamięć), a jedynie przepina adres szesnastkowy (np. `0x00A1B2C3`) z wektora jednego pokoju do wektora innego pokoju.

---

## 2. Szczegółowa Dokumentacja Klas i Konstruktorów

### 2.1. Klasa `TGatunek`
Reprezentuje niezmienny katalog parametrów fizjologicznych. Jest to obiekt typu *Read-Only* – po utworzeniu w pamięci, jego stan nie ma prawa ulec modyfikacji.

**Zarządzanie Pamięcią i Inicjalizacja:**
```cpp
class TGatunek {
private:
    std::string nazwaGatunku;
    double minWilgotnosc;
    double docelowaTemperatura;
// ...
};

TGatunek::TGatunek(const std::string& nazwa, double minWilg, double temp) 
    : nazwaGatunku(nazwa), minWilgotnosc(minWilg), docelowaTemperatura(temp) {}
```

### 2.2. Klasa `TDoniczka`
Reprezentuje fizyczne urządzenie, jego stan sensoryczny i logikę aktywacji (nawadnianie). Posiada mechanizm śledzenia własnego cyklu życia.

**Wstrzykiwanie Zależności i Rejestr:**
```cpp
std::vector<TDoniczka*> TDoniczka::rejestrDoniczek; // Pamięć współdzielona klasy

TDoniczka::TDoniczka(const std::string& nazwa, const TGatunek* wzorzecGatunku)
    : nazwaDoniczki(nazwa), roslinka(wzorzecGatunku), aktualnaWilgotnosc(0.0) {
    aktualizujWilgotnosc();
    rejestrDoniczek.push_back(this);
}
```
* Obiekt nie tworzy "swojego" gatunku. Otrzymuje twardy wskaźnik (`const TGatunek*`) na już istniejący w stercie obiekt. 
* Użycie `this`: Instancja natychmiast po narodzinach dopisuje swój adres do globalnego, statycznego rejestru. Pozwala to pokojom na jej zlokalizowanie z dowolnego miejsca w programie po samej nazwie (kluczu).

**Destruktor – Ochrona przed "Wiszącymi Wskaźnikami":**
```cpp
TDoniczka::~TDoniczka() {
    for (auto it = rejestrDoniczek.begin(); it != rejestrDoniczek.end(); ++it) {
        if (*it == this) {
            rejestrDoniczek.erase(it);
            break;
        }
    }
}
```
Zanim obszar pamięci zajmowany przez doniczkę zostanie zwolniony, instancja iteruje przez rejestr globalny i usuwa swój adres. Gdyby tego nie zrobiła, pokoje mogłyby próbować odwołać się do usuniętej pamięci.

**Logika Sensoryczna i Czasowa:**
Funkcja `aktualizujWilgotnosc()` nie używa przestarzałego `rand()`, lecz sprzętowego standardu C++11 `<random>`,co skutkuje uzyskaniem równomiernie rozłożonych wartości zmiennoprzecinkowe, symulujące szum przetwornika ADC w mikrokontrolerze. Do obsługi stempli czasowych przy podlewaniu zastosowano `localtime_s`.

### 2.3. Klasa `TPomieszczenie`
Zarządza wektorem wskaźników na doniczki (złożoność przestrzenna jest minimalna, gdyż przechowuje tylko zbiór 64-bitowych adresów pamięci, a nie całe obiekty).

**Inżynierski Algorytm Termostatu (`regulujTermostat`):**
Funkcja rozwiązuje problem optymalizacji wielokryterialnej. Jeśli w pokoju znajduje się roślina stepowa (wymaga 28°C) i leśna (wymaga 20°C), termostat minimalizuje globalny błąd średniokwadratowy. Oblicza średnią arytmetyczną wymagań dla n-obiektów.

```cpp
double wyliczonaTemp = sumaTemp / liczbaRoslin;
temperaturaPomieszczenia = std::round(wyliczonaTemp * 10.0) / 10.0; // Wymuszenie precyzji sterownika
```

**Mechanizm Aktywnego Routingu (Wariant B - Konflikt):**
Jeśli matematyczny kompromis zabija jednostkę (obliczono, że uchyb, czyli |T_pokoju - T_wymagana| > 5.0), obiekt typu `TPomieszczenie` przyjmuje referencję do wszystkich stref w budynku (`const std::vector<TPomieszczenie*>&`). Następnie wykonuje skanowanie i wyszukuje środowisko minimalizujące funkcję kosztu dla tej specyficznej rośliny, generując zalecenie logistyczne dla operatora.

### 2.4. Klasa `BazaRoslin`
Centralny sterownik systemu. Agreguje wskaźniki wszystkich instancji w programie i kontroluje cykl ich życia (Lifecycle).

**Zarządzanie Cyklem Życia:**
W C++ obiekty tworzone słowem `new` muszą być ręcznie zniszczone słowem `delete`, w przeciwnym razie dochodzi do wycieku pamięci. `BazaRoslin` bierze na siebie pełną odpowiedzialność za sprzątanie pamięci w systemie.
```cpp
BazaRoslin::~BazaRoslin() {
    for (auto p : listaPomieszczen) delete p;
    for (auto d : listaDoniczek) delete d;
    for (auto g : bazaGatunkow) delete g;
}
```

**Kaskadowe Usuwanie Węzłów (`usunDoniczkeZSystemu`):**
Aby bezpiecznie usunąć obiekt, system nie może użyć po prostu `delete`. Zaimplementowano usuwanie kaskadowe:
1. Wyszukanie wskaźnika w pokojach i wyrejestrowanie stamtąd.
2. Zwolnienie alokowanej pamięci doniczki (`delete`).
3. Usunięcie wskaźnika z głównego rejestru bazy.
4. Wywołanie `zapiszDoPliku()`, aby natychmiast uaktualnić strukturę JSON.

**Formatowanie JSON (`nlohmann`):**
Biblioteka pozwala na płynną transformację drzewa wskaźników na format dokumentowy. Przy zapisie do pliku `baza_relacyjna.json`, fizyczne adresy pamięci są konwertowane na ciągi znaków (klucze obce w bazie relacyjnej). Przy starcie programu proces ten jest odwracany – system tworzy obiekty `new` i dynamicznie paruje je ze sobą w pamięci.

---

## 3. Zabezpieczenia Interfejsu (CLI)

Plik `main.cpp` odpowiada za interakcję w konsoli. Został przygotowany jako interfejs odporny na usterki.

### Ochrona Strumienia Wejścia (`std::cin`)
Pętle walidacyjne zapobiegają błędom tzw. "brudnych wejść" (np. wpisaniu `tekst` zamiast `24.5`).
```cpp
while (!(std::cin >> tempD)) {
    std::cout << "Wartosc podajemy jako liczbe! -> ";
    std::cin.clear(); // 1. Zresetowanie flagi failbit w strumieniu
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // 2. Opróżnienie bufora wejściowego aż do znaku nowej linii
}
```

### Precyzja Wyświetlania
Aby zniwelować błędy zmiennoprzecinkowe typowe dla architektury procesorów x86/ARM (np. wypisywanie `24.0000001` zamiast `24.0`), zastosowano bibliotekę `<iomanip>`. 
Instrukcja `std::fixed << std::setprecision(1)` narzuca strumieniowi ściśle określony bufor formatowania. Modyfikator `std::defaultfloat` pełni następnie funkcję zabezpieczenia, przywracając domyślny tryb konsoli, aby to sztuczne formatowanie nie wpłynęło na inne części programu.