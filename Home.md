# Założenia Projektowe - Inteligentny System Monitorowania Roślin

## 1. Opis Projektu
Projekt ma na celu stworzenie zintegrowanego systemu (aplikacji) do zarządzania uprawą roślin wewnątrz pomieszczeń. System pozwala na monitorowanie kluczowych parametrów życiowych roślin, automatyzację podstawowych procesów pielęgnacyjnych oraz analizę danych historycznych.

## 2. Wymagania Funkcjonalne

### 2.1. Zarządzanie Zasobami
* **Dodawanie jednostek**: Możliwość wprowadzania do systemu nowych roślin wraz z przypisanymi do nich doniczkami.
* **Identyfikacja**: Każda roślina i doniczka powinny posiadać swoje unikalne identyfikatory lub nazwy.

### 2.2. Monitoring i Wizualizacja
* **Parametry czasu rzeczywistego**: Wyświetlanie aktualnych wartości:
    * Temperatury otoczenia.
    * Wilgotności otoczenia.
    * Wilgotności gleby dla każdej rośliny.
* **Interfejs Graficzny (GUI)**: Czytelna prezentacja danych w oknie aplikacji, zapewniająca intuicyjną nawigację.

### 2.3. Sterowanie i Automatyzacja
* **System nawadniania**: Możliwość zainicjowania procesu podlewania rośliny do momentu osiągnięcia zdefiniowanego poziomu wilgotności gleby.
* **Regulacja temperatury**: Funkcja pozwalająca na zmianę temperatury otoczenia (symulacja sterowania termostatem).

### 2.4. Interfejs Programistyczny (API)
* **Obsługa komend**: Możliwość sterowania systemem poprzez wpisywanie komend tekstowych wywołujących określone funkcjonalności (np. `water_plant(id, level)`, `set_temp(value)`).

## 3. Wymagania Techniczne i Przechowywanie Danych (opcjonalne)

### 3.1. Persystencja Stanu
* **Zapis do pliku**: Aktualny stan aplikacji (lista roślin, parametry, ustawienia) musi być przechowywany w zewnętrznym pliku (np. JSON, CSV lub XML).
* **Ciągłość pracy**: Po ponownym uruchomieniu aplikacja powinna wczytać ostatnio zapisany stan.

### 3.2. Analityka i Raportowanie
* **Wykresy czasowe**: Generowanie wykresów prezentujących zmiany parametrów w funkcji czasu:
    * Zmienność wilgotności gleby.
    * Zmienność temperatury otoczenia.
    * Zmienność wilgotności otoczenia.

## 4. Architektura Systemu (Logika)
System powinien być podzielony na warstwę logiki biznesowej (zarządzanie stanem i obliczenia), warstwę dostępu do danych (zapis/odczyt z pliku) oraz warstwę prezentacji (GUI i konsola API).

## 5. UML
[Architektura projektu](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=UML&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%22g9oGTePa5NwYHnE5QiQr%22%3E7ZzbctsqFIafRjPtRT0S6HgZu2naPe3szM50ergjEpaJZeFBOLLz9BssZJ2cVHEkxbGrm8AyYJnvFyxgKRqcLNZXDC1n32iAIw3owVqDHzUADNOB4o%2B0bJQFAD2zhIwEylYYbsgDVsa82IoEOKkU5JRGnCyrRp%2FGMfZ5xYYYo2m12JRG1W9dohA3DDc%2BiprWHyTgs8zqWnph%2F4xJOMu%2F2dDVJwuUF1aGZIYCmpZM8FKDE0Ypz1KL9QRHsvfyfsnqfXrk092NMRzzNhXSq8v18mL6m01Wwed%2FUv1XYKAP9p5mlCnhm7wTxK0vZdLfRCQOMIMaHN%2FSlUgGX28j8YEhDcifh0xa%2F11xUQ4re5IxFUBFmjM633Wk6IJxOiMc3yyRL8ukQkTCNiVRNKERZcIUyb79ECA2f6cBiLeXBiYibUyBDvT3u1b31%2FC2V1bD316yxpTGfH%2F57KqXz3rkHkUr1SPXEZkLy80m4XhB040qgBnH61IvKhJXmC4wZ6KUPiuJxbGzamkhLANYmU214uTPgXp%2BgKvySOk63DVdoBcJRf85SgBtlMAy6gotYr56YsF%2Bum%2BA5G%2FEHrSJqblW8IBiIm5Jn6cE8TlakMOoug2qAOoVqiZ0KlRhb1DheUK9pkGEU4VTYNQZDlcR8u%2BQnD%2FwYjkaCq1huX2xNc%2BT7TcaE04ZicOC5ZZxSqKQ8phqE0vzxv5gTy9w7Z4Qu%2BpmcNBwUprM6Yr5%2BCm9WA1xyHZvVJYyPqMhjVF0WVjHhXykXooyXyldKk3dYc43SlVoxakwzfgi9wrwmvCfsvrIUrlfqjGZ%2FrguZzZ5Jhad97Oc%2BVW0ILNFtW0ur%2Bev2P1O6spXRCzE%2FKkufkQTDEeIk%2Ftqt3cP2DshwM6REgavSdgzTohwGbBxPICtFwJWVa8pEUCKYd6qzeQ69EZ66bKqLWb3qRqpqWZ3Vy8QEjghITlHqiTzNYeKHMq5OXQX11%2F6ctUMu7p8dixzZPWFzz5PfGKtFUZqBS1pbOYMJ9oEamOYSmIkEd76xn%2BIN%2F5sKJfcNMy%2BKDttKO%2Fb1XqTcL%2FEHLMpvkuE%2BYqhKZEcRfrd1fcv7w%2BiaZlNmrVNLyPfi8oXWLA3ms9ZYBV4K3NLIqYVfiG3moUhpnLfU0xFQW7xI5QkxK9Of17dU35ikqtOu6LlTyTKZ9SW81ou2hLYLlwm8RPRplRgKX2f5HGPyjBqXNXuc0Ewa3F%2FbRuMPOg4pulAxzM816y0BU17ZOu2I5St2yaAoHrvmUfUm3Nmd7qOczoXnDW04MBRCM6sCU5h2qu3rqTg6MctBcceWArwKKVgeM4AWuh08d%2BzFowBtGAepRag8j%2F61UKn6%2Feep4ghtGAfpRZMCw6gBdi727mztIXYFpt1FNgMUMXmmE8M543abnVXwNVr5689e4uO2eVQADoeCozSOFDaZstGCbMio4aItl%2BmxoLDRwbjKCTmGNU9hUGcR6tLZcAhlQG885XGMM6k3aU2zGdoo6SE5gTTQht%2FmnrK0jhmMXQ%2BD3R6vG8PSLT2tBtvFmm753sYp9Br4wPmoZirRXThc7mxO5YbsMRH0Vd0i6NrmhBOaCyK3FLO6aJU4CIiofyAy%2FO68sHcnk63I3EL44Dci2Qok99lWM14suFzmsYy%2BDErIX5qqdCeernpltUt9aoHbCYbuuq00m5y7cgH1s9puwve0P8C6wGYA72%2BgLVaZZ3eCd1HGlQjWw9C1%2BYYrhYyYVl9Bba64DxRfk9WMZGHrZ7nvwZR2%2B6LqNfl0sdtLn0GiG85KOSk86O5lz1XZxow%2FmOTbuOGXaBGyiWjPk5WMpXHkg%2F2kDlOb8PmmcaM%2F6fC%2F0ke%2F48Z4it24Gs7zyfq9vbajnumQWO1qCPx85Hs0CLuSLg8%2BE7%2BpTHxH%2Bb9vQ1gV1F7Xm%2BoW4Ue%2FX1XryGVod7VA7WFTH7k172v9Jzzoz%2F6Sk0NDRgLvGeXqUUocLEdVYlieCQUeJu7xoyI3sdMe0F8sPOavpnX5bFRvoB6U9QNszV3MPJOiHyXW%2F9uc%2Bv%2FzZE3niD%2F4bTQO12if9XXProY6p8C326of%2BQcpH5gsS%2BUIigdXw4lnv0HFLb7vHeTeg5o8E7nPdUDRaobsDIzjaD7pxeUuhugYD8DlMgW%2F50kk0rxT17g5f8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

[Algorytm funkcji dodawania kwiatka](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=UML.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20id%3D%22C5RBs43oDa-KdzZeNtuy%22%20name%3D%22Page-1%22%3E5VrRdps4EP0aHrcHg43JY%2B2k3e52s%2Bm6u9k%2BKiBjBZlhhRyMv35HIAwYx9QOdtLTntNTaRCSmHvvzEiuYU%2BX64%2BCxIs%2FwKfcsEx%2FbdjXhmUNhmMb%2F1GWTFssyywsgWC%2BtlWGGdtQbSyHrZhPk8ZACcAli5tGD6KIerJhI0JA2hw2B95cNSYBbRlmHuFt6z3z5aKwuta4sv9KWbAoVx44V8WTJSkH6y9JFsSHtGaybwx7KgBk0Vqup5Qr75V%2Buf%2BU3fPPofPxty%2FJf%2BTvye9fb%2F%2F5pZjswzGvbD9B0Ej2O7VVTE39lhM71tLjElgJjx4Yp%2BmTyKwERMAq8qnalGnYk4VccmwOsPlIpcw0gchKAppAyAUEEBH%2BGSDW4%2BYQST1soPo08t8romD%2FgYMXFqYPjHO9Bvb0eBd7iRQQbrmgJtgCqwZz8kD5hHhhkG90ChwEPoogomoqdNRMf0u1uZvKiotJkf2rJns3KrvfthvBzvW60ct0T0uDiIBqv6feX1fRF%2Bdu5MU0mj7A8ClclH5%2FInyl%2FbllImqYwpLipDhAUE4ke2qiSrSWgu247at3wBBvy9TC35K%2BlP3YbE5RbFS%2FVbEOG7VtVKaci0fw0j6ShvvopaBNF0zSWUxyjqYY4pqUq1MJXTEJOEkSDUgHT1o4XINPUhIxiuYwZUSGBFvv7z7pkVRIuq7B0cZsUYtDQ%2B3vtIpZgxKTchaniZFrPo9yA59jwRj2GCQOkfonChJrJmsxAnvf9DKqXUUI1cmMWrg4X2CxXhJYNAOtAwzciTPlEJjPE9oIIZ2xyBrtLFPwqxWLuie6umxQc1%2Bqo59GH23O7vfLi7KhZoX5zsY%2Fr8BjezenPsPjE%2Bi3V%2BF9hvGDcNR42g11k8l7ubqH0zXGdzL3OwOg3Xdl9aKcO%2BgjNly4AprJFMSGFiUQ7iALAQsi%2Bqh6EDFvE7JL1UJDu4di6FCtcgIu6LxYNfFVwjnlEAiyRD%2FGVDDcGxW7z%2B6qB50wsjUt4%2FNgHzZ%2FhshbDU1A5CoKV3mdSlhep56AinM8KoM%2BStRD1cuPhsot2aTqlJAa05HhWiSJSP30cBlUbPNcqDg9ZpxDMftNJpxLH9GdXXH1V80e8v0JkutQTTN%2F9ZaQqjM5qG3jaT3Klo1omOLfCFL1eJW%2FCfXkhbu9kCBHw7Mlrz7v%2B%2FauMH7Diuy%2BXOv9du1FaI2PxOa542GH3tq1gu9tMqmvsmJMefg1xtQ2JrZSCMQyWxIe0UAJJd0ISOTqUtJoBbn%2BpGGfWxrujyyN8ZtShnuyMnByFie0WxVNz7e%2B%2FitdYoWIqUPkGUWCp%2FIMtvGDHI57mjwIbAWqlbIAZASqxruaGNOh4aI3zQ2jy9POQ%2B4e3ZhN3djujm527xr6083o3Lp5rWuF8%2F6O47xOleheuEq81D1Gy5v3WQr6VFUksjlWed4jK2o%2FTnKx1opCX2Uz8GNIGfXxDVX4pURILVuP5YLjNSXnptNVfEL2G%2B9eWPenYuf8EZUkcfEDf34s3ofZze31Sa602660m560zNFhGXyHJ7Fb%2Fdhf6KP6PxP2zf8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)