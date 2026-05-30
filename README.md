# 🌦️ Aplikacja Pogodowa (5-dniowa prognoza)

Prosta aplikacja frontendowa wyświetlająca prognozę pogody na najbliższe 5 dni dla wybranego miasta i kraju. 

Projekt powstał z użyciem czystego kodu (Vanilla JS) bez zewnętrznych frameworków.

## ✨ Funkcje
- Pobieranie danych pogodowych w czasie rzeczywistym z OpenWeatherMap API.
- Filtrowanie prognozy dla konkretnej godziny (12:00).
- Autorska animacja CSS: płynne pojawianie się kart po kolei oraz animowany pasek postępu.
- Podstawowa obsługa błędów sieciowych i niepoprawnych danych wejściowych.

## 🛠️ Technologie
- HTML5
- CSS3 (Flexbox, @keyframes, @property do animacji zmiennych)
- JavaScript (Async/Await, Fetch API, manipulacja DOM)

## 🚀 Jak uruchomić projekt lokalnie

1. Sklonuj repozytorium lub pobierz plik HTML.
2. Zarejestruj się na stronie [OpenWeatherMap](https://openweathermap.org) i wygeneruj darmowy klucz API.
3. Otwórz plik z kodem, znajdź zmienną `key` i wklej tam swój klucz:
   ```javascript
   const key = "TWÓJ_KLUCZ_API";
   ```
4. Uruchom plik w dowolnej przeglądarce.
