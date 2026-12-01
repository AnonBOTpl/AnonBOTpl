# ANONBOX_ARCHITECTURE.md — Architektura techniczna Anon BOX

**Wersja:** 0.1 (projekt do zatwierdzenia)
**Data:** 2026-12-01
**Status:** DO ZATWIERDZENIA PRZEZ WŁAŚCICIELA — dokument nie jest jeszcze wiążący.
**Sprzęt referencyjny:** AMD FX-8300, 16 GB RAM, NVIDIA GTX 1060 6 GB, Windows 11 Pro.
**Język dokumentu:** polski. Docelowy interfejs aplikacji: polski i angielski.

> **Nota metodyczna.** Dokument opisuje architekturę, nie implementację. Nie zawiera kodu, nie rozstrzyga pomiarów, nie zawiera wymyślonych wyników. Wszystkie liczby wydajnościowe są hipotezami do zmierzenia i są tak oznaczone. Propozycje z dokumentów źródłowych są traktowane jako hipotezy, nie jako zatwierdzone decyzje. Rozstrzygnięcie należy do właściciela.

---

## Spis treści

1. Cel dokumentu i status
2. Zakres, założenia i definicje
3. Wizja docelowa a zakres etapów
4. Zasady architektoniczne i invarianty
5. Workspace, granice modułów i zależności
6. Stack technologiczny i wersje
7. Model danych komórki
8. Pamięć, layout i chunk 64×64
9. Kontrakt symulacja–render
10. Czas, pętla symulacji i determinizm
11. Ciepło, energia i temperatura
12. Atmosfera, gazy, ciśnienie i próżnia
13. Automaty komórkowe: fazy, kolejność, ciecze i gazy
14. Chemia data-driven
15. Elektryczność
16. Magnetyzm
17. Mechanika strukturalna i integracja Rapier2D
18. Automatyka, logika, transport materiałów i teleportery
19. Scenariusze, zadania i format zapisu
20. Wydajność, pomiary, rejestr spike'ów i benchmarków
21. Rejestr decyzji, ryzyka i kryteria gotowości do implementacji

---

## 1. Cel dokumentu i status

### 1.1 Cel

Ten dokument jest głównym dokumentem referencyjnym architektury Anon BOX — dwuwymiarowego sandboxa fizycznego. Ma:

1. ustalić wspólny, jednoznaczny model pojęć i kontraktów między modułami,
2. rozstrzygnąć sprzeczności wykryte w audycie niezależnym,
3. oddzielić architekturę docelową od funkcji etapów późniejszych,
4. wskazać, które decyzje są zatwierdzone, które wymagają zmiany, które czekają na pomiar, a które są odłożone,
5. dać podstawę do rozpoczęcia implementacji etapu 1 bez zgadywania.

### 1.2 Czego dokument nie zawiera

- kodu, pseudokodu implementacyjnego, schematów struktur w Rust,
- harmonogramu, szacunków czasu, podziału pracy,
- wyników benchmarków i pomiarów (nie zostały wykonane),
- zatwierdzenia propozycji agentów w miejsce decyzji właściciela.

### 1.3 Status prawny dokumentu

| Element | Status |
|---|---|
| Dokument jako całość | Wersja 0.1 — do przeglądu i zatwierdzenia |
| Rejestr decyzji (rozdz. 21) | Mieszany: 6 decyzji do zatwierdzenia, 4 do zmiany, 6 oczekuje na test, reszta odłożona |
| Rejestr spike'ów (rozdz. 20) | Propozycja planu pomiarów, nie wyniki |
| Wersje technologii (rozdz. 6) | Zweryfikowane w oficjalnych źródłach 2026-12-01, ale nie zainstalowane ani nie przetestowane na sprzęcie referencyjnym |

### 1.4 Zasada nadrzędna

Żadna decyzja oznaczona jako `OCZEKUJE NA TEST` nie może wejść do implementacji jako założenie stałe. Do czasu pomiaru obowiązuje wartość domyślna wskazana w dokumencie, a kod musi pozwalać ją zmienić bez przebudowy architektury.

---

## 2. Zakres, założenia i definicje

### 2.1 Zakres

Architektura obejmuje: symulację komórkową, pola ciągłe (ciepło, atmosfera, elektryczność, magnetyzm), chemię data-driven, mechanikę brył sztywnych sprzężoną ze światem komórkowym, render, format zapisu, scenariusze oraz aplikację desktopową.

Architektura **nie** obejmuje: trybu wieloosobowego, chmury, modów z kodem wykonywalnym, platform mobilnych, 3D.

### 2.2 Założenia

| ID | Założenie | Konsekwencja |
|---|---|---|
| A-1 | Aplikacja desktopowa, jedna instancja, jeden użytkownik | Brak autoryzacji sieciowej, brak synchronizacji stanu |
| A-2 | Symulacja i render w tym samym procesie natywnym | Brak transportu klatek przez IPC |
| A-3 | Świat 2D na siatce komórek, rozmiar świata ograniczony | Pamięć i czas kroku zależą liniowo od liczby komórek |
| A-4 | Deterministyczna symulacja jest wymogiem, nie opcją | Stała kolejność faz, arytmetyka stabilna, brak zależności od zegara |
| A-5 | Sprzęt referencyjny jest dolnym progiem, nie celem optymalizacji | Wszystkie progi wydajności dotyczą FX-8300 + GTX 1060 |
| A-6 | Treści (materiały, reakcje, scenariusze) są danymi, nie kodem | Można je walidować i wersjonować niezależnie od binarki |

### 2.3 Definicje

| Pojęcie | Znaczenie w tym dokumencie |
|---|---|
| Komórka | Podstawowa jednostka siatki: jeden materiał, masa, temperatura, flagi |
| Chunk | Blok 64×64 komórek, jednostka lokalności pamięci i usypiania |
| Krok symulacji (tick) | Jeden pełny, deterministyczny przebieg wszystkich faz fizyki |
| Czas symulacji | Liczba kroków × stały przyrost; niezależny od czasu rzeczywistego |
| Czas renderu | Chwila prezentacji klatki; niezależna od kroku symulacji |
| Czas rzeczywisty | Zegar systemowy; służy tylko do tempa uruchamiania kroków |
| Faza | Jeden system fizyki w ustalonej kolejności (np. przewodzenie ciepła) |
| Snapshot | Niezmienny, wersjonowany opis stanu świata przekazywany do renderu |
| Materiał | Wpis w katalogu danych: identyfikator, właściwości, zachowanie |
| Scenariusz | Dane opisujące świat początkowy, cele i warunki, bez kodu |
| Etap | Zamknięty zakres funkcji z własnymi kryteriami wyjścia |

### 2.4 Poza zakresem wersji 0.1

- wybór konkretnych algorytmów solvera ciśnienia (tylko wymagania i warianty),
- ostateczne typy liczbowe pól (wskazane kandydatury i ograniczenia),
- docelowy rozmiar świata (tylko wartości domyślne i procedura ustalenia maksimum).

---

## 3. Wizja docelowa a zakres etapów

### 3.1 Zasada

Żadna funkcja z wizji docelowej nie jest usuwana. Wszystkie są przypisane do etapu. Architektura musi przewidywać ich miejsce, nawet jeśli implementacja etapu 1 ich nie zawiera.

### 3.2 Mapa funkcji wizji na etapy

| Funkcja wizji | Etap | Uwagi architektoniczne |
|---|---|---|
| Automaty komórkowe | 1–2 | Rdzeń świata; wymaga deterministycznej kolejności |
| SoA i chunk 64×64 | 1 | Layout pamięci ustalony przed pierwszym prototypem |
| Usypianie chunków | 2 | Wymaga poprawnego wykrywania aktywności i wybudzania |
| Temperatura i energia | 2–3 | Pole ciepła od początku w modelu komórki, solver w etapie 3 |
| Przewodzenie ciepła | 3 | Stabilność numeryczna, bilans energii |
| Przemiany fazowe | 3 | Zależą od temperatury i ciśnienia |
| Ciecze i gazy | 2–3 | Ciecze w etapie 2, gazy reaktywne w etapie 3 |
| Atmosfera i ciśnienie | 3 | Osobne pole tła + komórki gazów reaktywnych |
| Chemia data-driven | 4 | Katalog reakcji, walidacja, limity |
| Elektryczność | 5 | Pole przewodzenia, komponenty, obciążenie |
| Magnetyzm | 7 | Pole o zgrubnej rozdzielczości, siły na materiały |
| Mechanika strukturalna | 6 | Rapier2D + sprzężenie dwukierunkowe |
| Automatyka i logika | 8 | Komponenty, sygnały, kolejność aktualizacji |
| Transport materiałów i teleportery | 8 | Przepustowość, kolejki, limity |
| Scenariusze i zadania | 9 | Format danych, walidacja, wersjonowanie |
| Format zapisu i wczytywania | 1 (szkielet), 9 (pełny) | Własna reprezentacja, wersjonowany nagłówek |

### 3.3 Etapy

| Etap | Nazwa | Zakres | Kryterium wyjścia (skrót) |
|---|---|---|---|
| 1 | Fundamenty | Workspace, model komórki, chunk, pętla, render podstawowy, zapis szkieletowy | Deterministyczny krok na pustej i wypełnionej siatce, obraz na ekranie |
| 2 | Pierwszy prototyp symulacji | Piasek, woda, gaz prosty, usypianie chunków, interakcja użytkownika | Stabilna symulacja 1024×768 na sprzęcie referencyjnym |
| 3 | Ciepło i atmosfera | Pole ciepła, przemiany fazowe, ciśnienie, próżnia, uszczelnianie | Bilans energii w tolerancji, brak eksplozji numerycznych |
| 4 | Chemia | Katalog reakcji, spalanie, limity, walidacja | Reakcje deterministyczne i ograniczone zasobowo |
| 5 | Elektryczność | Przewodzenie, źródła, odbiorniki, zwarcia | Poprawność obwodów na zestawie testów |
| 6 | Mechanika | Rapier2D, sprzężenie dwukierunkowe, obciążenie materiałem | Belka ugina się pod ciężarem materiału |
| 7 | Magnetyzm | Pole, siły, interakcje z materiałami | Zachowanie zgodne z modelem, bez niestabilności |
| 8 | Automatyka i funkcje zaawansowane | Logika, sygnały, transport, teleportery | Złożone układy działają deterministycznie |
| 9 | Scenariusze i społeczność | Format scenariuszy, walidacja, wersjonowanie, udostępnianie | Scenariusz z pliku działa bez kodu |

Kolejność etapów 4–7 może zostać zmieniona po uzasadnieniu technicznym (np. jeśli pomiar wykaże, że mechanika jest tańsza niż chemia). Zmiana kolejności nie zmienia kontraktów międzymodułowych.

### 3.4 Zależności między etapami

- Etap 3 wymaga modelu komórki z etapu 1 i usypiania z etapu 2.
- Etap 4 wymaga temperatury i faz z etapu 3.
- Etap 6 wymaga stabilnego kontraktu renderu i zapisu z etapów 1–2.
- Etap 9 wymaga wszystkich formatów danych z etapów 1–8.

---

## 4. Zasady architektoniczne i invarianty

### 4.1 Invarianty nienaruszalne

| ID | Invariant | Uzasadnienie |
|---|---|---|
| I-1 | Silnik symulacji nie zależy od UI, Tauri ani Vue | Testowalność, uruchamianie headless |
| I-2 | Krok symulacji jest deterministyczny przy tym samym stanie wejściowym i tej samej wersji | Odtwarzalność, testy regresyjne, zapis |
| I-3 | Żadna faza nie jest pomijana z powodu budżetu klatki | Pominięcie fazy zmienia fizykę i łamie determinizm |
| I-4 | Czas symulacji, renderu i rzeczywisty są rozdzielone | Brak sprzężenia fizyki z zegarem |
| I-5 | Render nie modyfikuje stanu symulacji | Jednokierunkowy przepływ danych |
| I-6 | Każde pole komórki ma jedno znaczenie | Koniec z wieloznacznym `aux` |
| I-7 | Identyfikatory materiałów są wspólne dla symulacji i renderu | Brak mapowań pośrednich i rozjazdów |
| I-8 | Format zapisu ma własną, wersjonowaną reprezentację | Niezależność od wersji bibliotek zewnętrznych |
| I-9 | Dane treści są walidowane przed użyciem | Brak wykonania nieznanego kodu |
| I-10 | Pamięć jest liczona dla przypadku najgorszego, nie średniego | Brak niekontrolowanych alokacji w kroku |

### 4.2 Zasady projektowe

1. **Jeden właściciel stanu.** Każde pole stanu ma dokładnie jeden moduł zapisujący.
2. **Jawna kolejność.** Kolejność faz jest listą danych, nie kolejnością wywołań w kodzie.
3. **Brak ukrytego globalnego stanu.** Kontekst symulacji jest przekazywany jawnie.
4. **Lokalność pamięci.** Przetwarzanie w obrębie chunka, nie po całej siatce.
5. **Degradacja zamiast utraty.** Przy przeciążeniu zwalniamy jakość, nie poprawność.
6. **Rozszerzalność przez dane.** Nowy materiał lub reakcja nie wymaga nowego kodu fazy.
7. **Wersjonowanie na granicach.** Każdy format ma numer wersji i regułę migracji.
8. **Brak przedwczesnych abstrakcji.** Interfejs powstaje, gdy jest drugi implementator.

### 4.3 Czego architektura świadomie nie robi

- Nie dzieli kodu na dziesiątki crate'ów. Podział jest logiczny wewnątrz `anonbox-sim`.
- Nie wprowadza ECS jako uniwersalnego wzorca. Świat komórkowy to siatka, nie zbiór encji.
- Nie wprowadza serializacji opartej o typy biblioteki fizyki.
- Nie zakłada, że GPU policzy symulację. GPU renderuje; symulacja jest CPU.
- Nie zakłada, że jeden wątek wystarczy, ani że wątki są darmowe.

---

## 5. Workspace, granice modułów i zależności

### 5.1 Struktura workspace

Wymagany układ katalogów:

```
anonbox-format/     # formaty danych, zapis/wczytywanie, walidacja, migracje
anonbox-sim/        # silnik symulacji: świat, pola, fazy, chemia, mechanika
anonbox-render/     # render wgpu/WGSL, kamera, warstwy, snapshoty
anonbox-headless/   # uruchamianie symulacji bez UI (testy, benchmarki, CI)
anonbox-app/        # powłoka Tauri 2, mostek komend, cykl życia aplikacji
ui/                 # Vue 3 + TypeScript, wyłącznie warstwa prezentacji
```

Dopuszczalne dodatkowe elementy: `docs/`, `assets/`, `tools/` (skrypty deweloperskie). Nie tworzymy nowych crate'ów bez uzasadnienia w rejestrze decyzji.

### 5.2 Odpowiedzialności

| Moduł | Odpowiada za | Nie odpowiada za |
|---|---|---|
| `anonbox-format` | Schematy danych, wersje, migracje, walidacja, serializacja | Fizykę, render, UI |
| `anonbox-sim` | Stan świata, kroki, fazy, pola, chemia, mechanika | Format plików, obraz, interfejs |
| `anonbox-render` | Zamiana snapshotu na obraz, kamera, warstwy, shadery | Modyfikację stanu symulacji |
| `anonbox-headless` | Sterowanie symulacją bez okna, pomiary, testy | UI, render produkcyjny |
| `anonbox-app` | Okno, komendy, cykl życia, konfiguracja | Fizykę, reguły symulacji |
| `ui/` | Prezentacja, interakcja, i18n | Obliczenia fizyczne, stan świata |

### 5.3 Kierunek zależności

```
ui ──(komendy/zdarzenia)──> anonbox-app ──> anonbox-sim
                                   │              │
                                   ├──> anonbox-render
                                   └──> anonbox-format
anonbox-headless ──> anonbox-sim, anonbox-format
anonbox-render ──> anonbox-format (typy snapshotu)
anonbox-sim ──> anonbox-format (identyfikatory, wersje)
```

Zakazy:

- `anonbox-sim` nie może zależeć od `anonbox-render`, `anonbox-app` ani `ui/`.
- `anonbox-format` nie może zależeć od `anonbox-sim`.
- `ui/` nie może zawierać logiki fizycznej ani kopii stanu świata poza danymi prezentacyjnymi.

### 5.4 Moduły logiczne wewnątrz `anonbox-sim`

Podział logiczny (moduły języka, nie crate'y):

| Moduł | Zawartość |
|---|---|
| `world` | Siatka, chunki, metadane, indeksy, zapytania o sąsiedztwo |
| `cell` | Model komórki, flagi, konwersje, dostęp do pól |
| `time` | Kolejka kroków, zegary, budżet, polityka przeciążenia |
| `phases` | Rejestr faz, kolejność, uruchamianie, diagnostyka |
| `thermal` | Pole ciepła, przewodzenie, bilans energii, przemiany |
| `atmosphere` | Pola gazów, ciśnienie, przepływ, uszczelnianie |
| `fluids` | Ciecze i gazy reaktywne, ruch, wypór |
| `chemistry` | Katalog reakcji, dopasowanie, limity, kolejki |
| `electric` | Przewodzenie, obwody, obciążenie |
| `magnetic` | Pole magnetyczne, siły |
| `mechanics` | Integracja Rapier2D, sprzężenie z siatką |
| `automation` | Sygnały, komponenty logiczne, transport |
| `scenario` | Warunki początkowe, cele, zdarzenia z danych |

Wydzielenie crate'a jest dopuszczalne tylko wtedy, gdy moduł ma niezależny cykl życia, własne testy i realnego drugiego konsumenta. Do etapu 3 nie przewiduje się wydzieleń.

### 5.5 Zasady testowalności

- `anonbox-sim` musi dać się uruchomić bez okna i bez GPU.
- Każda faza ma test jednostkowy na małej siatce i test całego kroku.
- `anonbox-headless` jest jedynym miejscem uruchamiania benchmarków.
- Testy determinizmu porównują pełny hash stanu po N krokach.

---

## 6. Stack technologiczny i wersje

### 6.1 Wersje zweryfikowane

Weryfikacja: oficjalne źródła (crates.io API, rejestr npm, kanał stable Rust, nodejs.org), data 2026-12-01. Wersje nie zostały zainstalowane ani przetestowane na sprzęcie referencyjnym.

| Technologia | Wersja stabilna | Źródło | Uwagi |
|---|---|---|---|
| Rust | 1.100.1 | kanał stable, 2026-11-27 | Wymagania crate'ów: wgpu 1.87, Tauri 1.92, Rapier 1.86 — spełnione |
| Tauri | 2.13.0 | crates.io | CLI i `@tauri-apps/api` również 2.13.0 |
| wry | 0.58.2 | crates.io | Zależność Tauri; nie pinujemy bezpośrednio |
| wgpu | 30.0.2 | crates.io | Pin dokładny `=30.0.2` |
| Rapier2D | 0.36.1 | crates.io | `enhanced-determinism`, bez `parallel` |
| Vue | 3.5.46 | npm | |
| Vite | 8.4.0 | npm | |
| TypeScript | 6.0.3 (pin) | npm | `latest` = 7.0.2; pin do czasu testu zgodności z `vue-tsc` |
| vue-tsc | 3.3.14 | npm | peer `typescript >=5.0.0`; zgodność z TS 7 niepotwierdzona |
| Node.js | 26.14.0 LTS "Lithium" | nodejs.org | Wymagany przez Vite 8 |
| serde | 1.0.229 | crates.io | |
| zstd | 0.14.5 | crates.io | Kompresja zapisów |
| xxhash-rust | 0.8.21 | crates.io | Hash stanu i chunków |
| jsonschema | 0.63.2 | crates.io | Walidacja scenariuszy i katalogów |
| criterion | 0.8.2 | crates.io | Benchmarki (dev) |
| proptest | 1.12.0 | crates.io | Testy własnościowe (dev) |

### 6.2 Zasady wersjonowania

1. Wersje dokładne (`=`) dla wgpu, Rapiera i Tauri. Zmiana wymaga wpisu w rejestrze decyzji i przejścia testu S-02 lub S-08.
2. TypeScript pinowany do 6.0.3. Podniesienie do 7.x po potwierdzeniu, że `vue-tsc` i narzędzia typów Vue obsługują nowy kompilator.
3. Brak wersji beta, RC i alpha w gałęzi głównej. Tauri 3.0.0-alpha, TypeScript 7.1-beta, vue-i18n 12-alpha — wykluczone.
4. `Cargo.lock` i `package-lock.json` w repozytorium od pierwszego commita.
5. Aktualizacja zależności jest osobnym zadaniem z pomiarem, nie skutkiem ubocznym zmiany funkcji.

### 6.3 Ograniczenia sprzętowe wynikające ze stacku

| Ograniczenie | Wpływ |
|---|---|
| GTX 1060: brak nowych sterowników Game Ready od października 2025 | Każda aktualizacja wgpu wymaga testu S-08 na tej karcie |
| Poziom funkcji DX12 FL 12_1 jako baza | Brak polegania na funkcjach wymagających nowszych sterowników |
| FX-8300: 4 moduły CMT współdzielące FPU i L2, brak AVX2 | Nie wolno wymagać AVX2; równoległość 3–4 wątki to hipoteza do pomiaru |
| WebView2 IPC ~40–60 MB/s | Klatki nigdy nie przechodzą przez IPC; dane renderu zostają w Rust |
| 16 GB RAM | Rozmiar świata i liczba warstw pól ograniczone budżetem pamięci |

### 6.4 Czego stack nie zawiera

Brak Dockera, brak .NET/C# jako stosu głównego, brak Electrona, brak silnika 3D, brak zewnętrznego serwera. Narzędzia pomocnicze (np. Node do budowy UI) nie są częścią aplikacji w czasie działania.

---

## 7. Model danych komórki

### 7.1 Wymagania

Model musi:

1. mieć jednoznaczne znaczenie każdego pola (koniec z `aux` używanym do trzech celów),
2. mieć wspólny identyfikator materiału dla symulacji i renderu,
3. mieć zapas miejsca na flagi i przyszłe stany,
4. być deterministyczny w przetwarzaniu,
5. nie być projektowany wyłącznie pod minimalny rozmiar w bajtach,
6. rozdzielać dane gorące (co krok) od zimnych (rzadko).

### 7.2 Podział gorące/zimne

| Klasa | Dostęp | Przykłady |
|---|---|---|
| Gorące | Każdy krok, każda komórka | materiał, masa, temperatura, flagi |
| Ciepłe | Co kilka kroków lub przy aktywności | ładunek, żywotność, stan logiczny |
| Zimne | Rzadko, na żądanie | pochodzenie, metadane scenariusza, historia |

Dane gorące są w układzie SoA w obrębie chunka. Dane zimne są w osobnych strukturach, adresowanych przez stabilny identyfikator komórki.

### 7.3 Pola gorące

| Pole | Typ kandydat | Znaczenie | Uwagi |
|---|---|---|---|
| `material` | `u16` | Identyfikator materiału z katalogu | Wspólny z renderem; 65535 = pustka |
| `mass` | `u16` | Ilość materiału w komórce w jednostkach umownych | 0 = brak materiału |
| `temperature` | `i32` | Temperatura w milikelwinach | Arytmetyka stałoprzecinkowa, deterministyczna |
| `flags` | `u32` | Flagi stanu i zachowania | Zapas bitów; brak recyklingu znaczeń |

`flags` ma rezerwę i nie może być przeciążane semantycznie. Przykładowe grupy bitów: stan fazowy, ruch, palność, przewodzenie, uszczelnienie, znacznik kroku. Dokładna mapa bitów jest ustalana w etapie 1 i wersjonowana.

### 7.4 Pola ciepłe i zimne

| Pole | Typ kandydat | Znaczenie | Kiedy używane |
|---|---|---|---|
| `charge` | `i16` | Ładunek elektryczny komórki | Etap 5 |
| `life` | `u16` | Pozostały czas życia efektu | Etap 2+ |
| `logic_state` | `u8` | Stan komponentu automatyki | Etap 8 |
| `origin` | `u32` | Identyfikator źródła lub scenariusza | Zimne |

Zasada: nowa funkcja dodaje **nowe nazwane pole**, nie nowe znaczenie istniejącego. Pola są grupowane w bloki funkcjonalne i alokowane tylko, gdy funkcja jest włączona.

### 7.5 Identyfikatory materiałów

- Jeden katalog materiałów w `anonbox-format`.
- `material: u16` jest identyfikatorem indeksowanym w katalogu, nie dowolnym kluczem.
- Render otrzymuje ten sam identyfikator i korzysta z tabeli właściwości wizualnych.
- Brak osobnego `u8` identyfikatora renderu. Jeśli render potrzebuje mniejszego zakresu, używa mapowania wewnętrznego, ale kontrakt pozostaje `u16`.
- Pustka ma zarezerwowany identyfikator i nie jest materiałem.

### 7.6 Stan fazowy

Stan fazowy nie jest osobnym polem. Jest wyprowadzany z materiału i flag. Przemiana fazowa zmienia `material` i aktualizuje flagi w jednej operacji, co zapobiega niespójności.

### 7.7 Wersjonowanie modelu

Model komórki ma numer wersji zapisywany w pliku. Zmiana znaczenia pola wymaga nowej wersji i migracji. Dodanie pola z domyślną wartością nie wymaga migracji, ale wymaga wpisu w rejestrze.

### 7.8 Ograniczenia jawnie odrzucone

- `aux` o wielu znaczeniach — odrzucone.
- Typy wybierane wyłącznie dla oszczędności pamięci — odrzucone, jeśli utrudniają poprawność.
- Zmienna długość rekordu komórki — odrzucona, psuje lokalność i determinizm dostępu.
- Identyfikator materiału jako tekst — odrzucony w gorącej ścieżce.

---

## 8. Pamięć, layout i chunk 64×64

### 8.1 Wybór chunka

Chunk ma 64×64 = 4096 komórek. Uzasadnienie:

- mieści się w całości w cache L1/L2 procesora przy wybranych typach pól,
- jest jednostką usypiania i brudzenia,
- pozwala liczyć lokalne sumy i wykrywać aktywność bez skanowania świata,
- jest wystarczająco duży, by narzut pętli był mały, i wystarczająco mały, by usypianie miało sens.

Hipoteza do pomiaru: 64×64 jest lepsze od 32×32 i 128×128 na FX-8300. Test w S-01.

### 8.2 Układ pamięci

- Świat jest tablicą chunków w układzie wierszowym.
- W chunku dane gorące są w układzie SoA: osobne tablice dla materiału, masy, temperatury i flag.
- Indeks w chunku: `y * 64 + x`, bez wcięć i paddingów między wierszami.
- Sąsiedztwo między chunkami jest rozwiązywane przez indeks chunków, nie przez wskaźniki.
- Brak globalnych tablic SoA dla całego świata w gorącej ścieżce. Globalne widoki są budowane tylko dla faz wymagających dostępu całościowego (np. solver ciśnienia) i tylko na czas fazy.

### 8.3 Rozmiar komórki

Kandydat: 12–16 bajtów danych gorących na komórkę (materiał 2, masa 2, temperatura 4, flagi 4, rezerwa 0–4). Dla 1024×768 (786 432 komórek) daje to 9,4–12,6 MB. Dla 2048×2048 (4 194 304) — 50–67 MB. Do tego pola ciągłe i metadane.

Dokładny rozmiar jest ustalany po pomiarze w S-01. Nie optymalizujemy rozmiaru kosztem jednoznaczności pól.

### 8.4 Metadane chunka

| Pole | Znaczenie |
|---|---|
| `awake` | Czy chunk wymaga przetwarzania |
| `active_bbox` | Najmniejszy prostokąt zmienionych komórek |
| `last_active_step` | Krok ostatniej aktywności |
| `neighbor_mask` | Którzy sąsiedzi mogą wymagać wybudzenia |
| `content_hash` | Hash zawartości do wykrywania zmian i testów |
| `field_version` | Licznik zmian pól ciągłych |

### 8.5 Usypianie

Zasady:

1. Chunk usypia, gdy przez N kolejnych kroków nie zmienił się żaden jego gorący bajt i nie ma aktywnego wpływu z zewnątrz.
2. Wybudzenie następuje przy zmianie w chunku lub w sąsiedzie, który może wpływać na granicę.
3. Usypianie nie może zmieniać wyniku symulacji. Test: stan po N krokach z usypianiem i bez musi być identyczny.
4. Pola ciągłe mają własną aktywność; chunk śpiący nadal może być źródłem ciepła lub ciśnienia.
5. Fazy globalne (ciśnienie, elektryczność) mogą wymagać wybudzenia całych regionów. Region jest wyznaczany przed fazą, nie w trakcie.

### 8.6 Budżet pamięci

| Pozycja | 1024×768 | 2048×2048 | Uwaga |
|---|---|---|---|
| Komórki gorące | ~10–13 MB | ~50–67 MB | Zależy od finalnego rozmiaru rekordu |
| Metadane chunków | < 1 MB | < 1 MB | 12×16 i 32×32 chunków |
| Pole ciepła | ~3–6 MB | ~17–34 MB | Zależy od precyzji |
| Atmosfera tła | ~12–25 MB | ~67–134 MB | 4 pola o zgrubnej rozdzielczości |
| Elektryczność | ~3–6 MB | ~17–34 MB | Etap 5 |
| Magnetyzm | ~1,5–3 MB | ~8–17 MB | Pole zgrubne |
| Rapier2D | zależne od liczby brył | j.w. | Limit brył w scenariuszu |
| Suma orientacyjna | ~30–55 MB | ~160–290 MB | Mieści się w 16 GB, ale nie dowolnie |

Liczby są szacunkami projektowymi, nie pomiarami. Dokładne wartości po S-01 i S-03.

### 8.7 Zasady alokacji

- Wszystkie bufory o rozmiarze zależnym od świata są alokowane przy tworzeniu świata.
- Krok symulacji nie alokuje pamięci na stercie w ścieżce gorącej.
- Bufory robocze są wielokrotnego użytku i mają stały rozmiar.
- Zmiana rozmiaru świata tworzy nowy świat; nie ma reallokacji w trakcie.

---

## 9. Kontrakt symulacja–render

### 9.1 Zasada

Render czyta niezmienny snapshot. Nie widzi stanu mutowalnego. Nie może wpływać na symulację. Kontrakt jest wersjonowany i jawny.

### 9.2 Model przekazywania

- Symulacja i render działają w tym samym procesie natywnym.
- Symulacja publikuje snapshot przez podwójne buforowanie: zapis do bufora zapasowego, atomowa zamiana indeksu, odczyt przez render.
- Brak kopiowania całej siatki na każdą klatkę. Przekazywane są: nagłówek, lista brudnych chunków, dane brudnych chunków, stan brył, zdarzenia efektów.
- UI (Vue) nie otrzymuje klatek. Otrzymuje metryki i zdarzenia przez komendy Tauri.

### 9.3 Zawartość snapshotu

| Sekcja | Zawartość | Wersjonowana |
|---|---|---|
| Nagłówek | Wersja kontraktu, numer sekwencji, wymiary, krok symulacji | Tak |
| Siatka | Lista brudnych chunków i ich dane: materiał, masa, temperatura skwantowana, flagi | Tak |
| Tło | Pola atmosfery, ciśnienia, ciepła w rozdzielczości pola | Tak |
| Bryły | Pozycje, orientacje, kształty, stan kolizji | Tak |
| Efekty | Dym, iskry, cząstki wizualne (nie wpływają na fizykę) | Tak |
| Metryki | Czasy faz, liczba aktywnych chunków, zaległość kroków | Nie (diagnostyka) |

### 9.4 Kwantyzacja

- Temperatura w snapshocie jest kwantyzowana do poziomu wystarczającego dla wizualizacji (np. 1 K), ale symulacja zachowuje pełną precyzję.
- Masa może być agregowana wizualnie, jeśli render nie potrzebuje dokładnej wartości.
- Kwantyzacja jest opisana w kontrakcie i nie może zmieniać się bez zmiany wersji.

### 9.5 Brudzenie

- Chunk jest oznaczany jako brudny, gdy zmieni się którykolwiek bajt jego danych gorących lub pól widocznych.
- Render może ograniczyć aktualizacje do widocznego obszaru kamery.
- Brak brudzenia przy braku zmian. Brak pełnego odświeżania co klatkę.

### 9.6 Zgodność identyfikatorów

- `material: u16` w snapshocie jest tym samym identyfikatorem co w symulacji.
- Tabela właściwości wizualnych jest częścią katalogu materiałów i ma ten sam numer wersji.
- Brak mapowania `u16` → `u8` w kontrakcie. Render może mapować wewnętrznie, ale nie zmienia to danych wejściowych.

### 9.7 Wersjonowanie kontraktu

- Numer wersji kontraktu jest w nagłówku snapshotu.
- Niezgodność wersji jest błędem wykrywanym przy starcie, nie w trakcie działania.
- Zmiana układu pól lub znaczenia kwantyzacji wymaga nowej wersji.

### 9.8 Czego kontrakt nie zawiera

- Wskaźników i referencji do struktur symulacji.
- Typów Rapiera w interfejsie.
- Danych UI, tekstów i tłumaczeń.
- Pełnej historii stanu.

### 9.9 Testy kontraktu

1. Snapshot po N krokach jest identyczny dla tej samej sekwencji wejść.
2. Render nie zmienia hasha stanu symulacji.
3. Brak brudnych chunków oznacza brak zmian w obrazie.
4. Niezgodna wersja kontraktu zatrzymuje start z czytelnym błędem.

---

## 10. Czas, pętla symulacji i determinizm

### 10.1 Trzy czasy

| Czas | Definicja | Właściciel | Zastosowanie |
|---|---|---|---|
| Czas symulacji | `krok × dt_sim` | `anonbox-sim` | Fizyka, scenariusze, zapis |
| Czas renderu | znacznik prezentacji klatki | `anonbox-render` | Animacja, interpolacja wizualna |
| Czas rzeczywisty | zegar systemowy | `anonbox-app` | Tempo uruchamiania kroków, metryki |

`dt_sim` jest stałe. Nie zależy od liczby klatek ani od obciążenia. Wartość domyślna: 1/60 s. Zmiana `dt_sim` jest zmianą modelu fizycznego i wymaga nowej wersji symulacji.

### 10.2 Pętla

1. Aplikacja mierzy czas rzeczywisty od poprzedniej iteracji.
2. Akumulator czasu dodaje zmierzony interwał, ograniczony maksymalnym interwałem (klatka nie może dodać dowolnie dużo).
3. Dopóki akumulator ≥ `dt_sim`, wykonaj jeden pełny krok symulacji i odejmij `dt_sim`.
4. Render publikuje najnowszy snapshot. Render może interpolować wizualnie między krokami, ale nie zmienia stanu.
5. UI otrzymuje metryki i zdarzenia, nie stan świata.

### 10.3 Zakaz pomijania faz

Żadna faza nie jest pomijana z powodu braku czasu. Dopuszczalne reakcje na przeciążenie:

| Poziom | Warunek | Reakcja |
|---|---|---|
| 0 | Zaległość ≤ 1 krok | Normalna praca |
| 1 | Zaległość 2–4 kroki | Render obniża jakość efektów, symulacja bez zmian |
| 2 | Zaległość 5–30 kroków | Render ogranicza liczbę aktualizacji, symulacja nadal wykonuje wszystkie kroki |
| 3 | Zaległość > 30 kroków | Symulacja wstrzymana, UI pokazuje „zaległość”, użytkownik decyduje o zwolnieniu tempa |

Wstrzymanie jest jawne i odwracalne. Nie ma cichego gubienia kroków. Nie ma „doganiania” przez pomijanie faz.

### 10.4 Kolejka kroków

- Kolejka przechowuje żądania wykonania kroku z numerem sekwencji.
- Kroki są wykonywane w kolejności, bez współbieżności między krokami.
- W obrębie kroku fazy mogą być równoległe tylko wtedy, gdy nie mają zależności danych; kolejność efektów musi być deterministyczna.
- Brak równoległości między krokami. Krok N+1 nie startuje przed zakończeniem N.

### 10.5 Deterministyczność

Wymagania:

1. Stała kolejność faz zdefiniowana jako dane.
2. Stała kolejność iteracji komórek: wierszami, w obrębie chunka, chunki wierszami.
3. Arytmetyka stałoprzecinkowa tam, gdzie to możliwe (temperatura, masa, energia).
4. Brak zależności od czasu rzeczywistego, kolejności wątków i adresów pamięci.
5. Brak niedeterministycznych kontenerów w ścieżce decyzyjnej.
6. Redukcje równoległe mają stałą kolejność sumowania.
7. Liczby zmiennoprzecinkowe tylko tam, gdzie są konieczne, z jawną tolerancją i bez zależności od FMA.

### 10.6 Flaga STEP_PARITY

Stan zawiera licznik kroków i flagę parzystości. Flaga:

- jest zapisywana w pliku,
- jest częścią hasha stanu,
- pozwala wykryć kontynuację od niewłaściwego kroku,
- jest sprawdzana przy wczytywaniu i przy testach.

Brak flagi parzystości w poprzedniej propozycji był błędem audytu (C-04). Zostaje naprawiony.

### 10.7 Hash stanu

Hash obejmuje: licznik kroku, flagę parzystości, wszystkie pola gorące, pola ciągłe w pełnej precyzji, stan brył w reprezentacji własnej, stan generatora liczb losowych. Nie obejmuje metryk, tekstów i danych prezentacyjnych.

Test determinizmu: dwa niezależne uruchomienia z tym samym wejściem dają identyczny hash po N krokach. Test w S-07.

### 10.8 Losowość

- Generator liczb losowych ma jawny stan i jest zapisywany.
- Brak losowości w decyzjach fizycznych, chyba że scenariusz jawnie ją włączy.
- Losowość wizualna (efekty) jest oddzielona od stanu symulacji i nie wpływa na hash.

### 10.9 Zapis i odtwarzanie

- Zapis zawiera pełny stan, licznik kroku i flagę parzystości.
- Odtwarzanie wykonuje te same kroki z tym samym wejściem.
- Wejście użytkownika jest rejestrowane jako zdarzenia z numerem kroku, nie jako stan pośredni.

### 10.10 Testy czasu

1. Pusty świat: 10 000 kroków bez zmian hasha.
2. Świat aktywny: hash identyczny przy różnym tempie klatek.
3. Przeciążenie: liczba wykonanych kroków równa liczbie żądań, brak pominiętych faz.
4. Wstrzymanie i wznowienie: stan identyczny jak bez wstrzymania.
5. Zapis i odczyt w połowie: kontynuacja daje ten sam hash.

---

## 11. Ciepło, energia i temperatura

### 11.1 Model

Każda komórka ma temperaturę i pojemność cieplną wynikającą z materiału i masy. Energia wewnętrzna jest funkcją temperatury, masy i pojemności. Przewodzenie ciepła przenosi energię między sąsiadami zgodnie z przewodnością materiałów.

### 11.2 Wymagania

1. Stabilność numeryczna: schemat nie może generować oscylacji ani ujemnych pojemności.
2. Bilans energii: suma energii w układzie zamkniętym nie rośnie.
3. Brak arbitralnego clampowania transferu jako gwarancji stabilności.
4. Przemiany fazowe pobierają lub oddają ciepło utajone.
5. Pusta komórka ma zdefiniowaną pojemność (powietrze lub próżnia).
6. Wynik nie zależy od kolejności par w stopniu większym niż zdefiniowana tolerancja.

### 11.3 Schemat

Kandydat: wymiana parami z współczynnikiem wynikającym z przewodności i pojemności, z ograniczeniem wynikającym z fizyki, nie z arbitralnej stałej. Warianty:

| Wariant | Zaleta | Ryzyko |
|---|---|---|
| Wymiana parami (pairwise) | Prosty, lokalny, łatwy bilans | Wolna zbieżność, zależność od kolejności |
| Solver dyfuzyjny na siatce | Szybszy rozlew | Wymaga iteracji i kontroli stabilności |
| Schemat niejawny | Stabilny przy dużych krokach | Kosztowny, trudny determinizm |

Decyzja o wariancie: `OCZEKUJE NA TEST` (S-03). Do czasu pomiaru obowiązuje wymiana parami z współczynnikiem ≤ 0,20 i jawnym bilansem.

### 11.4 Bilans energii

Po każdej fazie cieplnej sprawdzany jest bilans: energia przed = energia po + straty zdefiniowane. Naruszenie powyżej tolerancji jest błędem testu, nie korektą w locie. Korekta „w locie” maskuje błędy i jest zabroniona.

### 11.5 Temperatura a stan fazowy

- Przemiana fazowa jest wyzwalana progiem temperatury i ciśnienia.
- Ciepło utajone jest odejmowane od źródła i dodawane do celu.
- Przemiana nie może tworzyć ani niszczyć masy.
- Przemiana jest wykonywana w fazie przemian, nie w fazie przewodzenia.

### 11.6 Zakresy i reprezentacja

- Temperatura w milikelwinach jako `i32` daje zakres ok. ±2,1 mln K — wystarczający.
- Wartości skrajne są ograniczone zakresem materiału, nie globalnym clampem.
- Brak `NaN` i `inf` w stanie; pojawienie się jest błędem krytycznym.

### 11.7 Sprzężenie z innymi systemami

| System | Sprzężenie |
|---|---|
| Atmosfera | Temperatura wpływa na ciśnienie i gęstość |
| Chemia | Reakcje mają progi temperatury i wydzielają ciepło |
| Elektryczność | Prąd wydziela ciepło |
| Mechanika | Brak bezpośredniego wpływu; temperatura może zmieniać materiał |
| Render | Temperatura wpływa na kolor i efekty |

### 11.8 Testy

1. Pręt z jednym gorącym końcem: profil temperatury monotoniczny, bez oscylacji.
2. Układ zamknięty: energia stała w tolerancji.
3. Przemiana fazowa: masa zachowana, ciepło utajone rozliczone.
4. Skrajne wartości: brak `NaN`, brak przepełnienia.
5. Determinizm: hash identyczny przy różnych podziałach pracy.

---

## 12. Atmosfera, gazy, ciśnienie i próżnia

### 12.1 Zakres

Atmosfera nie jest pojedynczym „poziomem tlenu”. Model obejmuje:

1. skład gazów (co najmniej kilka składników),
2. masę gazu w objętości,
3. temperaturę gazu,
4. ciśnienie,
5. ściśliwość i przepływ,
6. uszczelnianie przez ściany,
7. próżnię jako stan jawny.

### 12.2 Architektura dwuwarstwowa

| Warstwa | Rozdzielczość | Zawartość | Rola |
|---|---|---|---|
| Tło | Zgrubna (kandydat 4×4 komórki) | Mieszanka gazów, ciśnienie, temperatura | Otoczenie, wiatr, dyfuzja na dużą skalę |
| Gazy reaktywne | Pełna (komórki) | Gazy aktywne, dym, para | Reakcje, interakcje lokalne |

Uzasadnienie: pełna rozdzielczość dla wszystkich gazów jest zbyt kosztowna pamięciowo i obliczeniowo. Tło o zgrubnej rozdzielczości daje globalne zachowanie atmosfery, a komórki gazów reaktywnych obsługują lokalną fizykę.

Decyzja o rozdzielczości tła: `OCZEKUJE NA TEST` (S-03). 4×4 to wartość domyślna, nie zatwierdzona.

### 12.3 Skład i masa

- Każde pole tła przechowuje masę (lub gęstość) składników, nie tylko sumę.
- Skład jest wektorem o stałej liczbie składników w danym scenariuszu.
- Suma mas jest zachowana przy przepływie i mieszaniu.
- Reakcje zużywają i produkują składniki wg stechiometrii z katalogu.

### 12.4 Ciśnienie

- Ciśnienie jest funkcją masy, temperatury i objętości (równanie stanu gazu).
- Ściśliwość jest jawna: gaz może być zagęszczony w mniejszej objętości.
- Przepływ odbywa się z obszarów o wyższym ciśnieniu do niższego, z ograniczeniem prędkości.
- Brak przepływu przez ściany szczelne.
- Próżnia ma ciśnienie bliskie zeru i zdefiniowaną pojemność cieplną.

### 12.5 Uszczelnianie

- Materiał ma flagę szczelności.
- Szczelność jest liczona lokalnie: komórka szczelna blokuje przepływ w danym kierunku.
- Nieszczelność (dziura) powoduje przepływ zgodny z różnicą ciśnień.
- Uszczelnianie nie może zależeć od kolejności iteracji w sposób zmieniający wynik.

### 12.6 Solver

Kandydaci:

| Wariant | Opis | Ryzyko |
|---|---|---|
| MAC grid na tle | Pola prędkości na krawędziach, ciśnienie w środkach | Złożoność, koszt iteracji |
| Komórkowy przepływ lokalny | Prosty, lokalny | Wolna propagacja ciśnienia |
| Hybryda | Tło MAC, komórki lokalne | Dwa modele do uzgodnienia |

Decyzja: `OCZEKUJE NA TEST` (S-03). Do czasu pomiaru: lokalny przepływ na tle z ograniczoną liczbą iteracji, bez pełnego solvera globalnego.

### 12.7 Bilans masy

Po każdej fazie atmosfery sprawdzany jest bilans masy składników. Naruszenie powyżej tolerancji jest błędem. Wyciek przez granicę świata jest jawnie zdefiniowany (warunek brzegowy), nie przypadkowy.

### 12.8 Sprzężenie z komórkami

- Komórka gazu reaktywnego ma masę i temperaturę, a jej obecność wpływa na tło.
- Kondensacja i parowanie przenoszą masę między komórką a tłem.
- Dym jest reprezentowany jako komórki lub efekty wizualne — decyzja `OCZEKUJE NA TEST` (S-03). Domyślnie: dym jako komórki o niskiej masie, bo wpływa na fizykę.

### 12.9 Wydajność

- Pola tła są aktualizowane rzadziej niż komórki (kandydat: co 2–4 kroki), z jawnym licznikiem i bez wpływu na determinizm.
- Regiony nieaktywne są pomijane przez maskę aktywności.
- Rozmiar pola tła dla 2048×2048 przy 4×4: 512×512 = 262 144 punktów na składnik.

### 12.10 Części oznaczone jako eksperymentalne

| Element | Status |
|---|---|
| Dokładne równanie stanu | Eksperymentalne, do walidacji |
| Rozdzielczość tła | Eksperymentalne, S-03 |
| Model dymu | Eksperymentalne, S-03 |
| Sprzężenie tło–komórki | Eksperymentalne, S-03 |
| Uszczelnianie kierunkowe | Eksperymentalne, S-03 |

Elementy eksperymentalne nie mogą być traktowane jako gwarantowane w scenariuszach oznaczonych jako stabilne.

### 12.11 Testy

1. Zamknięta komora: masa i ciśnienie stabilne.
2. Nieszczelność: przepływ zgodny z różnicą ciśnień.
3. Próżnia: brak samorzutnego pojawienia się gazu.
4. Ogrzewanie zamkniętej komory: ciśnienie rośnie zgodnie z modelem.
5. Determinizm: hash identyczny przy różnych kolejnościach regionów.

---

## 13. Automaty komórkowe: fazy, kolejność, ciecze i gazy

### 13.1 Kolejność faz

Kolejność jest listą danych, wersjonowaną. Domyślna kolejność:

| Nr | Faza | Wejście | Wyjście |
|---|---|---|---|
| 1 | Wejście użytkownika | Zdarzenia | Zmiany komórek |
| 2 | Ruch cieczy | Masa, flagi | Nowe pozycje masy |
| 3 | Ruch gazów reaktywnych | Masa, ciśnienie | Nowe pozycje masy |
| 4 | Przewodzenie ciepła | Temperatury | Nowe temperatury |
| 5 | Przemiany fazowe | Temperatura, ciśnienie | Nowe materiały |
| 6 | Chemia | Materiały, temperatura | Nowe materiały, ciepło |
| 7 | Elektryczność | Ładunki, przewodność | Nowe ładunki, ciepło |
| 8 | Magnetyzm | Pole, materiały | Siły, ruch |
| 9 | Mechanika | Bryły, siatka | Pozycje, kontakt |
| 10 | Automatyka | Sygnały | Stany komponentów |
| 11 | Transport i teleportery | Kolejki | Przeniesienia masy |
| 12 | Zdarzenia scenariusza | Warunki | Zmiany świata |
| 13 | Zamknięcie kroku | Stan | Hash, licznik, parzystość |

Fazy 7–11 są aktywne dopiero od odpowiednich etapów. Ich pozycja w kolejności jest ustalona z góry, aby uniknąć późniejszych zmian wpływających na determinizm.

Numery faz w tej tabeli nie są numerami etapów z rozdz. 3. Etap określa zakres funkcji, faza określa miejsce w kroku symulacji.

### 13.2 Deterministyczne przetwarzanie komórek

Problem: przetwarzanie w miejscu (in-place) zależy od kolejności i może przenosić masę wielokrotnie w jednym kroku. Rozwiązanie:

- Każda faza ruchu czyta z bufora wejściowego i zapisuje do bufora wyjściowego.
- Po fazie następuje zamiana buforów.
- Kolejność iteracji jest stała: wiersze, potem kolumny w chunku, potem chunki.
- Komórka przeniesiona w danym kroku jest oznaczana flagą „przetworzona w tym kroku”, aby nie była przenoszona ponownie.

Wariant alternatywny: podwójne buforowanie bez flag. Wybór: `OCZEKUJE NA TEST` (S-01/S-07). Domyślnie: bufory + flaga kroku.

### 13.3 Ciecze

- Ciecz ma masę i dąży do wyrównania poziomu.
- Ruch: w dół, potem na boki, z ograniczeniem prędkości.
- Wypór: ciała o mniejszej gęstości unoszą się.
- Mieszanie: dwa materiały ciekłe mogą się mieszać lub nie, zależnie od danych materiału.
- Rozpływanie: masa może się rozdzielać na sąsiednie komórki z zachowaniem sumy.

### 13.4 Gazy

- Gaz wypełnia dostępną objętość.
- Ruch zależny od ciśnienia i temperatury.
- Gazy reaktywne są komórkami; tło atmosfery jest osobnym polem.
- Gaz może być wyparty przez ciecz lub ciało stałe.

### 13.5 Materiały sypkie

- Piasek i podobne opadają, tworząc stosy.
- Kąt usypu wynika z danych materiału.
- Brak symulacji ziaren; model komórkowy z regułami przesypu.

### 13.6 Ciała stałe

- Ciało stałe nie płynie, ale może się przesuwać jako całość (mechanika) lub odpadać (utrata podparcia).
- Wytrzymałość strukturalna jest częścią mechaniki, nie automatu komórkowego.
- Materiał stały może ulec zniszczeniu i zamienić się w odłamki.

### 13.7 Zamknięcie kroku

Po wszystkich fazach:

1. Zaktualizuj licznik kroku i flagę parzystości.
2. Policz hash stanu (lub jego inkrementalną aktualizację).
3. Oznacz brudne chunki.
4. Zaktualizuj maski aktywności.
5. Opublikuj snapshot.

### 13.8 Testy

1. Piasek tworzy stos o stabilnym kącie.
2. Woda wyrównuje poziom w naczyniu.
3. Gaz wypełnia zamkniętą komorę.
4. Masa jest zachowana w każdej fazie ruchu.
5. Brak wielokrotnego przeniesienia tej samej masy w jednym kroku.
6. Hash identyczny przy różnych rozmiarach chunków roboczych (jeśli równoległość jest używana).

---

## 14. Chemia data-driven

### 14.1 Zasada

Reakcje są danymi, nie kodem. Katalog reakcji jest ładowany, walidowany i wersjonowany. Silnik nie zawiera wiedzy chemicznej zapisanej w kodzie.

### 14.2 Model reakcji

Reakcja opisuje:

| Element | Znaczenie |
|---|---|
| Identyfikator | Stabilny klucz reakcji |
| Substraty | Materiały i minimalne ilości |
| Produkty | Materiały i ilości |
| Warunki | Temperatura, ciśnienie, obecność katalizatora |
| Energia | Ciepło wydzielone lub pochłonięte |
| Szybkość | Prawdopodobieństwo lub czas w krokach |
| Ograniczenia | Maksymalna liczba wystąpień, limit zasobów |

### 14.3 Dopasowanie

- Reakcja jest sprawdzana lokalnie w komórce i jej sąsiedztwie.
- Kolejność sprawdzania jest stała (kolejność w katalogu, potem według priorytetu).
- Reakcja zużywa substraty w całości lub w zdefiniowanej porcji; nie ma częściowego zużycia bez reguły.
- Wynik jest deterministyczny: brak losowości poza jawnym prawdopodobieństwem z zapisanym stanem generatora.

### 14.4 Limity

| Limit | Wartość domyślna | Uzasadnienie |
|---|---|---|
| Reakcje na komórkę na krok | 1 | Zapobiega kaskadzie |
| Reakcje na chunk na krok | limit zależny od rozmiaru | Kontrola kosztu |
| Łańcuch reakcji | limit głębokości | Zapobiega nieskończonym pętlom |
| Całkowita liczba reakcji na krok | limit globalny | Przeciążenie |

Limity są konfigurowalne w scenariuszu w dozwolonym zakresie. Przekroczenie limitu nie jest błędem; jest raportowane w metrykach.

### 14.5 Spalanie

- Spalanie jest reakcją z paliwem, utleniaczem i ciepłem.
- Przebieg jest stopniowy, nie natychmiastowy: paliwo zamienia się w produkty w czasie.
- Dym i popiół są produktami.
- Brak wybuchu całej chmury paliwa w jednym kroku.

### 14.6 Walidacja katalogu

1. Każdy substrat i produkt istnieje w katalogu materiałów.
2. Ilości są dodatnie i w dozwolonym zakresie.
3. Reakcja nie tworzy masy z niczego powyżej tolerancji.
4. Brak cykli bez strat energii.
5. Wersja katalogu jest zgodna z wersją silnika.
6. Schemat jest zgodny z `anonbox-format`.

### 14.7 Wersjonowanie

- Katalog ma numer wersji i sumę kontrolną.
- Scenariusz zapisuje wersję katalogu, na której powstał.
- Niezgodność wersji jest raportowana; migracja jest jawna.

### 14.8 Testy

1. Reakcja zużywa dokładnie zdefiniowane ilości.
2. Masa przed i po jest zgodna w tolerancji.
3. Energia jest rozliczona.
4. Limit reakcji zatrzymuje kaskadę.
5. Katalog z błędem jest odrzucany z czytelnym komunikatem.
6. Hash identyczny przy różnych kolejnościach regionów.

---

## 15. Elektryczność

### 15.1 Model

- Przewodniki mają przewodność i pojemność.
- Źródła mają napięcie i ograniczenie prądu.
- Odbiorniki pobierają moc i wydzielają ciepło.
- Izolatory blokują przepływ.
- Zwarcie jest wykrywane i raportowane.

### 15.2 Reprezentacja

- Ładunek lub potencjał jest polem na siatce.
- Komponenty (źródła, oporniki, przełączniki) są bytami w świecie, nie tylko komórkami.
- Połączenia są wyznaczane przez sąsiedztwo przewodników.
- Obwód jest analizowany jako graf lub jako lokalne równania, zależnie od wariantu.

### 15.3 Warianty solvera

| Wariant | Zaleta | Ryzyko |
|---|---|---|
| Lokalne wyrównywanie potencjału | Proste, lokalne | Wolna zbieżność, słabe dla dużych obwodów |
| Graf obwodów | Poprawne dla komponentów | Złożoność, koszt przebudowy grafu |
| Hybryda | Komponenty jako graf, przewodniki jako pole | Dwa modele do uzgodnienia |

Decyzja: `OCZEKUJE NA TEST` (S-04). Do czasu pomiaru: lokalne wyrównywanie potencjału z ograniczoną liczbą iteracji.

### 15.4 Aktualizacja

- Obwód jest przebudowywany tylko przy zmianie topologii.
- Wartości są aktualizowane co krok lub co N kroków, z jawnym licznikiem.
- Kolejność aktualizacji jest stała.
- Brak zależności od kolejności wątków.

### 15.5 Sprzężenia

| System | Sprzężenie |
|---|---|
| Ciepło | Prąd wydziela ciepło zgodnie z mocą |
| Chemia | Elektroliza jako reakcja z warunkiem ładunku |
| Mechanika | Brak bezpośredniego wpływu |
| Automatyka | Sygnały sterują przełącznikami |

### 15.6 Bezpieczeństwo modelu

- Brak nieograniczonego prądu: źródła mają limit.
- Zwarcie nie może wygenerować nieskończonego ciepła w jednym kroku.
- Wartości są ograniczone zakresem, ale ograniczenie wynika z modelu, nie z arbitralnego clampu.

### 15.7 Testy

1. Prosty obwód: żarówka świeci, prąd zgodny z prawem Ohma.
2. Zwarcie: wykryte, ciepło ograniczone.
3. Przełącznik: zmiana stanu natychmiastowa w kolejnym kroku.
4. Rozgałęzienie: prądy sumują się poprawnie.
5. Determinizm: hash identyczny przy różnych kolejnościach regionów.

---

## 16. Magnetyzm

### 16.1 Model

- Pole magnetyczne jest polem o zgrubnej rozdzielczości (kandydat: 4×4 lub 8×8 komórki).
- Materiały ferromagnetyczne reagują na pole i mogą je wzmacniać.
- Przewodniki z prądem wytwarzają pole.
- Siły działają na materiały magnetyczne i na przewodniki z prądem.

### 16.2 Uzasadnienie zgrubnej rozdzielczości

Pełne pole wektorowe na każdej komórce jest kosztowne pamięciowo i obliczeniowo. Pole zgrubne wystarcza do efektów wizualnych i mechanicznych w skali świata. Decyzja o rozdzielczości: `OCZEKUJE NA TEST` (S-06).

### 16.3 Aktualizacja

- Pole jest liczone z rozkładu źródeł (prądy, magnesy trwałe).
- Aktualizacja rzadsza niż krok symulacji, z jawnym licznikiem.
- Siły są aplikowane w fazie magnetyzmu, przed mechaniką.
- Brak sprzężenia zwrotnego, które mogłoby oscylować bez tłumienia.

### 16.4 Ograniczenia

- Brak relatywistyki.
- Brak indukcji elektromagnetycznej w etapie 7 (odłożone).
- Pole nie wpływa na ciepło bezpośrednio.

### 16.5 Testy

1. Magnes przyciąga materiał ferromagnetyczny.
2. Przewodnik z prądem wytwarza pole o oczekiwanym kierunku.
3. Brak sił na materiałach nieaktywnych magnetycznie.
4. Stabilność: brak oscylacji bez tłumienia.
5. Determinizm: hash identyczny przy różnych kolejnościach regionów.

---

## 17. Mechanika strukturalna i integracja Rapier2D

### 17.1 Zakres

Mechanika obejmuje bryły sztywne, złącza, kolizje i sprzężenie ze światem komórkowym. Nie obejmuje deformacji plastycznych ani symulacji ziaren.

### 17.2 Rapier2D

- Silnik: Rapier2D 0.36.1.
- Konfiguracja: `enhanced-determinism` włączone, `parallel` wyłączone.
- Reprezentacja brył i złączy jest własna (`anonbox-format`), nie oparta o typy serializacji Rapiera.
- Uzasadnienie: Rapier 0.36.0 zmienił format snapshotów, co łamie zapisy. Własna reprezentacja jest stabilna niezależnie od wersji biblioteki.

### 17.3 Sprzężenie dwukierunkowe

Wymagane są oba kierunki:

| Kierunek | Opis | Mechanizm |
|---|---|---|
| Świat → bryły | Materiał na bryle obciąża ją, wpływa na środek masy i tarcie | Masa i siły z komórek przypisanych do bryły |
| Bryły → świat | Bryła wypiera materiał, zgniata, przenosi | Kolizja i zajmowanie komórek |

Jednokierunkowy kontakt (tylko bryły wypierają materiał) jest niewystarczający. Test akceptacyjny wymaga, by belka uginała się pod ciężarem materiału.

### 17.4 Model obciążenia

- Każda bryła ma przypisany zbiór komórek (kształt).
- Masa materiału w komórkach jest sumowana i wpływa na masę bryły lub na siłę przykładaną w punkcie.
- Rozkład masy wpływa na moment bezwładności.
- Zmiana obciążenia jest aktualizowana co krok lub co N kroków, z jawnym licznikiem.

### 17.5 Złącza

- Złącza są danymi: typ, punkty, limity, sztywność.
- Złącze może być zniszczone po przekroczeniu progu siły.
- Zniszczenie złącza jest zdarzeniem deterministycznym.

### 17.6 Kolizje

- Kolizje bryła–bryła: Rapier2D.
- Kolizje bryła–komórka: własna warstwa, ponieważ Rapier nie zna siatki.
- Kolizja bryła–komórka nie może przenosić masy w sposób niedeterministyczny.

### 17.7 Test akceptacyjny

Belka lub most podparty na dwóch końcach, obciążony materiałem sypkim:

1. Belka ugina się proporcjonalnie do masy.
2. Po usunięciu obciążenia wraca do stanu początkowego (w zakresie sprężystym).
3. Przy przekroczeniu progu następuje zniszczenie.
4. Wynik jest deterministyczny.

Test jest wymagany przed uznaniem etapu 6 za zakończony. Test w S-08.

### 17.8 Ograniczenia

- Brak symulacji naprężeń w każdej komórce materiału stałego w etapie 6. Wytrzymałość jest właściwością bryły i złącza.
- Brak tkanin i lin w etapie 6 (odłożone).
- Liczba brył jest ograniczona przez scenariusz i budżet.

### 17.9 Zapis

- Zapis przechowuje własną reprezentację brył i złączy.
- Wersja zapisu jest niezależna od wersji Rapiera.
- Odtworzenie scenariusza nie wymaga tej samej wersji biblioteki.

### 17.10 Testy

1. Spadająca bryła zatrzymuje się na podłożu.
2. Stos brył jest stabilny.
3. Belka ugina się pod obciążeniem.
4. Zniszczenie złącza przy przekroczeniu progu.
5. Zapis i odczyt dają ten sam stan.
6. Determinizm: hash identyczny przy różnych kolejnościach regionów.

---

## 18. Automatyka, logika, transport materiałów i teleportery

### 18.1 Automatyka i logika

- Komponenty logiczne: źródła sygnału, bramki, czujniki, aktuatory.
- Sygnał jest wartością dyskretną lub ciągłą, zależnie od komponentu.
- Aktualizacja komponentów odbywa się w fazie automatyki, po fizyce, przed zamknięciem kroku.
- Kolejność aktualizacji jest stała: według identyfikatora komponentu.
- Brak sprzężeń zwrotnych bez opóźnienia: każdy komponent czyta stan z poprzedniego kroku.

### 18.2 Sieci sygnałów

- Połączenia są jawnymi krawędziami, nie tylko sąsiedztwem.
- Sieć jest przebudowywana przy zmianie topologii.
- Wartości są propagowane w stałej kolejności; brak zależności od kolejności wątków.
- Pętle są dozwolone, ale mają zdefiniowane opóźnienie jednego kroku.

### 18.3 Transport materiałów

- Transport obejmuje taśmy, rury, podajniki i inne elementy przenoszące materiał.
- Element ma pojemność, przepustowość i kolejkę.
- Kolejka jest deterministyczna: FIFO z jawnym limitem.
- Przeniesienie masy jest rozliczane w bilansie.

### 18.4 Teleportery

- Teleporter ma wejście, wyjście i pojemność.
- Przeniesienie jest natychmiastowe w ramach kroku lub z opóźnieniem zdefiniowanym w danych.
- Brak teleportacji do wnętrza ciała stałego; kolizja jest sprawdzana.
- Teleporter nie może tworzyć ani niszczyć masy.
- Para teleporterów jest jawna; brak niejawnego parowania.

### 18.5 Ograniczenia

| Element | Limit domyślny | Uzasadnienie |
|---|---|---|
| Komponenty logiczne | limit scenariusza | Kontrola kosztu |
| Połączenia | limit scenariusza | Kontrola kosztu |
| Przepustowość transportu | limit na element | Kontrola bilansu |
| Teleportacje na krok | limit globalny | Kontrola kosztu i wybuchów |

### 18.6 Testy

1. Bramka logiczna działa zgodnie z tabelą prawdy.
2. Pętla z opóźnieniem jest stabilna.
3. Taśma przenosi materiał z zachowaniem masy.
4. Teleporter nie tworzy masy.
5. Teleportacja do zajętego miejsca jest odrzucana lub odkładana.
6. Determinizm: hash identyczny przy różnych kolejnościach regionów.

---

## 19. Scenariusze, zadania i format zapisu

### 19.1 Zasada

Scenariusz jest danymi. Nie zawiera kodu, skryptów ani wyrażeń wykonywalnych. Wszystko, co robi scenariusz, robi przez dane zrozumiałe dla silnika.

### 19.2 Zawartość scenariusza

| Sekcja | Zawartość | Wymagana |
|---|---|---|
| Nagłówek | Identyfikator, wersja formatu, wersja silnika, autor, opis | Tak |
| Świat | Wymiary, warunki brzegowe, grawitacja, temperatura otoczenia | Tak |
| Materiały | Odwołania do katalogu i nadpisania dozwolonych właściwości | Tak |
| Układ początkowy | Warstwy, kształty, bryły, komponenty | Tak |
| Cele | Warunki ukończenia, ocena, komunikaty | Nie |
| Zdarzenia | Warunki i skutki w danych | Nie |
| Limity | Maksymalna liczba bytów, czas, zużycie zasobów | Tak |
| Tłumaczenia | Teksty PL i EN | Nie (ale zalecane) |

### 19.3 Brak kodu

Zabronione: skrypty, wyrażenia, odwołania do funkcji, wskaźniki, ścieżki plików wykonywalnych. Dozwolone: deklaratywne warunki i skutki z zamkniętego zbioru typów.

### 19.4 Walidacja

Walidacja odbywa się przed uruchomieniem scenariusza:

1. Zgodność ze schematem.
2. Istnienie wszystkich odwołań (materiały, komponenty, katalogi).
3. Zakresy wartości.
4. Limity zasobów.
5. Spójność celów i warunków.
6. Wersja formatu i zgodność z silnikiem.

Scenariusz niezgodny jest odrzucany z listą błędów. Nie ma częściowego uruchomienia.

### 19.5 Limity zasobów

| Zasób | Limit | Skutek przekroczenia |
|---|---|---|
| Komórki | Maksymalny rozmiar świata | Odrzucenie |
| Bryły | Limit scenariusza | Odrzucenie |
| Komponenty | Limit scenariusza | Odrzucenie |
| Reakcje na krok | Limit globalny | Raport, nie błąd |
| Czas walidacji | Limit | Odrzucenie |

### 19.6 Wersjonowanie i zgodność

- Format ma numer wersji `major.minor`.
- Zmiana `major` łamie zgodność; wymagana migracja.
- Zmiana `minor` dodaje pola z wartościami domyślnymi.
- Scenariusz zapisuje wersję silnika, na której powstał.
- Silnik odmawia uruchomienia scenariusza z nowszą wersją `major`.
- Migracje są jawne i testowane.

### 19.7 Format zapisu świata

- Nazwa i wersja: `anonbox.save/1`.
- Zawiera: nagłówek, wersję modelu komórki, wersję kontraktu, licznik kroku, flagę parzystości, stan świata, stan brył i złączy, stan generatora losowego, metadane scenariusza.
- Stan brył i złączy jest zapisany we własnej reprezentacji, niezależnej od wersji Rapiera.
- Kompresja: zstd, z jawnym poziomem i sumą kontrolną.
- Brak zapisu typów bibliotecznych i wskaźników.

### 19.8 Zgodność zapisu

- Wczytanie starszej wersji wymaga migracji.
- Wczytanie nowszej wersji jest odrzucane z komunikatem.
- Brak „cichego” ignorowania nieznanych pól w wersji `major`.
- Test: zapis, odczyt, kontynuacja — hash identyczny.

### 19.9 Testy poprawności scenariuszy

1. Scenariusz minimalny uruchamia się i kończy.
2. Scenariusz z błędem jest odrzucany z czytelnym komunikatem.
3. Scenariusz z przekroczonym limitem jest odrzucany.
4. Scenariusz z nieistniejącym materiałem jest odrzucany.
5. Ten sam scenariusz daje ten sam wynik przy powtórzeniu.
6. Scenariusz ze starszą wersją jest migrowany poprawnie.
7. Scenariusz nie może wykonać kodu.

### 19.10 Tłumaczenia

- Teksty w scenariuszu mają klucze i wersje PL/EN.
- Brak tekstu w danym języku powoduje fallback do EN i ostrzeżenie, nie błąd.
- Interfejs aplikacji korzysta z tych samych mechanizmów i18n.

---

## 20. Wydajność, pomiary, rejestr spike'ów i benchmarków

### 20.1 Sprzęt referencyjny

| Element | Wartość | Znaczenie |
|---|---|---|
| CPU | AMD FX-8300, 8 wątków w 4 modułach CMT | Współdzielone FPU i L2; brak AVX2 |
| RAM | 16 GB | Budżet pamięci całej aplikacji |
| GPU | NVIDIA GTX 1060 6 GB | Render; brak nowych sterowników Game Ready od X 2025 |
| OS | Windows 11 Pro | WebView2, DX12 FL 12_1 |

### 20.2 Założenia wydajnościowe wymagające pomiaru

Poniższe wartości są hipotezami. Żadna nie jest wynikiem pomiaru.

| ID | Hipoteza | Wpływ |
|---|---|---|
| P-01 | Krok symulacji 1024×768 zmieści się w 6 ms przy 3–4 wątkach | Rozmiar domyślnego świata |
| P-02 | Chunk 64×64 jest optymalny na FX-8300 | Layout i usypianie |
| P-03 | Usypianie daje ≥ 50% oszczędności w scenariuszach statycznych | Sens usypiania |
| P-04 | Pole ciepła na pełnej siatce jest tańsze niż solver globalny | Wybór schematu |
| P-05 | Atmosfera tła 4×4 jest wystarczająca wizualnie i fizycznie | Rozdzielczość tła |
| P-06 | Render nie jest wąskim gardłem przy 60 Hz na GTX 1060 | Budżet klatki |
| P-07 | Równoległość 3–4 wątki daje realny zysk przy CMT | Model wątków |
| P-08 | 2048×2048 jest osiągalne po optymalizacjach | Maksymalny świat |

### 20.3 Rejestr spike'ów

Każdy spike ma: cel, hipotezę, metodę, metryki, kryterium akceptacji i zależne decyzje. Spike nie jest implementacją funkcji.

| ID | Nazwa | Cel | Hipoteza | Metryki | Kryterium akceptacji | Zależne decyzje |
|---|---|---|---|---|---|---|
| S-01 | Rdzeń danych | Zmierzyć layout i koszt kroku | Chunk 64×64 + SoA jest najlepszy na FX-8300 | Czas kroku, cache misses, rozmiar | Krok 1024×768 ≤ 6 ms lub uzasadnione odstępstwo | DEC-19, DEC-02, DEC-03 |
| S-02 | Render i Tauri | Zmierzyć koszt okna, snapshotu i shaderów | Render nie przekracza 6 ms na klatkę | Czas klatki, koszt uploadu, zużycie VRAM | 60 Hz stabilne na GTX 1060 | DEC-01, DEC-10 |
| S-03 | Atmosfera | Sprawdzić model dwuwarstwowy | Tło 4×4 + komórki gazów jest wystarczające | Czas fazy, bilans masy, jakość wizualna | Brak wycieku masy, koszt w budżecie | DEC-18, DEC-04 |
| S-04 | Elektryczność | Porównać solver lokalny i graf | Lokalny wystarcza dla małych obwodów | Czas, zbieżność, poprawność | Obwody testowe poprawne | DEC-06 |
| S-05 | Chemia | Sprawdzić koszt katalogu reakcji | Katalog danych nie spowalnia kroku | Czas dopasowania, liczba reakcji | Limit reakcji działa, koszt w budżecie | DEC-11 |
| S-06 | Magnetyzm | Sprawdzić pole zgrubne | 4×4 lub 8×8 wystarcza | Czas, jakość efektu | Brak niestabilności, koszt w budżecie | DEC-07 |
| S-07 | Determinizm | Potwierdzić powtarzalność | Hash identyczny przy różnych wątkach | Liczba niezgodności | 100% zgodności na 10 000 kroków | DEC-03, DEC-14, DEC-20 |
| S-08 | Rapier2D | Sprawdzić sprzężenie dwukierunkowe | Belka ugina się pod obciążeniem | Ugięcie, stabilność, czas | Test belki zaliczony | DEC-08, DEC-21 |
| S-09 | GTX 1060 / wgpu | Sprawdzić kompatybilność | wgpu 30.0.2 działa na obecnym sterowniku | Start, obraz, błędy | Brak błędów urządzenia | DEC-10, DEC-01 |

### 20.4 Rejestr benchmarków

| ID | Benchmark | Co mierzy | Próg wstępny |
|---|---|---|---|
| B-01 | Krok na pustej siatce | Narzut pętli i faz | ≤ 1 ms dla 1024×768 |
| B-02 | Krok na wypełnionej siatce | Koszt pełnej aktywności | ≤ 6 ms dla 1024×768 |
| B-03 | Usypianie chunków | Zysk z usypiania | ≥ 50% w scenariuszu statycznym |
| B-04 | Pole ciepła | Koszt przewodzenia | ≤ 2 ms dla 1024×768 |
| B-05 | Atmosfera | Koszt pól tła i przepływu | ≤ 2 ms dla 1024×768 |
| B-06 | Chemia i elektryczność | Koszt faz | ≤ 1 ms każda |
| B-07 | Render i pamięć | Czas klatki, VRAM, RAM | 60 Hz, VRAM ≤ 4 GB, RAM ≤ 8 GB |

Progi są wstępne i podlegają korekcie po pierwszych pomiarach. Brak pomiaru nie pozwala oznaczyć benchmarku jako zaliczonego.

### 20.5 Procedura pomiaru

1. Pomiar na sprzęcie referencyjnym, bez debugera, w buildzie release.
2. Trzy przebiegi, raport z medianą i odchyleniem.
3. Ten sam scenariusz i ta sama wersja kodu.
4. Zapis konfiguracji: wersje, sterownik, ustawienia.
5. Brak wniosków z pojedynczego przebiegu.

### 20.6 Budżet klatki

| Element | Budżet docelowy | Uwaga |
|---|---|---|
| Symulacja | 6 ms | Wszystkie fazy |
| Render | 6 ms | Na GTX 1060 |
| UI i narzut | 4 ms | Vue, komendy |
| Zapas | 0,7 ms | 60 Hz = 16,7 ms |

Budżet jest hipotezą. Przekroczenie nie może prowadzić do pomijania faz.

### 20.7 Zasady optymalizacji

1. Najpierw pomiar, potem zmiana.
2. Optymalizacja nie może zmieniać wyniku symulacji.
3. Optymalizacja nie może wprowadzać zależności od kolejności wątków.
4. Brak optymalizacji „na wyczucie” bez benchmarku.
5. Każda optymalizacja ma test regresyjny.

---

## 21. Rejestr decyzji, ryzyka i kryteria gotowości do implementacji

### 21.1 Statusy i zasada

Dozwolone statusy:

| Status | Znaczenie |
|---|---|
| `ZATWIERDZONA` | Decyzja podjęta przez właściciela. **W tej wersji dokumentu żadna decyzja nie ma tego statusu.** |
| `GOTOWA DO ZATWIERDZENIA` | Brak zastrzeżeń technicznych i sprzeczności z audytem; czeka na podpis właściciela |
| `WYMAGA ZMIANY` | W obecnym brzmieniu nie może być przyjęta; wskazano kierunek korekty |
| `OCZEKUJE NA TEST` | Rozstrzygnięcie wymaga pomiaru na sprzęcie referencyjnym |
| `ODŁOŻONA` | Świadomie poza zakresem etapu 1; wraca w wskazanym etapie |

Status `GOTOWA DO ZATWIERDZENIA` dodano, ponieważ cztery wymagane statusy nie pozwalają uczciwie opisać decyzji bez zastrzeżeń, której właściciel jeszcze nie podpisał. Nie jest to obejście zasady: żadna decyzja nie jest oznaczona jako zatwierdzona bez decyzji właściciela.

### 21.2 Rejestr decyzji

| ID | Temat | Rekomendacja | Status | Test / etap |
|---|---|---|---|---|
| DEC-01 | Kompozycja renderu: wgpu pod WebView2 vs canvas+tile-diff vs WebGPU | A (wgpu) docelowo, B jako automatyczny fallback, C po ocenie | `OCZEKUJE NA TEST` | S-02, etap 1 |
| DEC-02 | Maksymalny rozmiar planszy i polityka degradacji | Domyślnie 1024×768; 2048×2048 jako „duży”; maksimum po B-02. Degradacja nie może pomijać faz | `WYMAGA ZMIANY` | B-02, S-01 |
| DEC-03 | Budżet wątków symulacji na FX-8300 | Hipoteza 3–4 wątki + 1 render/UI, konfigurowalne | `OCZEKUJE NA TEST` | S-01, S-07 |
| DEC-04 | Downsample pól gruboziarnistych: 4× czy 8× | 4× jako wartość domyślna | `OCZEKUJE NA TEST` | S-03 |
| DEC-05 | Entalpia (ciepło utajone) jako standard przemian fazowych | Tak, z jawnym bilansem energii | `GOTOWA DO ZATWIERDZENIA` | Etap 3 |
| DEC-06 | Obwód elektryczny: solver węzłowy (graf) + iskry CA + łuk progowy | Tak, z porównaniem wariantów | `OCZEKUJE NA TEST` | S-04, etap 5 |
| DEC-07 | Magnetyzm v1: dipole trwałe + elektromagnesy; silnik/generator w v1.x | Tak, zakres uproszczony i opisany w UI | `OCZEKUJE NA TEST` | S-06, etap 7 |
| DEC-08 | Mechanika: Rapier2D zamiast własnego solvera; ciała z bloków konstrukcyjnych | Tak, z własną serializacją | `OCZEKUJE NA TEST` | S-08, etap 6 |
| DEC-09 | TypeScript przypięty do 6.0.x do czasu wsparcia TS 7 przez vue-tsc | Tak; zweryfikowano: 6.0.3 istnieje, `latest` = 7.0.2 | `GOTOWA DO ZATWIERDZENIA` | Etap 1 |
| DEC-10 | wgpu: przypięcie dokładnej wersji, aktualizacje tylko przez ADR | Tak; `=30.0.2` | `GOTOWA DO ZATWIERDZENIA` | Etap 1 |
| DEC-11 | Zakres chemii v1: lista ~30–50 reguł | Wymagana lista od właściciela; reguły jako dane z limitami | `WYMAGA ZMIANY` | Etap 4 |
| DEC-12 | Format `anonbox.scenario/1` z allowlistą predykatów, bez kodu, smoke test headless | Tak | `GOTOWA DO ZATWIERDZENIA` | Etap 1/9 |
| DEC-13 | Zakres v1 i kolejność rozwoju | Kolejność etapów 1–9 z rozdz. 3; mechanika nie musi być ostatnia, ale po stabilnym zapisie i renderze | `WYMAGA ZMIANY` | Etapy 1–9 |
| DEC-14 | Determinizm: same-machine tak, cross-machine nie | Tak; hash stanu z flagą parzystości i wersją | `GOTOWA DO ZATWIERDZENIA` | S-07 |
| DEC-15 | Dystrybucja: NSIS + podpis + WebView2 systemowy; updater opt-in | Przenieść do etapu 9; nie blokuje architektury | `WYMAGA ZMIANY` | Etap 9 |
| DEC-16 | Licencja projektu i polityka użycia kodu TPT | Czysta implementacja, zero kopiowania; wybór licencji należy do właściciela | `GOTOWA DO ZATWIERDZENIA` | Przed pierwszym commitem |
| DEC-17 | Podział workspace: 5 crate'ów + `ui/`, moduły logiczne w `anonbox-sim` | Tak; wydzielanie crate'ów tylko z uzasadnieniem | `GOTOWA DO ZATWIERDZENIA` | Etap 1 |
| DEC-18 | Model atmosfery: skład, masa, ciśnienie, ściśliwość, próżnia, dwie warstwy | Tak; części eksperymentalne oznaczone | `OCZEKUJE NA TEST` | S-03, etap 3 |
| DEC-19 | Model komórki: hot/cold, jednoznaczne pola, brak `aux`, wspólny `u16` | Tak; dokładne typy po S-01 | `GOTOWA DO ZATWIERDZENIA` | S-01, etap 1 |
| DEC-20 | Polityka degradacji bez łamania determinizmu | Tak; poziomy 0–3 z rozdz. 10, progi po pomiarach | `GOTOWA DO ZATWIERDZENIA` | S-07 |
| DEC-21 | Serializacja mechaniki: własna reprezentacja brył i złączy | Tak; niezależna od wersji Rapiera | `GOTOWA DO ZATWIERDZENIA` | S-08 |

### 21.3 Sprzeczności źródłowe i rozstrzygnięcie

| ID | Sprzeczność | Rozstrzygnięcie w tym dokumencie |
|---|---|---|
| C-01 | `aux` używane do trzech różnych celów | Usunięte; osobne nazwane pola (rozdz. 7.4) |
| C-02 | `u16` materiał w symulacji vs `u8` w `CellDraw` | Wspólny `u16` w całym kontrakcie (rozdz. 7.5, 9.6) |
| C-03 | Globalne SoA vs lokalność chunków | SoA w chunku, brak globalnego SoA w gorącej ścieżce (rozdz. 8.2) |
| C-04 | Brak bitu `STEP_PARITY` | Dodany do stanu, zapisu i hasha (rozdz. 10.6) |
| C-05 | Przetwarzanie in-place vs bufory robocze | Bufory + flaga kroku; wariant do potwierdzenia w S-07 (rozdz. 13.2) |
| C-06 | Pomijanie faz przy braku budżetu | Zakazane; poziomy degradacji 0–3 (rozdz. 10.3) |
| C-07 | Dym jako komórki vs efekty wizualne | Domyślnie komórki; decyzja po S-03 (rozdz. 12.8) |
| C-08 | Jednokierunkowy kontakt mechaniki vs test belki | Sprzężenie dwukierunkowe wymagane (rozdz. 17.3) |
| C-09 | Domyślne 2048×2048 vs budżet 6 ms | Domyślnie 1024×768; 2048×2048 po B-02 (DEC-02) |
| C-10 | Niekompletny golden hash | Hash obejmuje wszystkie pola stanu i licznik (rozdz. 10.7) |

### 21.4 Ryzyka architektoniczne tego dokumentu

| ID | Ryzyko | Wpływ | Mitygacja |
|---|---|---|---|
| AR-01 | Typy pól wybrane przed pomiarem okażą się złe | Wysoki | S-01 przed implementacją etapu 2; wersjonowanie modelu |
| AR-02 | Dwupoziomowa atmosfera okaże się niewystarczająca | Średni | S-03; możliwość zmiany rozdzielczości bez zmiany kontraktu |
| AR-03 | Sprzężenie Rapier–siatka okaże się niestabilne | Wysoki | S-08; limit brył; test belki jako bramka |
| AR-04 | Deterministyczność złamana przez równoległość | Wysoki | S-07; stała kolejność redukcji; hash w CI |
| AR-05 | Budżet 6 ms nieosiągalny na FX-8300 | Wysoki | B-01…B-07; jawne poziomy degradacji; mniejszy świat |
| AR-06 | Sterowniki GTX 1060 przestaną wspierać wymagany profil | Średni | S-09 przy każdej aktualizacji wgpu; brak pośpiechu z aktualizacjami |
| AR-07 | Format scenariusza rozrośnie się w kod | Średni | Allowlista typów; walidacja; test „scenariusz nie wykonuje kodu” |
| AR-08 | Zbyt wczesne wydzielanie crate'ów | Niski | DEC-17; wydzielanie tylko z uzasadnieniem |

Pełny rejestr ryzyk R-01…R-18 pozostaje w `RISKS_AND_OPEN_QUESTIONS.md` i nie jest tu duplikowany.

### 21.5 Decyzje wymagane od właściciela przed etapem 1

1. Podpisanie DEC-17, DEC-19, DEC-20, DEC-21 (fundamenty).
2. Wybór domyślnego rozmiaru świata (DEC-02) — rekomendacja: 1024×768.
3. Wybór licencji i polityki TPT (DEC-16) przed pierwszym commitem.
4. Potwierdzenie zakresu chemii v1 (DEC-11) — lista materiałów i reakcji.
5. Potwierdzenie, że pomiary S-01, S-02, S-07, S-09 są warunkiem wejścia w etap 2.
6. Potwierdzenie, że dystrybucja (DEC-15) nie blokuje architektury.

### 21.6 Kryteria gotowości do implementacji

Etap 1 może się rozpocząć, gdy spełnione są **wszystkie** warunki:

| Nr | Kryterium | Weryfikacja |
|---|---|---|
| K-01 | Właściciel zatwierdził DEC-17, DEC-19, DEC-20, DEC-21 | Wpis w rejestrze |
| K-02 | Wersje z rozdz. 6 zainstalowane i budują pusty projekt | Build na sprzęcie referencyjnym |
| K-03 | Kontrakt symulacja–render ma numer wersji i test zgodności | Test jednostkowy |
| K-04 | Model komórki ma zamrożoną mapę pól i flag | Przegląd + test rozmiaru |
| K-05 | Format zapisu ma nagłówek, wersję i flagę parzystości | Test zapis/odczyt |
| K-06 | Pętla nie pomija faz i ma poziomy degradacji | Test przeciążenia |
| K-07 | Hash stanu obejmuje wszystkie pola i jest powtarzalny | Test S-07 (wstępny) |
| K-08 | Workspace ma wymagany układ i brak cykli zależności | Skrypt kontrolny |
| K-09 | Scenariusz minimalny przechodzi walidację i uruchomienie | Test headless |

Etap 2 może się rozpocząć, gdy dodatkowo:

| Nr | Kryterium | Weryfikacja |
|---|---|---|
| K-10 | S-01 i S-02 wykonane, wyniki zapisane | Raport z pomiarów |
| K-11 | B-01 i B-02 zmierzone na sprzęcie referencyjnym | Raport |
| K-12 | DEC-02 i DEC-03 rozstrzygnięte na podstawie pomiarów | Wpis w rejestrze |
| K-13 | Usypianie chunków nie zmienia hasha | Test porównawczy |

Etap 3 i dalsze mają własne bramki w rozdz. 3.3 oraz w rejestrze spike'ów.

### 21.7 Ograniczenia tego dokumentu

1. Wszystkie progi wydajnościowe są hipotezami.
2. Rozstrzygnięcia solverów (ciepło, atmosfera, elektryczność) są odłożone do pomiarów.
3. Dokładne typy pól są kandydaturami, nie postanowieniem.
4. Kolejność etapów może się zmienić po uzasadnieniu, bez zmiany kontraktów.
5. Dokument nie zawiera planu pracy ani szacunków czasu.

### 21.8 Rekomendacja

Dokument jest gotowy do przeglądu przez właściciela. Nie jest gotowy do traktowania jako zatwierdzona specyfikacja implementacyjna, dopóki:

- właściciel nie podpisze DEC-17, DEC-19, DEC-20, DEC-21,
- nie zostaną wykonane S-01, S-02, S-07 i S-09,
- nie zostaną rozstrzygnięte DEC-02 i DEC-03 na podstawie pomiarów.

Warunki te są celowo wąskie: pozwalają zacząć etap 1 bez czekania na pomiary dotyczące atmosfery, chemii i magnetyzmu.

---

**Koniec dokumentu — wersja 0.1**
