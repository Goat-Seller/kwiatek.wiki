# 🌿 Logika aplikacji i Architektura Systemu IoT (C++ Backend)
## 1. Architektura Systemu

Projekt opiera się na architekturze modularnej, zapewniającej ścisłą separację logiki biznesowej od warstwy prezentacji. Dzieli się na trzy główne komponenty:

* **backend (Biblioteka Statyczna `.lib`):** Hermetyczne serce systemu. Zarządza w pełni relacyjnym modelem danych w pamięci operacyjnej (RAM), mechanizmami persystencji (JSON), symulacją odczytów środowiskowych oraz algorytmami sterowania klimatem.
* **kwiatek / CLI (Aplikacja Konsolowa):** Moduł sterujący. Obsługuje pętlę zdarzeń, walidację strumieni wejścia/wyjścia oraz formatuje dane z czujników. Komunikuje się wyłącznie z API backendu.
* **frontend (Projekt Qt):** Okienkowy interfejs graficzny (GUI) pozwalający na wizualizację stanu systemu i zarządzanie nim bez użycia konsoli (moduł rozwijany równolegle).

### Paradygmat Relacyjny w RAM
Zamiast duplikować informacje, system działa jako sieć powiązanych wskaźników. Kiedy roślina jest przypisywana do pokoju, system nie kopiuje całego obiektu, a jedynie przepina jego adres z pamięci (np. `0x00A1B2C3`) do wektora odpowiedniego pokoju. Gwarantuje to absolutną spójność danych i znikome zużycie zasobów.

---

## 2. Szczegółowa Dokumentacja Klas i Konstruktorów

### 2.1. Klasa `TGatunek`
Reprezentuje niezmienny katalog parametrów fizjologicznych. Jest to obiekt typu *Read-Only* – po utworzeniu w pamięci, jego stan nie ma prawa ulec modyfikacji.

**Deklaracja i Inicjalizacja Konstruktora:**
```cpp
class TGatunek {
private:
    std::string nazwaGatunku;
    double minWilgotnosc;
    double docelowaTemperatura;
public:
    TGatunek(const std::string& nazwa, double minWilg, double temp);
    // ...
};

TGatunek::TGatunek(const std::string& nazwa, double minWilg, double temp) 
    : nazwaGatunku(nazwa), minWilgotnosc(minWilg), docelowaTemperatura(temp) {}
```
* **Stała referencja:** Zmienna `nazwa` przekazywana jest jako `const std::string&`, co chroni przed kosztownym kopiowaniem łańcuchów znaków w pamięci RAM.
* **Lista inicjalizacyjna:** Przypisanie wartości po dwukropku to najszybszy sposób alokacji w C++ – zmienne otrzymują swoje wartości fizycznie w momencie tworzenia obiektu, przed wejściem do ciała konstruktora.

### 2.2. Klasa `TDoniczka`
Reprezentuje fizyczne urządzenie, jego stan sensoryczny i logikę aktywacji. Posiada mechanizm śledzenia własnego cyklu życia.

**Deklaracja, Wstrzykiwanie Zależności i Rejestr:**
```cpp
class TDoniczka {
private:
    std::string nazwaDoniczki;
    const TGatunek* roslinka;
    double aktualnaWilgotnosc;
    static std::vector<TDoniczka*> rejestrDoniczek;
public:
    TDoniczka(const std::string& nazwa, const TGatunek* wzorzecGatunku);
    ~TDoniczka();
    // ...
};

TDoniczka::TDoniczka(const std::string& nazwa, const TGatunek* wzorzecGatunku)
    : nazwaDoniczki(nazwa), roslinka(wzorzecGatunku), aktualnaWilgotnosc(0.0) {
    aktualizujWilgotnosc();
    rejestrDoniczek.push_back(this);
}
```
* Obiekt nie tworzy własnej kopii danych gatunku. Otrzymuje twardy wskaźnik (`const TGatunek*`) na już istniejący w stercie wzorzec. 
* Użycie `this`: Instancja natychmiast po narodzinach dopisuje swój adres pamięci do globalnego, statycznego rejestru. Pozwala to na zlokalizowanie jej z dowolnego miejsca w programie.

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
Zanim obszar pamięci zajmowany przez doniczkę zostanie trwale zwolniony (`delete`), instancja iteruje przez rejestr globalny i usuwa swój wpis.

### 2.3. Klasa `TPomieszczenie`
Zarządza wektorem wskaźników na przypisane doniczki. Reprezentuje fizyczną strefę grzewczą budynku.

**Deklaracja i Inicjalizacja Konstruktora:**
```cpp
class TPomieszczenie {
private:
    std::string nazwaPomieszczenia;
    std::vector<TDoniczka*> doniczki;
    double temperaturaPomieszczenia;
public:
    TPomieszczenie(const std::string& nazwa, double tempPoczatkowa);
    // ...
};

TPomieszczenie::TPomieszczenie(const std::string& nazwa, double tempPoczatkowa)
    : nazwaPomieszczenia(nazwa), temperaturaPomieszczenia(tempPoczatkowa) {}
```
* **Optymalizacja wejścia:** Nazwa pokoju przekazywana jest bezpiecznie przez stałą referencję (`const std::string&`). 
* **Zarządzanie wektorem:** Konstruktor wykorzystuje listę inicjalizacyjną do przypisania nazwy i temperatury. Wektor wskaźników `doniczki` nie musi być jawnie inicjalizowany – kompilator automatycznie tworzy dla niego pustą, 64-bitową strukturę w pamięci, gotową do szybkiego przyjmowania adresów obiektów.

## 3. Najważniejsze Funkcje Systemu: Termostat i Podlewanie

### 3.1. Logika Nawadniania (`TDoniczka::Podlewanie`)
Funkcja symuluje pracę elektrozaworu nawadniającego. 

**Zasada działania:**
1. **Walidacja wskaźnika:** Funkcja upewnia się, że do doniczki przypisano żywy obiekt gatunku (`if (!roslinka) return false;`).
2. **Kontrola uchybu:** System generuje symulowane odczyty szumu z czujników ADC (przy pomocy sprzętowego generatora `std::mt19937`). Odczytana wilgotność jest porównywana z minimalną wilgotnością wymaganą przez `TGatunek`.
3. **Aktywacja i stempel czasowy:** Jeżeli system wykryje suszę, aktualizuje wilgotność do poziomu optymalnego. Następnie wykorzystuje bezpieczną funkcję wątkową `localtime_s`, aby pobrać dokładny czas systemowy. Czas ten jest formatowany (np. `YYYY-MM-DD HH:MM:SS`) i zapisywany w historii operacji węzła.

### 3.2. Algorytm Optymalizacji Klimatu (`TPomieszczenie::regulujTermostat`)
Funkcja będąca mózgiem układu HVAC. Rozwiązuje problem konfliktu , gdy w jednym pomieszczeniu znajduje się roślina np. stepowa i leśna.

**Zasada działania:**
1. **Wyznaczenie kompromisu:** Termostat iteruje przez wszystkie obiekty w pokoju i minimalizuje globalny błąd średniokwadratowy poprzez wyliczenie średniej arytmetycznej. 
2. **Ochrona Krytyczna:** Po ustaleniu kompromisu system przeprowadza pętlę weryfikacyjną. Bada uchyb bezwzględny dla każdej rośliny (`|T_pokoju - T_wymagana|`). Jeśli kompromis zagraża którejkolwiek jednostce (odchylenie > 5.0 °C), algorytm ogłasza konflikt logistyczny.
3. **Poszukiwanie alternatywy:** Funkcja skanuje parametry klimatyczne innych stref w budynku. Wyszukuje lokalizację o najmniejszym błędzie regulacji dla poszkodowanego organizmu i automatycznie generuje rekomendację relokacji.