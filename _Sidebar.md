# Projekt C (noclegPlus): jak korzystamy z GitHub Projects

Ten dokument jest dla wszystkich w zespole. Opisuje, jak działa nasza tablica zadań w GitHub Projects, jak wypełniać i zmieniać jej elementy oraz co znaczą pojęcia, które się tu pojawiają. Nie musisz znać programowania, żeby z tego korzystać.

Zamiast Jiry i Confluence używamy GitHub: planowanie zadań jest w **GitHub Projects**, dokumentacja w **Wiki** repozytorium `noclegPlus`.

---

## Część 1. Słowniczek dla laików

| Pojęcie | Co to znaczy po ludzku |
| --- | --- |
| **GitHub** | Strona internetowa, na której przechowujemy kod i dokumenty naszego projektu. Każdy z nas ma tam konto. |
| **Organizacja** | Wspólne konto na GitHub, do którego należy nasze repozytorium. |
| **Repozytorium (repo)** | „Folder” projektu na GitHub: kod, pliki i historia zmian w jednym miejscu. Nasze to `noclegPlus`. |
| **Wiki** | Wbudowany w repozytorium zbiór stron tekstowych. Tu piszemy dokumentację: cel, zespół, wymagania, decyzje. |
| **Projects** | Tablica zadań. Pokazuje wszystkie prace zespołu w postaci kart i pozwala je przesuwać między etapami. |
| **Issue (zgłoszenie)** | Pojedyncza praca do wykonania: funkcja, zadanie, błąd. Ma tytuł, opis, osobę odpowiedzialną i status. Każdy issue to jedna „karta” na tablicy. |
| **Draft issue (szkic)** | Karta tylko na tablicy Projects, bez osobnego zgłoszenia w repozytorium. Dobra na szybkie notatki, ale z czasem lepiej zamienić ją w pełny issue. |
| **Pull request (PR)** | Propozycja wprowadzenia zmian w kodzie, którą inni mogą obejrzeć, zanim trafi do głównej wersji projektu. |
| **Branch (gałąź)** | Osobna kopia kodu, na której pracujesz, nie psując tego, co działa u innych. |
| **Commit** | Zapisany krok zmiany w kodzie, z opisem co zrobiłeś. |
| **Label (etykieta)** | Kolorowy znacznik na issue, np. `błąd`, `dokumentacja`. Pomaga filtrować. |
| **Milestone (kamień milowy)** | Większy cel z terminem, np. „Wersja 1 do oddania”. |
| **Epik (Epic)** | Duży obszar funkcjonalny, który zbiera kilka historyjek, np. „Wyszukiwanie ofert”. Patrz część 3. |
| **Historyjka (User story)** | Opis funkcji z perspektywy użytkownika: „Jako ... chcę ..., aby ...”. Patrz część 3. |
| **Kryteria akceptacji** | Lista warunków, które muszą być spełnione, żeby historyjka była uznana za gotową. Każdy warunek da się sprawdzić tak/nie. |
| **Backlog** | Lista wszystkich pomysłów i zadań czekających na realizację, uporządkowana według ważności. |
| **Sprint (iteracja)** | Krótki, stały okres pracy, zwykle 1–2 tygodnie, z ustalonym celem. Na początku sprintu wybieramy z backlogu to, co zrobimy. |
| **Estymacja (Size / szacunek)** | Ocena pracochłonności, np. w skali S / M / L albo punktach. Służy do planowania, nie do oceniania ludzi. |
| **Priorytet** | Jak ważne jest zadanie: Wysoki, Średni, Niski. |
| **Blokada (Blocked)** | Zadanie nie może ruszyć, bo czeka na coś innego (inne zadanie, decyzja, dostęp). Zawsze wpisz powód w komentarzu. |
| **Zależność (Relationship)** | Sytuacja, w której zadanie B nie może się zacząć, dopóki nie skończy się zadanie A. |
| **Weryfikacja / odbiór** | Sprawdzenie, czy zadanie spełnia kryteria akceptacji, zanim uznamy je za zakończone. Robi to inna osoba niż autor. |
| **Zwrot do poprawy** | Zadanie wraca do autora z komentarzem, czego brakuje. Nie jest to porażka, tylko normalny etap pracy. |

---

## Część 2. Konfiguracja tablicy (co już mamy i jak to odtworzyć)

### 2.1. Pola (Fields)

Pola to „informacje” przypisane do każdej karty. Potrzebujemy następujących:

| Pole | Typ | Dozwolone wartości | Kto ustawia | Kiedy |
| --- | --- | --- | --- | --- |
| **Status** | Single select | Do zrobienia, W trakcie, Do weryfikacji, Zwrot do poprawy, Zakończone | Autor zadania, weryfikujący | Zawsze, przy każdej zmianie etapu |
| **Epic** | Single select | Lista epików z tabeli „Epiki” w Wiki (np. E1, E2 …) | Osoba tworząca historyjkę | Przy tworzeniu historyjki |
| **Sprint** | Iteration | Nazwy sprintów, np. Sprint 1 (start–koniec) | Koordynator | Na planowaniu sprintu |
| **Priorytet** | Single select | Wysoki / Średni / Niski | Zespół (wspólnie) | Przy planowaniu |
| **Szacunek (Effort)** | Single select | 1, 2, 3, 5, 8 (jedna skala dla całego zespołu) | Zespół (wspólnie) | Przy planowaniu |
| **Blokada** | Single select | Tak / Nie | Każdy, kto zauważy blokadę | Od razu, z komentarzem o powodzie |

Jak dodać pole: w widoku tablicy kliknij `+` na końcu nagłówków kolumn → **New field** → wybierz typ i wpisz opcje.

Jak zmienić wartości: menu pola (`⋯`) → **Edit field**. Zmiana nazwy opcji nie kasuje istniejących kart, ale usunięcie opcji tak.

### 2.2. Statusy (przepływ pracy)

| Status | Kiedy karta tu trafia | Kto przenosi dalej | Warunek przejścia |
| --- | --- | --- | --- |
| **Do zrobienia** | Zadanie jest opisane i ma przypisaną osobę | Autor, gdy zaczyna pracę | Osoba przypisana, opis i kryteria akceptacji gotowe |
| **W trakcie** | Ktoś aktywnie pracuje | Autor, gdy oddaje do sprawdzenia | Jest gotowy wynik (kod, dokument, scenariusz) |
| **Do weryfikacji** | Autor uważa, że skończył | Weryfikujący (inna osoba) | Sprawdzono każde kryterium akceptacji |
| **Zwrot do poprawy** | Weryfikujący znalazł brak | Autor, po poprawkach ponownie oddaje do weryfikacji | Komentarz z listą braków, autor poprawił |
| **Zakończone** | Wszystkie kryteria spełnione, dokumentacja zaktualizowana | Nikt dalej, weryfikujący zamyka | Wspólne warunki zakończenia (poniżej) |

**Wspólne warunki zakończenia każdego zadania:**
1. Wszystkie kryteria akceptacji są spełnione (sprawdzone przez inną osobę).
2. Dokumentacja w Wiki jest zaktualizowana, jeśli zadanie tego wymaga.
3. Issue ma link do powiązanej strony w Wiki lub do PR.
4. Blokada jest ustawiona na „Nie”.

**Przejścia zwrotne są dozwolone.** Z „Do weryfikacji” można wrócić do „Zwrot do poprawy”, a z „Zwrot do poprawy” do „W trakcie”. Nie przeskakujemy od „Do zrobienia” prosto do „Zakończone”.

### 2.3. Widoki (Tablice)

Jedna tablica Projects może mieć kilka widoków. Każdy pokazuje te same karty, inaczej je grupując.

| Widok | Jak go ustawić | Do czego służy |
| --- | --- | --- |
| **Tablica statusów** (Board, grupowanie: Status) | Układ **Board**, grupuj po **Status** | Codzienna praca. Widać, co kto robi i co czeka na weryfikację. |
| **Tablica epików** (Board, grupowanie: Epic) | Układ **Board**, grupuj po **Epic** | Widać postęp każdego obszaru funkcjonalnego. |
| **Tablica sprintów** (Board, filtr: Sprint) | Układ **Board**, filtr `sprint:@current` (albo konkretny sprint), grupuj po **Status** | Co jest w bieżącym sprincie i na jakim etapie. |
| **Tabela wszystkich zadań** | Układ **Table** | Przegląd i szybkie edytowanie pól. Dobra do planowania. |
| **Roadmapa** | Układ **Roadmap** (wymaga pól z datami) | Oś czasu, kiedy co ma być gotowe. Opcjonalnie. |

Jak utworzyć nowy widok: nad tablicą kliknij `+ New view` → wybierz układ → w ustawieniach widoku ustaw **Group by** / **Filter**. Nazwij widok tak, żeby było jasne, co pokazuje.

---

## Część 3. Epiki, historyjki i backlog

### 3.1. Epiki (co najmniej 2)

Epik to duży obszar. Nasze epiki są przykładowe, sugerujcie się templatką

| Epik | Zakres | Link do issue epika |
| --- | --- | --- |
| [EPIK] [numer np. E1] [nazwa obszaru, np. Wyszukiwanie ofert] | [co obejmuje] | [link] |
| [EPIK] [numer np. E2] [nazwa obszaru, np. Rezerwacje] | [co obejmuje] | [link] |

### 3.2. Historyjki (co najmniej 5)

Format tytułu i treści: **„Jako [rola] chcę [funkcja], aby [korzyść].”**

Każda historyjka ma:
- tytuł (krótki, np. „Rezerwacja terminu”),
- opis w formie powyżej,
- minimum 3 kryteria akceptacji (każde da się sprawdzić tak/nie),
- priorytet i Size,
- przypisany epik.

| ID | Tytuł | Epik | Priorytet | Szacunek | Link |
| --- | --- | --- | --- | --- | --- |
| [HISTORYJKA] H-01 | [tytuł] | E1 | Wysoki | 3 | [link] |
| [HISTORYJKA] H-02 | [tytuł] | E1 | Średni | 1 | [link] |
| [HISTORYJKA] H-03 | [tytuł] | E2 | Wysoki | 5 | [link] |
| [HISTORYJKA] H-04 | [tytuł] | E2 | Niski  | 2 | [link] |
| [HISTORYJKA] H-05 | [tytuł] | E2 | Średni | 8 | [link] |

### 3.3. Przykład dobrze opisanej historyjki

**Tytuł:** Rezerwacja terminu wizyty

**Opis:** Jako klient chcę wybrać dostępny termin, aby zarezerwować usługę w dogodnym dla mnie czasie.

**Kryteria akceptacji:**
1. Użytkownik może wybrać wyłącznie termin oznaczony jako dostępny dla wskazanej usługi.
2. Po poprawnym zapisaniu rezerwacji użytkownik widzi potwierdzenie z usługą, datą i godziną.
3. Jeśli termin został w międzyczasie zajęty, system nie tworzy rezerwacji i informuje o konieczności wyboru innego terminu.

**Zadania techniczne:** [np. „Model danych terminów”, osoba: X] [np. „Ekran wyboru terminu”, osoba: Y]

Zauważ, że kryteria mówią **co ma być**, a nie **jak to zrobić**. Sposób realizacji należy do zadań technicznych.

---

## Część 4. Jak wypełniać i zmieniać karty

### 4.1. Dodanie nowego elementu

1. Otwórz tablicę Projects.
2. Kliknij **+ Add item** (na dole kolumny albo w tabeli na dole listy).
3. Jeśli to pełne zadanie, wybierz **Create new issue** w repozytorium `noclegPlus` (zalecane). Jeśli to tylko szkic, wpisz tytuł i wybierz **Draft issue**.
4. Wypełnij: tytuł, opis, przypisz osobę (**Assignees**), ustaw pola (Status, Epic, Priorytet, Size).

### 4.2. Zmiana statusu

- **Najprościej:** przeciągnij kartę do innej kolumny na tablicy statusów.
- **W tabeli:** kliknij komórkę **Status** i wybierz nową wartość.
- **W karcie:** otwórz issue i zmień pole w panelu po prawej.

Pamiętaj o warunkach przejścia z części 2.2. Przenosząc do „Do weryfikacji”, dodaj komentarz, co zostało zrobione i gdzie to sprawdzić (link do PR, strony Wiki, zrzutu ekranu).

### 4.3. Komentarz do zadania

Zapisuj w komentarzu wszystko, czego nie widać w statusie: co blokuje, co zostało zmienione, dlaczego wybrałeś daną opcję. Komentarz od weryfikującego zawsze wskazuje konkretne kryterium, którego brakuje, np. „Kryterium 2 niespełnione: po zapisie nie widać potwierdzenia”.

### 4.4. Blokada

1. Ustaw pole **Blokada** na „Tak”.
2. W komentarzu napisz, na co czekasz i kto może to odblokować.
3. Po odblokowaniu ustaw „Nie” i usuń wpis z komentarza, jeśli już nieaktualny (albo dopisz, że problem rozwiązany).

### 4.5. Przypisanie osoby

Każdy issue ma dokładnie jedną osobę odpowiedzialną (Assignee). Jeśli zadanie jest wspólne, podziel je na podzadania z osobnymi przypisaniami.

### 4.6. Automatyzacje (opcjonalne, ustawia koordynator)

GitHub Projects potrafi sam zmieniać status. Warto włączyć w ustawieniach projektu (**⋯ → Workflows**):
- *Item added to project* → status **Do zrobienia**,
- *Item closed* → status **Zakończone**,
- *Pull request merged* → status **Zakończone**.

Automatyzacje nie zastępują weryfikacji. Zadanie zamknięte bez sprawdzenia kryteriów nadal wymaga komentarza weryfikującego.

---

## Część 5. Sprinty

- Długość sprintu: **[2] tygodnie** (Zaczyna się w niedzielę jednego zjazdu, kończy w niedzielę kolejnego).
- Na początku sprintu: wybieramy z backlogu historyjki i przypisujemy pole **Sprint**.
- W trakcie: codziennie (lub co dwa dni) każdy aktualizuje status swoich kart.
- Na końcu: przeglądamy, co zostało zakończone, a co przechodzi do następnego sprintu. Niedokończone karty zmieniamy na następny sprint, nie usuwamy ich.

Jak przypisać sprint: w tabeli kliknij komórkę **Sprint** w danym wierszu i wybierz nazwę. Zmiana sprintu na kartach przeciągniętych do przyszłego sprintu odbywa się w ten sam sposób.

---

## Część 6. Zasady pracy zespołu

- **Jedna prawda w jednym miejscu.** Status jest na tablicy, opis zadania w issue, dokumentacja w Wiki. Nie kopiujemy tych samych informacji w trzech miejscach.
- **Autor nie weryfikuje sam siebie.** Do zamknięcia zadania potrzebna jest inna osoba.
- **Aktualizujemy statusy na bieżąco.** Karta, która od tygodnia stoi w „W trakcie”, to sygnał do rozmowy, nie do obwiniania.
- **Pytania zadajemy wcześnie.** Blokada zgłoszona od razu kosztuje mniej niż ta odkryta w dniu oddania.
- **Każdy może zmieniać każdą kartę**, ale odpowiedzialność za konkretne zadanie ma jedna osoba. Zmiany w cudzej karcie zgłaszamy komentarzem.

---

## Część 7. Pierwsze kroki dla nowej osoby w zespole

1. Zaakceptuj zaproszenie do organizacji i do repozytorium `noclegPlus`.
2. Otwórz tablicę Projects i sprawdź, czy widzisz wszystkie widoki (Status, Epik, Sprint, Tabela).
3. Przeczytaj Wiki: strony **Cel i zakres** oraz **Zespół i zasady współpracy**.
4. Znajdź swoje zadania: w tabeli filtruj `assignee:@me`.
5. Wybierz jedną kartę ze statusem „Do zrobienia”, przenieś ją do „W trakcie” i dodaj komentarz, że zaczynasz.
6. Po zakończeniu przenieś do „Do weryfikacji” z linkiem do wyniku.

---

## Część 8. Najczęstsze problemy

| Problem | Co zrobić |
| --- | --- |
| Nie widzę tablicy | Sprawdź, czy masz zaproszenie do organizacji i do repozytorium. Poproś koordynatora o dostęp. |
| Nie mogę zmienić statusu | Upewnij się, że masz rolę Write w repozytorium. Jeśli tak, odśwież stronę. |
| Karta zniknęła z widoku | Prawdopodobnie działa filtr. Sprawdź nagłówek widoku (np. `sprint:@current`) albo wyczyść filtr. |
| Nie wiem, czy zadanie jest skończone | Przeczytaj kryteria akceptacji w issue. Jeśli któreś nie jest sprawdzone, zadanie nie jest skończone. |
| Dwie osoby zmieniły tę samą kartę | Sprawdź historię zmian w issue i ustal w komentarzu, która wersja obowiązuje. |
| Mam inny problem | Pisz do Gerarda... |

---

*Interfejs GitHub bywa aktualizowany, więc nazwy przycisków mogą się nieznacznie różnić. Jeśli coś wygląda inaczej, pisz na czacie i się ogarnie*