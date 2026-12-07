# NAKU TATTOO — Astro Architecture TO-BE

**Wersja** 1.0
**Data** 07.12.2026
**Strategia** ASTRO CLEAN BUILD

Dokument opisuje zatwierdzoną architekturę docelową. **APPROVED** oznacza decyzję projektową, **OPEN** decyzję do podjęcia, **NOT VERIFIED** brak potwierdzenia, a **BLOCKED** blokadę wdrożenia. Publiczne przełączenie pozostaje **BLOCKED**. Projektowanie Astro może być kontynuowane.

Wersje dokumentów stanowiące podstawę zatwierdzenia TO-BE:

- [Project Foundation 1.3](NAKU_TATTOO_PROJECT_FOUNDATION.md)
- [Functional Scope 1.1](NAKU_TATTOO_FUNCTIONAL_SCOPE.md)
- [Information Architecture 1.1](NAKU_TATTOO_INFORMATION_ARCHITECTURE.md)
- [Design System 1.0](NAKU_TATTOO_DESIGN_SYSTEM.md)
- [SEO & Measurement Strategy 1.0](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md)

## Architektura ekosystemu

**APPROVED.** Astro generuje statyczną witrynę NAKU TATTOO z jednego repozytorium i wspólnej bazy kodu PL/EN. Integracje z Booking i NAKU SHOP są przejściami użytkownika przez linki. Booking zachowuje odpowiedzialność za proces zgłoszeń i dane operacyjne. NAKU SHOP odpowiada za sprzedaż voucherów. Marka nadrzędna i subbrandy zachowują niezależność technologiczną.

```mermaid
flowchart TD
    Brand["nadiakubczak.com · marka nadrzędna"] --> Tattoo["nakutattoo.com · Astro SSG"]
    Brand --> Shop["NAKU SHOP · nakushop.com"]
    Repo["Repozytorium · kod i dane PL/EN"] --> Build["Build Astro"] --> Tattoo
    Tattoo -->|Link Inquiry| Booking["NAKU Booking System · Django"]
    Tattoo -->|Link do produktu| Shop
```

## 1. Struktura projektu

**APPROVED.** Standardową strukturę Astro wprowadzamy w miarę potrzeb. `src/assets` zawiera zasoby przetwarzane przez build. `public` zawiera pliki udostępniane bez przetwarzania.

```text
repozytorium/
├── src/
│   ├── pages/        trasy Astro PL/EN
│   ├── layouts/      Base Layout
│   ├── components/   współdzielone komponenty
│   ├── data/         dane i treści PL/EN
│   ├── styles/       style globalne i Design Tokens
│   ├── assets/       grafiki i pozostałe zasoby źródłowe
│   └── scripts/      skrypty interakcji
├── public/           pliki statyczne
└── docs/             dokumentacja projektu
```

## 2. Content & Data — SSOT

**APPROVED.** Statyczne dane i treści są wersjonowane w repozytorium. Katalog przechowuje wspólne identyfikatory i dane wzorów, a komponenty korzystają z właściwej treści PL lub EN. Zmiana katalogu trafia do publicznego wydania przez build. Zakres startowy obejmuje katalog w repozytorium bez CMS, dodatkowej bazy i automatycznej synchronizacji z Booking.

```mermaid
flowchart LR
    Catalog["Wspólne dane katalogu"] --> Build["Build Astro"]
    Content["Treści PL/EN w repozytorium"] --> Build
    Build --> PL["Strony PL"]
    Build --> EN["Strony EN"]
    Catalog --> Context["Identyfikator wzoru dla Try-on i Inquiry"]
```

## 3. Routing PL/EN

**APPROVED.** Natywny routing Astro obsługuje lokalizowane adresy pod `/pl/` i `/en/`. `/` kieruje domyślnie do `/pl/`. Centralna mapa wskazuje trasy publiczne, odpowiadające sobie strony PL/EN i przekierowania migracyjne HTTP 301. Reguły zachowują dozwolone parametry UTM oraz `design`.

**OPEN.** Dokładną mapę dotychczasowych URL i mechanizm wykonania HTTP 301 należy zweryfikować. Wymaganie dla `/`, domeny `www` i parametrów pozostaje częścią odbioru hostingu.

```mermaid
flowchart TD
    Root["/"] -->|HTTP 301| PL["/pl/ · domyślnie"]
    Legacy["Dotychczasowe adresy"] --> Map["Centralna mapa tras i przekierowań"]
    Map -->|301 · dopuszczone UTM i design| Target["Odpowiadająca trasa PL lub EN"]
    PL <-->|Przełącznik języka i hreflang| EN["/en/"]
```

## 4. Layouts & Components

**APPROVED.** Jeden Base Layout i wspólne komponenty obsługują obie wersje językowe. Globalne style i Design Tokens stosują [Design System 1.1](NAKU_TATTOO_DESIGN_SYSTEM.md). Natywny HTML i CSS obsługują prezentację. JavaScript służy wyłącznie wymaganym interakcjom. Zakres startowy korzysta z możliwości Astro i przeglądarki bez dodatkowych bibliotek UI. Menu pozostaje **DESIGNS — BOOKING — FAQ**.

```mermaid
flowchart TD
    Pages["Strony PL/EN"] --> Base["Base Layout"]
    Base --> Common["SEO Head · Header · Footer · Cookie Settings"]
    Base --> Content["Wspólne komponenty treści"]
    Styles["Globalne style i Design Tokens"] --> Base
    Styles --> Content
    Content --> JS["JavaScript dla niezbędnych interakcji"]
```

## 5. Tattoo Try-on

**APPROVED — wariant A.** Adaptujemy przeglądarkowy silnik z [try-on/manual.html](../try-on/manual.html). Jedna implementacja obsługuje wzory z katalogu na podstawie identyfikatora. Zachowujemy ręczne przesuwanie, skalowanie, obrót, odbicie, lokalny podgląd i udostępnianie z inicjatywy użytkownika tam, gdzie wspiera je urządzenie. Kamera startuje po akcji użytkownika i zgodzie przeglądarki. Adaptacja obsługuje nieznany identyfikator, odmowę dostępu i zwalnianie kamery. Klatki i podgląd są przetwarzane lokalnie, bez automatycznego uploadu. Snapchat i Lens Studio są poza zakresem startowym.

**NOT VERIFIED.** Aktualne zachowanie na urządzeniach mobilnych, w tym dostęp do kamery i udostępnianie.

```mermaid
flowchart TD
    Card["Karta wzoru"] -->|design| TryOn["Wspólny silnik Try-on"]
    Catalog["SSOT katalogu"] --> TryOn
    TryOn --> Camera{"Dostęp do kamery"}
    Camera -->|Zgoda| Preview["Ręczna przymiarka i lokalny podgląd"]
    Camera -->|Odmowa| Message["Komunikat i możliwość powrotu"]
    Preview --> Share["Udostępnienie z inicjatywy użytkownika"]
    Preview --> Stop["Zwolnienie kamery przy zakończeniu"]
```

## 6. Inquiry & Booking

**APPROVED.** Bezpośredni link z Astro prowadzi do istniejącego Django `/inquiry/`. Flash i Custom korzystają z jednego formularza. Dla Flash minimalna zmiana w Django przyjmie opcjonalny identyfikator przekazany przez URL, zwaliduje niezaufany parametr i podstawi kontekst w istniejące pole opisu. Booking pozostaje SSOT danych operacyjnych. Zakres korzysta z obecnego systemu bez nowego API i synchronizacji baz.

**Stan istniejący.** Kod Django ma formularz, zapis zgłoszenia i stronę potwierdzenia. Rozpoznanie kontekstu wzoru z URL, lokalizacja formularza i wybór preferowanego kanału to zmiany planowane. Odczyt z 07.12.2026 wykazał HTTP 500 na publicznym Inquiry. **PUBLIC LIVE jest BLOCKED** do przywrócenia publicznej ścieżki. Projektowanie Astro może być kontynuowane.

| Priorytet | Zatwierdzony zakres prac |
| --- | --- |
| P0 | Przywrócenie publicznego Inquiry. |
| P0 | Serwerowa walidacja zgodności Guest Spot i lokalizacji w publicznym formularzu. |
| P1 | Kontekst wzoru z URL i zapis w istniejącym opisie. |
| P1 | Formularz, błędy walidacji i potwierdzenie PL/EN. |
| P1 | Preferowany kanał kontaktu Instagram DM lub e-mail. |
| P1 | Link powrotny do NAKU TATTOO. |
| P2 | Wiarygodna historia statusów na potrzeby danych operacyjnych. |
| P2 | Instagram Messaging API. |

```mermaid
flowchart LR
    Flash["Flash · opcjonalny identyfikator wzoru"] --> Form["Django /inquiry/ · wspólny formularz"]
    Custom["Custom"] --> Form
    Form --> Validation["Walidacja Django"]
    Validation --> Save["Zapis w Booking"]
    Save --> Confirm["Potwierdzenie"]
    Confirm --> Back["Powrót do NAKU TATTOO"]
    Save --> Admin["Obsługa zgłoszenia w Booking"]
```

## 7. Instagram Feed

**APPROVED — wariant A + C.** Przy zatwierdzonym buildzie Astro pobiera do czterech publikacji, korzystając z istniejącej aplikacji Meta po potwierdzeniu uprawnień. Gdy pobranie się nie powiedzie lub zabraknie danych, build publikuje statyczny fallback z linkiem do profilu. Wzorzec wizualny pochodzi z NAKU SHOP. Pobranie i renderowanie Astro są niezależne od cache, bazy i dostępności sklepu. Sekret jest dostępny wyłącznie w bezpiecznym środowisku buildu i pozostaje poza publicznym artefaktem.

**OPEN.** Mechanizm automatycznego odświeżania. Zatwierdzony start obejmuje pobieranie przy zatwierdzonych buildach. GitHub Actions, Deploy Hook i dodatkowy harmonogram nie mają zatwierdzenia. Ewentualna automatyzacja musi ograniczać publikację do zatwierdzonego kodu.

**NOT VERIFIED.** Uprawnienia i ponowne użycie istniejącej aplikacji Meta dla buildu Astro, izolacja sekretu oraz prywatność ładowania miniaturek.

```mermaid
flowchart TD
    Build["Zatwierdzony build Astro"] --> Fetch["Pobranie z Meta w środowisku buildu"]
    Fetch --> Result{"Poprawne dane"}
    Result -->|Tak| Tiles["Do czterech statycznych kafli"]
    Result -->|Brak danych lub błąd| Link["Statyczny link do profilu"]
    Tiles --> Home["Home PL/EN"]
    Link --> Home
```

## 8. Voucher

**APPROVED.** Jeden komponent Voucher CTA jest używany w Home i Booking. Centralna konfiguracja zawiera link PL/EN z UTM do produktu w NAKU SHOP. CTA nie tworzy osobnej podstrony ani pozycji w menu. Zakup, cena, płatność, obsługa zamówienia i dane sprzedaży pozostają w NAKU SHOP. Pomiar kliknięcia stosuje [strategię SEO i pomiarów](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md#9-voucher--połączenie-biznesowe-subbrandów).

**OPEN.** Docelowe URL produktu. **NOT VERIFIED.** Zachowanie atrybucji UTM aż do zakupu.

```mermaid
flowchart LR
    Home["Home"] --> CTA["Wspólny Voucher CTA PL/EN"]
    Booking["Booking"] --> CTA
    CTA -->|Centralny link do produktu z UTM| Shop["NAKU SHOP · produkt i sprzedaż"]
```

## 9. SEO, Meta & Cookie Consent

**APPROVED.** Centralne SEO Head, publiczne trasy i mapa przekierowań realizują [SEO & Measurement Strategy 1.1](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md). Wspólne dane zasilają canonical, hreflang i sitemapę. Reguły indeksowania i `robots.txt` są zarządzane centralnie. Obowiązuje słownik zdarzeń ze strategii i jeden mechanizm zgód w obrębie domeny. Marketing jest domyślnie OFF i uruchamia się wyłącznie po odpowiedniej zgodzie. Zakres startowy jest bez GA4 i CAPI. Dodatkowy CMP pozostaje poza zakresem startowym pod warunkiem pozytywnej weryfikacji własnego mechanizmu zgód. Instagram Feed jest osobną integracją.

```mermaid
flowchart TD
    Routes["Dane stron i mapa tras"] --> SEO["SEO Head · canonical · hreflang · sitemap · robots"]
    Defaults["Marketing OFF"] --> Choice{"Zgoda marketingowa"}
    Choice -->|Tak| Meta["Meta · zatwierdzony słownik zdarzeń"]
    Choice -->|Brak lub wycofanie| Off["Marketing OFF"]
    Footer["Footer · Cookie Settings"] --> Choice
```

## 10. Hosting, DNS & Deployment

**APPROVED WARUNKOWO.** Render Static Site jest preferowany dla jednej statycznej usługi z publicznym artefaktem Astro. Architektura nie wymaga Web Service, bazy ani dodatkowego Render Crona. Alternatywny hosting rozpatrujemy wyłącznie, gdy Render nie spełnia wymagań. Układ `/pl/` i `/en/` oraz domyślne `/` → `/pl/` obowiązują niezależnie od platformy.

**APPROVED.** Auto-Deploy OFF. Odbiór preview i decyzja GO poprzedzają jawnie zatwierdzone wdrożenie dokładnego SHA. Po wdrożeniu weryfikujemy publiczną wersję i działanie zmienionych ścieżek. [Model pracy w Foundation](NAKU_TATTOO_PROJECT_FOUNDATION.md) · [Punkt odniesienia AS-IS dla infrastruktury](DEPLOYMENT_MAP.md)

| Bramka | Status i dowód potrzebny do GO |
| --- | --- |
| HTTP 301 | **NOT VERIFIED.** Sprawdzić ścieżki migracyjne, root i www oraz końcowy adres HTTPS bez zbędnych łańcuchów. |
| Parametry URL | **NOT VERIFIED.** Sprawdzić `Location` i zachowanie dopuszczonych UTM oraz `design`. |
| Koszty i limity workspace | **NOT VERIFIED.** Potwierdzić dostępne pule transferu, buildów i domen. |
| Sekrety preview | **NOT VERIFIED.** Potwierdzić, że kod preview nie otrzyma produkcyjnego poświadczenia. |
| DNS i powrót | **NOT VERIFIED.** Potwierdzić stan strefy, własność konfiguracji i działający punkt powrotu. |
| Publiczny Booking | **BLOCKED.** HTTP 500 odnotowany 07.12.2026. Potrzebny działający publiczny Inquiry. |
| Niezależność pozostałych witryn | **NOT VERIFIED.** Potwierdzić brak wpływu DNS i współdzielonych limitów na Booking, NAKU SHOP i markę nadrzędną. |

```mermaid
flowchart LR
    Local["LOCAL · build i testy"] --> Git["GIT · zatwierdzony SHA"]
    Git --> Preview["PREVIEW · odbiór tego SHA"]
    Preview --> Go{"GO · potwierdzone bramki"}
    Go -->|Zgoda na wdrożenie| Live["LIVE · wdrożenie i weryfikacja SHA"]
    Go -->|Blokada| Hold["Wstrzymane przełączenie"]
```

## 11. Security, Testing & Rollback

**APPROVED.** HTTPS, minimalne zależności, ochrona sekretów i lokalne przetwarzanie zdjęć Try-on. Dane klientów pozostają w Booking i NAKU SHOP w granicach ich odpowiedzialności. Publiczny build nie zawiera sekretów ani danych klientów.

Minimalny odbiór obejmuje build, routing, desktop i urządzenia mobilne, WCAG 2.2 AA, Try-on, Inquiry, Voucher, Instagram, SEO, zgody oraz kontrolę publicznego artefaktu pod kątem sekretów. Dobór narzędzi testowych wynika z potrzeb implementacji. Zakończenie zadania obejmuje odbiór, dokumentację i bieżący cleanup w jego zakresie.

Przywrócenie kodu i builda opiera się na poprzednim zaakceptowanym artefakcie lub odtworzeniu go z zapisanego SHA. DNS i konfigurację hostingu przywracamy osobno według zapisanych wartości i po zatwierdzeniu operacji. Po przywróceniu sprawdzamy publiczne adresy i Booking.

```mermaid
flowchart TD
    Rollback["Zatwierdzony rollback"] --> Build["Kod lub build · poprzedni artefakt lub SHA"]
    Rollback --> DNS["DNS i konfiguracja · zapisane poprzednie wartości"]
    Build --> Verify["Sprawdzenie LIVE"]
    DNS --> Verify
    Verify --> Checks["Publiczne URL, przekierowania i dostępność Booking"]
```

## Zasady nadrzędne

AS SIMPLE AS POSSIBLE · KISS · DRY · YAGNI · SSOT · REUSE BEFORE CREATE · Mobile First · LOW COGNITIVE LOAD BY DESIGN.
