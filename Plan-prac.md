# Plan prac – noclegPlus (Projekt C)

Dokument opisuje harmonogram sprintów, podział ról w zespole, zasady pracy z backlogiem oraz zakres wersji pierwszej (MVP) aplikacji **noclegPlus** realizowanej w ramach przedmiotu *Projekt Zespołowy* (Vistula 2026).

* **Tablica projektu (GitHub Projects):** [IT PDW Projekt C - Nocleg+](https://github.com/orgs/weballin-inc/projects/5)
* **Repozytorium:** [weballin-inc/noclegPlus](https://github.com/weballin-inc/noclegPlus)
* **Stack technologiczny:** Backend – Python, FastAPI, SQLite + SQLModel (`/docs` Swagger) | Frontend – React + Vite + Mantine

---

## 1. Zespół i podział ról

| Osoba | Konto GitHub | Rola wiodąca | Rola zapasowa | Obszar w backlogu |
|---|---|---|---|---|
| Gerard Kalinowski | `@Tsuyoshi6322` | Koordynator Projektu | Przedstawiciel Klienta | Odbiór biznesowy historyjek |
| Wiktor Janusik | `@wiktor00505` | Analityk i projektant rozwiązania | Programista backendu | Model danych, wymagania, wsparcie weryfikacji |
| Mateusz Boruch | `@Asain13` | DevOps / Integracja | Tester manualny | CI/CD, środowisko, weryfikacja kryteriów akceptacji |
| Michał Sadłowski | `@MagicOnioNn` | Tester automatyczny | Tester manualny | Testy `pytest`, testy regresyjne, weryfikacja KA |
| Jakub Majewski | `@QMajto` | Programista backendu | Tester automatyczny | Backend (FastAPI / SQLModel) |
| Daniel Kruk | `@Verenda` | Programista backendu | Analityk i projektant | Backend (FastAPI / SQLModel) |
| Radosław Banach | `@radek923329` | Programista frontendu | Analityk i projektant | Frontend (React / Vite) |
| Jakub Baranowski | `@Maliszus` | Programista frontendu | Przedstawiciel Klienta | Frontend (React / Vite) |

---

## 2. Harmonogram sprintów

Sprinty trwają 2 tygodnie (z wyjątkiem dłuższego okresu świątecznego) i kończą się na zjazdach uczelnianych. Obrona projektu zaplanowana jest na **23–24.01.2027**.

| Sprint (iteracja na tablicy) | Termin | Elementy | Punkty | Cel sprintu |
|---|---|---|---|---|
| **Sprint 4 (do Zjazd 6)** | 07.12 – 19.12.2026 | `Z-1`, `Z-2`, `Z-3`, `Z-4`, `H-6`, `H-1` | 10 | Działający szkielet aplikacji, CI, konta użytkowników i wyszukiwanie noclegów |
| **Sprint 5 (do Zjazd 7)** | 21.12.2026 – 09.01.2027 *(okres świąteczny)* | `H-3`, `H-7`, `H-2` | 14 | Klient przegląda szczegóły obiektu, filtruje wyniki i rezerwuje wolny termin |
| **Sprint 6 (do Zjazd 8)** | 11.01 – 23.01.2027 *(stabilizacja i obrona)* | `H-10`, `H-5`, `H-12`, `H-8`, `Z-5`, `Z-6` | 16 | Panel administratora, pakiety wypoczynkowe, instrukcja uruchomienia i testy regresyjne |
| **Zapas** | *(bez sprintu)* | `H-13`, `H-4` | 8 | Wchodzą do Sprintu 6 tylko po zamknięciu jego głównych elementów |
| **Odłożone (poza v1)** | *(bez sprintu, priorytet Niski)* | `H-9`, `H-11`, `H-14` | 11 | Poza zakresem pierwszej wersji (bez rozbicia na zadania) |

---

## 3. Epiki (zakres funkcjonalny i techniczny)

* **[#4] [E1] Katalog i wyszukiwanie ofert** *(Właściciel: `@wiktor00505`, Wysoki)* – wyszukiwanie po dacie i miejscowości (`H-1`), filtrowanie (`H-2`), szczegóły obiektu (`H-7`).
* **[#7] [E2] Rezerwacja** *(Właściciel: `@QMajto`, Wysoki)* – rezerwacja wolnego terminu (`H-3`), lista moich rezerwacji (`H-8`), zapas: e-mail (`H-4`), odłożone: anulowanie (`H-9`).
* **[#8] [E3] Konta i administracja** *(Właściciel: `@wiktor00505`, Wysoki)* – rejestracja i logowanie (`H-6`), zarządzanie obiektami/pokojami (`H-10`), dodawanie pakietów (`H-5`), odłożone: podgląd rezerwacji admina (`H-11`).
* **[#9] [E4] Pakiety wypoczynkowe** *(Właściciel: `@radek923329`, Średni)* – przeglądanie pakietów (`H-12`), zapas: rezerwacja pakietu (`H-13`), odłożone: usługi dodatkowe (`H-14`).
* **[#10] [E5] Fundament techniczny i jakość** *(Właściciel: `@Asain13`, Wysoki)* – epik techniczny (enabler) zawierający zadania `Z-1`–`Z-6`.

### Zarządzanie ryzykiem w Sprincie 6
W ostatnim sprincie kolejność prac jest wymuszona zależnościami: **`H-10` → `H-5` → `H-12`**. Jeśli realizacja `H-10` (panel obiektów i pokoi) się opóźni, pakiety (`H-5`, `H-12`) spadają do zapasu, a priorytetem zostają `H-8` (moje rezerwacje) oraz stabilizacja (`Z-5`, `Z-6`).

---

## 4. Zasady pracy i Definition of Done (DoD)

* **Przepływ na tablicy:** `Do zrobienia` → `W trakcie` → `Do weryfikacji` → `Zakończone` (w razie uwag: `Zwrot do poprawy`).
* **Limit pracy (WIP):** Jedna osoba odpowiada maksymalnie za 2 historyjki w jednym sprincie.
* **Blokady:** Zablokowane zgłoszenie oznaczamy etykietą `blocked`, polem `Blokada: Tak` oraz komentarzem z opisem przyczyny.

**Historyjka jest gotowa (Definition of Done), gdy:**
1. Kod znajduje się w Pull Requeście powiązanym z issue (`Closes #nr`) i został zmergowany do gałęzi głównej.
2. Wszystkie testy i linter przechodzą na zielono w CI (GitHub Actions).
3. Osoba inna niż autor sprawdziła i odznaczyła wszystkie kryteria akceptacji w treści issue.
4. Jeśli zmieniło się API lub model danych, zaktualizowano stronę Wiki **„Projekt rozwiązania”**.

---

## 5. Pełny wykaz elementów backlogu

================ RAPORT KOŃCOWY (WKLEJ DO CZATU / WIKI) ================

| Nr | Tytuł | Typ | Rodzic | Sprint | Osoba | Link |
|---|---|---|---|---|---|---|
| #4 | [E1] Katalog i wyszukiwanie ofert | Epik | - | - | @wiktor00505 | https://github.com/weballin-inc/noclegPlus/issues/4 |
| #7 | [E2] Rezerwacja | Epik | - | - | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/7 |
| #8 | [E3] Konta i administracja | Epik | - | - | @wiktor00505 | https://github.com/weballin-inc/noclegPlus/issues/8 |
| #9 | [E4] Pakiety wypoczynkowe | Epik | - | - | @radek923329 | https://github.com/weballin-inc/noclegPlus/issues/9 |
| #10 | [E5] Fundament techniczny i jakość | Epik | - | - | @Asain13 | https://github.com/weballin-inc/noclegPlus/issues/10 |
| #6 | [H-1] Wyszukiwanie noclegu po dacie i miejscowości | Historyjka | E1 (#4) | Sprint 4 | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/6 |
| #11 | [H-2] Filtrowanie wyników po cenie i standardzie | Historyjka | E1 (#4) | Sprint 5 | @radek923329 | https://github.com/weballin-inc/noclegPlus/issues/11 |
| #12 | [H-3] Rezerwacja wolnego terminu noclegu | Historyjka | E2 (#7) | Sprint 5 | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/12 |
| #13 | [H-4] E-mailowe potwierdzenie rezerwacji | Historyjka | E2 (#7) | - | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/13 |
| #14 | [H-5] Dodawanie pakietu wyjazdowego przez administratora | Historyjka | E3 (#8) | Sprint 6 | @wiktor00505 | https://github.com/weballin-inc/noclegPlus/issues/14 |
| #15 | [H-6] Rejestracja i logowanie użytkownika | Historyjka | E3 (#8) | Sprint 4 | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/15 |
| #16 | [H-7] Szczegóły obiektu noclegowego | Historyjka | E1 (#4) | Sprint 5 | @Maliszus | https://github.com/weballin-inc/noclegPlus/issues/16 |
| #17 | [H-8] Lista moich rezerwacji | Historyjka | E2 (#7) | Sprint 6 | @Maliszus | https://github.com/weballin-inc/noclegPlus/issues/17 |
| #18 | [H-9] Anulowanie rezerwacji przez klienta | Historyjka | E2 (#7) | - | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/18 |
| #19 | [H-10] Zarządzanie obiektami i pokojami przez administratora | Historyjka | E3 (#8) | Sprint 6 | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/19 |
| #20 | [H-11] Podgląd rezerwacji przez administratora | Historyjka | E3 (#8) | - | @wiktor00505 | https://github.com/weballin-inc/noclegPlus/issues/20 |
| #21 | [H-12] Przeglądanie pakietów wypoczynkowych | Historyjka | E4 (#9) | Sprint 6 | @radek923329 | https://github.com/weballin-inc/noclegPlus/issues/21 |
| #22 | [H-13] Rezerwacja pakietu dla wybranej liczby osób | Historyjka | E4 (#9) | - | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/22 |
| #23 | [H-14] Usługi dodatkowe do rezerwacji noclegu | Historyjka | E4 (#9) | - | @wiktor00505 | https://github.com/weballin-inc/noclegPlus/issues/23 |
| #24 | [Z-1] Szkielet backendu: FastAPI, SQLModel, SQLite, struktura katalogów | Zadanie | E5 (#10) | Sprint 4 | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/24 |
| #25 | [Z-2] Szkielet frontendu: React + Vite + biblioteka komponentów | Zadanie | E5 (#10) | Sprint 4 | @radek923329 | https://github.com/weballin-inc/noclegPlus/issues/25 |
| #26 | [Z-3] Model danych obiektów i pokoi + dane testowe (seed) | Zadanie | E5 (#10) | Sprint 4 | @wiktor00505 | https://github.com/weballin-inc/noclegPlus/issues/26 |
| #27 | [Z-4] CI w GitHub Actions | Zadanie | E5 (#10) | Sprint 4 | @Asain13 | https://github.com/weballin-inc/noclegPlus/issues/27 |
| #28 | [Z-5] Instrukcja uruchomienia projektu od zera | Zadanie | E5 (#10) | Sprint 6 | @Asain13 | https://github.com/weballin-inc/noclegPlus/issues/28 |
| #29 | [Z-6] Scenariusze testów regresyjnych przed obroną | Zadanie | E5 (#10) | Sprint 6 | @MagicOnioNn | https://github.com/weballin-inc/noclegPlus/issues/29 |
| #30 | [H-1.1] Endpoint GET /offers/search z parametrami miejscowość, od, do | Zadanie | H-1 (#6) | Sprint 4 | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/30 |
| #31 | [H-1.2] Formularz wyszukiwania i lista wyników | Zadanie | H-1 (#6) | Sprint 4 | @Maliszus | https://github.com/weballin-inc/noclegPlus/issues/31 |
| #32 | [H-1.3] Testy pytest endpointu wyszukiwania (wolne/zajęte terminy, brak wyników) | Zadanie | H-1 (#6) | Sprint 4 | @MagicOnioNn | https://github.com/weballin-inc/noclegPlus/issues/32 |
| #33 | [H-2.1] Parametry cena_min, cena_max, gwiazdki w GET /offers/search | Zadanie | H-2 (#11) | Sprint 5 | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/33 |
| #34 | [H-2.2] Komponent filtrów nad listą wyników | Zadanie | H-2 (#11) | Sprint 5 | @radek923329 | https://github.com/weballin-inc/noclegPlus/issues/34 |
| #35 | [H-3.1] Model danych Reservation (pokój, użytkownik, daty, kwota, status) | Zadanie | H-3 (#12) | Sprint 5 | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/35 |
| #36 | [H-3.2] Endpoint sprawdzania dostępności pokoju w zakresie dat | Zadanie | H-3 (#12) | Sprint 5 | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/36 |
| #37 | [H-3.3] POST /reservations z walidacją konfliktu terminów | Zadanie | H-3 (#12) | Sprint 5 | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/37 |
| #38 | [H-3.4] Widok wyboru terminów i ekran potwierdzenia | Zadanie | H-3 (#12) | Sprint 5 | @Maliszus | https://github.com/weballin-inc/noclegPlus/issues/38 |
| #39 | [H-3.5] Testy automatyczne konfliktu terminów (dwie rezerwacje na ten sam pokój i dni) | Zadanie | H-3 (#12) | Sprint 5 | @MagicOnioNn | https://github.com/weballin-inc/noclegPlus/issues/39 |
| #40 | [H-4.1] Wysyłka przez testowy serwer SMTP (np. Mailpit) lub zapis do logu w trybie dev | Zadanie | H-4 (#13) | - | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/40 |
| #41 | [H-4.2] Szablon treści e-maila | Zadanie | H-4 (#13) | - | @wiktor00505 | https://github.com/weballin-inc/noclegPlus/issues/41 |
| #42 | [H-5.1] Model Package i POST /admin/packages | Zadanie | H-5 (#14) | Sprint 6 | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/42 |
| #43 | [H-5.2] Formularz dodawania pakietu w panelu administratora | Zadanie | H-5 (#14) | Sprint 6 | @Maliszus | https://github.com/weballin-inc/noclegPlus/issues/43 |
| #44 | [H-6.1] Model User z rolą (klient/administrator) i hashowaniem hasła | Zadanie | H-6 (#15) | Sprint 4 | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/44 |
| #45 | [H-6.2] Endpointy /auth/register, /auth/login, /auth/logout z tokenem | Zadanie | H-6 (#15) | Sprint 4 | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/45 |
| #46 | [H-6.3] Formularze rejestracji i logowania, przechowywanie tokenu na froncie | Zadanie | H-6 (#15) | Sprint 4 | @radek923329 | https://github.com/weballin-inc/noclegPlus/issues/46 |
| #47 | [H-6.4] Testy automatyczne rejestracji (duplikat e-maila, złe hasło) | Zadanie | H-6 (#15) | Sprint 4 | @MagicOnioNn | https://github.com/weballin-inc/noclegPlus/issues/47 |
| #48 | [H-7.1] Endpoint GET /properties/{id} z pokojami | Zadanie | H-7 (#16) | Sprint 5 | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/48 |
| #49 | [H-7.2] Widok szczegółów obiektu | Zadanie | H-7 (#16) | Sprint 5 | @Maliszus | https://github.com/weballin-inc/noclegPlus/issues/49 |
| #50 | [H-8.1] Endpoint GET /me/reservations | Zadanie | H-8 (#17) | Sprint 6 | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/50 |
| #51 | [H-8.2] Widok „Moje rezerwacje” | Zadanie | H-8 (#17) | Sprint 6 | @Maliszus | https://github.com/weballin-inc/noclegPlus/issues/51 |
| #52 | [H-10.1] Endpointy CRUD /admin/properties i /admin/rooms | Zadanie | H-10 (#19) | Sprint 6 | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/52 |
| #53 | [H-10.2] Ochrona endpointów administratora sprawdzeniem roli | Zadanie | H-10 (#19) | Sprint 6 | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/53 |
| #54 | [H-10.3] Panel administratora: lista i formularze obiektów i pokoi | Zadanie | H-10 (#19) | Sprint 6 | @radek923329 | https://github.com/weballin-inc/noclegPlus/issues/54 |
| #55 | [H-12.1] Endpointy GET /packages i GET /packages/{id} | Zadanie | H-12 (#21) | Sprint 6 | @Verenda | https://github.com/weballin-inc/noclegPlus/issues/55 |
| #56 | [H-12.2] Widok listy i szczegółów pakietu | Zadanie | H-12 (#21) | Sprint 6 | @radek923329 | https://github.com/weballin-inc/noclegPlus/issues/56 |
| #57 | [H-13.1] POST /packages/{id}/reservations z kontrolą limitu miejsc (na modelu z H-3.1) | Zadanie | H-13 (#22) | - | @QMajto | https://github.com/weballin-inc/noclegPlus/issues/57 |
| #58 | [H-13.2] Formularz rezerwacji pakietu z wyborem liczby osób | Zadanie | H-13 (#22) | - | @radek923329 | https://github.com/weballin-inc/noclegPlus/issues/58 |
| #59 | [H-13.3] Testy automatyczne limitu miejsc (ostatnie miejsca, przekroczenie limitu) | Zadanie | H-13 (#22) | - | @MagicOnioNn | https://github.com/weballin-inc/noclegPlus/issues/59 |
