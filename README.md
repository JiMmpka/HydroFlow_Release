# HydroFlow

Dodatek do programu Microsoft Excel dla Windows do obliczeń przepływów w
kanalizacji deszczowej: obliczenie przepływu, automatyczny dobór wymiarów kanałów i
spadków, dodawanie i usuwanie odcinków, nowy arkusz obliczeń z aktualnego
szablonu.

Dodatek działa **wyłącznie z tabelami obliczeń przepływów w standardzie CPK**.
Nie jest przeznaczony
do tabel w standardzie PKP PLK.

## Pobieranie

**[Pobierz HydroFlow.zip](https://github.com/JiMmpka/HydroFlow_Release/releases/download/Release/HydroFlow.zip)** — zawsze aktualna wersja.

Strona wydania (opis nowości): https://github.com/JiMmpka/HydroFlow_Release/releases/latest

Wszystkie zmiany w kolejnych wersjach: [Historia zmian](CHANGELOG.md).

## Wymagania

- Windows, Microsoft Excel 2016 lub nowszy / Microsoft 365 (32- lub 64-bitowy).
- Dostęp do internetu przy logowaniu i przy pierwszym utworzeniu nowego
  arkusza. Po zalogowaniu dodatek działa także bez internetu do 3 dni.
- Konto (firmowy adres e-mail) dodane przez administratora. Dodatek działa na
  jednym komputerze — przy zmianie komputera poinformuj administratora.
  Administrator to osoba, która dodała Twoje konto — kontakt do niej jest w
  e-mailu z informacją o dodatku.

## Instalacja

1. Pobierz `HydroFlow.zip`.
2. **Odblokuj pobrany plik:** kliknij `HydroFlow.zip` prawym przyciskiem →
   **Właściwości** → na dole zakładki **Ogólne** zaznacz **Odblokuj** →
   **OK**. Zrób to **przed rozpakowaniem** — bez tego Excel nie wczyta
   dodatku.

   ![Właściwości pliku HydroFlow.zip z zaznaczonym polem Odblokuj](obrazy/odblokuj.png)

3. Rozpakuj **cały folder `HydroFlow`** w stałe miejsce na dysku (np.
   `Dokumenty\HydroFlow`). W środku są `HydroFlow.xlam` i folder `bin`.
   - **Folder `bin` musi zawsze leżeć obok `HydroFlow.xlam`** — bez niego
     dodatek nie działa.
   - Nie zmieniaj nazw plików w folderze `bin`.
4. W Excelu: **Plik → Opcje → Dodatki** → na dole **Zarządzaj: Dodatki
   programu Excel → Przejdź…** → **Przeglądaj…** → wskaż `HydroFlow.xlam` →
   upewnij się, że dodatek jest zaznaczony → **OK**.
5. **Zamknij Excel i uruchom go ponownie** — dopiero wtedy skróty klawiszowe
   dodatku działają we wszystkich plikach.

Po instalacji w Excelu pojawia się karta wstążki **Flows**.

**Komunikat „Ten typ pliku nie jest obsługiwany w widoku chronionym”** przy
starcie Excela oznacza, że pliki rozpakowano bez odblokowania. Zamknij Excel,
usuń rozpakowany folder `HydroFlow`, odblokuj `HydroFlow.zip` (krok 2),
rozpakuj go ponownie w to samo miejsce i uruchom Excel.

## Pierwsze użycie — logowanie

Przy pierwszym obliczeniu (albo po kliknięciu **„Zaloguj się”** w grupie
„Konto”) dodatek poprosi o firmowy adres e-mail i wyśle na niego kod. Wpisz kod
z wiadomości w oknie, które się pojawi. Ponowne logowanie może być potrzebne po
dłuższym czasie bez internetu, po aktualizacji dodatku albo po kliknięciu
„Wyloguj”.

**Wiadomość z kodem może trafić do folderu Wiadomości-śmieci.** W Outlooku
kliknij ją tam prawym przyciskiem → **Zgłoś → Nie wiadomość-śmieć** — kolejne
kody trafią do Skrzynki odbiorczej.

Dodatek działa na jednym komputerze. **Przy zmianie komputera** (także po
ponownej instalacji Windows albo zmianie nazwy komputera) dodatek na nowym
komputerze nie zadziała, dopóki administrator na to nie pozwoli — skontaktuj
się z nim.

Okno o braku dostępu — skontaktuj się z administratorem i prześlij zrzut
ekranu z oknem.

## Karta Flows

![Karta Flows na wstążce Excela](obrazy/wstazka-flows.png)

Przyciski i skróty obliczeń działają na arkuszu `Przepływy` albo `IS Solver`.

| Grupa | Przycisk | Skrót | Działanie |
|---|---|---|---|
| Arkusz | Nowy arkusz | — | Tworzy nowy plik obliczeń z aktualnego szablonu |
| Obliczenia przepływu | Oblicz przepływ | Ctrl+W | Oblicza przepływ dla przyjętych wymiarów i spadków |
| Dobór wymiarów kanałów | Oblicz przepływ z doborem wymiarów kanałów | Ctrl+K | Dobiera średnice kolektorów (dla rowów szerokość) bez zmiany spadków |
| Dobór wymiarów kanałów i spadków | Oblicz przepływ z doborem wymiarów kanałów i spadków | Ctrl+I | Oblicza przepływ z automatycznym doborem optymalnych średnic i spadków kanałów. W przypadku rowów automatycznie dobiera szerokość rowu bez zmiany wysokości i spadku rowu |
| Dodaj / Usuń odcinek | Dodaj odcinek | Ctrl+Q | Dodaje odcinek poniżej wskazanego (zaznacz nazwę odcinka w kolumnie A) |
| Dodaj / Usuń odcinek | Usuń odcinek | Ctrl+E | Usuwa wskazany odcinek (zaznacz nazwę odcinka w kolumnie A) |
| Ustawienia doboru | Globalne: … / Ten plik: … / Ustawienia… | — | Pokazują aktualne ustawienia doboru; kliknięcie otwiera okno ustawień |
| Konto | Zaloguj się / Zalogowany | — | Logowanie albo sprawdzenie, czy masz dostęp |
| Konto | Wyloguj | — | Wylogowuje z tego komputera — przy następnym użyciu dodatek poprosi o kod z e-maila |
| Pomoc | Pomoc | — | Otwiera tę instrukcję na stronie dodatku |

Przed obliczeniami dodatek sprawdza tabelę. Jeśli coś się nie zgadza, może
wskazać komórki do poprawienia albo zapytać, czy przywrócić wzory — „Tak”
przywraca wzory, „Nie” zostawia arkusz bez zmian.

## Nowy arkusz

Przycisk **„Nowy arkusz”** (grupa „Arkusz”) tworzy nowy plik obliczeń z
aktualnego szablonu HydroFlow:

1. W oknie **„HydroFlow - zapisz nowy arkusz”** wybierz folder i nazwę.
   Istniejącego pliku dodatek nie zastępuje.
2. Nowy plik otwiera się w Excelu.

Nowy arkusz ma jeden odcinek — kolejne dodasz przyciskiem **„Dodaj odcinek”** (Ctrl+Q).
Arkusz jest chroniony — komórki ze wzorami są zablokowane.

## Ustawienia doboru

Grupa **„Ustawienia doboru”** na karcie Flows pokazuje aktualne ustawienia,
np. „Globalne: DN160, maks. 5‰” i „Ten plik: jak globalne”. Kliknięcie
któregoś z tych przycisków albo **„Ustawienia…”** otwiera okno **„HydroFlow —
ustawienia doboru”**.

![Okno HydroFlow — ustawienia doboru](obrazy/ustawienia-doboru.png)

- **Średnica startowa** — najmniejsza średnica brana pod uwagę: dodatek zaczyna
  dobór od tej średnicy.
- **Spadek maksymalny** — dodatek przyjmuje spadek minimalny dla danej średnicy
  (1000/DN), ale nie większy niż ustawiony (przy 5‰: DN110, DN160 i DN200 — 5‰,
  DN250 — 4‰). Opcja **„ze wzoru (bez limitu)”** — dodatek przyjmuje spadek
  minimalny dla danej średnicy bez ograniczenia z góry (np. DN110 — 9,1‰, DN160
  — 6,25‰).
- **Dobór bez ograniczeń** — średnica startowa DN110 i spadek „ze wzoru (bez
  limitu)”.
- **Ustawienia globalne** — dla wszystkich plików na tym komputerze, które nie
  mają własnych ustawień. Domyślnie **DN160 i maks. 5‰**.
- **Ten plik** — własne ustawienia zapisane w pliku (działają też u osoby,
  której go przekażesz), mają pierwszeństwo przed globalnymi. **Po zmianie
  zapisz plik** (np. Ctrl+S).

## Zgłaszanie problemu

Opisz administratorowi (kontakt — w e-mailu z informacją o dodatku), co się stało. Jeśli pojawiło się okno z komunikatem,
dołącz zrzut ekranu tego okna.

## Aktualizacja

O nowej wersji dodatek informuje oknem **„HydroFlow - nowa wersja”** z
przejściem do strony pobierania.

1. Pobierz nowy `HydroFlow.zip` i **odblokuj go** — tak samo jak przy
   [instalacji](#instalacja) (krok 2).
2. Zamknij Excel.
3. Zastąp zawartość folderu `HydroFlow` nowymi plikami (`HydroFlow.xlam` i
   cały folder `bin`).
4. Uruchom Excel.

**Przy aktualizacji z wersji 1.0.x** zaloguj się raz od nowa kodem z e-maila
(sekcja [Pierwsze użycie](#pierwsze-użycie--logowanie)).

## Dla działu IT — sprawdzenie pobranego pliku

W sekcji Assets wydania jest też `manifest.json` z numerem wersji i sumą
kontrolną SHA-256 pliku `HydroFlow.zip`.
