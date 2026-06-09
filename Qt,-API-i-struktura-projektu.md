# Architektura integracji warstwy logicznej (C++) z GUI (Qt/QML)

## Topologia warstw i przepływ sterowania (Flow aplikacji)

System jest podzielony na dwa główne komponenty.

###  Backend: Abstrakcja Logiki (Czysty C++)
Klasy takie jak `TDoniczka` i `TGatunek` operują wyłącznie w domenie standardowej biblioteki C++ (`<string>`, wektory). Hermetyzuje ona stan obiektu oraz logikę proceduralną.
Backend jest niezależny od pozostałych części kodu więc może być kompilowany osobno jako biblioteka statyczna.

### Frontend: Warstwa Interfesju graficznego (QML)
Pliki `.qml` oraz wrapper-y, które odpowiednio deklarują interfejs graficzny oraz łączą i tłumaczą Funkcje logiki C++ na metody Qt. 

---
## Główne pliki startowe

### Main.cpp - Uruchamia silnik Qt, nadaje domyślny styl aplikacji oraz inicializuje globalny obiekt `SystemController`, dzięki któremu Qt ma dostęp do backendu.

### main.qml - Główna rama aplikacji. Działa jako router przełączający się miedzy widokami aplikacji.

### qml.qrc - Plik zasobów. Załącza pliki qml bezpośrednio do pliku wykonawczego.

## Pliki widoków i inne komponenty
W aplikacji znajdziemy 3 pliki widoków:

### MainHubView.qml - Ekran główny z dynamicznie wygenerowaną siatką pokoi.

### RoomDetailView.qml - Widok doniczek wpokoju.

### SpeciesManagementView - Widok zarządzania gatunkami.

### RoomTile.qml i DoniczkaTile.qml - Mniejsze powtarzalne elementy aplikacji

#### Pliki qml odpowiadają za tworzenie szablony i definiowanie wartsty wizualnej naszego projketu, troche jak kod css.

## Warsta łączenia

### SystemController.h - Główny węzeł komunikacyjny. Jedyny stały punkt dostępu QML do logiki napisanejh w backendzie. Wystawia listy poprzez Q_PROPERTY i nasłuchuje komend wywoływanych z GUI przez Q_INVOKABLE.

### PomieszczenieWrapper.h i DoniczkaWrapper.h - Tłumaczy funkcje napisane w C++ na klasy natywne Qt dba o poprawny przekszdałcanie danych w obie strony

##  Mechanizm obustronnej komunikacji

### Przepływ QML -> C++ (Wyzwalanie akcji)
1. Użytkownik inicjuje interakcję z komponentem UI (np. kliknięcie `Button` powoduje wywołanie zdarzenia `onClicked`).
2. Silnik QML asynchronicznie wywołuje metodę oznaczoną jako `Q_INVOKABLE`: `DoniczkaController.podlej()`.
3. W ciele tej metody we Wrapperze, następuje wywołanie funkcji czystego C++ na wskaźniku: `m_doniczka->Podlewanie()`.

### Przepływ C++ -> QML (Propagacja stanu)
1. Metoda natywna modyfikuje zmienne wewnątrz klasy `TDoniczka`.
2. Natychmiast po wykonaniu logiki C++, Wrapper emituje sygnał Qt: `emit wilgotnoscChanged();`.
3. Silnik QML, nasłuchujący tego sygnału ze względu na powiązanie typu *property binding*, automatycznie odpytuje metodę `getWilgotnosc()` (zdefiniowaną w `Q_PROPERTY`) i odświeża wyrenderowane węzły graficzne (np. uaktualnia element `Text`).
