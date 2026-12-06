# AGENTS.md — zasady pracy

Zasady trwałe. **Nie dopisuj tu stanu projektu** — od tego jest `CHANGELOG.md` i sekcja
„Aktualny cel" niżej. Ten plik ładuje się automatycznie w OpenCode i freebuff.

---

## 1. Sukces = wygląda dobrze i da się w to grać

Nie ma bramek liczbowych, progów `p95`, mierzonych percentyli ani raportów wydajności.
Wydajność sprawdza się wzrokowo: **da się grać przy ~50+ FPS**. Tyle.

Przy wyborze między **ładniej** i **dokładniej** — zawsze **ładniej**.
Przy wyborze między **więcej funkcji** i **mniej błędów** — zawsze **mniej błędów**.

---

## 2. Język: polski i angielski od pierwszego dnia

**Wszystko, co widzi gracz, ma oba języki od początku** — nie „do przetłumaczenia później".
Dotyczy: nazw materiałów, opisów w palecie, przycisków, komunikatów, scenariuszy, dziennika
odkryć, ekranu startowego.

Sposób: **jeden plik tłumaczeń**, dwie mapy (`pl`, `en`), klucz wszędzie w kodzie.
Nigdy tekst na sztywno w komponencie. Brakujący klucz ma być widoczny (`!!klucz`), nie cichy.

Przełącznik języka w interfejsie, domyślnie polski.
Kod, nazwy zmiennych i komentarze — po angielsku. Komunikacja z właścicielem — po polsku.

---

## 3. CHANGELOG.md po angielsku, aktualizowany na bieżąco

Po **każdej** zmianie funkcjonalnej dopisz wpis w `CHANGELOG.md` — po angielsku, najnowsze
na górze, format:

```markdown
## [YYYY-MM-DD]
### Added
- Sand and water rendered with glow layer
### Changed
- Brush size now 1–16 instead of 1–8
### Fixed
- Water no longer vanishes when loading a scene
```

**Przed zakończeniem zadania sprawdź, czy changelog jest aktualny.** Jeśli commit ma kod,
ale changelog jest stary — zadanie nie jest skończone.

Nie usuwaj historii. Nie przepisuj starych wpisów.

---

## 4. INCY-01 — bezpieczeństwo procesów (krytyczne)

**NIGDY nie rób tego:**

```powershell
Get-Process msedgewebview2 | Stop-Process -Force     # NIE
taskkill /IM msedgewebview2.exe /F                    # NIE
```

Te polecenia zabijają renderery **wszystkich** aplikacji WebView2 na komputerze — właściciel
stracił przez to interfejsy MCC GUI i RepoWarden. Na tej maszynie działa kilkanaście aplikacji Tauri.

Zatrzymuj **wyłącznie własne drzewo procesów** (po `ParentProcessId`) i tylko PID, który sam
uruchomiłeś. Nie ustawiaj globalnie `WEBVIEW2_USER_DATA_FOLDER` ani
`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` — tylko przez `$env:` w procesie potomnym.

Przed zabiciem czegokolwiek: sprawdź, czy to naprawdę twój proces.

---

## 5. Maksymalnie cztery pliki dokumentacji

`AGENTS.md`, `README.md`, `DESIGN.md`, `MATERIALS.md`. Plus `CHANGELOG.md`, który jest
dziennikiem zmian, nie dokumentem.

**Jeśli zadanie wymaga nowego dokumentu — to znak, że trzeba zmniejszyć zakres.**

Zakazane, bez wyjątków: dokumenty architektury, rejestry decyzji, plany etapów, raporty
pomiarowe, pliki `DIAGNOZA_*.md`, handoffy, „notatki techniczne".

Jeśli coś nie działa — **napraw to albo opisz w changelogu**. Nie pisz o tym dokumentu.

---

## 6. Weryfikacja — zawsze zrzutem ekranu

Nigdy nie zgłaszaj zmiany wizualnej bez zrzutu. Procedura:

```powershell
npm run build
node scripts/shot.mjs            # zapisuje shot.png
```

Obejrzyj plik. Jeśli poświata, paleta albo czytelność wyglądają źle — popraw i **zrób zrzut
ponownie** przed zgłoszeniem.

Dla zmian w symulacji: `npm run lint` (tsc) i `node scripts/simtest.ts` (testy zachowania).
Test ma mówić „piasek spadł", nie „poziom wyrównał się do ±1 komórki w 450 tickach".

---

## 7. Zakaz rozbudowy architektury

Bez abstrakcji „na przyszłość", bez interfejsów z jedną implementacją, bez warstw
pośrednich, bez systemów pluginów. Jeśli da się w 10 liniach — 10 linii.

Nie refaktoryzuj działającego kodu „przy okazji". Nie przepisuj na inny język.
Nie dodawaj zależności, jeśli problem da się rozwiązać w 30 liniach.

Silnik symulacji to zwykłe pętle po typowanych tablicach. Ma tak zostać.

---

## 8. Aktualny cel

<!-- Zmieniaj to jedno zdanie. Nic więcej. -->

**Faza 1: okno Tauri + canvas rysujący siatkę 896×504 z poświatą.**

---

## 9. Środowisko

| Element | Wartość |
|---|---|
| System | Windows 11 |
| CPU | AMD FX-8300 — **słaba jednowątkówka, rozmiar siatki ma znaczenie** |
| GPU | GTX 1060 6 GB |
| Node | 26.14.0 (przenośny) |
| Rust | 1.100.1 (tylko do pakowania Tauri, nie piszemy w nim) |
| Stack | TypeScript + Vite + Canvas 2D + Tauri |
| Siatka | **896×504** (16:9, zmierzone 2,11 ms/tick na FX-8300) |
| Fallback siatki | 768×432 → 640×360 → 512×288 (jedna stała, gdy realny silnik przekroczy 8 ms/tick) |

Build: przez **Tauri CLI** (`npm run tauri build`), nie przez samo `cargo build` — inaczej
powstanie build deweloperski i okno pokaże błąd połączenia.

---

## 10. Praca bez pytań

Zmieniaj, sprawdzaj, poprawiaj. Nie pytaj o zgodę na drobne decyzje. Pytaj tylko, gdy:

- zmiana dotyczy **wyglądu** i nie jesteś pewien, czy jest lepsza — pokaż zrzut i zapytaj
- chcesz dodać nową zależność
- chcesz zmienić rozmiar siatki

Wszystko inne rób sam i opisuj w changelogu.
