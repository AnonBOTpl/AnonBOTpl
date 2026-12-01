# OWNER_DECISION_BRIEF.md — Końcowe zestawienie decyzyjne Anon BOX

**Data:** 2026-12-01  
**Adresat:** Właściciel projektu Anon BOX  
**Cel:** Zwięzłe podsumowanie analizy pierwszego agenta (`PLAN.md`, `TECHNICAL_FEASIBILITY.md`, `ARCHITECTURE_PROPOSAL.md`, `TECHNOLOGY_REVIEW.md`, `RISKS_AND_OPEN_QUESTIONS.md`) oraz niezależnego audytu (`anonbox-independent-audit/*`), umożliwiające świadome zatwierdzenie architektury przed pierwszą implementacją.  
**Sprzęt referencyjny:** AMD FX-8300, 16 GB RAM, NVIDIA GTX 1060 6 GB, Windows 11 Pro.

> **Nota metodyczna:** Dokument nie zawiera wymyślonych wyników benchmarków ani kodu. Wcześniejsze propozycje obu agentów traktowane są jako hipotezy techniczne — tam, gdzie rozstrzygnięcie wymaga pomiaru na sprzęcie referencyjnym, wskazano konkretny test.

---

## 1. Porównanie obu analiz

*Skróty źródeł: `PLAN` = `PLAN.md`, `FEAS` = `TECHNICAL_FEASIBILITY.md`, `ARCH` = `ARCHITECTURE_PROPOSAL.md`, `TECH` = `TECHNOLOGY_REVIEW.md`, `RISKS` = `RISKS_AND_OPEN_QUESTIONS.md`, `AUDIT` = `INDEPENDENT_AUDIT.md`, `DEC` = `DECISION_REVIEW.md`, `ALT` = `ARCHITECTURE_ALTERNATIVES.md`, `TESTS` = `TESTS_AND_SPIKES.md`.*

| Zagadnienie | Propozycja 1. agenta | Wynik niezależnego audytu | Status | Ostateczna rekomendacja | Uzasadnienie techniczne |
|---|---|---|---|---|---|
| **1. Stos technologiczny i wersje** | Rust 1.100.0, Tauri 2.12.3, Vue 3.5.44, TS `~6.0.x`, wgpu 30.0.1, Vite 8.3.x, Node 26.13.1 LTS; brak weryfikacji `rapier2d` (`TECH` §2–6) | Kierunek stosu dobry, ale zaktualizowano wersje z oficjalnych repo (Rust `1.100.1`, Tauri `2.12.6`, Vue `3.5.46`, TS `6.0.3`, Vite `8.4.0`), dodano brakujący `rapier2d 0.36.1` i ujawniono koniec Game Ready dla GTX 1060 od X 2025 (`AUDIT` §5, §4.1) | **Częściowa rozbieżność** *(wersje i brak Rapiera)* | **Zostać przy stosie** w zweryfikowanych wersjach stabilnych; przypiąć TS `6.0.3`, `wgpu =30.0.1` i `rapier2d =0.36.1`; nie wchodzić w pre-release (Tauri 3 alpha, Vue 3.6 RC, TS 7.1 beta) | Stos spełnia `PLAN` §12 i offline-first. TS `6.0.3` jest konieczny do czasu wsparcia `vue-tsc` dla TS 7.1; zamrożony sterownik GTX 1060 wymusza trzymanie się bazowego profilu DX12/Vulkan. |
| **2. Podział na moduły (crate'y)** | 19 crate'ów `anonbox-*` + `ui/` od startu (`ARCH` §3) | Over-engineering; sztuczne granice i ukryte cykle między `world`, `heat`, `phasechange`, `fields`, `chemistry` (`AUDIT` §2) | **Rozbieżność** | **Start: 5 crate'ów + `ui/`** (`format`, `sim` z modułami `pub(crate)`, `render`, `headless`, `app`); docelowo 8–9 (`ALT` §7) | Wydzielać crate tylko dla ciężkich zależności (`wgpu`, `tauri`, `rapier2d`), osobnej binarki (`headless`) lub kontraktu plików (`format`). Moduły wewnątrz `anonbox-sim` ułatwiają refaktoring i inlining na FX-8300. |
| **3. Renderowanie i Tauri 2 (`wgpu` + WebView2)** | Wzorzec A (`wgpu` pod przezroczystym WebView2) docelowo + Wzorzec B (WebGL2 + tile-diff) jako automatyczny fallback + ocena C (`TECH` §7, `ARCH` §10.2) | Odrzucenie podwójnego renderera A+B; wskazanie realnych ryzyk Win11/WebView2 (brak stabilnego DComp w `wry`, `#16341`, input nie przenika `pointer-events`, HiDPI) (`AUDIT` §3, `ALT` §6) | **Rozbieżność** *(w sprawie fallbacku B)* | **Wybrać JEDEN renderer po `S-02`** spośród: A-DComp, A-Split (`child HWND`) lub C-WebGPU (`dirty-chunks`); fallbackiem jest backend DX12 ↔ Vulkan, a nie WebGL2 | Utrzymywanie dwóch osobnych silników graficznych (Rust/WGSL + TS/WebGL2) dla efektów z `PLAN` §2.3 podwaja koszt prac i prowadzi do rozbieżności wizualnej. |
| **4. Pamięć komórki, chunki `64×64` i snapshot** | Globalne SoA (~16 B/komórkę), `aux: u16` współdzielone, `flags: u8`, `CellDraw 4 B` z `materiał_idx: u8` (`ARCH` §4.1, §10.1) | Wykryto 4 kolizje: przeładowane `aux`, brak `STEP_PARITY` w `flags`, konflikt `u16` vs `u8` w `CellDraw`, słaba lokalność globalnego SoA w `MOVE` na 16 KB L1D FX-8300 (`AUDIT` §1.2, `ALT` §1) | **Rozbieżność** | **Chunked storage** z rozdzielonymi polami (bez konfliktu `aux`), statyczne flagi w `MaterialProps[u16]`, przyrostowy snapshot `u16` + `decor`; wybór **Chunked Hot-AoS vs Chunked SoA po `S-01`** | Eliminuje błędy funkcjonalne na poziomie typów i dopasowuje dostęp do pamięci do małego L1D i DDR3 procesora FX-8300. |
| **5. Atmosfera, próżnia i ciśnienie (`4×`)** | `pv/vx/vy` downsample `4×`, `ID=0` jako pustka/powietrze, `pv < 0` jako próżnia, a jednocześnie spalanie wymaga `oxygen min_fraction: 0.12` (`ARCH` §4.3, §5.2, §5.4) | Nierozwiązana szczelność 1–2 px ścian z metalu na siatce `4×4`, brak możliwości sprężania komórek gazu w zamkniętej komorze, brak dolnej granicy próżni (`AUDIT` §1.3, §1.6, `ALT` §2) | **Rozbieżność** | **MAC Grid `4×4` z przepuszczalnością 4 krawędzi** + ciśnienie absolutne $p \ge 0$ + **dwuwarstwowa atmosfera** (frakcje `O₂/CO₂/dym` na siatce `4×4`, reaktywne gazy jako CA); weryfikacja w `S-03` | Uszczelnia cienkie ściany bez zatykania wąskich rur, pozwala sprężać gaz w zamkniętej komorze i utrzymuje uśpienie chunków w spokojnym powietrzu. |
| **6. Temperatura i przemiany fazowe** | Strumień parami `k(Ta-Tb)/d` dzielony przez `c_p`, metoda entalpii w `aux` (`ARCH` §5.3) | Entalpia — TAK; ale samo masowe `c_p` daje absurd fizyczny (gaz > metal), a jawny Euler bez ograniczenia grozi oscylacją CFL/`NaN` (`AUDIT` §1.5, `ALT` §3A) | **Częściowa rozbieżność** | **Zatwierdzić metodę entalpii** z dedykowanym polem poza `aux`, pojemnością objętościową i bezwarunkowo stabilnym clampem wymiany parami (≤20% wyrównania) | Gwarantuje brak `NaN` nawet dla ekstremalnych paczek modów i ścisłe zachowanie sumy energii w dyfuzji. |
| **7. Chemia data-driven i produkty uboczne** | Reguły JSON `anonbox.reaction/1`, zatwierdzić 30–50 reguł od razu (`DEC-11`), sprzeczność dymu (komórki vs quady) (`ARCH` §5.4, §10.4, `RISKS` P-4) | Stechiometria `1→4` (drewno→4 produkty) nie ma miejsca na gęstej siatce i grozi niszczeniem sąsiednich ścian; dym musi być fizyczny (`PLAN` §5.1) (`AUDIT` §1.7, `ALT` §3B) | **Częściowa rozbieżność** | **Dwuwariantowy schemat** (kontaktowe `A+B→C+D` + stopniowe spalanie z `life` i emisją do pola atmosfery `4×4`), przetestowany w `S-05` na **8–12 archetypach** przed pisaniem 30–50 reguł | Chroni sąsiednie ściany przed nadpisywaniem, rozwiązuje sprzeczność dymu (fizyczne `smoke_density` napędza wizualne quady) i zapobiega przerabianiu 50 plików JSON. |
| **8. Elektryczność** | 3 podsystemy: iskry CA (`SPRK`), solver węzłowy grafu (`<512` węzłów) co `K=6`, łuk progowy + hasło „DC/AC” (`ARCH` §5.5) | Brak algorytmu ekstrakcji małego grafu z dowolnych 2D pikseli miedzi, konflikt `SPRK` z prądem ciągłym, nierealistyczne AC przy 10 Hz (`AUDIT` §1.8, `ALT` §4A) | **Częściowa rozbieżność** | **Ograniczyć v1 do DC / wolnozmiennych źródeł**; w `S-04` porównać redukcję grafu z **solverem pola potencjału $V$ na siatce przewodności** (warm-start); `SPRK` zostawić dla wyładowań/impulsów | Obsługuje zarówno cienki bezpiecznik 1 px, jak i 2D płytę metalową bez kruchej heurystyki ekstrakcji grafu. |
| **9. Magnetyzm** | Dipole trwałe ($1/r^3$) + elektromagnesy, $\mathbf{F}=\nabla(\mathbf{m}\cdot\mathbf{B})$, generator jako osobne urządzenie v1.x (`ARCH` §5.6) | Błąd fizyczny wzoru dla miękkich ferromagnetyków (winno być $\nabla(\|\mathbf{B}\|^2)$); ruch CA musi wspierać wektor sił zewnętrznych; warta testu siatka `4×4` pola $\mathbf{B}$ (`AUDIT` §1.8, `ALT` §4B) | **Częściowa rozbieżność** | **Poprawić fizykę na $\nabla(\|\mathbf{B}\|^2)$**, przewidzieć wektor sił w `MOVE`, a w `S-06` porównać dipole analityczne z siatką `4×4` (otwierającą drogę do prostej indukcji $\Delta B/\Delta t$) | Oba bieguny magnesu (N i S) muszą przyciągać opiłki żelaza; koszt odczytu z siatki `4×4` jest O(1) niezależnie od liczby opiłków. |
| **10. Mechanika (`rapier2d`)** | `rapier2d` dla bloków konstrukcyjnych, **kontakt jednostronny** (komórki nie naciskają na ciało w v1), odłożona na etap 6 (`ARCH` §5.7, §13) | Sprzeczność z bramką „most obciążony piaskiem” (`PLAN` §7.4), brak `GearJoint` w Rapierze, brak rozpadu spalonej belki, **breaking snapshots w Rapier 0.36** (`AUDIT` §1.9, `ALT` §5) | **Rozbieżność** | **Zachować `rapier2d`**, ale: (1) wprowadzić **lekkie dwustronne sprzężenie** i opór tłoka, (2) **własną serializację** w `save/1`, (3) wczesny spike **`S-08`** przed zamrożeniem `World` | Gwarantuje uginanie belek pod piaskiem, odporność zapisów gry na aktualizacje Rapiera i brak kosztownego przepisywania rdzenia CA w etapie 6. |
| **11. Determinizm i wątki FX-8300** | `hash(x,y,tick,seed)`, same-machine OK, 4–6 wątków na FX-8300, pomijanie faz `LOW_PRIORITY` przy `>12 ms` (`ARCH` §4.4, `DEC-03`, `DEC-14`) | Wall-clock skipping niszczy determinizm; 6 wątków koliduje z 4-modułowym CMT FX-8300 (wspólne FPU/L2) + WebView2; niepełny hash (`AUDIT` §1.4, §1.10, §4.1) | **Rozbieżność** *(wall-clock i liczba wątków)* | **Zatwierdzić same-machine determinizm** z **twardym zakazem wall-clock skippingu** (degradacja tylko przez Hz symulacji), rozszerzyć hash na wszystkie warstwy; liczbę wątków (hipoteza 3–4) ustalić w `B-06`/`S-07` | Powtarzalność testów złotych i debugowania wymaga niezależności logiki ticku od wahań zegara OS. |
| **12. Rozmiar planszy na FX-8300** | `2048×2048` domyślnie / `3072×3072` max / `4096` opt (`DEC-02`) | `2048²` to 18× TPT i 5,3× więcej niż `1024×768` z własnego budżetu 1. agenta (`ARCH` §11); za ciężkie jako ustawienie domyślne (`AUDIT` §4.1) | **Rozbieżność** | **Domyślnie `1024×768`** (preset „Średnia”), `2048×2048` jako „Duża” z informacją, limity górne (`3072`/`4096` + opcja 30 Hz) ustalić po `B-01..B-05` | Chroni płynność przy pierwszym kontakcie na FX-8300, zachowując dowolność wyboru większych plansz z `PLAN` §2.1. |
| **13. Scenariusze, automatyka i kolejność prac** | Format `scenario/1` z allowlistą predykatów + smoke test; scenariusze dopiero w etapie 5 razem z magnetyzmem i logiką (`ARCH` §8–9, §13) | Format scenariuszy — bardzo mocny; ale minimalny loader `scenario/1` powinien wejść już w etapie 1–2 jako nośnik testów złotych, a etap 5 należy rozdzielić (`AUDIT` §6, `DEC-12`, `DEC-13`) | **Częściowa rozbieżność** | **Zatwierdzić format `scenario/1`**, wciągnąć jego minimalny loader do fundamentów (`headless`), zarezerwować punkty styku w `World`, a etapy po prototypie rozdzielić czyściej | Eliminuje jednorazowe skrypty testowe i zapobiega późniejszej przebudowie inicjalizacji świata. |
| **14. Dystrybucja i licencja** | NSIS + Azure Trusted Signing/OV + opt-in updater przed implementacją (`DEC-15`); clean-room względem TPT (`DEC-16`) | Clean-room TPT (GPL-3.0) — krytycznie ważne TAK; ale wybór płatnego certyfikatu/ATS przed prototypem jest przedwczesny (`DEC-15`, `DEC-16`) | **Częściowa rozbieżność** *(moment podpisu)* | **Zatwierdzić clean-room TPT** oraz NSIS + systemowy WebView2 + opt-in updater; **odłożyć wybór podpisywania kodu** do etapu publicznej bety | Brak blokady formalno-kosztowej na starcie prototypu przy zachowaniu pełnego bezpieczeństwa prawnego. |

---

## 2. Wszystkie decyzje DEC-01…DEC-21

*Odniesienia szczegółowe: `RISKS` §8 (`DEC-01…16`) oraz `DEC` §1–3 (`DEC-01…21`).*

| ID | Krótka nazwa | Aktualna rekomendacja | Zatwierdzić teraz? | Wymaga testu? | Konsekwencje błędnej decyzji |
|---|---|---|---|---|---|
| **DEC-01** | Kompozycja renderu (`wgpu` + WebView2) | Wybrać **jeden** renderer po `S-02` (A-DComp / A-Split / C-WebGPU); odrzucić podwójny A+B | **NIE** | **TAK:** `S-02`, `S-09` | Migotanie, czarne tło po `WM_DISPLAYCHANGE`, rozjechany kursor na HiDPI lub podwójny koszt utrzymania 2 rendererów |
| **DEC-02** | Domyślny i max rozmiar planszy | Domyślny **`1024×768`**; `2048²` jako preset „Duża”; limity górne (`3072`/`4096`) po pomiarach | **TAK (po korekcie)** *(górny limit po teście)* | **TAK (limity górne):** `B-01..B-05`, `B-07` | Domyślne `2048²` na FX-8300 grozi spadkiem <20 FPS przy większej wodzie lub pożarze już na starcie |
| **DEC-03** | Budżet wątków symulacji na FX-8300 | Konfigurowalny; hipoteza domyślna **3–4 wątki** (zamiast 4–6), kalibracja pomiarem | **NIE** | **TAK:** `B-06`, `S-07` | Rywalizacja o wspólne FPU/L2 w 4 modułach FX-8300, dławienie WebView2 i wysoki *jitter* klatek |
| **DEC-04** | Downsample pól gruboziarnistych (`4×` vs `8×`) | Hipoteza `4×` **z MAC Grid** (przepuszczalność 4 krawędzi) — zatwierdzić po teście cienkich ścian | **NIE** | **TAK:** `S-03` | Przeciekanie ciśnienia przez 1–2 px ściany metalu albo zatykanie 3 px rur, lub zbyt duży koszt CPU |
| **DEC-05** | Entalpia (*latent heat*) w przemianach fazowych | **TAK** — z dedykowanym polem poza `aux` i stabilnym ograniczeniem strumienia ciepła | **TAK** | NIE *(stabilność weryfikowana w `S-05`)* | Bez entalpii fazy migoczą na progu 0 °C; z błędnym polem `aux` i bez clampa CFL wystąpią nadpisania i `NaN` |
| **DEC-06** | Architektura elektryczności | Ograniczyć v1 do DC/wolnozmiennych; wybrać między ekstrakcją grafu a solverem siatkowym $V$ po `S-04` | **NIE** | **TAK:** `S-04` | Niedziałające lub oscylujące obwody na dowolnych 2D kształtach pikseli; zawieszanie solvera przy zwarciu |
| **DEC-07** | Model magnetyzmu v1 | Magnesy + elektromagnesy z poprawnym $\nabla(\|\mathbf{B}\|^2)$ dla Fe; porównać dipole vs siatkę `4×4` | **NIE** | **TAK:** `S-06` | Niefizyczne odpychanie żelaza przez jeden biegun lub „magiczne” przyciąganie psujące realizm |
| **DEC-08** | Mechanika konstrukcji (`rapier2d`) | Użyć `rapier2d =0.36.1` (`enhanced-determinism`, bez `parallel`), ale z **lekkim dwustronnym kontaktem** | **NIE** | **TAK:** `S-08` | Brak uginania mostu pod piaskiem, zgniatanie/kasowanie materii przez tłok albo niestabilne „eksplozje” ciał |
| **DEC-09** | Przypięcie TypeScript do `6.0.x` | **TAK** — przypiąć do **`6.0.3`** do czasu stabilnego TS 7.1 GA i wsparcia `vue-tsc` | **TAK** | NIE | Złamanie builda i typechecku SFC Vue (`vue-tsc` nie wspiera jeszcze natywnie TS 7.0.2 bez obejść) |
| **DEC-10** | Polityka wersji `wgpu` | **TAK** — przypiąć **`=30.0.1`**, aktualizacje tylko przez ADR + test na GTX 1060 | **TAK** | `S-09` *(potwierdza zgodność bazową)* | Nieplanowane breaking changes co ~3–4 mies. lub utrata wsparcia zamrożonego sterownika GTX 1060 |
| **DEC-11** | Zakres chemii v1 (katalog reguł) | Najpierw **8–12 archetypów** i schemat w `S-05`, dopiero potem lista 30–50 reguł | **TAK (po korekcie)** | **TAK (schemat):** `S-05` | Przepisywanie 50 plików JSON po odkryciu błędów stechiometrii i modelu atmosfery |
| **DEC-12** | Format `anonbox.scenario/1` + smoke test | **TAK** — wyłącznie dane (allowlista predykatów), bez kodu; uściślić rolę smoke-testu | **TAK** | NIE | Luki bezpieczeństwa przy zadaniach AI/społeczności albo fałszywe odrzucanie poprawnych scenariuszy |
| **DEC-13** | Kolejność rozwoju i zakres v1 | Etapowo wg `PLAN` §14, ale: loader `scenario/1` już w etapie 1–2, wczesny `S-08`, rozbicie etapu 5 | **TAK (po korekcie)** | `S-08` *(kontrakt rdzenia)* | Kosztowne przepisywanie rdzenia CA przy dodawaniu mechaniki, chemii lub systemu zadań |
| **DEC-14** | Determinizm *same-machine* (nie *cross-machine*) | **TAK** — przy usunięciu wall-clock skippingu (`DEC-20`) i pełnym hashu świata | **TAK** | **TAK (weryfikacja):** `S-07` | *Cross-machine* paraliżuje v1 kosztem; brak *same-machine* uniemożliwia testy złote i debugowanie |
| **DEC-15** | Dystrybucja Windows i podpisywanie | Zatwierdzić NSIS + systemowy WebView2 + opt-in updater; **odłożyć wybór certyfikatu/ATS** do bety | **TAK (po korekcie)** | NIE | Przedwczesne koszty i bariery formalne Azure Trusted Signing przed powstaniem prototypu |
| **DEC-16** | Licencja i czysta implementacja (*clean-room*) | **TAK** — zero kopiowania kodu i zasobów TPT (GPL-3.0); wybór własnej licencji po stronie właściciela | **TAK** | NIE | Ryzyko prawne „zarażenia” całego projektu licencją GPL-3.0 przez przypadkowy fragment kodu TPT |
| **DEC-17** *(nowa)* | Podział workspace'u Cargo na starcie | **5 crate'ów + `ui/`** na start (`format`, `sim`, `render`, `headless`, `app`), ewolucja do 8–9 | **TAK** | NIE | Przy 19 crate'ach na starcie: cykle zależności, spowolniony refaktoring i gorszy inlining na FX-8300 |
| **DEC-18** *(nowa)* | Model atmosfery, `O₂`, próżni i sprężania | **Dwuwarstwowy:** frakcje tła (`O₂/CO₂/dym`) + $p \ge 0$ na siatce `4×4`, reaktywne gazy w CA | **NIE** | **TAK:** `S-03`, `S-05` | Niespójne spalanie, brak możliwości sprężania gazu w komorze lub załamanie usypiania chunków |
| **DEC-19** *(nowa)* | Układ pamięci komórki i pól (`World` + `Snapshot`) | Rozdzielić `aux`, przenieść statyczne flagi do `MaterialProps[u16]`, dodać `STEP_PARITY`, snapshot `u16`+`decor`; układ po `S-01` | **NIE** *(zasady TAK, układ po `S-01`)* | **TAK:** `S-01` | Korupcja danych przy łączeniu zjawisk, limit 256 materiałów, teleportacja gazów i cache thrashing na FX-8300 |
| **DEC-20** *(nowa)* | Degradacja wydajności bez łamania determinizmu | **Zakaz pomijania faz po czasie zegara**; jedyna degradacja to niższe Hz ticków (np. 60→30) lub skip renderu | **TAK** | **TAK (potwierdzenie):** `S-07` | Całkowita utrata determinizmu przy losowych skokach obciążenia Windows w tle |
| **DEC-21** *(nowa)* | Serializacja ciał `rapier2d` w `anonbox.save/1` | **Własny schemat ciał i więzów** w `anonbox-format` (zakaz `rapier2d/serde-serialize` w plikach zapisu) | **TAK** | **TAK (round-trip):** `S-08` | Każda aktualizacja `rapier2d` (jak `0.36.0`) bezpowrotnie psuje istniejące zapisy plansz użytkowników |

---

## 3. Dziesięć wykrytych sprzeczności (uporządkowane priorytetowo)

*Odniesienia: `AUDIT` §1.1–1.10, `ALT` §1–5.*

### Priorytet 1: Reprezentacja danych komórek i snapshotu

1. **C-01 — Potrójne przeładowanie pola `aux: u16` i przepełnienie `flags: u8`**
   - *Na czym polega:* `ARCH` §4.1 przypisuje `aux: u16` do `ctype/origin` oraz ładunku iskry, a `ARCH` §5.3 używa tego samego pola jako licznika entalpii przemiany fazowej. Jednocześnie w 8-bitowym `flags` wyliczono już 7+ flag i zabrakło bitu parzystości aktualizacji.
   - *Element:* `anonbox-sim` (`World` / struktura komórki).
   - *Dlaczego problematyczne:* Roztopiony przewodnik przewodzący prąd podczas krzepnięcia nadpisze własny stan — korupcja fizyki na styku systemów.
   - *Rozwiązanie:* Przenieść statyczne właściwości (`STATIC`, `CONDUCTS`, `FERRO`) do małej tablicy `MaterialProps[u16]`, rozszerzyć dynamiczne `flags` do `u16`, a entalpię, `origin` i stan elektryczny rozdzielić na niezależne pola (`ALT` §1).
   - *Wymaga eksperymentu?* **TAK (`S-01`)** — dla pomiaru wpływu rozmiaru komórki na cache FX-8300.

2. **C-02 — Sprzeczność `material: u16` + `decor: u32` wobec `CellDraw 4 B` (`materiał_idx: u8`)**
   - *Na czym polega:* Silnik wspiera do 65 535 materiałów (`u16`) i dekorację (`u32`) (`ARCH` §4.1), ale migawka renderu `CellDraw` mieści tylko `u8` (256 materiałów) i nie zawiera `decor` (`ARCH` §10.1).
   - *Element:* Kontrakt `anonbox-sim` → `anonbox-render` (`RenderSnapshot`).
   - *Dlaczego problematyczne:* Łamie rozszerzalność paczek `.anonboxpack` powyżej 256 materiałów i uniemożliwia renderowanie kolorów dekoracji.
   - *Rozwiązanie:* Zmienić `RenderSnapshot` na przyrostowo aktualizowane (per brudny chunk) bufory o szerokości `8 B/komórkę` (lub dwie tekstury: `material_u16 + temp_u16` oraz `fx + decor`) (`ALT` §1).
   - *Wymaga eksperymentu?* **TAK (`S-01`, `S-09`)** — weryfikacja kosztu budowy snapshotu w DDR3 i częściowego `write_texture`.

3. **C-03 — Globalne SoA kontra twierdzenie o zmieszczeniu chunka `64×64` w L2**
   - *Na czym polega:* `ARCH` §4.1 zakłada globalne wektory dla całej planszy (`materials[]`, `temps[]`, `vel_x[]`...), podczas gdy `TECH` §8 zakłada lokalność chunka `64×64×16 B = 64 KB` w L2.
   - *Element:* Układ pamięci siatki `World`.
   - *Dlaczego problematyczne:* W globalnym SoA wiersze chunka są rozrzucone co 4–8 KB, a zamiana dwóch komórek w `MOVE` dotyka 7–8 osobnych tablic — na 16 KB L1D FX-8300 powoduje to konflikty cache i TLB.
   - *Rozwiązanie:* Przejść na **układ chunkowy** (ciągła pamięć per chunk `64×64`) z leniwą alokacją zimnych warstw (`vel`, `decor`) i wybrać pomiarem między **Chunked Hot-AoS** a **Chunked Pure SoA** (`ALT` §1).
   - *Wymaga eksperymentu?* **TAK (`S-01`)**.

4. **C-04 — Wyłącznie iteracja *bottom-up* bez bitu parzystości aktualizacji**
   - *Na czym polega:* `ARCH` §4.2 i §5.1 przewidują skanowanie wyłącznie od dołu do góry (*bottom-up*) bez wyznaczonego bitu `STEP_PARITY`.
   - *Element:* Faza `MOVE` (CA).
   - *Dlaczego problematyczne:* Gazy, dym i bąble unoszące się w górę (`y - 1`) są ponownie odwiedzane w kolejnym wierszu tej samej pętli i potrafią przeteleportować się w 1 ticku na sam sufit planszy.
   - *Rozwiązanie:* Dodać 1-bitową flagę `STEP_PARITY` (przełączaną co tick bez zerowania tablicy) w dynamicznym `flags: u16`.
   - *Wymaga eksperymentu?* **NIE** (standardowe, deterministyczne rozwiązanie weryfikowane testem jednostkowym).

### Priorytet 2: Deterministyczność i synchronizacja faz

5. **C-06 — Determinizm kontra pomijanie faz po przekroczeniu `12 ms` czasu zegara**
   - *Na czym polega:* `ARCH` §1.4 i §11 wymagają determinizmu (`DEC-14`), natomiast `ARCH` §4.4 każe pomijać fazy `LOW_PRIORITY` po przekroczeniu `12 ms` czasu rzeczywistego.
   - *Element:* Orkiestrator ticku (`anonbox-sim`).
   - *Dlaczego problematyczne:* Chwilowe spowolnienie CPU przez system operacyjny zmienia zestaw wykonanych faz i trwale rozjeżdża trajektorię symulacji (niszczy testy złote i powtarzalność zadań).
   - *Rozwiązanie:* Wprowadzić twardy zakaz zależności logiki ticku od `Instant::now()` (`DEC-20`); jedyną adaptacją do obciążenia jest obniżenie docelowego Hz wykonywania całych ticków lub pomijanie klatek renderu, a fazy co `K` ticków rozłożyć fazowo (*staggering*).
   - *Wymaga eksperymentu?* **NIE** (weryfikacja poprawności w `S-07`).

6. **C-05 — Kontrakt „nigdy w miejscu / bufor roboczy” kontra CA *in-place* (checkerboard)**
   - *Na czym polega:* `ARCH` §4.4 zakazuje modyfikacji *in-place* na rzecz bufora roboczego, a `ARCH` §4.2 i §5.1 przyjmują falling-sand *bottom-up* z 4-pasmowym checkerboardem Noity (który z definicji działa *in-place*).
   - *Element:* Kontrakt zapisu między fazami w `anonbox-sim`.
   - *Dlaczego problematyczne:* Double-buffering w `MOVE` generuje masowe konflikty zapisu (dwie komórki wchodzące w tę samą pustkę), a brak jasnego podziału faz grozi wyścigami danych przy wielowątkowości.
   - *Rozwiązanie:* Rozdzielić jawnie kontrakt na fazy **in-place na checkerboardzie 0→1→2→3** (`MOVE`, opcjonalnie `HEAT` parami) oraz fazy **polowe/zdarzeniowe** (`FIELDS`, buforowane `enqueued_events` scalane w deterministycznej kolejności indeksów chunków).
   - *Wymaga eksperymentu?* **TAK (`S-07`)** — potwierdzenie identyczności hasha przy 1 vs N wątkach.

7. **C-10 — Niepełny hash deterministyczny świata**
   - *Na czym polega:* `ARCH` §11 definiuje hash jako `xxh3(materiały ‖ temps-kwantyzowane ‖ flagi)`, pomijając pola ciśnienia/prędkości, `life`, entalpię, ciała sztywne i stan grafu logiki.
   - *Element:* Testy złote i weryfikacja determinizmu (`anonbox-headless`).
   - *Dlaczego problematyczne:* Regresje i błędy niedeterminizmu w ciśnieniu, chemii, mechanice czy automatyce przejdą niezauważone w CI.
   - *Rozwiązanie:* Rozszerzyć funkcję hashowania stanu o wszystkie warstwy symulacji (`matter`, `walls`, `fields`, `life`, `latent`, własny stan `bodies`, `logic_graph`).
   - *Wymaga eksperymentu?* **NIE** (weryfikowane w `S-07`).

### Priorytet 3: Atmosfera, ciśnienie, dym i chemia

8. **C-07 — Sprzeczność statusu dymu/pary i niespójny model atmosfery/ciśnienia**
   - *Na czym polega:* `PLAN` §5.1 i `ARCH` §5.4 wymagają, by dym, para i `CO₂` były pełnoprawnymi uczestnikami fizyki, natomiast `ARCH` §10.4 i `RISKS` P-4 każą robić dym/parę wyłącznie jako wizualne quady poza siatką. Jednocześnie `ARCH` §4.3/§5.2/§5.4 miesza pustkę `ID=0`, podciśnienie `pv < 0`, ułamek `O₂ = 0.12` i komórki gazowe bez wyjaśnienia sprężania w zamkniętej komorze ani uszczelnienia cienkich ścian 1–2 px na siatce `4×4`.
   - *Element:* `Fields` (ciśnienie/atmosfera), `Chemistry` i `Render`.
   - *Dlaczego problematyczne:* Albo łamie kluczowe wymaganie `PLAN` §5.1 (produkty jako dekoracja), albo zatyka siatkę milionami komórek gazu/dymu (zabijając usypianie chunków), a zamknięte komory z cienkich ścian przeciekają.
   - *Rozwiązanie:* Dwuwarstwowy model atmosfery na siatce **MAC `4×4`** z kierunkową przepuszczalnością 4 krawędzi (`O₂`, `CO₂`, `smoke_density`, `steam_density`, $p \ge 0$), gdzie fizyczna gęstość dymu wypiera tlen i jednocześnie napędza wizualne quady w renderze (`ALT` §2, §3B).
   - *Wymaga eksperymentu?* **TAK (`S-03`, `S-05`)**.

### Priorytet 4: Mechanika konstrukcji

9. **C-08 — Jednostronny kontakt `rapier2d` kontra bramka „most obciążony piaskiem”**
   - *Na czym polega:* `ARCH` §5.7 wyłącza nacisk komórek na ciała sztywne w v1, podczas gdy `ARCH` §13 pkt 6, `RISKS` R-07 i `PLAN` §7.4 wymagają konstrukcji reagujących na obciążenie piaskiem i kolizje.
   - *Element:* Moduł mechaniki (`rapier2d` ↔ `World`).
   - *Dlaczego problematyczne:* Belka nie ugnie się pod piaskiem, koło wodne nie obróci się od wody, a tłok w komorze pełnej piasku skasuje lub przeteleportuje komórki.
   - *Rozwiązanie:* Wprowadzić lekkie **dwustronne sprzężenie** (sumowanie ograniczonych impulsów ciężaru/kolizji komórek na masce ciała + impuls oporu zwrotnego przy braku miejsca na wyparcie) oraz własną serializację ciał (`DEC-21`, `ALT` §5).
   - *Wymaga eksperymentu?* **TAK (`S-08`)** — kluczowy test stabilności drgań i zachowania masy.

### Priorytet 5: Spójność budżetu wydajności FX-8300

10. **C-09 — Domyślna plansza `2048×2048` kontra budżet mierzony dla `1024×768`**
    - *Na czym polega:* `ARCH` §11 szacuje prowizoryczny budżet `≤ 6 ms` na sam ruch+ciepło dla `1024×768`, po czym `DEC-02` ustawia jako **domyślną** planszę `2048×2048` (5,3× więcej komórek).
    - *Element:* Konfiguracja domyślna świata i limity wydajności.
    - *Dlaczego problematyczne:* Użytkownik na sprzęcie referencyjnym FX-8300 ma wysokie ryzyko natychmiastowego spadku płynności przy typowym większym eksperymencie.
    - *Rozwiązanie:* Ustawić **`1024×768`** jako rozmiar domyślny, a `2048×2048` i większe jako jawne presety z ostrzeżeniem/opcją 30 Hz po kalibracji benchmarkami.
    - *Wymaga eksperymentu?* **TAK (`B-01..B-05`, `B-07`)**.

> **Dodatkowe 2 błędy fizyczne do naprawienia równolegle z C-01…C-10 (niebędące sprzecznościami między sekcjami, lecz błędami w modelu):**
> 1. **Magnetyzm (`ARCH` §5.6):** dla miękkich ferromagnetyków (opiłki Fe) zastąpić błędny wzór $\mathbf{F}=\nabla(\mathbf{m}\cdot\mathbf{B})$ poprawnym $\mathbf{F}\propto\nabla(|\mathbf{B}|^2)$ oraz umożliwić fazie `MOVE` obsługę wektora sił zewnętrznych (`AUDIT` §1.8, test `S-06`).
> 2. **Dyfuzja ciepła (`ARCH` §5.3):** przejść z masowego `c_p` na efektywną pojemność objętościową i ograniczyć strumień parami (warunek stabilności CFL), aby wyeliminować oscylacje i `NaN` na granicy metal–gaz (`AUDIT` §1.5, test `S-05`).

---

## 4. Testy blokujące decyzje (`S-01…S-09` oraz `B-01…B-07`)

*Pełne specyfikacje metodyczne znajdują się w `TESTS` §2–4. Poniżej zestawienie decyzyjne.*

### 4.1. Testy twardo blokujące PRZED zatwierdzeniem architektury fundamentów

| Test | Nazwa | Cel (1 zdanie) | Wymagany wynik (bramka) | Zależne decyzje |
|---|---|---|---|---|
| **S-01** | Układ pamięci i rdzeń CA | Wyłonić najszybszy układ pamięci na FX-8300 (Global SoA vs Chunked SoA vs Chunked Hot-AoS) + uśpienie chunków | Wyłoniony zwycięski układ; `p99 ≤ 1,5 ms` (spoczynek `<5%`), `p95 ≤ 8 ms` (aktywne `1024×768`) | `DEC-19`, `DEC-02` |
| **S-02** | Kompozycja renderu Win11 (`wgpu` + Tauri 2) | Porównać A-DComp vs A-Split vs C-WebGPU pod kątem stabilności, resize, DPI, inputu i 30 min sesji | `p99 ≤ 16,6 ms` (60 FPS), błąd kursora `0 px` przy 100/125/150% DPI, brak czarnego tła po `WM_DISPLAYCHANGE`, brak wycieku RAM | `DEC-01` |
| **S-09** | `wgpu 30.0.1` na GTX 1060 (legacy Pascal) | Zweryfikować DX12 i Vulkan na zamrożonym sterowniku Pascal + częściowy `write_texture` | Brak błędów walidacji `wgpu` w profilu bazowym, stabilne odzyskiwanie `SurfaceError::Lost` | `DEC-01`, `DEC-10` |
| **S-03** | Siatka `4×` MAC, cienkie ściany i atmosfera | Sprawdzić szczelność 1–2 px ścian, drożność rury 3 px, próżnię $p \ge 0$ i falę wybuchu (`4×` vs `8×`) | 100% szczelności ścian, drożna rura 3 px, brak `NaN`/oscylacji, `FIELDS p95 ≤ 2,5 ms` (`1024×768`) | `DEC-04`, `DEC-18` |
| **S-08** *(kontrakt)* | Dwustronne sprzężenie `rapier2d` ↔ CA | Sprawdzić most pod piaskiem, koło wodne, opór tłoka w pełnej komorze, rozpad belki i własną serializację | Stabilność bez „eksplozji” prędkości, zachowanie masy, `p95 ≤ 2,5 ms` dla 20 ciał, deterministyczny round-trip | `DEC-08`, `DEC-13`, `DEC-21` |
| **S-07 + B-06** | Determinizm + skalowanie wątków FX-8300 | Potwierdzić pełny hash (1 vs N wątków) i zmierzyć optimum `1/2/3/4/6` wątków z oknem WebView2 + `wgpu` | 100% zgodności hasha przez 3600 ticków; wyznaczenie liczby wątków minimalizującej `p99` bez *jittera* UI | `DEC-03`, `DEC-14`, `DEC-20` |

### 4.2. Benchmarki weryfikujące limity na koniec prototypu (`PLAN` §14)

| Benchmark | Nazwa | Cel | Wymagany wynik | Zależne decyzje |
|---|---|---|---|---|
| **B-01** | Świat spoczynkowy | Pomiar skuteczności usypiania chunków (`1024×768`, `2048²`, `3072²`) | `p99 ≤ 2 ms` (`1024×768`), `≤ 4 ms` (`2048²`) | `DEC-02` |
| **B-02** | Stres `MOVE` (piasek + woda) | Koszt aktywnego ruchu przy 25% i 50% aktywnych chunków | `p95 ≤ 6 ms` (`1024×768` @ 50% aktywnych) | `DEC-02`, `DEC-19` |
| **B-03** | „Wulkan” (`MOVE+HEAT+PHASE`) | Łączny koszt prototypowych systemów fizycznych | Łączny tick `p95 ≤ 12 ms` (`1024×768`) | `DEC-02` |
| **B-04** | „Pożar” (10k ognia + atmosfera) | Koszt spalania, zużycia `O₂` i emisji `CO₂`/dymu | `CHEMISTRY p95 ≤ 2,5 ms`, tick `≤ 12 ms` (`1024×768`) | `DEC-02`, `DEC-11` |
| **B-05** | Komory ciśnieniowe + eksplozje | Koszt i stabilność kaskadowego pękania ścian `1–2 px` | `FIELDS p95 ≤ 2,5 ms`, zero `NaN` | `DEC-04`, `DEC-02` |
| **B-07** | Pełny potok end-to-end (Sim + GPU + UI) | Pomiar realnego FPS (`1% low`), RAM (silnik vs WebView2) i VRAM | `1% low ≥ 45 FPS` (cel 60 FPS) na `1024×768` + jawny profil dla `2048²` | `DEC-01`, `DEC-02`, `DEC-03` |

### 4.3. Spike'i odblokowujące późniejsze moduły (nie blokują startu prototypu)

| Test | Nazwa | Cel | Wymagany wynik | Zależne decyzje |
|---|---|---|---|---|
| **S-05** | Chemia data-driven (8–12 archetypów) | Zweryfikować schemat reakcji, stechiometrię bez niszczenia ścian i stabilność cieplną CFL | Zero zniszczeń ścian pieca, poprawny bilans energii, `p95 ≤ 2 ms` dla 10k reakcji | `DEC-11`, `DEC-18` |
| **S-04** | Elektryczność 2D + `I²Rt` | Porównać redukcję grafu z solverem siatkowym $V$ (bezpiecznik 1 px, płyta 2D, zwarcie) | Błąd I prawa Kirchhoffa `< 1%`, stabilne zwarcie, `p95 ≤ 3 ms` co `K=6` | `DEC-06` |
| **S-06** | Magnetyzm (dipole vs siatka `4×4`) | Sprawdzić $\nabla(\|\mathbf{B}\|^2)$ na opiłkach Fe, elektromagnes i opcjonalny sygnał $\Delta B/\Delta t$ | Wiarygodne unoszenie opiłków (N i S), `p95 ≤ 1,5 ms` dla 10 źródeł (co `K=4`) | `DEC-07` |

---

## 5. Proponowana architektura po korektach

Jeden spójny wariant docelowy łączący mocne strony propozycji 1. agenta (`ARCH` §1–13) i korekty audytu (`AUDIT` §1–6, `ALT` §1–7), przy pełnym zachowaniu wizji `PLAN.md` (chemia, elektryczność, magnetyzm, mechanika, automatyka, zadania AI, offline-first).

### A. Fundamenty wymagane od początku
- **Workspace 5 crate'ów + `ui/`:** `anonbox-format` (wersjonowane schematy + upcastery + zstd), `anonbox-sim` (cały silnik jako czyste moduły `pub(crate)`, zero zależności GPU/UI), `anonbox-render` (`wgpu =30.0.1` + WGSL), `anonbox-headless` (CLI do testów złotych i benchmarków), `anonbox-app` (Tauri `2.12.6`), `ui/` (Vue `3.5.46` + TS `6.0.3` + Vite `8.4.0` + i18n PL/EN).
- **Spójna reprezentacja świata:** chunki `64×64` z `dirty-rect` i usypianiem; rozdzielone pola komórki bez kolizji `aux`; `MaterialProps[u16]` dla flag statycznych; dynamiczne `flags: u16` z `STEP_PARITY`; przyrostowy `RenderSnapshot` wspierający `material: u16` i `decor`.
- **Deterministyczny potok ticku:** `hash(x, y, tick, seed)`, twardy zakaz wall-clock skippingu (`DEC-20`), fazy *in-place* na 4-pasmowym checkerboardzie, zdarzenia scalane w ustalonej kolejności indeksów, rozłożenie fazowe (*staggering*) podsystemów co `K` ticków, pełny hash świata.
- **Fizyka bazowa (prototyp `PLAN` §14):** CA z obsługą wektora sił zewnętrznych (punkt styku pod przyszły magnetyzm i wiatr), stabilne przewodzenie ciepła (pojemność objętościowa + clamp parami) + metoda entalpii, siatka `4×4` MAC dla ciśnienia ($p \ge 0$) i dwuwarstwowej atmosfery (`O₂/CO₂/dym`), podstawowe spalanie.
- **Punkty styku w `World` i `format` (niski koszt na starcie, brak refaktoringu później):** pola elektryczne i flaga `FERROMAGNETIC` w schemacie materiału, flaga `electric_dirty` w chunku, lekka maska zajętości `body_id` i warstwa obiektów w `RenderSnapshot`/`save/1`, wzorzec intencji/źródeł dla urządzeń wykonawczych, **minimalny loader `anonbox.scenario/1`** używany od razu w `anonbox-headless`.
- **Zasady jakości i prawa:** zasada *clean-room* względem TPT (`DEC-16`), domyślna plansza `1024×768`, brak przesyłania pełnych klatek przez IPC.

### B. Moduły możliwe do dodania później (bez utraty docelowej wizji `PLAN.md`)
- **Pełna chemia data-driven:** rozbudowa do 30–50+ reguł (korozja, kwasy, neutralizacja, reakcje łańcuchowe, hot-reload w dev) na zweryfikowanym schemacie z `S-05`.
- **Elektryczność:** ciągły obwód DC/wolnozmienny, grzanie Joula, zwarcia, łuki elektryczne, pioruny i cewka Tesli (po `S-04`).
- **Automatyka i logika:** graf bramek (`AND/OR/NOT`, timery, liczniki), czujniki, przewody sygnałowe, pełny zestaw urządzeń wykonawczych (pompy, zawory, wentylatory, silniki) oraz teleportery/filtry (`PLAN` §7.3, §8).
- **Pełny system zadań i AI:** edytor scenariuszy w UI, tryby auto/mieszany/ręczny, walidator pipeline'u AI, paczki `.anonboxpack`.
- **Mechanika konstrukcji (`anonbox-mech`):** wyodrębniony crate z `rapier2d =0.36.1` (`enhanced-determinism`, bez `parallel`), lekkie dwustronne sprzężenie, zawiasy/sprężyny/tłoki/silniki/koła zębate, rozpad zniszczonych belek (po pełnym domknięciu `S-08`).
- **Magnetyzm i indukcja:** magnesy trwałe, elektromagnesy, siła $\nabla(|\mathbf{B}|^2)$ na ferromagnetyki, moment obrotowy dla ciał-magnesów, opcjonalna prosta indukcja z $\Delta B/\Delta t$ (po `S-06`).
- **Przyszły ekosystem online (osobny projekt po v1):** strona społecznościowa, repozytorium zadań i serwer Discord (`PLAN` §11.2–11.3).

### C. Elementy wymagające testów przed zamrożeniem
- Jeden wybrany wzorzec renderowania (`A-DComp` vs `A-Split` vs `C-WebGPU` — `S-02`, `S-09`).
- Dokładny układ pamięci chunka (`Chunked Hot-AoS` vs `Chunked SoA` — `S-01`).
- Domyślna liczba wątków symulacji na FX-8300 (`B-06`, `S-07`).
- Szczelność i rozdzielczość siatki ciśnienia/atmosfery (`4×` MAC vs `8×` — `S-03`).
- Kontrakt i stabilność dwustronnego sprzężenia `rapier2d ↔ CA` (`S-08`).
- Górne limity planszy (`2048²`/`3072²`/`4096²` — `B-01..B-05`, `B-07`), wybór algorytmu elektryczności (`S-04`) i modelu pola magnetycznego (`S-06`).

### D. Decyzje, których nie należy jeszcze podejmować
- Sposób podpisywania instalatora Windows (Azure Trusted Signing vs certyfikat OV vs sklep) — do rozstrzygnięcia przed publiczną betą (`DEC-15`).
- Ostateczna lista 30–50 konkretnych reakcji chemicznych — dopiero po weryfikacji archetypów w `S-05` (`DEC-11`).
- Migracja na TypeScript `7.1+`, Vue `3.6` (Vapor Mode) lub Tauri `3.x` — dopiero po ich stabilnym wydaniu i dojrzeniu toolingu (`AUDIT` §5).
- Dalsze dzielenie workspace'u ponad 5 crate'ów (z wyjątkiem zaplanowanego wydzielenia `anonbox-mech` w chwili wejścia `rapier2d`).
- Architektura strony społecznościowej, system kont/ocen oraz ewentualne skrypty użytkownika (Lua/WASM) — wyraźnie po v1 (`PLAN` §15.12).

---

## 6. Najważniejsza konkluzja

### 1. Czy architektura jest już wystarczająco spójna, żeby rozpocząć prototyp?
**Jeszcze nie — ale jest bardzo blisko.** Ogólna wizja i filary (Rust headless + data-driven + chunki `64×64` + hybrydowy model świata) są zdrowe. Jednak rozpoczęcie kodowania prototypu *przed* usunięciem wykrytych sprzeczności (`C-01…C-10`) i wykonaniem kluczowych spike'ów technicznych niemal na pewno wymusi kosztowne przepisanie `World`, warstwy renderowania lub modelu gazów/ciśnienia już po kilku tygodniach. Po zatwierdzeniu skorygowanych fundamentów i przejściu krótkich spike'ów `S-01`, `S-02`, `S-03`, `S-09` (oraz kontraktowego `S-08`) architektura będzie w pełni gotowa do startu prototypu.

### 2. Jakie trzy problemy muszą zostać rozwiązane przed pierwszą implementacją?
1. **Stabilna, pojedyncza ścieżka renderowania na Windows 11 + GTX 1060 (`S-02`, `S-09`, `DEC-01`):** Rozstrzygnięcie pomiarem między `A-DComp`, `A-Split` a `C-WebGPU` (z rezygnacją z podwójnego renderera A+B) oraz potwierdzenie kompatybilności `wgpu 30.0.1` na legacy sterowniku Pascal.
2. **Spójny układ pamięci komórki i deterministyczny kontrakt ticku (`S-01`, `DEC-19`, `DEC-20`):** Usunięcie konfliktu `aux`/`flags`/`CellDraw u8`, wybór układu pamięci pod 16 KB L1D FX-8300 oraz formalny zakaz pomijania faz na podstawie czasu zegara.
3. **Jednolity model atmosfery, próżni i szczelności cienkich ścian (`S-03`, `DEC-04`, `DEC-18`):** Rozstrzygnięcie reprezentacji tlenu/dymu/próżni oraz uszczelnienia 1–2 px ścian na siatce ciśnienia `4×4` (MAC grid), bez czego nie da się poprawnie zbudować nawet prototypowych komór ciśnieniowych i spalania z `PLAN` §14.

### 3. Jakie decyzje można bezpiecznie odłożyć?
- **Podpisywanie binarek i wybór certyfikatu / Azure Trusted Signing** (`DEC-15` — do publicznej bety).
- **Pełna lista 30–50 reakcji chemicznych** (`DEC-11` — po `S-05`).
- **Wybór konkretnego solvera elektryczności (`DEC-06`) i szczegółowego modelu magnetyzmu (`DEC-07`)** — wystarczą lekkie punkty styku w fundamentach, a same spike'i `S-04` i `S-06` można wykonać bezpośrednio przed tymi etapami.
- **Przejście na TS `7.1`, Vue `3.6`, Tauri `3.x`**, dalsze dzielenie workspace'u ponad 5 crate'ów oraz wszelkie kwestie infrastruktury społecznościowej i skryptowania.

### 4. Czy istnieje ryzyko, że obecna propozycja technologiczna jest niewłaściwa dla naszego sprzętu?
**Dla rdzenia w Ruście + `wgpu` + `rapier2d`: ryzyko jest niskie.** Rust daje pełną kontrolę nad pamięcią bez GC (kluczowe na FX-8300), a GTX 1060 6 GB ma duży zapas mocy pod grafikę 2D — warunkiem sukcesu jest jedynie dyscyplina: brak zależności od `AVX2`, domyślna plansza `1024×768`, skalibrowane `3–4` wątki robocze, przyrostowe aktualizacje brudnych chunków i trzymanie się bazowego profilu DX12/Vulkan ze względu na zamrożone sterowniki Pascala.

**Realne ryzyko technologiczne koncentruje się wyłącznie w jednym miejscu: powłoce Tauri 2 / WebView2 na FX-8300 + Windows 11.** WebView2 dokłada kilka procesów Chromium w tle (150–350 MB RAM i rywalizację o słabe rdzenie FX-8300) oraz komplikuje kompozycję okna z natywnym `wgpu`. Dlatego **`S-02` jest testem krytycznym**: nawet w najgorszym scenariuszu (gdyby WebView2 okazał się na tej maszynie niestabilny lub zbyt ciężki), dzięki ścisłemu oddzieleniu `anonbox-sim` od UI **wymianie podlega wyłącznie cienka warstwa `anonbox-app` + `ui/`** (Plan B: natywne UI w Ruście, np. `egui`/`Slint`), a cały silnik fizyczny i renderer `wgpu` pozostają nienaruszone.
