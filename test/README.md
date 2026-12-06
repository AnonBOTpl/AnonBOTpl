# Anon BOX

Piaskownica fizyczna 2D — piasek, woda, ogień, lawa. Wrzucasz materiały na planszę i patrzysz,
co się dzieje. **Celem jest obserwacja i zabawa.**

Aplikacja desktopowa na Windows. Polski i angielski.

---

## Stos

| Warstwa | Technologia |
|---|---|
| Język | TypeScript |
| Build | Vite |
| Symulacja | Typed arrays (`Uint8Array`, `Float32Array`), CPU |
| Rysowanie | Canvas 2D (trzy warstwy — patrz `DESIGN.md`) |
| Okno | Tauri 2 (systemowy WebView2) |
| Siatka | **896×504** — 16:9, ×2 skala = 1792×1008 na 1920×1080 |

Bez backendu, bez sieci, bez bazy danych. Wszystko lokalnie.

---

## Uruchomienie

```powershell
npm install
npm run dev          # okno Tauri z hot reloadem
npm run build        # build produkcyjny
npm run lint         # TypeScript, sprawdzenie typów
npm run tauri build  # gotowy plik .exe
```

**Build produkcyjny zawsze przez `npm run tauri build`**, nie przez samo `cargo build` —
inaczej powstanie build deweloperski i okno pokaże błąd połączenia.

---

## Struktura

```
src/
  sim/          silnik symulacji — pętle po tablicach, zero zależności
    engine.ts     krok symulacji, ruch materiałów
    materials.ts  definicje materiałów (dane, nie kod)
    renderer.ts   trzy warstwy rysowania
    serialize.ts  zapis i wczytanie scen
  ui/           interfejs — paleta, panele, kafelki
  i18n/         tłumaczenia PL/EN (jeden plik, dwie mapy)
  App.tsx       główny układ
src-tauri/      konfiguracja okna (nie ruszać bez powodu)
scripts/
  shot.mjs      zrzut ekranu do shot.png
  simtest.ts    testy zachowania symulacji
MATERIALS.md    lista materiałów — tu dodajesz treść
DESIGN.md       jak ma wyglądać
AGENTS.md       zasady pracy agenta
CHANGELOG.md    dziennik zmian (po angielsku)
```

---

## Gdzie co zmieniać

| Chcę… | Plik |
|---|---|
| dodać materiał | `MATERIALS.md` (opis) → `src/sim/materials.ts` (dane) |
| zmienić zachowanie materiału | `src/sim/engine.ts` |
| poprawić wygląd | `src/sim/renderer.ts` + `DESIGN.md` |
| dodać tekst w interfejsie | `src/i18n/` — **zawsze oba języki** |
| zmienić układ okna | `src/App.tsx` |

---

## Stan

Aktualny cel i faza: **`AGENTS.md` §8**. Historia zmian: **`CHANGELOG.md`**.
