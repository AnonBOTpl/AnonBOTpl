## Rekomendacja na skrót

**Jeden parametryczny rig 2D: malowany tułów + proceduralne nogi i czułki, pieczony do atlasu klatek, rendering przez GPU instancing.**

Nie generujesz klatki ani wariantu osobno. Jeden tułów, jeden rig, parametry robią robotnice, zwiadowczynie, żołnierze i królową. Animacje wynikają z gait parameterów, nie z nowych obrazków. Tokeny AI idą na jeden tułów i kod, nie na 15 assetów × 8 klatek.

---

## 1. Metody — ocena względna (1–5)

| Metoda | Jakość | Animacja | Warianty | Wydajność | Koszt assetów | Tokeny AI | Implementacja |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ręczny spritesheet, klatka po klatce | 5 | 4 | 2 | 5 | 1 | 5 | 4 |
| Szkielet 2D runtime (Spine, DragonBones, Rive, Skeleton2D) | 4 | 5 | 4 | 3 | 3 | 4 | 3 |
| Wektor proceduralny (SVG/Canvas, animacja kodem) | 3 | 4 | 5 | 4 | 5 | 5 | 3 |
| Shader SDF / proceduralny rendering | 3 | 4 | 5 | 5 | 4 | 3 | 2 |
| Pre-render 3D → flipbook 2D | 5 | 5 | 4 | 5 | 2 | 5 | 2 |
| AI-generowane arkusze klatek | 3 | 2 | 2 | 5 | 4 | 1 | 3 |
| **Rig + bake + instancing (hybryda)** | **4–5** | **5** | **5** | **5** | **4** | **4** | **3** |

Ocena względna, nie absolutna. „Tokeny AI 5” = metoda prawie nie zużywa tokenów.

---

## 2. Co naprawdę ogranicza każdą metodę

**Ręczny spritesheet.** Najlepsza kontrola jakości. Ale każda zmiana chodu, każdy typ mrówki i każdy kierunek to nowe klatki. Przy 6 zachowaniach × 4 kierunkach × 8 klatkach robi się 192 obrazy. Koszt pracy rośnie liniowo. Nie spełnia warunku „bez generowania każdej grafiki osobno”.

**Szkielet 2D runtime.** Anatomia spójna, animacja tania, warianty przez skalę i paletę. Problem: koszt CPU rośnie z liczbą instancji. 200–400 mrówek z 20 kośćmi każda to już dużo transformacji i draw calls, jeśli nie masz batching. Do symulacji z tysiącem mrówek to zły domyślny wybór. Dobry jako etap autorski, zły jako runtime.

**Wektor proceduralny.** Najtańsze warianty i najmniejszy plik. Ale czysty wektor wygląda płasko i cartoonowo. Do „naturalistycznej, lekko uproszczonej” grafiki brakuje tekstury i światła. Świetny do ikon, UI i schematów, słabszy do stworzeń.

**Shader SDF.** Jeden draw call, nieskończone warianty, świetna wydajność. Ale anatomię mrówki trzeba zakodować w shaderze. To trudne w utrzymaniu i trudne do art-directingu. Efekt zwykle stylizowany, nie naturalistyczny.

**Pre-render 3D → flipbook.** Najwyższa jakość i najlepszy stosunek realizmu do wydajności. Jeden model, jedna animacja, wiele kierunków i kolorów. Koszt: model, armature, render pipeline, atlas. To nie koszt tokenów, to koszt pracy i zależności od Blendera. Jeśli masz grafika 3D, to najlepsza opcja jakościowa. Bez niego projekt utknie.

**AI-generowane arkusze klatek.** Test pokazał główny problem: pojedyncza ilustracja nie daje spójnych klatek, a wycinanie cienkich odnóży i ciemnych partii z tła jest zawodne. Tokeny rosną szybko, kontrola spada. Nadaje się na koncept i pojedynczy tułów, nie na produkcję animacji.

**Rig + bake + instancing.** Łączy zalety: jedna anatomia, proceduralne zachowania, warianty z parametrów, runtime tak tani jak spritesheet. Koszt: trzeba raz zbudować rig i baker. To jest rekomendacja.

---

## 3. Koszt tokenów — rząd wielkości

| Podejście | Przygotowanie | Tokeny AI | Uwaga |
|---|---|---:|---|
| Osobny asset na element | 15–20 assetów × 2–4 próby | 300k–1,2M | rośnie z każdą poprawką |
| Osobne klatki animacji | 6 zachowań × 4 kierunki × 8 klatek | nierealne | spójność klatek nieosiągalna |
| **Rig + bake** | 1 tułów × 2–3 próby + kod | **70k–140k** | warianty i klatki free |
| Wektor w kodzie | kod + 1 koncept | 20k–50k | najmniej tokenów, najniższa naturalność |
| 3D pre-render | model + rig + baker | 0–30k | koszt w roboczogodzinach, nie w tokenach |

Kluczowe: w rig + bake tokeny nie skalują się z liczbą mrówek ani zachowań. To jedyna metoda, która spełnia oba ograniczenia jednocześnie.

---

## 4. Rekomendowany pipeline

### 4.1 Jeden tułów, nie cała mrówka

Generujesz raz jeden obraz tułowia: głowa + tułów + odwłok, widok 3/4 z góry, przezroczyste tło, 256–384 px. Nogi i czułki są rysowane kodem jako zwężane linie z dwóch segmentów. Powód: cienkie odnóża i tak są liniami w skali gry, a wycinanie ich z ilustracji to główne źródło błędów. Kolor nóg pobierany z palety tułowia, wspólny ciemny outline.

To rozwiązuje problem, który wyszedł w teście: cień i ciemny oskórek nie muszą być matowane, bo nie są częścią tekstury.

### 4.2 Parametry zamiast wariantów

Jeden rig, cztery zestawy parametrów:

- robotnica: skala 1.0, odwłok 1.0, nogi 1.0
- zwiadowczyni: skala 0.9, nogi 1.1, jaśniejsza paleta
- żołnierz: skala 1.15, głowa 1.25, żuwaczki 1.3
- królowa: skala 1.6, odwłok 1.8, tułów 1.1, osobny tułów

Kolor: hue shift i jasność na materiale. Deterministyczny seed daje drobne różnice między osobnikami bez nowych plików.

### 4.3 Animacja proceduralna, nie klatki autorskie

Rig ma ok. 20–24 kości: 3 na ciało, 6 nóg × 3, 2 czułki × 2, żuwaczki.

Chód: faza tripodalna, przesunięcie nóg 0/3/4 vs 1/2/5, długość kroku i częstotliwość zależne od prędkości. Stopa liczona IK do krzywej kroku. Ciało dostaje bob i przechył.

Zachowania to zestawy parametrów, nie nowe animacje:

- **walk**: faza bazowa, amplituda średnia
- **run**: wyższa częstotliwość, dłuższy krok, niżej ciało
- **carry**: przednie nogi uniesione, pokarm przypięty do gniazda żuwaczek
- **dig**: przednie nogi pracują w cyklu, ciało pochylone, cząstki gleby
- **idle/groom**: czułki i przednie nogi, reszta stoi
- **alarm**: krótkie szarpnięcia, wyższa częstotliwość

### 4.4 Bake do atlasu

Rig jest autorski, runtime jest głupi i szybki.

- 4 kierunki (lewo/prawo przez mirror), 6 klipów, 8–10 klatek, 12 fps
- ok. 192–240 klatek
- komórka 96–128 px dla robotnicy, 160–192 px dla królowej
- atlas 2048² lub 4096², trimming, 2 px padding, alpha dilation

Bake raz na build. Runtime: jedna tekstura, jeden material, instanced quads. Na instancję idzie indeks klatki, tint, flip i pozycja. 1000–2000 mrówek to kilka draw calls, nie tysiące.

### 4.5 LOD

- blisko: pełny rig, 12 fps, tekstura
- średnio: 4 klatki na klip
- daleko: 2 klatki albo sam silhouette sprite

Przy symulacji i tak dominuje logika, nie rendering. LOD głównie oszczędza pamięć atlasu.

### 4.6 Gniazdo i otoczenie — inny problem, ta sama filozofia

Gniazda nie pieczesz jako grafiki. Trzymasz graf tuneli: węzły, krawędzie, szerokości, komory. Renderujesz go jako maskę/mesh z jednym tilesetem ścian. Kopanie zmienia graf, nie asset. Komory to stemple prefabów.

Otoczenie: tileset 8–12 kafli + 6–10 dekalów (kamień, korzeń, liść). Roślinność: 6–8 sprite'ów z shaderem wiatru. Brood: 3 bazowe kształty (jajo, larwa, poczwarka) z morph/squash-stretch, nie 15 rysunków.

To wszystko nie zużywa tokenów na warianty.

---

## 5. Dlaczego to wygrywa

1. **Anatomia jest gwarantowana przez rig, nie przez szczęście generatora.** Zawsze 6 nóg i 2 czułki.
2. **Warianty są darmowe.** Caste to liczby. Nowy typ mrówki to nowy wpis w konfiguracji, nie nowy asset.
3. **Zachowania są darmowe.** Nowe zachowanie to nowy zestaw parametrów gait, nie nowa animacja.
4. **Runtime jest przewidywalny.** Bake zamienia koszt animacji na koszt pamięci, a pamięć jest tania.
5. **Tokeny są ograniczone.** Jeden tułów i kod. Poprawka stylu to zmiana palety i rebake, nie regeneracja 200 klatek.
6. **Spójność stylistyczna wynika z konstrukcji.** Jedna paleta, jeden outline, jedno światło.

Słaby punkt: jakość tułowia zależy od jednego obrazu. Jeśli ten obraz jest zły, cały zestaw jest zły. Dlatego tułów dostaje 2–3 próby i twardą ocenę w skali gry, a nie w 800%.

---

## 6. Wdrożenie bez zbędnych kosztów

Kolejność, każdy etap kończy się czymś widocznym:

1. **Paleta i skala** — 48–96 px na mrówkę w typowym zoomie. To ustala, ile detalu ma sens.
2. **Tułów** — jeden obraz, 2–3 próby, ocena na tle szachownicy i w skali 1×.
3. **Rig i nogi proceduralne** — statyczna poza, potem gait. Bez atlasu.
4. **Zachowania** — walk, run, carry, dig. Bez nowych assetów.
5. **Baker + atlas + instancing** — dopiero gdy ruch wygląda dobrze.
6. **Gniazdo i otoczenie** — tileset, graf tuneli, deale.

Szacunek: 3–5 dni pracy przy jednym tułowiu i jednym rigu. Tokeny: 70k–140k łącznie. Zero generowania per asset.

---

## 7. Ryzyka i zabezpieczenia

- **Szew na styku nóg z tułowiem** → nogi rysowane pod tułowiem, punkty zaczepu schowane.
- **Kolor nóg nie pasuje do tułowia** → paleta pobierana z tułowia, wspólny outline.
- **Płaskie nogi przy malowanym tułowiu** → gradient na linii, ciemna krawędź, szum tekstury 5–10%.
- **Za duży atlas** → 4 kierunki, mirror, 96 px, LOD.
- **Dryf stylu** → jedna paleta, jedna szerokość outline, jedno źródło światła, zapisane jako stałe.
- **Królowa psuje proporcje** → osobny tułów, ten sam rig i ten sam baker.

---

## 8. Kiedy zmienić rekomendację

Jeśli pojawi się grafik 3D albo wymaganie „realizm jak z plansz”, lepszy jest **pre-render 3D → flipbook**: jeden model, jedna armature, 8 kierunków, bake. Runtime identyczny, jakość wyższa. Koszt nie jest w tokenach, tylko w pracy i w zależności od Blendera. Dla obecnego zakresu i ograniczenia tokenowego to nadmiar.

Jeśli gra ma być bardzo mała i stylizowana, wystarczy **czysty wektor proceduralny** — najmniej tokenów, ale tracisz naturalizm.

Rig + bake jest środkiem, który nie traci ani anatomii, ani wydajności, ani kontroli kosztów.