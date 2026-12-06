# ANT COLONY — TECH STACK

**Dokument:** Rekomendowany stos technologiczny  
**Status:** decyzja wstępna, do potwierdzenia prototypem  
**Zakres:** technologia i zasady współpracy, nie architektura systemów

## 1. Wybrany stos technologiczny

- **Silnik:** Godot 4, stabilna gałąź.
- **Język:** C# / .NET, wersja wspierana przez wybraną wersję Godot.
- **Rendering:** Godot `CanvasItem` jako podstawowy mechanizm 2D.
- **Optymalizacja renderingu:** `MultiMesh`, tylko po potwierdzeniu potrzeby.
- **Symulacja:** własna, niezależna od cyklu renderowania.
- **Środowisko:** siatka komórek podzielona na chunki.
- **Zachowania zbiorowe:** system feromonów.

### Uzasadnienie

Projekt jest desktopową grą 2D z dużą liczbą prostych agentów i dynamicznie zmieniającym się gniazdem. Nie potrzebuje 3D, fizyki ani rozbudowanego edytora scen.

Godot daje gotowe okno, kamerę, zoom, input, UI i eksport desktopowy. C# daje wydajność i typowanie potrzebne do symulacji oraz przyspieszania czasu. Reszta stosu jest własna, bo symulacja kolonii jest sednem gry, a nie dodatkiem do silnika.

Mrówki nie są nodami sceny. Jeden węzeł symulacji i jeden węzeł rysujący wystarczają. Dzięki temu scena Godota obsługuje aplikację, a nie tysiące agentów.

## 2. Rola poszczególnych technologii

**Godot 4**
- okno aplikacji, input, kamera i zoom;
- UI: statystyki, historia, pauza i prędkość czasu;
- eksport na desktop;
- warstwy 2D i shadery dla tła oraz gniazda.

**C# / .NET**
- cała logika symulacji: mrówki, kolonia, potomstwo, zasoby;
- feromony, siatka środowiska, kopanie i rozbudowa;
- przygotowanie danych dla renderera i UI.

**CanvasItem**
- proceduralne rysowanie mrówek, potomstwa i prostych elementów;
- rysowanie warstw gniazda i powierzchni;
- podstawowa metoda renderingu, dopóki wydajność jest wystarczająca.

**MultiMesh**
- opcjonalna metoda rysowania dużej liczby mrówek;
- wdrażana tylko po pomiarze, nie na zapas;
- nie zmienia symulacji, konsumuje ten sam snapshot.

**Własna symulacja**
- stały krok, niezależny od liczby klatek;
- pauza i przyspieszanie czasu;
- brak zależności od sceny, nodów i renderera.

**Siatka komórek i chunki**
- ziemia, tunele, komory, skała, pokarm i woda;
- kopanie i rozbudowa jako zmiana komórek;
- aktualizacja tylko zmienionych chunków.

**Feromony**
- siatka kanałów, np. pokarm i dom;
- dyfuzja i zanik;
- lokalne decyzje mrówek bez centralnego planowania szlaków.

## 3. Współpraca symulacji, renderowania i interfejsu

Symulacja nie zna renderera. Renderer nie modyfikuje symulacji.

1. Warstwa aplikacji obsługuje kamerę, zoom, pauzę i prędkość czasu.
2. Symulacja wykonuje stały krok, np. 20–30 Hz.
3. Po kroku publikuje snapshot: pozycje, kąty, typy, stany, fazy animacji i ładunki.
4. Renderer czyta snapshot i rysuje mrówki oraz środowisko.
5. UI czyta agregaty i zdarzenia: populację, zasoby, potomstwo i historię.

Przy 60 fps renderer interpoluje pozycje między krokami symulacji. Przyspieszanie czasu oznacza kilka kroków symulacji na klatkę, z górnym limitem. Pauza zatrzymuje kroki, nie rendering.

Kamera i przełączanie widoku nie zatrzymują ani nie resetują kolonii.

## 4. Założenia wydajnościowe

- Cel: płynna gra desktopowa przy setkach, a w razie potrzeby kilku tysiącach widocznych mrówek.
- Podane liczby są orientacyjne. Nie są gwarantowanym limitem ani zobowiązaniem.
- Koszt symulacji rośnie z liczbą agentów i liczbą kroków na klatkę.
- Przyspieszanie czasu ma stały budżet kroków, żeby nie zablokować klatki.
- Rendering startuje na `CanvasItem`. `MultiMesh` wchodzi dopiero po pomiarze.
- Środowisko aktualizuje tylko brudne chunki, nie całą siatkę.
- Bez atlasów animacji, LOD i instancingu na zapas.
- Próg przejścia na `MultiMesh` ustalamy empirycznie na docelowym sprzęcie.

## 5. Czego świadomie nie wybieramy

- **Unity** — ciężki editor i narzut nieproporcjonalny do prostego 2D.
- **MonoGame** — dobry plan B, ale UI, kamera, input i eksport to dodatkowa praca.
- **Rust + Bevy** — wydajność na wyrost, słabsza iteracja wizualna i UI.
- **TypeScript + PixiJS + Electron/Tauri** — ryzyko GC i wydajności przy tysiącach agentów oraz pakowania desktopu.
- **Python + pygame** — za wolne dla wielu agentów i przyspieszania czasu.
- **C++ + SDL/SFML** — koszt developmentu i utrzymania nieproporcjonalny.
- **Własny silnik** — rozwiązywałby problem, którego nie mamy.
- **GDScript w symulacji** — C# wystarcza; mieszanie języków zwiększa utrzymanie.
- **Nody per mrówka** — narzut sceny i utrudnione przyspieszanie czasu.
- **Silnik fizyczny** — ruch i kolizje na siatce są prostsze i wystarczające.
- **Behavior tree, GOAP, framework ECS** — overkill dla automatów stanów i reguł lokalnych.
- **`MultiMesh` od pierwszego dnia** — optymalizacja bez pomiaru.
- **Rig, IK, atlas animacji** — poza ustalonym kierunkiem graficznym.
- **Generowanie każdego assetu przez AI** — poza ustalonym kierunkiem graficznym.

## 6. Kwestie otwarte do prototypowania

- Rzeczywista liczba mrówek w 60 fps na `CanvasItem` i próg, przy którym potrzebny jest `MultiMesh`.
- Rozmiar komórki siatki i chunków a wygląd tuneli oraz koszt aktualizacji.
- Rozdzielczość siatki feromonów, koszt dyfuzji i czytelność szlaków.
- Górny limit przyspieszania czasu i budżet kroków na klatkę.
- Jakość interpolacji przy kroku symulacji 20–30 Hz.
- Koszt pamięci i wydajność dwóch widoków tego samego świata.
- Rozmiar i czas startu eksportu C# na docelowych systemach.
- Docelowy system operacyjny i minimalny sprzęt referencyjny.
- Czy determinizm z seedem jest potrzebny w pierwszej wersji.
- Zakres UI w Godot `Control` bez rozbudowy ponad potrzeby.
