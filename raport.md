## Rekomendacja

**Godot 4 z C# (.NET).** Symulacja pisana własnym kodem, data-oriented, poza sceną. Rendering przez `CanvasItem._draw`, z gotową ścieżką przejścia na `MultiMesh`, gdy liczba mrówek przekroczy ~1–2 tys.

Godot nie dlatego, że jest popularny. Dlatego, że daje gotowe okno, kamerę, zoom, input, UI, audio i eksport desktopowy. Symulację i tak piszesz sam, więc silnik nie przeszkadza.

---

## 1. Język i silnik

- **C# na .NET** — wydajny dla setek i tysięcy agentów, typowany, dobre narzędzia, szybka iteracja.
- **Godot 4, aktualna stabilna gałąź** — 2D, UI, kamera, eksport Windows/Linux/macOS.
- **Bez GDScript** w logice symulacji. Mieszanie języków zwiększa koszt utrzymania. C# wystarcza do wszystkiego.

Kluczowe: mrówki **nie są nodami**. Jedna scena, jeden węzeł symulacji, jeden węzeł rysujący. Scena Godota obsługuje aplikację, nie agentów.

---

## 2. Renderowanie 2D

**Pierwszy etap: `CanvasItem._draw`.**

- Mrówka to kilka `DrawCircle`, `DrawLine`, `DrawColoredPolygon`.
- Kontur, gradient i cień rysowane tymi samymi prymitywami.
- Jeden węzeł rysuje wszystkie mrówki, jeden ziemię i gniazdo, jeden powierzchnię.
- `_draw` jest cache'owany do momentu `QueueRedraw()`. Przy ruchomych mrówkach i tak odświeżasz co klatkę, więc dla 300–800 mrówek to prosty i wystarczający start.

**Ścieżka skali: `MultiMeshInstance2D`.**

- Kilka siatek: głowa, tułów, odwłok, segment nogi, czułek.
- Po jednym MultiMesh na typ części. Instancje dostają transform, kolor i UV.
- 1000 mrówek × ~11 części = ~11 tys. instancji, kilka draw calls.
- To nie jest osobna architektura. Renderer czyta ten sam snapshot, zmienia się tylko sposób wystawienia go GPU.

Kamera: `Camera2D` z zoomem. Dwa widoki to ta sama scena i ta sama symulacja, przełączane warstwami i kamerą. Nie ma drugiego świata.

Tło i gniazdo: tekstury chunków + shader wygładzający krawędzie. Nie tysiące tile nodów.

---

## 3. Symulacja mrówek

- **Stały krok 20–30 Hz**, akumulator, render 60 fps z interpolacją pozycji.
- **Dane w tablicach structów**, nie obiekty w scenie: pozycja, kąt, typ, stan, faza animacji, cel, ładunek.
- **Prosty automat stanów** na mrówkę: szukaj, wracaj, nieś, kop, opiekuj się, odpoczywaj, alarm.
- **Reguły lokalne + tablica zadań kolonii**, nie GOAP, nie behavior tree, nie utility AI z warstwami.
- **Feromony**: 2 kanały (pokarm, dom) na wspólnej siatce, dyfuzja i zanik. To daje szlaki bez centralnego planowania.
- **Spatial hash** do sąsiadów i kolizji. Dla gniazda wystarczy sąsiedztwo komórek.
- **Deterministyczny RNG** z seedem. Ułatwia debugowanie i powtarzanie sytuacji.
- **Przyspieszanie czasu**: N kroków symulacji na klatkę, z górnym limitem i budżetem czasu. Pauza zatrzymuje ticki, nie rendering.

Królowa, jaja, larwy i zasoby to encje danych, nie osobne systemy. Mają timery i progi, nie własne silniki.

---

## 4. Dynamiczne środowisko i gniazdo

**Jedna siatka komórek, 8–16 px świata.**

- Typy: ziemia, powietrze, skała, tunel, komora, pokarm, woda.
- Kopanie = usuwanie komórek. Rozbudowa = zmiana typu i szerokości.
- Komora = region komórek z rolą, nie osobny asset.
- Siatka podzielona na chunki 64×64. Zmiana komórki oznacza chunk jako dirty.
- Render: jedna tekstura na chunk, aktualizowana tylko dla dirty chunków.
- Shader wygładza krawędzie i dodaje cień, żeby tunel nie wyglądał jak pikselowy labirynt.

**Powierzchnia** to warstwa tile'ów i dekalów nad tą samą siatką. Wejście do gniazda łączy oba widoki. Przełączenie widoku nie resetuje i nie pauzuje symulacji.

To rozwiązanie skaluje się do dużych gniazd i nie wymaga generowania geometrii od zera przy każdym kopnięciu.

---

## 5. Komunikacja symulacja → rendering

Trzy warstwy, bez cyklicznych zależności:

1. **Symulacja** aktualizuje stan i raz na tick publikuje snapshot: tablice pozycji, kątów, typów, stanów, faz animacji, ładunków.
2. **Renderer** czyta snapshot i rysuje. Nie modyfikuje symulacji.
3. **UI** czyta agregaty i zdarzenia: populacja, zasoby, potomstwo, historia.

Kamera, zoom, pauza i prędkość czasu to warstwa aplikacji. Nie wchodzą do symulacji.

Brak nodów per mrówka oznacza brak narzutu sceny, prosty serialny debug i łatwe przyspieszanie czasu.

---

## 6. Alternatywy i dlaczego odpadły

| Technologia | Dlaczego nie |
|---|---|
| **Unity** | Ciężki editor, licencjonowanie, narzut na prostą grę 2D. Więcej infrastruktury niż produktu. |
| **MonoGame** | Świetna kontrola i wydajność, ale UI, kamera, input, audio i eksport to własna robota. Wolniejsze dojście do atrakcyjnego produktu. Dobre jako plan B. |
| **Rust + Bevy** | Wydajność i ECS na miejscu, ale 2D UI, edytor i iteracja wizualna są słabsze. Overkill dla tego zakresu. |
| **TypeScript + PixiJS + Tauri/Electron** | Renderowanie i UI bardzo dobre, ale GC i pojedynczy wątek przy tysiącach agentów, plus pakowanie desktopu. Mniej przewidywalne niż C#. |
| **Python + pygame** | Za wolne dla wielu agentów i przyspieszania czasu. Prototyp tak, produkt nie. |
| **C++ + SDL/SFML** | Kontrola i wydajność, ale koszt developmentu i utrzymania nieproporcjonalny. |
| **Defold / LÖVE** | Proste 2D, ale słabsze UI i mniejsza swoboda przy własnej symulacji i dużych gniazdach. |
| **Własny silnik** | Niepotrzebne ryzyko. Problem to symulacja, nie okno i renderer. |

---

## 7. Ryzyka i ograniczenia

1. **`_draw` przy dużej liczbie mrówek** — 2 tys. × 11 prymitywów to dużo komend na klatkę. Mitygacja: wcześnie zmierzyć 500/1000/2000, potem MultiMesh. Renderer czyta snapshot, więc zmiana jest lokalna.
2. **Gniazdo na siatce może wyglądać blokowo** — mitygacja: shader wygładzający, cień, odpowiedni rozmiar komórki. Nie schodzić do 1 px komórki na start.
3. **Eksport C#** — większy plik i zależność od .NET. Zaakceptować, sprawdzić eksport na początku, nie na końcu.
4. **Strojenie emergencji** — najtrudniejsze. Potrzebne wczesne debug overlaye: stany, feromony, cele, ścieżki. Bez tego iteracja jest slepa.
5. **Przyspieszanie czasu** — może zjeść CPU. Twardy limit kroków na klatkę i budżet czasu. Lepiej degradować rendering niż symulację.
6. **Dwa widoki** — ryzyko rozjazdu. Jedno źródło prawdy, jedna siatka, kamera tylko zmienia warstwę.
7. **Scope creep** — pogoda, drapieżniki i sezony przed działającą pętlą „pokarm → potomstwo → praca” zabiją projekt.

---

## Werdykt

Godot 4 + C# daje najkrótszą drogę do działającej, atrakcyjnej gry desktopowej bez budowania własnego UI i shella aplikacji. Symulacja pozostaje w pełni twoja, prosta i data-oriented. Rendering zaczyna się od `_draw`, a skaluje przez MultiMesh bez zmiany logiki.

To nie jest wybór „najpopularniejszego silnika”. To wybór narzędzia, które usuwa pracę niezwiązaną z grą, a nie narzuca architektury symulacji.
