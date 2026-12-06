# MATERIALS.md — materiały

**To jest jedyny plik, który ma rosnąć.** Materiały to treść gry, nie architektura —
nie ma limitu i nie powinno go być.

Dla każdego materiału: kategoria, kolor, zachowanie po ludzku (2–3 zdania), interakcje.
Bez progów w Kelvinach, bez tabel parametrów, bez testów akceptacyjnych.

Zasada: **opisuj to, co gracz widzi.** Nie „entalpia przejścia fazowego", tylko „lód topi się
przy ogniu i zmienia w wodę".

---

## Kategorie

| Kategoria | Zachowanie | Ilość |
|---|---|---|
| **Proszki** | sypią się, układają w kopce, toną w cieczach | ~12 |
| **Ciała stałe** | nieruchome, palne lub nie | ~10 |
| **Ciecze** | płyną, rozlewają się, wyrównują poziom | ~6 |
| **Gazy** | unoszą się, rozpraszają | ~4 |
| **Energia** | ogień, iskry, plazma | ~3 |

Start: **15 materiałów** z podstawowych kategorii. Cel docelowy: kilkadziesiąt, potem więcej.
Kilkaset materiałów nie kosztuje wydajności — materiał to dane, nie kod.

---

## Kategorie materiałów (lista robocza)

### Proszki
| Materiał | PL / EN | Kolor | Zachowanie |
|---|---|---|---|
| Piasek | Piasek / Sand | `#e2be76` | Sypie się, tworzy kopce, tonie w wodzie |
| Ziemia | Ziemia / Dirt | `#7a5838` | jak piasek, ale ciemniejszy i cięższy |
| Popiół | Popiół / Ash | `#6c6a66` | lekki, unosi się w wodzie |
| Sól | Sól / Salt | `#f6f6fa` | rozpuszcza się w wodzie |
| Proch | Proch / Gunpowder | `#4a464e` | wybucha od ognia |
| Węgiel | Węgiel / Coal | `#2a282e` | pali się długo, daje ciepło |

### Ciała stałe
| Materiał | PL / EN | Kolor | Zachowanie |
|---|---|---|---|
| Kamień | Kamień / Stone | `#767c86` | nieruchomy, niepalny |
| Drewno | Drewno / Wood | `#8a6034` | pali się |
| Metal | Metal / Metal | `#9aa4b0` | przewodzi ciepło, nie pali się |
| Lód | Lód / Ice | `#a8d8f0` | topi się przy ogniu → woda |
| Ściana | Ściana / Wall | `#3a4048` | niezniszczalna, do budowy komór |

### Ciecze
| Materiał | PL / EN | Kolor | Zachowanie |
|---|---|---|---|
| Woda | Woda / Water | `#2c6ace` | spada, rozlewa się, gasi ogień, paruje od lawy |
| Olej | Olej / Oil | `#74481e` | lżejszy od wody, palny |
| Lawa | Lawa / Lava | `#ff6014` | gorąca, podpala, paruje wodę, zastyga w kamień |
| Kwas | Kwas / Acid | `#6ade3a` | rozpuszcza materiały (poza ścianą) |

### Gazy
| Materiał | PL / EN | Kolor | Zachowanie |
|---|---|---|---|
| Para | Para / Steam | `#c8d4e0` | unosi się, skrapla się w wodę |
| Dym | Dym / Smoke | `#4a4a52` | unosi się, zanika |

### Energia
| Materiał | PL / EN | Kolor | Zachowanie |
|---|---|---|---|
| Ogień | Ogień / Fire | `#ff8a14` | pali materiały palne, gaśnie bez paliwa, daje poświatę |

---

## Format wpisu

```markdown
### Piasek / Sand
**Kategoria:** proszek · **Kolor:** `#e2be76`
**Zachowanie:** Sypie się w dół, po zetknięciu z przeszkodą osypuje się po skosie.
Układa się w kopce o naturalnym nachyleniu. Tonie w wodzie.
**Interakcje:** ogień → szkło · kwas → rozpuszcza się · woda → tonie, nie miesza się
```

---

## Zasady dodawania

1. **Opisz w tym pliku, potem w kodzie.** Nie odwrotnie.
2. **Nazwa po ludzku w obu językach.** Nigdy `SAND` w interfejsie.
3. **Kolor musi być odróżnialny** od już istniejących — sprawdź na zrzucie.
4. **Maksymalnie 3 reguły zachowania** na materiał na start. Więcej dopiero, gdy podstawowe działają.
5. **Interakcje w obie strony.** Jeśli woda gasi ogień, to ogień musi „widzieć" wodę.

---

## Odblokowywanie (progres)

Materiały startowe: **5** (Piasek, Woda, Kamień, Drewno, Ogień).

Reszta odblokowuje się przez eksperymenty. Format wpisu:

```markdown
### Lawa / Lava
**Odblokowanie:** woda + ogień naniesione na to samo miejsce
```

Zasada: **odblokowanie musi być odkrywalne przypadkiem**, ale nie być oczywiste od razu.
Gracz ma pomyśleć „a co się stanie, jeśli…".

<!-- Sekcja odblokowań będzie rozbudowywana wraz z materiałami -->
