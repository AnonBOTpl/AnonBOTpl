# DESIGN.md — jak ma wyglądać i działać

Krótko i konkretnie. Ten dokument rozstrzyga spory wizualne. Jeśli kod i ten plik się kłócą,
**ten plik ma rację** (albo go popraw świadomie).

---

## 1. Kierunek: arkadowy, nie techniczny

Gra ma wyglądać jak **zabawka**, nie jak narzędzie inżyniera. Symulacja może być pod spodem
skomplikowana — na wierzchu ma być prosta, ciepła i czytelna.

| Tak | Nie |
|---|---|
| Duże kafelki materiałów z ikonami | Gęsta lista nazw i skrótów |
| Mało tekstu, dużo koloru | Tabele, liczby, parametry |
| Zaokrąglone rogi, miękkie cienie | Kąty proste, obramowania 1 px |
| Ciemny motyw z ciepłymi akcentami | Szarość i biel jak w edytorze kodu |
| Materiały nazwane po ludzku („Piasek") | Kody i skróty („SAND", „WATR") |

**Test:** pokaż zrzut komuś, kto nie wie, co to za program. Jeśli powie „jaka fajna gra" —
dobrze. Jeśli „co to za program" — źle.

---

## 2. Trzy warstwy rysowania

To jest sedno wyglądu. Każda warstwa osobno, nakładane w tej kolejności:

### Warstwa 1 — siatka
Canvas o rozmiarze siatki (896×504), jedna komórka = jeden piksel.
Wypełniany przez `putImageData` z tablicy kolorów. **Tylko brudne fragmenty** — nie cała siatka
w każdej klatce.

Skalowanie na ekran: `imageSmoothingEnabled = false` — **ostre piksele, zero rozmycia**.

### Warstwa 2 — poświata (glow)
Kopia warstwy 1, rozmyta i nałożona z `globalAlpha ≈ 0.3`. To jedna komenda i to ona sprawia,
że lawa i ogień świecą.

**Największy efekt wizualny na jedną linię kodu.** Jeśli poświata nie działa — wygląd jest
o połowę gorszy i to jest priorytet nr 1 do naprawy.

### Warstwa 3 — cząsteczki
Osobny canvas **ponad** siatką: dym, iskry, para. Nie są częścią symulacji — to efekt.
Tanie, a robi najwięcej dla wrażenia „żyje".

Kilkadziesiąt cząsteczek wystarczy. Mają mieć własne życie (wznoszenie, zanikanie, rozmywanie),
nie być przywiązane do komórek.

---

## 3. Kolory

- **Tło:** bardzo ciemne, lekko niebieskawe (`#090d13`), nie czarne — czarne wygląda tanio
- **Materiały:** ciepłe, nasycone, ale niezbyt jaskrawe
- **Poświata:** ciepła przy ogniu/lawie, chłodna przy prądzie/lodzie
- **UI:** ciemny panel, jasne akcenty, akcent kolorem odpowiadającym wybranemu materiałowi

Każdy materiał ma **jeden kolor bazowy** plus opcjonalnie warianty (np. trzy odcienie piasku
dla ziarnistości). Wariant wybierany deterministycznie z pozycji — nie losowo w każdej klatce,
bo będzie migotać.

---

## 4. Układ ekranu

```
┌──────────────────────────────────────────────────┐
│  nagłówek: tytuł · FPS · liczba komórek · [PL/EN]│  ~44 px
├──────────────────────────────────┬───────────────┤
│                                  │  PALETA       │
│   PLANSZA (canvas)               │  kafelki      │
│   skalowana, wyśrodkowana        │  materiałów   │
│                                  │  ~240 px      │
├──────────────────────────────────┴───────────────┤
│  pasek: wybrany materiał · rozmiar pędzla · pauza│  ~40 px
└──────────────────────────────────────────────────┘
```

- Plansza **nigdy nie jest zabierana poniżej ~480 px szerokości**
- Skala całkowita: **×2** w pełnym ekranie (1792×1008 na 1920×1080), ×1 w oknie 1440×900
- Paleta domyślnie **zwinięta** — plansza jest ważniejsza
- Kafelki materiałów: minimum 56×56 px, kolor + ikona + nazwa

---

## 5. Reakcja na akcję

Sprzężenie zwrotne jest ważniejsze niż realizm:

- **Kliknięcie pędzlem** — natychmiastowa zmiana koloru pod kursorem, bez opóźnienia
- **Brak miejsca na materiał** — krótkie „pstryknięcie" kafelka (nie komunikat tekstowy)
- **Nowe odkrycie** — subtelna animacja + dźwięk (jeśli będzie dźwięk)
- **Kursor** — zawsze pokazuje rozmiar pędzla (okrąg/obrys), nie systemowa strzałka

**Wstrząs ekranu: pominięty** decyzją właściciela. Nie dodawać.

---

## 6. Czego nie robić wizualnie

- Nie dodawać siatek, osi, współrzędnych, numerków komórek
- Nie pokazywać temperatury jako liczby na planszy (może być w inspektorze po najechaniu)
- Nie używać więcej niż 2 krojów pisma
- Nie robić animacji interfejsu dłuższych niż 200 ms
- Nie rozmywać planszy przy skalowaniu

---

## 7. Rozstrzyganie sporów

Gdy nie wiesz, jak coś zrobić:

1. Otwórz `CHANGELOG.md` i sprawdź, jak robiono podobne rzeczy wcześniej
2. Zrób zrzut **obu** wersji i porównaj obok siebie
3. Wybierz tę, która jest **bardziej czytelna z odległości metra** od ekranu
4. Jeśli nadal nie wiesz — zapytaj właściciela, załączając zrzuty
