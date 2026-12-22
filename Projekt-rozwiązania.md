## Backend – architektura i konfiguracja (Z-1)

### 1. Wykorzystane technologie

Backend aplikacji noclegPlus został zaimplementowany w języku Python
z wykorzystaniem frameworka FastAPI. Komunikacja pomiędzy frontendem
a backendem odbywa się za pomocą interfejsu REST API z wykorzystaniem
protokołu HTTP i formatu danych JSON.

| Technologia | Wersja wykorzystana w Z-1 | Zastosowanie |
|---|---|---|
| Python | 3.12.10 | Język programowania backendu |
| FastAPI | 0.141.1 | Tworzenie i obsługa API |
| SQLModel | 0.0.51 | Definiowanie modeli i obsługa bazy danych |
| SQLAlchemy | 2.1.10 | Komunikacja z relacyjną bazą danych |
| SQLite | 3.49.1 | Przechowywanie danych |
| Uvicorn | 0.52.1 | Serwer aplikacji |
| Ruff | 0.17.8 | Kontrola jakości i formatowanie kodu |

### 2. Architektura rozwiązania

Aplikacja wykorzystuje architekturę klient-serwer z podziałem
na warstwę prezentacji, warstwę logiki aplikacji oraz warstwę danych.

- Warstwa prezentacji – frontend odpowiedzialny za interakcję z użytkownikiem.
- Warstwa logiki aplikacji – backend odpowiedzialny za obsługę żądań HTTP,
  walidację danych oraz realizację logiki biznesowej.
- Warstwa danych – baza SQLite odpowiedzialna za przechowywanie danych.

#### Schemat komunikacji

```mermaid
flowchart TD
    A["Użytkownik"] --> B["Frontend – React + Vite"]
    B -->|Żądanie HTTP| C["Backend – FastAPI + Uvicorn"]
    C --> D["SQLModel / SQLAlchemy"]
    D -->|Zapytanie SQL| E[("SQLite")]
    E -->|Dane| D
    D --> C
    C -->|Odpowiedź JSON| B
```

### 3. Struktura katalogów backendu

```text
backend/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── database.py
│   ├── models/
│   │   └── __init__.py
│   ├── routers/
│   │   ├── __init__.py
│   │   └── health.py
│   └── templates/
│       └── .gitkeep
├── tests/
│   └── .gitkeep
├── .gitignore
├── requirements.txt
└── README.md
```

| Katalog lub plik | Przeznaczenie |
|---|---|
| `app/` | Główny kod aplikacji backendowej |
| `app/main.py` | Inicjalizacja FastAPI, konfiguracja CORS i rejestracja routerów |
| `app/database.py` | Konfiguracja bazy danych i zarządzanie sesjami |
| `app/models/` | Modele tabel bazy danych |
| `app/routers/` | Endpointy obsługujące żądania HTTP |
| `app/routers/health.py` | Sprawdzanie działania API i połączenia z bazą |
| `app/templates/` | Szablony wiadomości e-mail |
| `tests/` | Testy automatyczne backendu |
| `__init__.py` | Inicjalizacja pakietów Pythona |
| `.gitkeep` | Zachowanie pustych katalogów w repozytorium |
| `.gitignore` | Reguły pomijania plików przez Git |
| `requirements.txt` | Lista wymaganych bibliotek |
| `README.md` | Instrukcja instalacji i uruchomienia backendu |

### 4. Konfiguracja bazy danych

Aplikacja wykorzystuje relacyjną bazę danych SQLite.
Obsługa bazy danych realizowana jest za pomocą biblioteki SQLModel
oraz SQLAlchemy.

Plik bazy danych jest tworzony automatycznie podczas uruchamiania
aplikacji w lokalizacji `backend/noclegplus.db`.

Konfiguracja znajduje się w pliku `backend/app/database.py`.

| Element | Funkcja |
|---|---|
| `DB_PATH` | Określenie lokalizacji pliku bazy danych |
| `engine` | Zarządzanie połączeniami z bazą danych |
| `enable_foreign_keys()` | Włączenie kontroli kluczy obcych |
| `init_db()` | Tworzenie brakujących tabel na podstawie modeli |
| `get_session()` | Udostępnianie sesji na czas obsługi żądania |

Dla każdego nowego połączenia z bazą danych wykonywane jest
polecenie `PRAGMA foreign_keys = ON`, które włącza kontrolę
integralności referencyjnej.

Każde żądanie wymagające dostępu do bazy danych może korzystać
z osobnej sesji, która zostaje automatycznie zamknięta
po zakończeniu jej wykorzystywania.

Lokalny plik bazy danych jest pomijany przez Git.

Modele obiektów noclegowych, pokoi oraz diagram ERD zostaną
uzupełnione w ramach zadania Z-3 (#26).

### 5. Konfiguracja CORS

W celu umożliwienia komunikacji pomiędzy frontendem a backendem
skonfigurowano mechanizm CORS (Cross-Origin Resource Sharing).

| Parametr | Wartość |
|---|---|
| Dozwolone źródło | `http://localhost:5173` |
| Adres backendu | `http://localhost:8000` |
| Dozwolone metody HTTP | GET, POST, PUT, PATCH, DELETE, OPTIONS |
| Dodatkowe dozwolone nagłówki | Content-Type, Authorization |

Konfiguracja znajduje się w pliku `backend/app/main.py`
i wykorzystuje mechanizm CORSMiddleware.

### 6. Interfejs API

#### GET /health

Endpoint umożliwia sprawdzenie działania aplikacji backendowej
oraz połączenia z bazą danych SQLite.

| Parametr | Wartość |
|---|---|
| Metoda HTTP | GET |
| Endpoint | `/health` |
| Parametry wejściowe | Brak |
| Wymagane uwierzytelnienie | Nie |
| Kod poprawnej odpowiedzi | 200 OK |
| Format odpowiedzi | JSON |

Endpoint wykonuje zapytanie `SELECT 1` w celu sprawdzenia
możliwości komunikacji z bazą danych.

Przykładowa poprawna odpowiedź:

```json
{
    "status": "ok",
    "database": "ok"
}
```

### 7. Dokumentacja API

FastAPI automatycznie generuje dokumentację interfejsu API
na podstawie zdefiniowanych endpointów.

| Adres lokalny | Przeznaczenie |
|---|---|
| http://localhost:8000/docs | Interaktywna dokumentacja Swagger UI |
| http://localhost:8000/redoc | Dokumentacja ReDoc |
| http://localhost:8000/openapi.json | Specyfikacja OpenAPI |

### 8. Weryfikacja działania

W ramach zadania Z-1 przeprowadzono lokalną weryfikację
działania backendu.

| Sprawdzenie | Wynik |
|---|---|
| Uruchomienie serwera Uvicorn | Poprawny |
| Dostępność dokumentacji Swagger | HTTP 200 OK |
| Działanie endpointu GET /health | HTTP 200 OK |
| Połączenie z SQLite | Poprawny |
| Kontrola kluczy obcych | Włączona |
| CORS OPTIONS dla localhost:5173 | HTTP 200 OK |
| CORS GET dla localhost:5173 | HTTP 200 OK |
| CORS OPTIONS dla localhost:5174 | HTTP 400 Bad Request – zgodnie z oczekiwaniami |
| Kontrola jakości kodu Ruff | Poprawny |
| Formatowanie kodu Ruff | Poprawny |


Szczegółowa instrukcja instalacji oraz uruchomienia aplikacji
znajduje się w pliku `backend/README.md`.