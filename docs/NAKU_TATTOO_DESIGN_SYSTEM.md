# NAKU TATTOO — Design System

**Wersja** 1.1

**Data** 07.12.2026

**Podstawa** [Project Foundation 1.2](NAKU_TATTOO_PROJECT_FOUNDATION.md), [Functional Scope 1.0](NAKU_TATTOO_FUNCTIONAL_SCOPE.md), [Information Architecture 1.0](NAKU_TATTOO_INFORMATION_ARCHITECTURE.md), ustalenia Design System Audit i Global Typography Audit przekazane w zakresie zadania oraz [NAKU SHOP Issue #75](https://github.com/AgaKub/naku-online-shop/issues/75).

## 1. Shared Design System

Trzy domeny stosują wspólną paletę, typografię i standardy UI. Każda zachowuje własne logo, grafiki i charakter. Django i Astro pozostają niezależne. Wspólnym punktem odniesienia są reguły projektowe, bez wspólnej biblioteki komponentów.

```mermaid
flowchart TD
    Brand["Umbrella Brand · Nadia Kubczak"] --> System["Shared Design System · paleta, typografia, UI"]
    System --> Nadia["nadiakubczak.com · marka artystyczna"]
    System --> Tattoo["nakutattoo.com · tatuaże"]
    System --> Shop["nakushop.com · sklep"]
```

Wszystkie schematy w dokumencie pokazują funkcję i układ. Finalny wygląd podlega odbiorowi.

## 2. Logo

Dedykowane logo NAKU TATTOO przygotuje Nadia. Status **PENDING — NADIA**. Prace projektowe mogą toczyć się równolegle.

## 3. Kolorystyka

Paleta NAKU SHOP stanowi wspólny standard. Poniższe wartości odczytano z `:root` publicznego CSS podlinkowanego z NAKU SHOP PL. Wartości HEX dla kolorów półprzezroczystych pokazują bazę RGB, a przezroczystość podano osobno zgodnie ze źródłem. [Źródłowy arkusz CSS NAKU SHOP](https://nakushop.com/static/shop/shop.50f17f8047ba.css)

| Token źródłowy | HEX | Zastosowanie źródłowe |
| --- | --- | --- |
| `--shop-background` | `#FFFFFF` | Białe tło |
| `--shop-text`, `--shop-text-muted` | `#050505` | Tekst, także wariant pomocniczy |
| `--shop-pink` | `#EF8BA9` | Różowy akcent |
| `--shop-green` | `#05AA75` | Zielony akcent |
| `--shop-grid-pink` | `#F5C2DC` | Róż kratki |
| `--shop-pink-soft` | `#D58AA6` | Delikatne tło, alfa 0,06 |
| `--shop-border` | `#D58AA6` | Obramowanie, alfa 0,18 |

Subbrandy mogą zmieniać hierarchię i proporcje akcentów w ramach tej palety. W Astro wartości definiujemy centralnie jako CSS design tokens, a komponenty korzystają z odwołań do tokenów. Dominujące akcenty NAKU TATTOO, role kolorów i kontrast w konkretnych zestawieniach wymagają odbioru.

## 4. Global Typography

Docelowo jedna rodzina Global Webfont dla trzech domen, z obsługą PL/EN, minimalnym zestawem potrzebnych wag i odpowiednią licencją. Opcje przekazane Nadii to **Futura PT** i **Jost**. Status wyboru **PENDING — NADIA’S DECISION**. Zakup licencji i instalacja fontów pozostają poza zatwierdzonym zakresem. Issue #75 jest otwarte i ma priorytet P1. [Global Font PL/EN](https://github.com/AgaKub/naku-online-shop/issues/75)

Obecny stack sklepu to `Futura, "Futura PT", "Trebuchet MS", Arial, sans-serif`. Dostępność kroju zależy od urządzenia, więc wynik może się różnić. Każda strona stosuje jedną globalną deklarację, dziedziczoną przez komponenty, także przyciski i pola formularzy. [Źródłowy arkusz CSS NAKU SHOP](https://nakushop.com/static/shop/shop.50f17f8047ba.css)

```mermaid
flowchart LR
    Font["Global Webfont · PL/EN · wybór Nadii"] --> Nadia["nadiakubczak.com"]
    Font --> Tattoo["nakutattoo.com"]
    Font --> Shop["nakushop.com"]
```

## 5. Header i nawigacja

**NAKU SHOP / ADAPT.** Jeden komponent Header, jedno źródło danych nawigacji, motyw kratki, logo prowadzące do Home. Natywny HTML i CSS. Na telefonie punktem wyjścia jest widoczne menu bez hamburgera, pod warunkiem zachowania czytelności. Proporcje zależą od logo i odbioru wizualnego.

```text
Desktop  [ Logo → Home ]   [ DESIGNS | BOOKING | FAQ ]   · motyw kratki

Mobile   [ Logo → Home ]                                · motyw kratki
         [ DESIGNS | BOOKING | FAQ ]
```

## 6. Layout i karty wzorów

**Katalog NAKU SHOP / ADAPT.** Jeden komponent karty kolekcji i jeden komponent karty wzoru. Katalog pobiera dane z jednego źródła. Grafiki zachowują oryginalne proporcje. Karta wzoru pokazuje nazwę, cenę i dostępność, oferuje Try-on dla odpowiednich wzorów oraz prowadzi do wspólnej ankiety Inquiry z kontekstem wzoru. Przekazywanie identyfikatora wzoru przez URL jest zatwierdzone w [Astro Architecture TO-BE 1.0](NAKU_TATTOO_ASTRO_ARCHITECTURE.md#6-inquiry--booking).

```text
Karta kolekcji                 Karta wzoru
[ Grafika kolekcji ]           [ Grafika wzoru ]
[ Nazwa kolekcji   ]           [ Nazwa · cena ]
[ Zobacz wzory     ]           [ Dostępność · tekst i kolor ]
                               [ Try-on, jeśli dotyczy ] [ Inquiry ]
```

Wąski kontener służy treści, a szerszy katalogowi. Układ 3 → 2 → 1 jest punktem wyjścia. Proporcje, spacing i breakpointy wymagają odbioru na rzeczywistych grafikach.

```text
Desktop  [ A ][ B ][ C ]    Tablet  [ A ][ B ]    Mobile  [ A ]
         [ D ][ E ][ F ]            [ C ][ D ]            [ B ]
                                    [ E ][ F ]            [ C ] …
```

## 7. Wspólne komponenty UI

**REUSE BEFORE CREATE.** Natywny HTML, CSS, JavaScript i komponenty Astro wystarczają jako baza. Jedno źródło stylów globalnych, jeden komponent na powtarzalny element i jedno źródło powtarzalnych danych oraz treści. Zakres zakłada pracę bez dodatkowych bibliotek UI.

| Element | Strategia |
| --- | --- |
| Header, Footer | **ADAPT** wzorców NAKU SHOP |
| FAQ | **REUSE** wzorca NAKU SHOP opartego na `details` i `summary` |
| Instagram Feed, Cookie Consent | **ADAPT** wzorców NAKU SHOP |
| Przyciski i linki | Wspólny standard UI |
| Karty kolekcji i wzorów | **ADAPT** katalogu NAKU SHOP |
| Inquiry | Istniejący Booking System jako punkt odniesienia |
| Try-on | Istniejące rozwiązanie do inspekcji |

Statusy wzorów to **Available**, **Reserved** i **Unavailable**. Każdy status ma widoczną etykietę tekstową i wyróżnienie kolorem. Zatwierdzone kierunki techniczne Inquiry, Instagram Feed i Try-on określa [Astro Architecture TO-BE 1.0](NAKU_TATTOO_ASTRO_ARCHITECTURE.md).

## 8. Responsywność i Accessibility

Mobile First, jedna baza kodu, CSS Grid i Flexbox oraz tylko potrzebne breakpointy. Cel projektowy to **WCAG 2.2 AA**. Weryfikujemy czytelny kontrast, widoczny fokus, obsługę dotykiem i klawiaturą, semantyczny HTML i odpowiednie teksty alternatywne. Optymalizujemy obrazy z zachowaniem proporcji i ograniczamy JavaScript. **LOW COGNITIVE LOAD BY DESIGN** oznacza czytelną hierarchię, jasne akcje i widoczne stany. Zgodność potwierdzamy podczas implementacji i odbioru.

```mermaid
flowchart LR
    Mobile["Mobile · układ bazowy"] --> Tablet["Tablet · więcej przestrzeni"]
    Tablet --> Desktop["Desktop · pełna szerokość katalogu"]
```

## 9. Zasady nadrzędne

AS SIMPLE AS POSSIBLE · KISS · DRY · YAGNI · SSOT · REUSE BEFORE CREATE · Separation of Concerns · Mobile First · LOW COGNITIVE LOAD BY DESIGN · Accessibility by Design · Security by Design · Privacy by Design · SEO by Design · Measurement by Design · LOCAL → GIT → LIVE.

## 10. Otwarte decyzje i ograniczenia

- Nadia przygotowuje dedykowane logo i wybiera wspólny krój.
- Dominujące akcenty, role kolorów i kontrast wymagają odbioru.
- Proporcje nagłówka i kart, spacing i dokładne breakpointy wymagają sprawdzenia na rzeczywistych grafikach i urządzeniach.
- Odbiór wizualny i dostępności pozostaje otwarty.
