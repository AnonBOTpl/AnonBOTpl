# ANONBOX_ARCHITECTURE.md — Architektura techniczna Anon BOX

**Wersja:** 0.1 (projekt do przeglądu i zatwierdzenia przez właściciela)  
**Data:** 2026-12-01  
**Platforma docelowa:** Windows 11 (64-bit), aplikacja desktopowa offline-first  
**Sprzęt referencyjny:** AMD FX-8300, 16 GB RAM, NVIDIA GTX 1060 6 GB, Windows 11 Pro  
**Język interfejsu:** Polski i angielski (PL/EN)  

> **Zasada nadrzędna dokumentu:** Anon BOX jest **cyfrowym laboratorium fizycznym 2D inspirowanym The Powder Toy**, zaprojektowanym z myślą o przyjemności eksperymentowania, mieszania materiałów i obserwowania nieoczekiwanych interakcji. Nie jest to program CAD, symulator inżynieryjny, narzędzie do obliczeń naukowych ani silnik mechaniki budowlanej. Każda liczba wydajnościowa poniżej to **hipoteza projektowa do zmierzenia**, a żadna decyzja w rozdziale 20 nie została zatwierdzona bez zgody właściciela.

---

## 1. Cel i wizja aplikacji

Anon BOX udostępnia użytkownikowi jeden wspólny, dwuwymiarowy świat widziany z boku, w którym można swobodnie tworzyć i niszczyć materię, łączyć substancje, podgrzewać, chłodzić, budować komory ciśnieniowe, proste obwody i urządzenia automatyki oraz sprawdzać, co wydarzy się w rezultacie.

Kluczowe założenia wizji:
- **Jeden spójny świat symulacji:** materiały, ciepło, ciecze, gazy, ciśnienie, reakcje chemiczne, elektryczność, magnetyzm i urządzenia oddziałują na siebie w jednym środowisku, a nie w osobnych trybach.
- **Wiarygodność zamiast akademickiej dokładności:** właściwości materiałów są inspirowane rzeczywistością, ale modele obliczeniowe dobieramy tak, aby dawały ciekawe, zrozumiałe i płynne rezultaty na sprzęcie referencyjnym.
- **Swobodny sandbox na pierwszym miejscu:** brak obowiązkowych celów; scenariusze i zadania stanowią rozszerzenie, a nie barierę.
- **Lokalność (offline-first):** pełna funkcjonalność działa bez internetu i bez infrastruktury serwerowej.
- **Samodzielny projekt (clean-room):** inspiracja koncepcjami *The Powder Toy*, bez kopiowania kodu ani zasobów (TPT jest objęty licencją GPL-3.0).

---

## 2. Zakres funkcjonalny

### 2.1. Co projekt obejmuje (docelowo)
- **Materiały:** ciała stałe, proszki i materiały ziarniste (piasek, ziemia, kamień), ciecze (woda, olej, paliwa, lawa, kwasy), gazy (para, dym, CO₂, O₂, gazy palne/reaktywne), materiały palne (drewno, papier, węgiel), metale i przewodniki, szkło/ceramika, substancje reaktywne i energetyczne.
- **Fizyka i interakcje:** grawitacja, ruch i kolizje materiałów, przepływ cieczy i gazów, ciśnienie i próżnia, przewodzenie ciepła, topnienie, zamarzanie, parowanie, kondensacja, spalanie z produktami ubocznymi, reakcje chemiczne data-driven.
- **Elektryczność i magnetyzm:** przewodniki, izolatory, źródła zasilania, przełączniki, podstawowe obwody, zwarcia, nagrzewanie przewodników, iskry/łuki, magnesy trwałe, elektromagnesy i przyciąganie materiałów ferromagnetycznych.
- **Automatyka i proste urządzenia w świecie:** przewody sygnałowe, bramki logiczne (`AND`, `OR`, `NOT`), czujniki, przekaźniki, przełączniki, pompy, zawory, wentylatory, elementy transportujące materiały, teleportery.
- **Prosta mechanika sandboxowa:** grawitacja, kolizje, odrzut od ciśnienia/eksplozji, przesuwanie, obracanie i proste mechanizmy/urządzenia dopasowane do świata 2D.
- **Narzędzia użytkownika:** wybór i nanoszenie materiałów, pędzle o różnych rozmiarach, gumka/usuwanie, zaznaczanie obszarów, wypełnianie (*flood fill*), kopiowanie i przenoszenie fragmentów planszy, pauza/wznowienie, krok pojedynczy, regulacja prędkości symulacji, czyszczenie/reset świata, kamera (zoom/pan), zapis i wczytywanie eksperymentów, podstawowy tryb inspekcji (odczyt materiału, temperatury, ciśnienia pod kursorem).
- **Scenariusze i zadania:** gotowe eksperymenty, zadania z celami opisanymi danymi (bez kodu wykonywalnego), zapis i udostępnianie plików scenariuszy.

### 2.2. Czego świadomie NIE budujemy
- **Brak rozbudowanej mechaniki konstrukcyjnej:** nie projektujemy symulacji naprężeń belek, uginania belek i mostów pod obciążeniem, analizy wytrzymałości materiałów, profesjonalnej mechaniki budowlanej ani solvera deformacji konstrukcji.
- **Brak obowiązkowego silnika brył sztywnych (`Rapier2D`) na starcie:** nie wprowadzamy ciężkiego zewnętrznego silnika fizycznego w fundamentach tylko dla funkcji, z których właściciel zrezygnował (szczegóły w rozdz. 12.3).
- **Brak symulatora naukowego:** bez pełnych równań Naviera–Stokesa (CFD), bez pełnych równań Maxwella, bez obliczeń chemicznych ab initio, bez pełnego symulatora obwodów SPICE z reaktancją AC.
- **Brak zbędnej złożoności produktowej:** bez 3D, bez trybu multiplayer, bez skryptowania w Lua/WASM, bez wymogu internetu, kont użytkowników, serwerów, Dockera, WSL czy C#/.NET.

---

## 3. Funkcje docelowe i podział na etapy

Wszystkie funkcje z wizji właściciela pozostają w architekturze, ale są wdrażane etapowo, tak aby **pierwszy etap bardzo szybko dostarczył działający, przyjemny w użyciu sandbox**.

| Obszar | Etap 1 (Rdzeń sandboxa) | Etap 2 (Ciepło, fazy, ciecze/gazy) | Etap 3 (Chemia i atmosfera) | Etap 4 (Elektryczność i automatyka) | Etap 5 (Magnetyzm, urządzenia, scenariusze) |
|---|---|---|---|---|---|
| Okno, kamera, renderer, narzędzia edycji | Pełne podstawy (pędzel, gumka, pauza, prędkość, reset) | Zaznaczanie, kopiowanie, wypełnianie, inspekcja | Widoki diagnostyczne (temp, ciśnienie) | Edycja elementów elektrycznych i przewodów | Edytor prostych scenariuszy, polerowanie UI |
| Świat, chunki `64×64`, zapis/odczyt | Siatka, chunki, podstawowy zapis `save/1` | Usypianie chunków, undo/redo | Rozszerzenie zapisu o atmosferę | Rozszerzenie o obwody i logikę | Kompletny `save/1` + `scenario/1` |
| Materiały i ruch | Piasek, kamień, woda, drewno, metal, ogień; grawitacja, ruch | Lód, para, olej, lawa, szkło; pełne przemiany fazowe | Katalog materiałów rozszerzalny (dane) | Przewodniki, izolatory, źródła, przełączniki | Ferromagnetyki, materiały specjalne |
| Temperatura i energia | Podstawowa temperatura i proste przewodzenie | Stabilna dyfuzja + entalpia (topnienie, wrzenie) | Ciepło reakcji ($\Delta H$) | Grzanie przewodników (zwarcia/prąd) | Integracja czujników temperatury |
| Ciśnienie, gazy, próżnia | — *(rezerwacja w architekturze)* | Podstawowe ciśnienie `4×4`, próżnia, wiatr | Spójna atmosfera (tlen, dym, CO₂), komory | Pompy, zawory, wentylatory | Zaawansowane eksperymenty ciśnieniowe |
| Chemia | Podstawowe podpalanie drewna | Rozszerzone spalanie | Silnik reakcji data-driven + produkty uboczne | Reakcje wyzwalane energią/iskrą | Rozbudowa katalogu reakcji |
| Elektryczność, magnetyzm, mechanizmy | — | — | — | Prąd, zwarcia, iskry/łuki, bramki logiczne, czujniki | Magnesy, elektromagnesy, transport, teleportery, proste mechanizmy |
| Scenariusze i zadania | Minimalny loader `scenario/1` dla testów headless | — | — | — | Tryb zadań (auto/mieszany/ręczny), gotowe eksperymenty |

---

## 4. Proponowany stack technologiczny

Wersje zweryfikowane w oficjalnych źródłach na dzień **2026-12-01** (oddzielono wersje stabilne od pre-release). Stack nie jest traktowany jako bezwarunkowo zatwierdzony — warstwa renderowania (`wgpu` + Tauri) wymaga praktycznego testu `S-02` i `S-09` na sprzęcie referencyjnym.

### 4.1. Zestaw podstawowy (wersje stabilne)

| Technologia | Rola | Wersja stabilna (2026-12-01) | Wersje pre-release (NIE używać) | Uwagi i źródło |
|---|---|---|---|---|
| **Rust** | Silnik symulacji, formaty, narzędzia headless | **`1.100.1`** (Edition 2024, wyd. 2026-11-27) | Beta `1.101.0`, Nightly `1.102.0` | Brak GC, przewidywalna wydajność na FX-8300; [blog.rust-lang.org](https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/), [releases.rs](https://releases.rs/) |
| **Tauri 2** | Powłoka desktopowa Windows 11 (WebView2) | **`2.13.0`** (`tauri`, `tauri-cli`, `@tauri-apps/api`, wyd. 2026-11-28) | `3.0.0-alpha.x` | Mały rozmiar, systemowy WebView2 na Win11, model capabilities; [v2.tauri.app/release/](https://v2.tauri.app/release/) |
| **wgpu** | Renderowanie 2D GPU (DX12 / Vulkan, WGSL) | **`30.0.2`** (wyd. 2026-11-12; przypiąć dokładnie `=30.0.2`) | Kolejny major `31.0` w rozwoju | Częste breaking releases co ~3–4 mies. — aktualizacje tylko świadomie i z testem na GTX 1060; [gfx-rs/wgpu](https://github.com/gfx-rs/wgpu/releases) |
| **Vue 3** | Interfejs użytkownika (panele, paleta, ustawienia, i18n) | **`3.5.46`** (wyd. 2026-11-20) | `3.6.0-rc.17` (Vapor Mode) | Dojrzały ekosystem (Pinia, `vue-i18n`); [vuejs/core](https://github.com/vuejs/core/releases) |
| **TypeScript** | Typowanie warstwy UI | **`6.0.3`** *(rekomendowany pin)*; najnowsze stable: `7.0.2` | `7.1-beta` (2026-10-20) | TS `7.0.2` wymaga obejść w `vue-tsc` do czasu stabilnego TS `7.1` z *content mappers*; pin do `6.0.3` gwarantuje bezproblemowy build Vue; [microsoft/TypeScript](https://github.com/microsoft/typescript/releases) |
| **Vite** | Bundler i serwer deweloperski UI | **`8.4.0`** (wyd. 2026-11-26) | — | Stabilna linia 8.x; [vitejs/vite](https://github.com/vitejs/vite/releases) |
| **Node.js** | Wyłącznie środowisko budowania frontendu (dev/build) | **`26.14.0` LTS "Lithium"** (wyd. 2026-11-30) | `27.0.0-alpha.x` | Nie jest częścią aplikacji końcowej użytkownika; [nodejs.org](https://nodejs.org/en/blog/release/v26.14.0) |

Pomocnicze biblioteki Rust (do weryfikacji przy inicjalizacji projektu): `serde` + `serde_json` (dane), `zstd` (kompresja zapisów), `xxhash-rust` (hash testowy), `rayon` (wielowątkowość dopiero po testach `S-07`/`B-06`), `jsonschema` (walidacja danych), `criterion` / `proptest` (testy dev).

**Brak `Rapier2D` w stacku bazowym:** zgodnie z decyzją o rezygnacji z mechaniki konstrukcyjnej `rapier2d` nie wchodzi do zależności projektu w wersji 0.1.

### 4.2. Czego stack nie wymaga
- Brak Dockera, brak WSL, brak C#/.NET, brak Electrona, brak zewnętrznej bazy danych ani usług sieciowych.
- Wszystkie narzędzia deweloperskie działają natywnie na Windows 11.

---

## 5. Architektura aplikacji

### 5.1. Struktura workspace Cargo (5 crate'ów + `ui/`)

Utrzymujemy prosty, 5-crate'owy workspace zamiast przedwczesnego rozbijania silnika na kilkanaście małych paczek:

```text
anon-box/
├── Cargo.toml                 # workspace Cargo + wspólne wersje zależności
├── crates/
│   ├── anonbox-format/        # formaty plików: save/1, scenario/1, material/1, reaction/1 + walidacja
│   ├── anonbox-sim/           # cały silnik symulacji (moduły wewnętrzne pub(crate), zero UI/GPU)
│   ├── anonbox-render/        # renderer GPU (wgpu + WGSL) czytający wyłącznie RenderSnapshot
│   ├── anonbox-headless/      # lekka binarka CLI do testów złotych, benchmarków i walidacji
│   └── anonbox-app/           # aplikacja desktopowa Tauri 2 (okno, komendy UI, I/O, spięcie całości)
├── ui/                        # aplikacja Vue 3 + TypeScript + Vite (PL/EN)
└── content/                   # wbudowane katalogi materiałów, reakcji i przykładowe eksperymenty
```

### 5.2. Kierunek zależności i zasada izolacji

```text
           ui/ (Vue 3 — tylko komendy, metadane ≤10 Hz, edytory)
                         │ invoke / events (ZERO pikseli w JSON)
                         ▼
                   anonbox-app (Tauri 2)
                   ├──► anonbox-render (wgpu) ──► [kontrakt RenderSnapshot]
                   ├──► anonbox-sim ────────────► anonbox-format
                   └──► anonbox-format

         anonbox-headless (CLI) ──► anonbox-sim ──► anonbox-format
```

- **`anonbox-sim` nie zna Tauri, Vue ani `wgpu`.** Dzięki temu całą fizykę można uruchamiać i testować bez okna i bez karty graficznej (`anonbox-headless`).
- **`anonbox-render` nigdy nie modyfikuje stanu symulacji.** Pobiera wyłącznie gotowy, read-only `RenderSnapshot`.
- **`ui/` (Vue 3) nigdy nie renderuje siatki komórek ani nie otrzymuje klatek przez IPC.** Odpowiada za menu, paletę materiałów, rozmiar pędzla, pasek narzędzi, kontrolki czasu (pauza/prędkość), dialogi zapisu/odczytu, ustawienia, podgląd parametrów pod kursorem (≤10 Hz) oraz tłumaczenia PL/EN.
- Wewnątrz `anonbox-sim` podsystemy rozdzielone są na czyste moduły Rust (`world`, `materials`, `walls`, `motion`, `heat`, `fields`, `chemistry`, `electric`, `magnet`, `automation`, `snapshot`) — co zapewnia porządek kodu bez narzutu utrzymywania 15+ osobnych `Cargo.toml`.

### 5.3. Narzędzia edycji i interakcja użytkownika
Wszystkie akcje edycyjne użytkownika (pędzel, gumka, wypełnianie, wklejanie zaznaczonego obszaru, zmiana parametrów środowiska, reset) są przesyłane jako lekkie komendy do kolejki wejść silnika i aplikowane w dedykowanej pierwszej fazie kroku symulacji. Dzięki temu edycja jest spójna z pauzą, krokiem pojedynczym oraz mechanizmem cofania (`undo/redo` opartym na zapisie zmienionych chunków).

---

## 6. Architektura silnika symulacji

### 6.1. Podział na chunki `64×64` i usypianie
- Świat 2D dzielony jest na chunki **`64×64` komórek** (4096 komórek w chunku).
- Każdy chunk utrzymuje: prostokąt aktywności (`dirty_rect`), flagę wybudzenia (`awake`), licznik kroków bezczynności oraz flagę brudzenia dla renderera (`render_dirty`).
- **Usypianie:** jeśli przez określoną liczbę kroków (np. 60–120) w chunku nie zaszła żadna zmiana materiału, ruchu ani istotnej różnicy temperatury/reakcji, chunk przechodzi w stan uśpienia i jest pomijany w gorących pętlach.
- **Wybudzanie:** edycja użytkownika, ruch cząstki na granicę sąsiedniego chunka, aktywne źródło ciepła/prądu/ciśnienia lub zmiana materiału w pasie granicznym natychmiast wybudza odpowiedni chunk.
- *Uwaga realistyczna:* usypianie nie może wprowadzać losowości, ale dla ciągłej dyfuzji ciepła próg bezczynności ($\varepsilon$) jest świadomym przybliżeniem wydajnościowym (kalibrowanym w `S-01` i `S-07`).

### 6.2. Czas symulacji, pętla i zakaz pomijania faz
Rozdzielamy trzy niezależne pojęcia czasu:
1. **Czas symulacji (`tick_id` × stałe `dt_sim`, np. 1/60 s):** jedyna podstawa fizyki; regulacja prędkości symulacji przez użytkownika (np. `0.25×`, `1×`, `2×`, pauza, 1 krok) zmienia wyłącznie liczbę ticków wywoływanych na sekundę czasu rzeczywistego, a **nie** wartość `dt_sim`.
2. **Czas renderu:** prezentacja najnowszego dostępnego snapshotu (cel 60 FPS).
3. **Czas rzeczywisty:** zegar systemowy używany wyłącznie przez pętlę aplikacji do dawkowania ticków.

**Twarda zasada determinizmu (`DEC-20`):** silnik **nigdy nie pomija faz wewnątrz ticku** z powodu przekroczenia czasu zegara. Jeśli CPU nie nadąża za 60 tickami/s:
- najpierw ograniczamy częstość publikacji snapshotu / jakość efektów wizualnych w renderze,
- następnie zmniejszamy tempo wywoływania całych ticków (symulacja naturalnie zwalnia, np. do 30–45 ticków/s, zachowując identyczną fizykę), zamiast cicho gubić fazy.

### 6.3. Kolejność faz w jednym kroku (ticku)

Kolejność jest stała i jawna. Fazy z późniejszych etapów są wyłączone do czasu ich wdrożenia, ale mają zarezerwowane miejsce w potoku:

1. **Wejście użytkownika (`INPUT`):** aplikacja pędzli, ścian, wklejania, narzędzi.
2. **Pola zgrubne (`FIELDS`, od etapu 2):** aktualizacja ciśnienia, wiatru i atmosfery `4×4` (z uwzględnieniem pomp/wentylatorów).
3. **Ruch materii (`MOVE`):** grawitacja, spadanie proszków, rozlewanie cieczy, unoszenie gazów, wypieranie gęstościowe, wpływ wiatru i sił zewnętrznych.
4. **Ciepło i przemiany fazowe (`HEAT_AND_PHASE`):** stabilne przewodzenie ciepła parami + aktualizacja entalpii i zmiana stanu skupienia.
5. **Reakcje chemiczne (`CHEMISTRY`, od etapu 3):** spalanie i reguły data-driven na aktywnych komórkach; produkty i ciepło zapisywane deterministycznie.
6. **Elektryczność (`ELECTRIC`, od etapu 4):** propagacja energii/prądu, zwarcia, grzanie przewodników, iskry/łuki (z opcjonalnym uruchamianiem cięższej części co `K` ticków wg `tick_id`).
7. **Magnetyzm (`MAGNET`, od etapu 5):** aktualizacja pola magnetycznego i wektorów sił na ferromagnetyki (co `K` ticków wg `tick_id`).
8. **Automatyka i urządzenia (`AUTOMATION`, od etapu 4–5):** ewaluacja bramek logicznych, czujników, przekaźników, zaworów, przenośników i teleporterów (odczyt stanu z poprzedniego kroku zapobiega nieskończonym pętlom w jednym ticku).
9. **Zamknięcie kroku (`FINALIZE`):** przełączenie parzystości kroku, aktualizacja uśpienia chunków, opcjonalny check celów scenariusza, publikacja przyrostowego `RenderSnapshot`.

Dla faz działających co `K` ticków stosujemy przesunięcie fazowe (*staggering*, np. elektryczność dla `tick % 4 == 0`, magnetyzm dla `tick % 4 == 2`), aby uniknąć jednoczesnego skoku obciążenia w jednym ticku.

### 6.4. Realistyczny determinizm i współbieżność
- Celujemy w **determinizm w obrębie tej samej maszyny i wersji binarki (`same-machine`)**, wystarczający do testów złotych, debugowania i powtarzalnych eksperymentów (bez kosztownego *cross-machine bit-exact*).
- **Losowość:** używana tam, gdzie sandbox jej potrzebuje (wybór kierunku ześlizgu piasku L/P, iskrzenie, spalanie), ale wyłącznie jako deterministyczny **`hash(x, y, tick_id, world_seed)`** — zakaz globalnego strumieniowego RNG, który psuje powtarzalność przy usypianiu chunków.
- **Zapobieganie wielokrotnemu ruchowi w jednym ticku:** każda komórka posiada 1-bitową flagę **`STEP_PARITY`** porównywaną z parzystością `tick_id & 1`. Pozwala to wykonywać ruch *in-place* (szybka zamiana komórek bez kosztownego double-bufferingu i konfliktów zapisu), przy jednoczesnej poprawnej obsłudze zarówno spadania w dół, jak i unoszenia gazów w górę.
- **Wielowątkowość (wdrażana dopiero po sprawdzeniu poprawności single-thread):** 4-pasmowy schemat *checkerboard* na chunkach `64×64` (pasy `0 → 1 → 2 → 3` wykonywane sekwencyjnie, chunki wewnątrz pasa równolegle), ze scalaniem zdarzeń w stałej kolejności indeksów chunków.

---

## 7. Model danych materiałów i komórek

### 7.1. Rejestr materiałów (data-driven)
Materiały definiowane są w plikach danych (`anonbox.material/1`, JSON z walidacją schematu) i ładowane przy starcie do płaskiej tablicy **`MaterialProps[u16]`** (mieści się w cache L1/L2 procesora):
- **Identyfikatory:** stabilne klucze tekstowe w plikach (np. `"sand"`, `"water"`, `"copper"`), mapowane w runtime na **`u16`** (`0` zarezerwowane dla pustki). Pliki zapisu mapują indeksy przez tabelę palety nazw, dzięki czemu dodanie nowego materiału nigdy nie psuje starych zapisów.
- **Przykładowe właściwości (opcjonalne z sensownymi domyślnymi):** stan skupienia (`solid`, `powder`, `liquid`, `gas`, `energy`), gęstość, pojemność cieplna, przewodnictwo cieplne, temperatura topnienia/wrzenia + materiał docelowy przemiany + ciepło utajone, palność / temperatura zapłonu, przewodność elektryczna, odporność dielektryczna, tagi (`FLAMMABLE`, `CONDUCTOR`, `FERROMAGNETIC`, `SEALANT`, `ACID_RESISTANT`), kolor bazowy i wariancja wizualna.

### 7.2. Model komórki — jednoznaczne pola, bez przeładowanego `aux`

Poprzednie analizy ujawniły krytyczny błąd przeładowywania jednego pola `aux` trzema sprzecznymi znaczeniami (pochodzenie, iskra, entalpia). W niniejszej architekturze **każde pole ma dokładnie jedno znaczenie**, a właściwości statyczne materiału nie są powielane w każdej komórce (są czytane z `MaterialProps[material]`).

**Warstwa gorąca (obecna w każdym aktywnym chunku `64×64`):**

| Pole | Typ kandydat | Znaczenie |
|---|---|---|
| `material` | `u16` | Identyfikator materiału (`0` = pustka); wspólny z rendererem |
| `temp` | `f32` | Temperatura komórki w Kelwinach (jedyna reprezentacja temperatury — brak duplikatu „osobnego pola ciepła”) |
| `life` | `u16` | Licznik życia / pozostałego paliwa (ogień, iskra, wypalające się drewno, dym) |
| `flags` | `u16` | Wyłącznie flagi **dynamiczne** (`STEP_PARITY`, `BURNING`, `HAS_LATENT`, `HAS_ELEC`, `HAS_DECOR` itp.) |
| `latent` | `u16` | Znormalizowany licznik postępu przemiany fazowej (`0..65535`) — osobne pole, zero konfliktu |
| `variant` | `u16` | Wariant wizualny / materiał pochodzenia (`origin`, np. z czego powstała lawa) |

*Razem warstwa gorąca: **14 B → wyrównane do 16 B** (4 komórki = 1 linia cache 64 B; cały chunk `64×64` = **64 KB**).*

**Warstwa zimna / opcjonalna (leniwie alokowana per chunk jako `Option<Box<[T; 4096]>>` tylko tam, gdzie faktycznie używana):**
- `vel: (i16, i16)` lub `(f32, f32)` — lokalna prędkość cząstki/kropli (gdy potrzebna poza siatką wiatru);
- `elec: u16` — stan elektryczny / ładunek iskry (alokowany od etapu 4 wyłącznie w chunkach zawierających przewodniki/iskry);
- `decor: u32` — kolor malowania/dekoracji (alokowany tylko w chunkach pomalowanych przez użytkownika).

**Warstwa ścian (`walls`):** osobna, lekka siatka bloków `4×4` (`u8` na blok — np. ściana niezniszczalna, izolator termiczny/elektryczny, ściana przepuszczająca tylko gazy/ciecze), inspirowana *The Powder Toy*, która nie zajmuje miejsca komórki materiału.

### 7.3. Układ pamięci chunka (do weryfikacji w `S-01`)
Rezygnujemy z **globalnego SoA** rozrzucającego wiersze chunka po pamięci RAM. Każdy chunk `64×64` trzyma dane w sposób ciągły lokalnie. W spike'u `S-01` na FX-8300 należy zmierzyć dwa warianty i wybrać szybszy:
- **Wariant A (Chunked Hot-AoS + Cold-SoA):** gorące `16 B` w jednej strukturze (1 linia cache przy zamianie komórek w `MOVE`), warstwy zimne osobno;
- **Wariant B (Chunked Pure SoA):** osobne tablice `[T; 4096]` wewnątrz chunka (lepsza wektoryzacja dyfuzji ciepła, ale więcej linii cache przy zamianie w `MOVE`).

---

## 8. System temperatury i energii

- **Jedno źródło prawdy:** każda komórka ma temperaturę `temp: f32` w Kelwinach (np. domyślna temperatura otoczenia `293.15 K`). Nie tworzymy oddzielnej, zduplikowanej siatki ciepła.
- **Stabilne przewodzenie parami (bez ryzyka `NaN`):**
  - Każdy materiał ma efektywną pojemność cieplną objętościową $C_{\text{eff}}$ (wyliczaną przy ładowaniu katalogu z gęstości i ciepła właściwego, z rozsądnym dolnym limitem dla gazów, tak by zachować fizyczną hierarchię *metal/woda > kamień/drewno > gaz*, a jednocześnie uniknąć rozpiętości rzędu $10^5$ rozwalającej krok czasowy).
  - Dla pary sąsiadujących komórek $(a, b)$ wyliczamy transfer energii proporcjonalny do $k_{\text{pair}}(T_a - T_b)$ (gdzie $k_{\text{pair}} = \min(k_a, k_b)$) i **ograniczamy go do $\le 20\%$ energii pełnego wyrównania temperatur**:
    $$\Delta E_{\max} = 0{,}20 \cdot \frac{C_a C_b}{C_a + C_b}|T_a - T_b|$$
  - Następnie aktualizujemy obie komórki jednocześnie ($T_a \leftarrow T_a - \Delta E / C_a$, $T_b \leftarrow T_b + \Delta E / C_b$). Daje to **bezwarunkową stabilność numeryczną (zero oscylacji i `NaN`)** oraz ścisłe zachowanie sumy energii w dyfuzji.
- **Izolacja termiczna próżni:** w komórkach próżni przewodnictwo $k = 0$ (gorący obiekt w próżni nie traci ciepła przez przewodzenie; ewentualne powolne stygnięcie radiacyjne bardzo gorących obiektów >1000 K jest prostym członem opcjonalnym).
- **Przemiany fazowe (metoda entalpii):** gdy `temp` przekroczy próg topnienia/krzepnięcia/wrzenia/kondensacji (z możliwością lekkiej korekty temperatury wrzenia przez lokalne ciśnienie), nadmiarowa energia zamiast od razu zmieniać temperaturę zasila pole `latent: u16`. Dopiero po osiągnięciu progu `latent` komórka zmienia `material` (np. `lód → woda → para`). Dzięki temu lód topi się stopniowo, a woda wrze wiarygodnie bez migotania na granicy 0 °C / 100 °C.

---

## 9. System cieczy i gazów

Aby spełnić zasadę spójności bez dublowania systemów (oraz zachować płynność na FX-8300), rozdzielamy role jasno i prosto:

### 9.1. Ciecze (automat komórkowy)
- Ciecze są komórkami CA: spadają pod wpływem grawitacji, rozlewają się na boki (zasięg rozlewania zależy od lepkości/płynności materiału), a cięższe ciecze i proszki wypierają lżejsze ciecze (np. piasek tonie w wodzie, olej pływa po wodzie).
- Ciecze poddają się silnym podmuchom pola ciśnienia/prędkości (fala wybuchu rozchlapuje wodę, pompa może tłoczyć ciecz w górę rury).

### 9.2. Ciśnienie, próżnia i atmosfera (siatka zgrubna `4×4`)
- Na siatce o rozdzielczości **4× mniejszej** niż siatka komórek (dla `1024×768` to tylko `256×192` = 49 tys. bloków; dla `2048×2048` to `512×512` = 262 tys. bloków) przechowujemy:
  - **ciśnienie absolutne** $p \ge 0$ (gdzie $0$ = próżnia, $1{,}0$ = ciśnienie normalne — nigdy ujemne!),
  - **pole prędkości powietrza** `(vx, vy)`,
  - **lekkie tło atmosfery** — kilka kluczowych wielkości: ilość tlenu (`O₂`), gazów spalinowych (`CO₂`) i gęstość dymu/pary tła.
- **Uszczelnianie cienkich ścian (rozwiązanie problemu `4×4`):** dla każdego bloku `4×4` przeliczamy (tylko przy zmianie ciał stałych/ścian w tym bloku) prostą **przepuszczalność 4 krawędzi (`N/S/E/W`)** z 16-bitowej maski zajętości. Dzięki temu nawet **cienka ściana z metalu czy szkła (1–2 px)** potrafi szczelnie zamknąć komorę ciśnieniową bez zatykania sąsiednich wąskich kanałów. Szczegóły i porównanie `4×` vs `8×` weryfikuje `S-03`.
- **Sprężanie i próżnia:** pompa może wypompować blok do $p \to 0$ (próżnia dusi ogień i zasysa materię po rozszczelnieniu) albo wtłoczyć gaz i podnieść $p$ w zamkniętej komorze, nawet gdy cała siatka jest wizualnie zajęta. Zbyt wysokie ciśnienie może rozerwać zniszczalne ściany i wywołać falę ciśnienia.
- **Gazy specjalne jako komórki CA:** gazy o wyrazistym zachowaniu lokalnym (np. para wodna, wodór, chlor, gaz palny, dym aktywny) występują jako komórki CA unoszące się przez wypór, spychane przez `(vx, vy)` i zdolne do lokalnych reakcji; spokojne powietrze tła nie tworzy milionów komórek, dzięki czemu **usypianie chunków pozostaje w pełni skuteczne**.

---

## 10. System reakcji chemicznych

Reakcje chemiczne są **data-driven** (`anonbox.reaction/1`) i projektowane tak, aby unikać sztywnych reguł „A dotyka B, więc B znika”, a jednocześnie zachować prostotę i szybkość na FX-8300:

- **Dwa czytelne typy reguł w danych:**
  1. **Reakcje kontaktowe (`exchange`):** para sąsiadujących komórek `A + B → C + D` (np. `metal + kwas`, `kwas + zasada`, `piasek + lawa → szkło`). Liczba komórek stałych/ciekłych pozostaje spójna (brak niszczenia sąsiednich niereagujących ścian!), a opcjonalny produkt gazowy emitowany jest do pola `4×4` lub wyłącznie w wolnego sąsiada.
  2. **Procesy stopniowe (`burn` / `decay`):** np. spalanie drewna, węgla, oleju. Komórka zużywa własny zapas paliwa (`life`), pobiera tlen z pola `4×4` (brak tlenu lub próżnia gasi ogień), wydziela ciepło ($\Delta H$), emituje dym/CO₂/płomień w wolne sąsiedztwo lub pole atmosfery, a po wypaleniu zostawia popiół (`ash`).
- **Produkty uboczne są prawdziwe:** popiół opada, dym unosi się i gromadzi pod sufitem, CO₂ wypiera tlen i dusi płomień, a wydzielone ciepło potrafi zapalić sąsiednie materiały.
- **Kontrola kosztu i determinizm:** indeksowanie reguł po identyfikatorze pierwszego reagenta (`Vec<RuleId>` per `material: u16` — zero `HashMap` w gorącej pętli), limit prób reakcji na komórkę (np. 1 wykonana reakcja/komórkę/tick), deterministyczny wybór przy konflikcie.
- **Walidacja przy ładowaniu:** sprawdzenie istnienia materiałów, sensownych zakresów temperatury i energii oraz brak trywialnych pętli „perpetuum mobile”. Na etapie projektowania najpierw testujemy 8–12 archetypów reakcji (`S-05`), a dopiero potem budujemy szerszy katalog.

---

## 11. Elektryczność i magnetyzm

Oba systemy projektujemy w duchu *The Powder Toy+* — tak, aby były **wdrażane stopniowo**, dawały bogate efekty w eksperymentach i nie wymagały naukowej symulacji pól EM.

### 11.1. Elektryczność (wdrażana etapowo w Etapie 4)
1. **Poziom podstawowy (przewodnictwo i impulsy energii):** materiały przewodzące (miedź, żelazo, woda z solą) przenoszą energię od źródeł zasilania; izolatory (szkło, guma, drewno, próżnia) blokują przepływ; przełączniki otwierają i zamykają ścieżkę.
2. **Obwody, opór, zwarcia i nagrzewanie:** na połączonych obszarach przewodników wyznaczamy rozkład potencjału/prądu (w `S-04` porównamy prosty solver lokalny/siatkowy na aktywnych przewodnikach z lekkim grafem obwodu dla małych układów DC). Zbyt mały opór przy źródle oznacza **zwarcie** — wysoki prąd (z limitem źródła) silnie nagrzewa przewodniki (ciepło Joula), co może stopić cienki drut (naturalny bezpiecznik!) lub zapalić sąsiednie materiały.
3. **Iskry i łuki elektryczne:** przy przekroczeniu progu napięcia przez przerwę w przewodniku (zależnie od medium — trudniej w próżni/izolatorze, łatwiej w powietrzu) powstaje iskra/łuk przewodzący energię, rozgrzewający powietrze i inicjujący zapłon.
4. *Świadome uproszczenie:* w v1 obsługujemy prąd stały (DC) i wolnozmienne źródła impulsowe; bez reaktancji AC, fazy i symulacji RF.

### 11.2. Magnetyzm (wdrażany w Etapie 5)
- **Źródła pola:** magnesy trwałe (bieguny N/S) oraz elektromagnesy (cewki zasilane prądem ze świata elektryczności — wyłączenie prądu natychmiast wyłącza pole!).
- **Model obliczeniowy:** zgrubne pole wektorowe $\mathbf{B} = (B_x, B_y)$ na siatce `4×4` (lub `8×8`, do sprawdzenia w `S-06`), przeliczane tylko wokół aktywnych źródeł i co kilka ticków (`K = 4`).
- **Oddziaływanie na materię:**
  - Na materiały miękkie ferromagnetyczne (opiłki żelaza, proszki metali) działa siła proporcjonalna do **gradientu kwadratu pola** $\mathbf{F} \propto \nabla(|\mathbf{B}|^2)$ — dzięki temu **oba bieguny (N i S) przyciągają żelazo** z wyraźnym spadkiem siły wraz z odległością.
  - Faza ruchu `MOVE` od początku przyjmuje opcjonalny wektor sił zewnętrznych, więc opiłki żelaza mogą być unoszone w bok i w górę wbrew grawitacji.
- *Świadome uproszczenie:* bez pełnych równań Maxwella; prosta indukcja (ruch magnesu przy cewce) pozostaje opcjonalnym rozwinięciem późniejszym, możliwym dzięki istnieniu pola $\mathbf{B}$ na siatce.

---

## 12. Automatyka i proste mechanizmy

### 12.1. Automatyka w świecie (bez skryptowania)
Automatyka powstaje przez układanie i łączenie fizycznych elementów w świecie:
- **Elementy logiczne:** przewody sygnałowe (izolowane od zwykłego prądu lub zasilane niskim sygnałem logicznym `0/1`), bramki `AND`, `OR`, `NOT`, przełączniki, przekaźniki, proste timery/generatory impulsów.
- **Czujniki (odczytujące realny stan świata):** temperatury, ciśnienia, obecności materiału / poziomu cieczy, przepływu.
- **Urządzenia wykonawcze (oddziałujące na realną fizykę):** pompy (zmiana ciśnienia/tłoczenie), zawory (otwieranie/zamykanie ściany), wentylatory (dodawanie prędkości `(vx, vy)`), grzałki/chłodnice, przełączniki prądu.
- **Zasada stabilności:** elementy automatyki czytają stan z końca poprzedniego kroku i aktualizują się w stałej kolejności — dzięki temu pętle logiczne (np. zegar/migacz z bramki `NOT`) działają stabilnie i deterministycznie bez zawieszania silnika.

### 12.2. Transport materiałów i teleportery
- **Elementy transportujące:** proste przenośniki/taśmy (nadają lokalny kierunek ruchu leżącym na nich proszkom/cieczom) oraz filtry materiałowe (przepuszczają tylko wskazany typ materiału).
- **Teleportery:** powiązane pary punktów `wejście → wyjście` (z opcjonalnym filtrem materiału). Przenoszą komórkę z zachowaniem jej temperatury i właściwości tylko wtedy, gdy na wyjściu jest wolne miejsce — bez tworzenia ani niszczenia materii.

### 12.3. Prosta mechanika i świadoma rezygnacja z `Rapier2D` na starcie
Zgodnie z wyklarowaną wizją właściciela **rezygnujemy z mechaniki konstrukcyjnej** (belek, naprężeń, mostów, uginania, analizy wytrzymałości).
- **Co wystarczy w sandboxie:**
  1. Naturalna fizyka CA: grawitacja, spadanie, kolizje, przesyp proszków, wypór cieczy, odrzut materiałów od fal ciśnienia i eksplozji.
  2. Proste mechanizmy oparte na siatce i urządzeniach: przesuwane ściany/tłoki sterowane sygnałem, zawory, wirniki/wentylatory, przenośniki oraz proste obiekty/pociski przemieszczające się po planszy i kolidujące ze światem.
- **Stanowisko w sprawie `Rapier2D`:** w wersji 0.1 **nie włączamy `Rapier2D`** do fundamentów ani do etapów 1–4. Wprowadzenie zewnętrznego silnika brył sztywnych wnosi duży koszt integracji z siatką CA (rasteryzacja, wypieranie materii, stabilność zderzeń), który nie jest uzasadniony bez mechaniki konstrukcyjnej. Jeśli w etapie 5 lub późniejszym pojawi się realna potrzeba swobodnie obracających się, kolidujących ze sobą prostych klocków/kółek (np. tocząca się beczka lub obrotowa zapadka), `Rapier2D` (lub prosty własny moduł kolizji 2D) będzie można dołożyć jako **opcjonalny, odizolowany moduł** — bez przebudowy rdzenia CA.

---

## 13. Renderowanie

### 13.1. Kontrakt `RenderSnapshot`
- Silnik publikuje gotowy, niemutowalny `RenderSnapshot` przez podwójne buforowanie (render nigdy nie blokuje symulacji).
- Snapshot aktualizowany jest **przyrostowo** (wyłącznie dla chunków z flagą `render_dirty`), bez kopiowania całej planszy co klatkę.
- Zawartość per zmieniona komórka: `material: u16`, skwantyzowana nieliniowo temperatura (`u8` lub `u16`, aby dokładnie oddać zarówno zakres lodu/wody, jak i żaru 1000–3000 K), flagi wizualne i opcjonalny kolor `decor` (przesyłany tylko dla chunków z dekoracją) + zgrubne pola wizualizacji (ciśnienie, dym, łuki, sygnały logiczne).

### 13.2. Wybór jednego wzorca integracji z Tauri 2 (bez podwójnego renderera!)
Odrzucamy wcześniejszą propozycję utrzymywania dwóch osobnych rendererów (Wzorzec A w `wgpu`/WGSL + Wzorzec B w WebGL2/GLSL jako „automatyczny fallback”), ponieważ podwaja ona koszt pracy nad grafiką.
Zamiast tego w spike'u **`S-02`** porównamy trzy czyste warianty **jednego** renderera i wybierzemy najlepszy dla Windows 11 + FX-8300 + GTX 1060:
1. **A-Split (`child HWND`):** natywne podokno `wgpu` zajmujące obszar roboczy obok dokowanych paneli Vue/WebView2 (najprostszy input pędzla, brak problemów z przezroczystością DWM, prosta obsługa HiDPI; ograniczenie: modale otwierane jako osobne okienka lub tymczasowo ukrywające viewport).
2. **A-DComp:** powierzchnia `wgpu` pod przezroczystym WebView2 przez DirectComposition + przekazywanie zdarzeń myszy z DOM (`getCoalescedEvents()`). Najlepsza swoboda pływającego UI, najwyższa złożoność integracji Win32.
3. **C-WebGPU:** renderer WGSL wewnątrz WebView2 (WebGPU działa domyślnie w Edge/WebView2 na Win11) + przesył wyłącznie brudnych chunków przez binarny kanał Tauri (`tauri::ipc::Response`). Najprostsze okno i DPI, ale wymaga pomiaru przepustowości przy dużej liczbie aktywnych chunków.

Fallbackiem dla `wgpu` jest zmiana backendu (**DX12 ↔ Vulkan**), a nie drugi silnik w JavaScript. W skrajnym przypadku, gdyby żaden wariant WebView2 nie zapewniał płynności na FX-8300, dzięki oddzieleniu `anonbox-sim` można podmienić samą powłokę UI (Plan B: natywne UI w Ruście).

### 13.3. Oprawa wizualna
Renderer podkreśla zjawiska płynące z prawdziwej fizyki: paleta materiałów z delikatnym szumem/wariancją (zamiast płaskich pikseli), żar i delikatny *bloom* sterowany rzeczywistą temperaturą, wizualne chmury dymu/pary napędzane fizycznym polem atmosfery, rozbłyski i linie łuków elektrycznych, opcjonalne nakładki podglądu (mapa ciepła, mapa ciśnienia, widoczność przewodów/sygnałów).

---

## 14. Zapis i odczyt świata

- **Format `anonbox.save/1`:** własny, wersjonowany plik binarny kompresowany przez `zstd` z sumą kontrolną i limitem rozmiaru przy wczytywaniu (ochrona przed uszkodzonymi lub złośliwymi plikami).
- **Niezależność od bibliotek:** format przechowuje wyłącznie własne struktury domenowe z `anonbox-format` — nigdy surowe typy wewnętrznych bibliotek zewnętrznych.
- **Zawartość pliku:** nagłówek z wersją formatu (`major.minor`), tabela palety nazw materiałów (`u16 ↔ string_id`), wymiary świata, ustawienia środowiska (grawitacja, temperatura otoczenia), licznik `tick_id`, `world_seed`, dane chunków (komórki gorące + obecne warstwy zimne), siatka ścian, pola zgrubne `4×4` (od etapu 2), stan urządzeń i logiki (od etapu 4).
- **Rozszerzalność:** chunki i sekcje opcjonalne są oznaczone nagłówkami sekcji, dzięki czemu zapis z Etapu 1 można łatwo rozszerzać w kolejnych etapach przez proste upcastery `v1 → v2` bez łamania starszych eksperymentów.

---

## 15. Scenariusze i zadania

- **Format `anonbox.scenario/1`:** czytelny, wersjonowany plik JSON walidowany przez JSON Schema (`anonbox-format`).
- **Tylko dane, zero kodu wykonywalnego:** zakaz skryptów, makr i ścieżek systemowych. Scenariusz opisuje wyłącznie: metadane (tytuł, opis PL/EN, autor, tagi), parametry świata, układ początkowy (proste prymitywy wypełniania obszarów, stemple lub osadzony stan planszy), ewentualne ograniczenia narzędzi/materiałów oraz deklaratywne warunki celu.
- **Allowlista predykatów celu (read-only):** np. obecność/brak materiału w obszarze, średnia/maksymalna temperatura w obszarze, poziom ciśnienia, stan czujnika/sygnału logicznego, przetrwanie `N` kroków, złożenia `all_of`/`any_of`/`not` oraz ręczne potwierdzenie użytkownika (`manual_confirm`).
- **Tryby korzystania:** pełny sandbox (brak celu), eksperyment z opisem (ocena ręczna), zadanie automatyczne lub mieszane. Z każdego scenariusza użytkownik może swobodnie przejść do otwartego eksperymentowania.
- **Walidacja i testy headless:** każdy scenariusz (własny lub wygenerowany przez AI) przechodzi przed uruchomieniem walidację schematu, weryfikację istnienia materiałów, sprawdzenie limitów rozmiaru oraz opcjonalny smoke-test w `anonbox-headless`.

---

## 16. Wydajność i ograniczenia sprzętowe

### 16.1. Konsekwencje sprzętu referencyjnego
- **AMD FX-8300:** 4 moduły Piledriver (8 wątków całkowitoliczbowych dzielących 4 jednostki FPU i 4×2 MB L2), **mały L1D (16 KB na rdzeń)**, pamięć DDR3, **brak instrukcji AVX2**.
  - *Konsekwencje:* zakaz kompilacji wymagającej `AVX2`; oszczędna gorąca pętla bez alokacji na stercie; lokalność chunkowa; domyślny budżet wątków symulacji to hipoteza **3–4 wątki** (zostawiając zapas dla WebView2, renderera i OS), kalibrowana pomiarem `B-06`.
- **NVIDIA GTX 1060 6 GB (Pascal):** bardzo duży zapas wydajności i VRAM pod grafikę 2D, ale **NVIDIA zakończyła wydawanie sterowników Game Ready dla Pascala w październiku 2025** (do X 2028 wychodzą wyłącznie łatki bezpieczeństwa).
  - *Konsekwencje:* trzymamy się bazowego profilu WebGPU / DX12 FL 12_1 (bez nowatorskich rozszerzeń GPU) i testujemy każdą aktualizację `wgpu` na tej karcie (`S-09`).
- **16 GB RAM:** pamięć nie jest głównym wąskim gardłem, ale budżet należy monitorować **osobno dla silnika Rust i osobno dla procesów WebView2** (typowo 150–350 MB RAM dla WebView2).

### 16.2. Rozmiary świata i realistyczny szacunek pamięci (hipotezy)

Domyślny rozmiar startowy to **`1024×768`** (~786 tys. komórek — ponad 3× więcej niż *The Powder Toy* `612×384`). Większe plansze (`2048×2048` jako preset „Duża”, wyższe jako eksperymentalne) będą dostępne z jawną informacją o obciążeniu, a ich górny limit zostanie ustalony dopiero po benchmarkach `B-01..B-07`.

| Składnik (szacunek orientacyjny) | `1024×768` (domyślny) | `2048×2048` („Duża”) | Uwaga |
|---|---|---|---|
| Warstwa gorąca komórek (`16 B/komórkę`) | ~12,6 MB | ~67 MB | Stała alokacja przy starcie świata |
| Warstwy zimne (`vel`, `elec`, `decor`) | ~2–10 MB | ~10–40 MB | Alokowane leniwie tylko w używanych chunkach |
| Ściany + pola `4×4` (ciśnienie, wiatr, atmosfera, magnetyzm) | ~1,5–2,5 MB | ~8–12 MB | Rozdzielczość 16× mniejsza niż siatka komórek |
| Podwójny bufor `RenderSnapshot` + bufory pomocnicze | ~15–20 MB | ~70–90 MB | Aktualizowany przyrostowo |
| Stos Undo/Redo (delta-chunki, np. 20 kroków) | ~10–30 MB | ~30–100 MB | Z twardym limitem pamięci |
| **Razem silnik Rust (orientacyjnie)** | **~40–75 MB** | **~185–310 MB** | + osobno WebView2 (~150–350 MB) |

---

## 17. Testowanie i kryteria akceptacji

### 17.1. Piramida testów
- **Testy jednostkowe i własnościowe (`proptest`):** zachowanie masy w ruchu, brak `NaN`/oscylacji w dyfuzji ciepła, bilans energii w układzie zamkniętym, poprawność `STEP_PARITY` (brak teleportacji gazów), walidacja schematów `anonbox-format`.
- **Testy złote (`anonbox-headless`):** uruchamianie scenariuszy przez `N` kroków i porównywanie pełnego hasha stanu (materiały, temperatura, `life`, `latent`, ściany, pola `4×4`, urządzenia, parzystość).
- **Fuzzing parserów:** przed udostępnieniem ładowania zewnętrznych plików scenariuszy i zapisów.

### 17.2. Niezbędne spike'i techniczne (przed zamrożeniem odpowiednich obszarów)

| ID | Nazwa | Cel | Kluczowe kryterium przejścia | Kiedy potrzebny |
|---|---|---|---|---|
| **S-01** | Układ pamięci i rdzeń CA | Porównać Chunked Hot-AoS vs Chunked SoA + usypianie chunków na FX-8300 | Wybór szybszego układu; spoczynek `p99 ≤ 1,5 ms`, aktywne `1024×768 p95 ≤ 8 ms` | Przed Etapem 1 |
| **S-02** | Render + Tauri 2 na Win11 | Porównać A-Split vs A-DComp vs C-WebGPU (resize, DPI 100/125/150%, focus, pędzel, 30 min sesji) | Stabilne 60 FPS, błąd kursora `0 px`, brak czarnego tła po `WM_DISPLAYCHANGE`, brak wycieków | Przed Etapem 1 |
| **S-09** | `wgpu 30.0.2` na GTX 1060 | Sprawdzić DX12 i Vulkan na zamrożonym sterowniku Pascal + częściowy `write_texture` | Zero błędów walidacji `wgpu` w profilu bazowym | Przed Etapem 1 |
| **S-07** | Determinizm i wątki | Sprawdzić pełny hash (1 vs 2/3/4/6 wątków) i skalowanie na FX-8300 z oknem UI (`B-06`) | 100% zgodności hasha; wyznaczenie optymalnej liczby wątków | Przed włączeniem wielowątkowości |
| **S-03** | Siatka `4×4` MAC i atmosfera | Sprawdzić szczelność ścian 1–2 px, drożność rury 3 px, próżnię i falę wybuchu (`4×` vs `8×`) | Szczelne ściany, brak `NaN`, `FIELDS p95 ≤ 2,5 ms` (`1024×768`) | Przed Etapem 2 |
| **S-05** | Chemia data-driven | Przetestować 8–12 archetypów (spalanie w piecu, `Na+H₂O`, kwas, lawa+piasek) | Brak niszczenia ścian pieca, stabilny bilans energii, `p95 ≤ 2 ms` | Przed Etapem 3 |
| **S-04** | Elektryczność 2D | Porównać prosty solver siatkowy z lekkim grafem (bezpiecznik, zwarcie, płyta 2D) | Stabilne grzanie przy zwarciu, `p95 ≤ 3 ms` co `K` ticków | Przed Etapem 4 |
| **S-06** | Magnetyzm | Sprawdzić pole `4×4` / dipole i siłę $\nabla(\|\mathbf{B}\|^2)$ na opiłkach żelaza | Oba bieguny przyciągają Fe, `p95 ≤ 1,5 ms` co `K` ticków | Przed Etapem 5 |

*(Poprzedni spike `S-08` dotyczący mostów i uginania belek w Rapier2D został świadomie usunięty jako niezgodny z aktualną wizją.)*

### 17.3. Benchmarki referencyjne (FX-8300 + GTX 1060)
Wszystkie pomiary w `--release` (bez `AVX2`), raportując `p50 / p95 / p99 / max`:
- **B-01:** świat spoczynkowy (skuteczność usypiania na `1024×768` i `2048²`);
- **B-02:** aktywny ruch piasku i wody (25% i 50% aktywnych chunków);
- **B-03:** scena „Wulkan” (lawa + piasek + woda + przewodzenie ciepła + fazy);
- **B-04:** scena „Pożar” (10 000 aktywnych komórek ognia + atmosfera + dym);
- **B-05:** komory ciśnieniowe z cienkich ścian + eksplozja;
- **B-06:** skalowanie `1 / 2 / 3 / 4 / 6` wątków na FX-8300 (headless i z oknem WebView2);
- **B-07:** pełny potok end-to-end (FPS `1% low`, CPU/GPU frame time, RAM silnika vs WebView2, VRAM).

---

## 18. Ryzyka i nierozstrzygnięte kwestie

### 18.1. Najważniejsze ryzyka techniczne
1. **Integracja `wgpu` + WebView2 na Windows 11:** potencjalne artefakty przy resize, zmianach DPI lub `WM_DISPLAYCHANGE`, a przy C-WebGPU — przepustowość przesyłu przy pełnoekranowym ruchu. *Mitygacja:* twardy spike `S-02` przed budową UI i gotowość do wyboru najstabilniejszego z trzech wariantów (lub Planu B w czystym Ruście).
2. **Wydajność na AMD FX-8300 przy dużej aktywności:** mały L1D i słaby pojedynczy wątek mogą ograniczać gęste sceny na dużych planszach. *Mitygacja:* domyślne `1024×768`, usypianie chunków, układ chunkowy z `S-01`, przyrostowy snapshot i twarde pomiary `B-01..B-07`.
3. **Współdziałanie wielu systemów bez wybuchu złożoności:** dodawanie chemii, elektryczności i atmosfery może wprowadzać nieoczekiwane sprzężenia zwrotne (np. prąd → ciepło → topnienie → reakcja). *Mitygacja:* jeden pisarz per faza, kolejność faz bez rekurencji w ticku, bezwarunkowo stabilny clamp wymiany ciepła i testy złote.
4. **Zamrożone sterowniki NVIDIA Pascal (GTX 1060):** nowsze wersje `wgpu` mogą w przyszłości zaostrzać wymagania wobec sterowników. *Mitygacja:* przypięcie `wgpu =30.0.2`, bazowy profil WebGPU i test `S-09` przed każdym upgradem.
5. **Powolny dryf zakresu (scope creep):** pokusa rozbudowywania mechaniki, fizyki płynów lub skryptowania poza potrzeby cyfrowego laboratorium. *Mitygacja:* wyraźne trzymanie się rozdz. 2.2 i bramek etapowych.

### 18.2. Otwarte kwestie do rozstrzygnięcia przez właściciela
- **Q-01 (Licencja projektu):** wybór docelowej licencji własnej Anon BOX (np. MIT/Apache-2.0 vs zamknięta vs GPL) — zasada *clean-room* względem TPT obowiązuje niezależnie od wyboru.
- **Q-02 (Styl wizualny UI vs wariant okna):** czy w przypadku problemów z przezroczystym oknem (A-DComp) akceptowalny jest klasyczny układ z dokowanymi panelami wokół viewportu (A-Split, jak w edytorach graficznych), który jest znacznie prostszy i stabilniejszy na Windows 11?
- **Q-03 (Proste obiekty dynamiczne w przyszłości):** czy w Etapie 5 wystarczą mechanizmy na siatce (tłoki, przenośniki, wirniki, pociski), czy docelowo oczekiwane są także swobodnie toczące się/obracające obiekty (np. skrzynki, kulki), które mogłyby uzasadnić opcjonalny moduł kolizji 2D?
- **Q-04 (Podpisywanie instalatora Windows):** odłożenie decyzji o certyfikacie / Azure Trusted Signing do momentu publicznej dystrybucji beta.

---

## 19. Plan etapów implementacji

*Logiczna kolejność prac oparta na kryteriach wyjścia (bez harmonogramu datowego).*

1. **Etap 0 — Krótkie spike'i rozstrzygające (`S-01`, `S-02`, `S-09`):**
   - *Cel:* wybór jednego wzorca renderowania na Win11 + GTX 1060 oraz wybór układu pamięci chunka na FX-8300.
   - *Kryterium wyjścia:* zapisane raporty z pomiarów i zatwierdzenie przez właściciela `DEC-01` i `DEC-19`.
2. **Etap 1 — Pierwszy działający sandbox (MVP):**
   - *Zakres:* 5 crate'ów + `ui/` (PL/EN), okno i wybrany renderer, siatka `1024×768` w chunkach `64×64`, podstawowe materiały (piasek, kamień, woda, drewno, metal, ogień), grawitacja, ruch, kolizje, podstawowa temperatura i spalanie, narzędzia edycji (pędzle, gumka, wypełnianie, pauza/prędkość, reset, kamera), zapis i odczyt `anonbox.save/1`, minimalny loader `scenario/1` dla testów `headless`.
   - *Kryterium wyjścia:* użytkownik może budować eksperymenty, zapisać i wczytać świat; działają testy determinizmu (`S-07`); pierwszy pomiar wydajności na FX-8300 (`B-01`, `B-02`, `B-07`).
3. **Etap 2 — Ciepło, fazy, ciecze, gazy i ciśnienie (poprzedzony `S-03`):**
   - *Zakres:* usypianie chunków + skalibrowana wielowątkowość (`B-06`), stabilna dyfuzja ciepła z metodą entalpii (topnienie, zamarzanie, parowanie, kondensacja), siatka `4×4` MAC dla ciśnienia, próżni i wiatru, dodatkowe materiały (lód, para, lawa, szkło, olej), narzędzia zaznaczania/kopiowania, inspekcja pod kursorem, undo/redo.
   - *Kryterium wyjścia:* działają komory ciśnieniowe z cienkich ścian, próżnia oraz przemiany fazowe; przejście bramki wydajności `B-03`, `B-05`.
4. **Etap 3 — Chemia data-driven i atmosfera (poprzedzony `S-05`):**
   - *Zakres:* silnik reakcji `anonbox.reaction/1`, spójna atmosfera (`O₂`, `CO₂`, dym), prawdziwe produkty uboczne, katalog bazowych reakcji (spalanie, kwasy, utlenianie/korozja, gwałtowne reakcje egzotermiczne), rozszerzalny katalog materiałów z walidacją.
   - *Kryterium wyjścia:* ogień gaśnie bez tlenu, produkty uboczne reagują dalej, `B-04` w budżecie.
5. **Etap 4 — Elektryczność i automatyka (poprzedzony `S-04`):**
   - *Zakres:* przewodniki, izolatory, źródła zasilania, przełączniki, obwody DC, zwarcia i grzanie przewodników, iskry/łuki; przewody sygnałowe, bramki `AND/OR/NOT`, czujniki, przekaźniki, pompy, zawory, wentylatory.
   - *Kryterium wyjścia:* można zbudować prosty układ z czujnikiem poziomu/temperatury sterującym pompą lub zaworem oraz obwód ze zwarciem i bezpiecznikiem.
6. **Etap 5 — Magnetyzm, urządzenia transportowe, proste mechanizmy i system zadań (poprzedzony `S-06`):**
   - *Zakres:* magnesy trwałe i elektromagnesy, przyciąganie ferromagnetyków, przenośniki, filtry, teleportery, proste mechanizmy sandboxowe; pełny system scenariuszy i zadań (auto/mieszany/ręczny), zestaw wbudowanych eksperymentów, edytor zadań w UI.
   - *Kryterium wyjścia:* wszystkie obszary wizji działają razem w jednym świecie, scenariusze wczytują się bezpiecznie bez kodu.

---

## 20. Rejestr decyzji architektonicznych (`DEC-01…DEC-21`)

Dozwolone statusy: `OCZEKUJE NA TEST` · `WYMAGA ZMIANY` · `OTWARTA` · `GOTOWA DO ZATWIERDZENIA` · `ZATWIERDZONA`.  
**W wersji 0.1 żadna decyzja nie ma statusu `ZATWIERDZONA` — ostateczne zatwierdzenie należy wyłącznie do właściciela projektu.**

### 20.1. Tabela zbiorcza

| ID | Krótka nazwa | Proponowane rozstrzygnięcie | Status |
|---|---|---|---|
| **DEC-01** | Kompozycja renderu (`wgpu` + Tauri 2) | Wybrać **jeden** renderer po `S-02` (A-Split / A-DComp / C-WebGPU); bez podwójnego A+B | `OCZEKUJE NA TEST` |
| **DEC-02** | Rozmiar planszy | Domyślny `1024×768`; `2048²` jako preset „Duża”; limity górne po `B-01..B-07` | `OCZEKUJE NA TEST` |
| **DEC-03** | Liczba wątków symulacji (FX-8300) | Konfigurowalne; hipoteza startowa 3–4 wątki, weryfikacja w `B-06`/`S-07` | `OCZEKUJE NA TEST` |
| **DEC-04** | Rozdzielczość pól zgrubnych (`4×` vs `8×`) | Hipoteza `4×` z przepuszczalnością krawędzi (MAC), test w `S-03` | `OCZEKUJE NA TEST` |
| **DEC-05** | Przemiany fazowe (metoda entalpii) | Tak — dedykowane pole `latent: u16` + stabilna dyfuzja ciepła | `GOTOWA DO ZATWIERDZENIA` |
| **DEC-06** | Model elektryczności | Prąd DC, przewodnictwo, zwarcia, grzanie, łuki (bez pełnego AC/SPICE); solver po `S-04` | `OCZEKUJE NA TEST` |
| **DEC-07** | Model magnetyzmu | Magnesy + elektromagnesy, $\nabla(\|\mathbf{B}\|^2)$ na Fe; siatka `4×4` vs dipole w `S-06` | `OCZEKUJE NA TEST` |
| **DEC-08** | Mechanika i rezygnacja z `Rapier2D` na starcie | **Rezygnacja z mechaniki konstrukcyjnej i `Rapier2D` w fundamentach**; mechanika natywna w CA | `WYMAGA ZMIANY` |
| **DEC-09** | Przypięcie TypeScript do `6.0.3` | Tak — do czasu stabilnego TS `7.1` i wsparcia `vue-tsc` | `GOTOWA DO ZATWIERDZENIA` |
| **DEC-10** | Polityka wersji `wgpu` | Przypiąć `=30.0.2`; aktualizacje przez ADR + test `S-09` na GTX 1060 | `GOTOWA DO ZATWIERDZENIA` |
| **DEC-11** | Zakres startowy chemii | Najpierw 8–12 archetypów reakcji (`S-05`), potem rozbudowa katalogu | `WYMAGA ZMIANY` |
| **DEC-12** | Format scenariuszy `anonbox.scenario/1` | Wyłącznie dane (allowlista predykatów, zero kodu) + walidacja headless | `GOTOWA DO ZATWIERDZENIA` |
| **DEC-13** | Podział i kolejność etapów | 5 realistycznych etapów (+ Etap 0 spike'i); działający sandbox już w Etapie 1 | `WYMAGA ZMIANY` |
| **DEC-14** | Poziom determinizmu | `same-machine` TAK, `cross-machine` NIE; `hash(x,y,tick,seed)` + pełny hash stanu | `GOTOWA DO ZATWIERDZENIA` |
| **DEC-15** | Dystrybucja Windows i podpisywanie | NSIS + systemowy WebView2 + offline-first; wybór certyfikatu/podpisu odłożony do bety | `OTWARTA` |
| **DEC-16** | Licencja i polityka clean-room względem TPT | Clean-room (zero kodu/zasobów TPT); wybór własnej licencji po stronie właściciela | `OTWARTA` |
| **DEC-17** | Struktura workspace Cargo | 5 crate'ów + `ui/` (`format`, `sim`, `render`, `headless`, `app`) | `GOTOWA DO ZATWIERDZENIA` |
| **DEC-18** | Spójny model atmosfery i próżni | Ciśnienie absolutne $p \ge 0$ + tło `O₂/CO₂/dym` na `4×4` + gazy reaktywne w CA | `OCZEKUJE NA TEST` |
| **DEC-19** | Model komórki i układ pamięci | Jednoznaczne pola bez `aux`, `material: u16` w snapshocie; układ chunka po `S-01` | `OCZEKUJE NA TEST` |
| **DEC-20** | Degradacja wydajności bez pomijania faz | Zakaz pomijania faz po czasie zegara; przy przeciążeniu zwalnia tempo ticków / render | `GOTOWA DO ZATWIERDZENIA` |
| **DEC-21** | Niezależność formatu zapisu od bibliotek | Własne wersjonowane typy w `anonbox.save/1` (uproszczone po wycofaniu Rapiera z etapu 1) | `WYMAGA ZMIANY` |

### 20.2. Szczegółowe karty decyzji (uzasadnienie, zalety, ograniczenia, konsekwencje, alternatywy)

- **DEC-01 (`OCZEKUJE NA TEST` — Kompozycja renderu):**
  - *Uzasadnienie:* Na Win11 przezroczysty WebView2 nad `wgpu` ma znane krawędzie (DWM, input, HiDPI), a utrzymywanie dwóch rendererów (A+B) jest nieproporcjonalnie drogie.
  - *Zalety:* Jeden zestaw shaderów WGSL, decyzja oparta na faktach z `S-02` i `S-09`.
  - *Ograniczenia:* Wymaga wykonania spike'a przed budową okna.
  - *Konsekwencje:* `anonbox-render` projektujemy jako czysty konsument `RenderSnapshot`, niezależny od wyboru A-Split / A-DComp / C-WebGPU.
  - *Alternatywa:* Plan B w czystym Ruście (`winit` + `wgpu` + `egui`/`Slint`), jeśli WebView2 okaże się niestabilny na FX-8300.

- **DEC-02 (`OCZEKUJE NA TEST` — Rozmiar planszy):**
  - *Uzasadnienie:* `1024×768` to 3× więcej niż TPT i realistyczny rozmiar pod 60 Hz na FX-8300; `2048²` jako wartość domyślna grozi niskim FPS w aktywnych scenach.
  - *Zalety:* Dobre pierwsze wrażenie i zapas mocy; pełna swoboda wyboru większych plansz jako presetów.
  - *Ograniczenia:* Górny twardy limit wymaga pomiaru `B-01..B-07`.
  - *Konsekwencje:* Świat musi akceptować dowolne wymiary będące wielokrotnością `64`.
  - *Alternatywa:* Stały mały rozmiar jak w TPT (odrzucone — `PLAN.md` zakłada elastyczne rozmiary).

- **DEC-03 (`OCZEKUJE NA TEST` — Budżet wątków na FX-8300):**
  - *Uzasadnienie:* FX-8300 ma 4 moduły ze wspólnym FPU i L2; użycie wszystkich 8 wątków zagłodzi WebView2 i zwiększy *jitter*.
  - *Zalety:* Stabilniejsze czasy klatki i responsywny interfejs.
  - *Ograniczenia:* Optymalna liczba (1/2/3/4/6) zależy od realnego obciążenia i musi wyniknąć z `B-06`.
  - *Konsekwencje:* Etap 1 startuje jako prosty, poprawny single-thread; wielowątkowość dochodzi po `S-07`/`B-06`.
  - *Alternatywa:* `rayon` z domyślną liczbą wątków OS (ryzyko przycięć UI).

- **DEC-04 (`OCZEKUJE NA TEST` — Rozdzielczość pól `4×` vs `8×`):**
  - *Uzasadnienie:* `4×` daje 16× mniej punktów niż pełna siatka i dobrą szczegółowość w komorach; kierunkowa przepuszczalność krawędzi (MAC) rozwiązuje cienkie ściany.
  - *Zalety:* Realistyczne komory i rury przy niskim koszcie pamięci (~2–10 MB).
  - *Ograniczenia:* Wymaga testu `S-03` pod kątem kosztu CPU i szczelności 1 px ścian.
  - *Konsekwencje:* Siatka pól ma własne współrzędne `W/4 × H/4` i niezależną aktualizację maski szczelności.
  - *Alternatywa:* `8×` (4× szybciej, ale grube, „klockowate” ściany w małych urządzeniach).

- **DEC-05 (`GOTOWA DO ZATWIERDZENIA` — Metoda entalpii):**
  - *Uzasadnienie:* Zapobiega migotaniu na progu 0 °C / 100 °C i daje naturalne tempo topnienia/wrzenia.
  - *Zalety:* Bardzo dobra wiarygodność fizyczna niskim kosztem obliczeniowym.
  - *Ograniczenia:* Zajmuje osobne 2 B (`latent: u16`) w komórce.
  - *Konsekwencje:* Katalog materiałów definiuje ciepło utajone przemian; brak przeciążania pola `aux`.
  - *Alternatywa:* Natychmiastowa przemiana po przekroczeniu temperatury (prostsza, ale sztuczna wizualnie).

- **DEC-06 (`OCZEKUJE NA TEST` — Elektryczność):**
  - *Uzasadnienie:* Sandbox potrzebuje przewodzenia, przełączników, zwarć, grzania przewodników i łuków, ale nie pełnego symulatora AC/SPICE.
  - *Zalety:* Czytelne, satysfakcjonujące eksperymenty bez ciężkiej matematyki obwodów reaktancyjnych.
  - *Ograniczenia:* Sposób rozwiązywania obwodów na dowolnych 2D pikselach wymaga porównania w `S-04`.
  - *Konsekwencje:* W fundamentach wystarczy właściwość przewodności w materiale i miejsce na warstwę `elec` w chunku.
  - *Alternatywa:* Wyłącznie iskry CA jak w TPT (zbyt ubogie dla napięcia, oporu i zwarć) lub pełny solver MNA SPICE (zbyt ciężki dla pikseli).

- **DEC-07 (`OCZEKUJE NA TEST` — Magnetyzm):**
  - *Uzasadnienie:* Proste pole zgrubne i poprawna siła $\nabla(|\mathbf{B}|^2)$ dają wiarygodne przyciąganie opiłków żelaza do obu biegunów magnesu i elektromagnesu.
  - *Zalety:* Niski koszt, naturalne powiązanie z prądem z Etapu 4.
  - *Ograniczenia:* Brak pełnego ekranowania magnetycznego i fal EM; szczegóły rozdzielczości po `S-06`.
  - *Konsekwencje:* Faza `MOVE` musi od początku potrafić dodać lokalny wektor siły zewnętrznej do grawitacji.
  - *Alternatywa:* Brak pola (tylko proste promienie przyciągania wokół magnesów — prostsze, ale gorzej skaluje się z liczbą źródeł i zamyka drogę do prostej indukcji).

- **DEC-08 (`WYMAGA ZMIANY` — Mechanika i rezygnacja z `Rapier2D` w fundamentach):**
  - *Uzasadnienie:* Poprzednie dokumenty wprowadzały mechanikę konstrukcyjną (mosty, uginanie belek, obciążenia) i obowiązkowy `Rapier2D`, co jest sprzeczne z aktualną wizją właściciela.
  - *Zalety:* Ogromne uproszczenie rdzenia, brak najtrudniejszego ryzyka integracyjnego (dwustronny kontakt CA↔bryły), szybsze dojście do grywalnego sandboxa.
  - *Ograniczenia:* Brak swobodnie obracających się wielokątów/belek z fizyką brył sztywnych w pierwszych etapach.
  - *Konsekwencje:* Usunięcie `rapier2d` z zależności początkowych i usunięcie `S-08` z testów blokujących; skupienie na bogatej fizyce CA i prostych urządzeniach na siatce.
  - *Alternatywa:* Opcjonalny, późniejszy moduł prostych obiektów dynamicznych (własny 2D lub `rapier2d`), jeśli w Etapie 5 pojawi się taka realna potrzeba użytkownika.

- **DEC-09 (`GOTOWA DO ZATWIERDZENIA` — TypeScript `6.0.3`):**
  - *Uzasadnienie:* `vue-tsc` nie wspiera jeszcze natywnie TS `7.0.2` bez obejść (TS `7.1` jest wciąż w becie).
  - *Zalety:* Stabilny toolchain Vue 3 + Vite 8 bez marnowania czasu na walkę z kompilatorem.
  - *Ograniczenia:* Brak 10× szybszego typechecku TS 7 do czasu stabilnego TS `7.1` (przy małym UI Vue różnica w czasie budowania jest pomijalna).
  - *Konsekwencje:* Pin `"typescript": "6.0.3"` w `ui/package.json`.
  - *Alternatywa:* TS `7.0.2` + `typescript-native-bridge` (niepotrzebne ryzyko na starcie).

- **DEC-10 (`GOTOWA DO ZATWIERDZENIA` — Przypięcie `wgpu =30.0.2`):**
  - *Uzasadnienie:* Częste breaking releases `wgpu` oraz zamrożone sterowniki Pascal GTX 1060 wymagają pełnej kontroli nad aktualizacjami.
  - *Zalety:* Przewidywalne buildy i brak nagłych regresji graficznych.
  - *Ograniczenia:* Ręczna decyzja przy chęci przejścia na nowszą wersję.
  - *Konsekwencje:* Exact pin w `Cargo.toml` + test `S-09` przy każdym upgrade'zie.
  - *Alternatywa:* Luźne `^30` lub `glow`/OpenGL (OpenGL na Windows ma gorsze wsparcie długoterminowe niż DX12/Vulkan przez `wgpu`).

- **DEC-11 (`WYMAGA ZMIANY` — Zakres chemii data-driven):**
  - *Uzasadnienie:* Zamknięcie listy 30–50 reakcji przed przetestowaniem mechanizmu stechiometrii i atmosfery grozi przepisywaniem danych.
  - *Zalety:* Schemat reakcji powstaje na bazie 8–12 zróżnicowanych archetypów (`S-05`), a potem jest łatwo rozszerzany.
  - *Ograniczenia:* Pełna lista reakcji powstanie dopiero na wejściu do Etapu 3.
  - *Konsekwencje:* W Etapie 1–2 wystarcza proste spalanie i podstawowe przemiany; pełny silnik reguł w Etapie 3.
  - *Alternatywa:* Sztywne kodowanie wszystkich reakcji w Rust (szybkie na starcie, ale sprzeczne z wizją rozszerzalności data-driven).

- **DEC-12 (`GOTOWA DO ZATWIERDZENIA` — Format scenariuszy `anonbox.scenario/1`):**
  - *Uzasadnienie:* Deklaratywne dane z allowlistą predykatów gwarantują bezpieczeństwo i prostą współpracę z zadaniami użytkowników oraz AI.
  - *Zalety:* Zero ryzyka wykonania złośliwego kodu; długoterminowa kompatybilność.
  - *Ograniczenia:* Nie wyrazi dowolnej logiki niestandardowej (co jest zgodne z brakiem skryptowania).
  - *Konsekwencje:* Minimalny loader w `anonbox-format` od Etapu 1 służy też jako format testów złotych.
  - *Alternatywa:* Skrypty Lua/WASM (świadomie odrzucone jako zbędna złożoność i ryzyko bezpieczeństwa).

- **DEC-13 (`WYMAGA ZMIANY` — Podział na 5 etapów):**
  - *Uzasadnienie:* Poprzedni 9-etapowy plan z ciężką mechaniką konstrukcyjną opóźniał powstanie grywalnego sandboxa i mieszał priorytety.
  - *Zalety:* Już Etap 1 daje działającą aplikację z zapisem, edycją i podstawową fizyką; brak blokowania prototypu późniejszymi systemami.
  - *Ograniczenia:* Część efektów (ciśnienie, elektryczność, magnetyzm) dochodzi iteracyjnie w kolejnych etapach.
  - *Konsekwencje:* Kolejność etapów 3–5 można elastycznie zamieniać po Etapie 2 bez zmiany fundamentów.
  - *Alternatywa:* Budowa wszystkich systemów fizycznych jednocześnie przed UI (wysokie ryzyko utraty kontroli nad zakresem).

- **DEC-14 (`GOTOWA DO ZATWIERDZENIA` — Determinizm `same-machine`):**
  - *Uzasadnienie:* Zapewnia powtarzalność testów złotych i debugowania bez narzutu arytmetyki stałoprzecinkowej/programowego `f32` wymaganego dla *cross-machine*.
  - *Zalety:* Praktyczny kompromis wydajności i jakości w aplikacji offline-first.
  - *Ograniczenia:* Wyniki między różnymi architekturami CPU mogą się minimalnie różnić po tysiącach kroków (akceptowalne bez multiplayera).
  - *Konsekwencje:* Losowość wyłącznie przez `hash(x, y, tick_id, seed)`, per-cell `STEP_PARITY`, pełny hash stanu w testach.
  - *Alternatywa:* Pełny *cross-machine* determinizm (nieuzasadniony koszt w aplikacji jednoosobowej).

- **DEC-15 (`OTWARTA` — Dystrybucja Windows i podpisywanie):**
  - *Uzasadnienie:* Technicznie NSIS + systemowy WebView2 + brak wymuszonego auto-updatera pasują idealnie, ale wybór i finansowanie certyfikatu (Azure Trusted Signing vs OV vs platforma dystrybucji) nie mają wpływu na architekturę kodu.
  - *Zalety:* Brak blokady formalnej i kosztowej na etapie prototypu.
  - *Ograniczenia:* Wczesne niepodpisane buildy pokażą ostrzeżenie SmartScreen na obcych komputerach.
  - *Konsekwencje:* Temat wraca dopiero przed pierwszym wydaniem publicznym.
  - *Alternatywa:* Zakup certyfikatu przed implementacją (niepotrzebny przedwczesny koszt).

- **DEC-16 (`OTWARTA` — Licencja projektu i polityka clean-room):**
  - *Uzasadnienie:* Czysta implementacja (zero kodu i zasobów z TPT) chroni przed wymuszonym copyleft GPL-3.0; wybór własnej licencji należy wyłącznie do właściciela.
  - *Zalety:* Pełna swoboda prawna projektu od pierwszego commita.
  - *Ograniczenia:* Wymaga dyscypliny przy inspirowaniu się TPT (wyłącznie koncepcje, nigdy kopiowanie kodu).
  - *Konsekwencje:* Do ustalenia przez właściciela przed otwarciem repozytorium dla osób trzecich.
  - *Alternatywa:* Brak (zasada clean-room jest bezwarunkowo zalecana, chyba że projekt sam świadomie wybierze GPL-3.0).

- **DEC-17 (`GOTOWA DO ZATWIERDZENIA` — Workspace 5 crate'ów + `ui/`):**
  - *Uzasadnienie:* Daje pełną izolację silnika od UI i GPU bez narzutu zarządzania 19 drobnymi crate'ami.
  - *Zalety:* Szybka iteracja, brak sztucznych cykli, łatwiejszy inlining na FX-8300.
  - *Ograniczenia:* Wymaga utrzymania czystych granic modułów `pub(crate)` wewnątrz `anonbox-sim`.
  - *Konsekwencje:* Wydzielenie kolejnego crate'a w przyszłości tylko przy pojawieniu się ciężkiej zależności zewnętrznej.
  - *Alternatywa:* 19 crate'ów od startu (odrzucone jako over-engineering).

- **DEC-18 (`OCZEKUJE NA TEST` — Spójny model atmosfery i próżni):**
  - *Uzasadnienie:* Łączy ciśnienie absolutne $p \ge 0$ i tło `O₂/CO₂/dym` na siatce `4×4` z komórkami gazów reaktywnych — usuwa sprzeczność między pustką, tlenem, sprężaniem i usypianiem chunków.
  - *Zalety:* Niski koszt pamięci i CPU, prawdziwa próżnia i duszenie ognia, brak zatykania świata milionami komórek powietrza.
  - *Ograniczenia:* Wymaga zaprojektowania czystego transferu między polem `4×4` a komórkami (np. para/dym) i weryfikacji w `S-03`.
  - *Konsekwencje:* W Etapie 1 rezerwujemy prosty interfejs otoczenia; pełne wdrożenie w Etapie 2–3.
  - *Alternatywa:* Cała atmosfera jako komórki CA (duże obciążenie FX-8300 i utrata usypiania chunków).

- **DEC-19 (`OCZEKUJE NA TEST` — Model komórki i układ pamięci):**
  - *Uzasadnienie:* Rozdzielenie `aux` na osobne pola i wspólny `material: u16` w symulacji i renderze usuwa 4 sprzeczności z audytu; wybór konkretnego layoutu chunka zależy od pomiaru na FX-8300.
  - *Zalety:* Prosty, czytelny kod bez ukrytych nadpisań stanu i pełne wsparcie >256 materiałów.
  - *Ograniczenia:* Układ (Chunked Hot-AoS vs Chunked SoA) wymaga wyniku `S-01`.
  - *Konsekwencje:* Zamrożenie pól gorących przed kodowaniem Etapu 1.
  - *Alternatywa:* Globalne SoA (odrzucone ze względu na L1D/TLB FX-8300) lub `temperature: i32` w milikelwinach (odrzucone jako niepotrzebna komplikacja wobec `f32` przy determinizmie `same-machine`).

- **DEC-20 (`GOTOWA DO ZATWIERDZENIA` — Zakaz pomijania faz po czasie zegara):**
  - *Uzasadnienie:* Pomijanie faz przy przekroczeniu `12 ms` natychmiast łamie determinizm.
  - *Zalety:* Gwarantuje powtarzalność fizyki niezależnie od chwilowych obciążeń systemu Windows.
  - *Ograniczenia:* W skrajnie ciężkiej scenie symulacja zwolni poniżej 60 ticków/s zamiast „oszukiwać” pomijając część fizyki.
  - *Konsekwencje:* Pętla aplikacji steruje wyłącznie tempem wywoływania całych ticków i częstością renderu.
  - *Alternatywa:* Adaptacyjne pomijanie podsystemów (niezalecane — niszczy testy złote).

- **DEC-21 (`WYMAGA ZMIANY` — Niezależność formatu zapisu `anonbox.save/1`):**
  - *Uzasadnienie:* Po wycofaniu `Rapier2D` z fundamentów (zmiana `DEC-08`) decyzja nie dotyczy już obowiązkowej serializacji brył i złączy przed Etapem 1, lecz zostaje uproszczona do ogólnej zasady: `anonbox.save/1` zapisuje wyłącznie własne, wersjonowane typy z `anonbox-format`.
  - *Zalety:* Odporność zapisów użytkownika na aktualizacje dowolnych zależności bez projektowania nieistniejących struktur brył.
  - *Ograniczenia:* Wymaga utrzymywania prostych mapperów przy zapisie/odczycie.
  - *Konsekwencje:* Prosty, wersjonowany zapis gotowy już w Etapie 1.
  - *Alternatywa:* Bezpośrednia serializacja struktur roboczych silnika (`#[derive(Serialize)]` na wnętrzu `World` — szybka, ale łamie stare zapisy przy każdej refaktoryzacji).
