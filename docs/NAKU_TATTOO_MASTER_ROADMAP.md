# NAKU TATTOO — Master Roadmap

**Wersja** 1.0 · **Data** 23.12.2026 · **Strategia** ASTRO CLEAN BUILD

**PUBLIC LIVE — BLOCKED.** TO-BE odnotowuje HTTP 500 dla publicznego Inquiry 07.12.2026. Do GO potrzebne są aktualne dowody działania Booking i spełnienia wszystkich bramek. Prace nad Astro mogą trwać.

## Podstawa

- [Project Foundation 1.4](NAKU_TATTOO_PROJECT_FOUNDATION.md)
- [Functional Scope 1.2](NAKU_TATTOO_FUNCTIONAL_SCOPE.md)
- [Information Architecture 1.2](NAKU_TATTOO_INFORMATION_ARCHITECTURE.md)
- [Design System 1.1](NAKU_TATTOO_DESIGN_SYSTEM.md)
- [SEO & Measurement Strategy 1.1](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md)
- [Astro Architecture TO-BE 1.0](NAKU_TATTOO_ASTRO_ARCHITECTURE.md)

## Project Control

[Istniejąca tablica](https://github.com/users/AgaKub/projects/2) · Todo → Ready → In Progress → Done. Wszystkie 21 ID to oznaczenia robocze. Numery # dotyczą istniejących Issues NAKU SHOP.

P0, P1 i P2 określają priorytet biznesowy. O zgodzie na PUBLIC LIVE decydują bramki wydania. Przykładowo S4 ma P1, a zapis stanu wyjściowego GSC musi poprzedzić migrację. R2 ma P0 i następuje po publikacji.

**MERGE ≠ DEPLOYMENT ≠ DONE.** Każde zadanie wymaga testów w swoim zakresie, zapisu wyników, aktualnej dokumentacji i cleanupu po sprawdzeniu użycia. Zmiany publikowane wymagają też potwierdzenia na LIVE.

**Repo** T = `AgaKub/naku-tattoo-landing`. Kolumna zależności wskazuje również prace i wzorce spoza tego repozytorium.

AS SIMPLE AS POSSIBLE · KISS · DRY · YAGNI · SSOT · REUSE BEFORE CREATE · Mobile First · LOW COGNITIVE LOAD BY DESIGN.

### Performance by Design

- Kontrola wydajności jako stałe kryterium odbioru każdego etapu.
- Minimalizacja wagi HTML, CSS, JS i grafik.
- Responsive images, lazy loading poza pierwszym ekranem.
- Priorytet zasobu LCP, zapobieganie CLS, ograniczanie JS.
- Zachowanie jakości i oryginałów prac Nadii.
- Budżety wydajności ustalane na podstawie pomiarów.
- Q3: pełny audyt wydajności i Core Web Vitals.
- R2: weryfikacja rzeczywistej wydajności LIVE.

Referencja: NAKU SHOP #123 — Image Optimization.

## Etapy i zależności

Diagram pokazuje kolejność etapów. Weryfikację hostingu Q1 można rozpocząć po F2.

```mermaid
flowchart TD
    F[Foundation] --> C[Core Website] --> I[Integrations] --> S[SEO & Privacy] --> Q[Quality & Infrastructure] --> R[PUBLIC LIVE]
    B[NAKU Booking] -->|Inquiry| I
    H[NAKU SHOP] -->|Voucher i Feed| I
    H -->|SEO 32| S
    P[Render i DNS] --> Q
```

### 1. Foundation

| ID | Cel | Zakres | Priorytet | Zależności | Kryteria akceptacji | Repo |
|---|---|---|---|---|---|---|
| F1 | Zachować poprzednią wersję | Spis zasobów, zapis SHA i konfiguracji, osobna gałąź ASTRO CLEAN BUILD | P0 | Kontrola LOCAL / GIT / LIVE | Potwierdzono możliwość odtworzenia wersji i dostęp do zasobów. LIVE bez zmian. | T |
| F2 | Uzyskać pierwszy build | Minimalna konfiguracja Astro SSG | P0 | F1 | Powtarzalny build generuje działający statyczny HTML. | T |
| F3 | Współdzielić podstawę PL/EN | Base Layout, mapa tras, globalne style i tokeny, HTML/CSS i niezbędny JS | P0 | F2, Design System, SHOP #75 jako odniesienie | Trasy /pl/ i /en/ korzystają z jednego layoutu. Przełącznik otwiera odpowiednik strony. Docelowe 301 sprawdza Q2. | T |

### 2. Core Website

| ID | Cel | Zakres | Priorytet | Zależności | Kryteria akceptacji | Repo |
|---|---|---|---|---|---|---|
| C1 | Ułatwić wejście i kontakt | Home, Hero, About, Header, Footer z Contact, Information, Legal i Brand | P0 | F3 | Logo prowadzi do Home. Menu DESIGNS — BOOKING — FAQ działa na telefonie i desktopie. Dostępne są e-mail, Instagram i DM. | T |
| C2 | Ułatwić wybór wzoru | Flash, kolekcje, ceny, dostępność, Custom, inspiracje, wycena indywidualna i portfolio w Designs | P0 | F3, treści PL/EN | Jeden katalog zasila oba języki. Flash ma stabilne ID, cenę i dostępność. Obie ścieżki prowadzą do Inquiry przez I2. | T |
| C3 | Wyjaśnić zasady rezerwacji | Booking, wejście do Inquiry, Guest Spots i Booking Rules | P0 | F3, dane lokalizacji | Użytkownik znajduje zasady i lokalizacje. Guest Spots mają jedno źródło także przy prezentacji na Home. | T |
| C4 | Ułatwić samodzielne znalezienie odpowiedzi | FAQ na details/summary i Aftercare | P0 | C1, C3 | FAQ i Aftercare są dostępne niezależnie ze stopki. FAQ działa z klawiatury i współdzieli zasady z Booking. | T |

### 3. Integrations

| ID | Cel | Zakres | Priorytet | Zależności | Kryteria akceptacji | Repo |
|---|---|---|---|---|---|---|
| I1 | Umożliwić przymiarkę Flash | Adaptacja `try-on/manual.html`, jeden silnik dla ID z katalogu | P1 | C2 | Na telefonie po akcji i zgodzie działają przesuwanie, skalowanie, obrót, odbicie i lokalny podgląd bez uploadu. Sprawdzono udostępnianie na wspieranych urządzeniach, odmowę, błędne ID i zwolnienie kamery. | T |
| I2 | Doprowadzić do zapisu zgłoszenia | Bezpośrednie linki Flash i Custom do jednego Django `/inquiry/`, opcjonalny `design` dla Flash | P0 | C2, C3, Booking P0, kontekst według P1 | Obie ścieżki kończą się zapisem i potwierdzeniem. Serwer odrzuca błędną parę Guest Spot i lokalizacji. Brak ID nie blokuje zgłoszenia. | T |
| I3 | Pokazać publikacje Instagram | Przy zatwierdzonym buildzie do czterech kafli na Home, statyczny fallback | P1 | C1, Q1, Meta, SHOP #14 | Błąd lub brak danych daje link do profilu PL/EN. Build działa niezależnie od sklepu. Sprawdzono prywatność miniaturek i izolację sekretu. | T |
| I4 | Skierować do zakupu vouchera | Jeden CTA w Home i Booking, centralne linki PL/EN z UTM, bez osobnej strony i pozycji menu | P1 | C1, C3, produkt SHOP | Oba miejsca prowadzą do właściwego produktu w danym języku. Potwierdzono UTM na wejściu i zapisano wynik sprawdzenia atrybucji do zakupu. | T |

### 4. SEO & Privacy

**Warunek S1.** Przed implementacją sprawdzić najnowszą zatwierdzoną architekturę [NAKU SHOP #32](https://github.com/AgaKub/naku-online-shop/issues/32). Porównać LOCAL (HEAD i worktree), GIT (zdalna gałąź wydania) i LIVE (SHA ze źródła wdrożeniowego). Zapisać wersję odniesienia i wynik SYNC, INTENTIONAL GAP, DRIFT lub UNKNOWN. Wykorzystać wyniki zakończonych audytów bez ich powtarzania. Uwzględnić przebudowę automatycznej kwalifikacji treści do indeksowania i ujednoliconą obsługę parametrów trackingowych.

| ID | Cel | Zakres | Priorytet | Zależności | Kryteria akceptacji | Repo |
|---|---|---|---|---|---|---|
| S1 | Kontrolować indeksowanie | Wspólny SEO Head, title, description, canonical, hreflang, sitemap, robots.txt i Open Graph | P0 | F3, C1–C4, SHOP #32 | Testy stron publicznych, technicznych i URL z trackingiem potwierdzają spójną kwalifikację, czyste canonical, wzajemne odpowiedniki językowe i poprawny skład sitemap. | T |
| S2 | Zapewnić kontrolę zgody | Privacy Policy i Cookie Consent PL/EN, Cookie Settings w stopce, jeden mechanizm w domenie | P0 | C1 | Marketing domyślnie OFF. Akceptacja i odmowa są równie łatwe. Wybór działa między językami. Zmiana i wycofanie zatrzymują niedozwolone śledzenie. | T |
| S3 | Mierzyć intencje po zgodzie | Osobny Meta Pixel Tattoo, sześć zdarzeń i UTM według strategii | P1 | S2, C1–C2, I1, I2, I4, dostęp Meta | Każde zdarzenie występuje raz na właściwą akcję. Brak wysyłki przed zgodą, po odmowie i wycofaniu. Sprawdzono URL, referrer, payload i automatyczne dopasowanie pod kątem danych klientów, Inquiry i zdjęć. | T |
| S4 | Wykrywać skutki migracji | Google Search Console, stan wyjściowy i monitoring | P1 | Dostęp GSC, S1 dla nowej sitemap | Przed migracją zapisano punkt odniesienia. Ustalono tygodniową kontrolę indeksowania, sitemap i błędów oraz miesięczną analizę wyświetleń, kliknięć, CTR, pozycji, fraz i stron. | T |

S3 obejmuje wyłącznie **Page View, Design View, Try-on, Inquiry Click, Instagram DM Click, Voucher Click**. Wspólne parametry to `utm_source`, `utm_medium`, `utm_campaign`. Zgłoszenia i rezerwacje potwierdza Booking, zakupy potwierdza SHOP. Feed działa oddzielnie od pomiaru. GA4 i CAPI pozostają poza zakresem startowym.

### 5. Quality & Infrastructure

| ID | Cel | Zakres | Priorytet | Zależności | Kryteria akceptacji | Repo |
|---|---|---|---|---|---|---|
| Q1 | Potwierdzić przydatność Render Static Site | Jedna usługa, HTTPS, koszty, limity transferu, buildów i domen, preview, sekrety | P0 | F2, dostęp do workspace | Zapisano koszty i dostępne limity. Auto-Deploy OFF. Preview nie dostaje sekretu produkcyjnego. Potwierdzono brak wpływu na pozostałe witryny. | T |
| Q2 | Zachować stare linki | Mapa URL, kampanie, root, www, HTTP 301 i parametry | P0 | F3, S1, Q1 | Testy statusu i Location prowadzą bez zbędnych łańcuchów do HTTPS na nakutattoo.com bez www. / prowadzi do /pl/, stare EN do EN. Dozwolone UTM i design pozostają zachowane. | T |
| Q3 | Odebrać wydanie na preview | Build, PL/EN, funkcje, wygląd, wydajność, desktop, mobile, WCAG 2.2 AA, SEO i prywatność | P0 | C1–C4, I1–I4, S1–S3, Q1–Q2 | Dla tego samego SHA potwierdzono ścieżki i integracje, zgody, klawiaturę, fokus, dotyk, kontrast i ALT. Artefakt jest wolny od sekretów i danych klientów. | T |
| Q4 | Zapewnić odwracalność migracji | Własność i stan strefy DNS, poprzednie wartości hostingu, plan przełączenia i powrotu | P0 | F1, Q1, Q2, dostęp DNS | Potwierdzono punkt powrotu i niezależność Booking, SHOP oraz marki nadrzędnej. Osobno opisano odtworzenie artefaktu lub SHA i przywrócenie DNS oraz konfiguracji. | T |

### 6. PUBLIC LIVE

**Bramka GO przed R1.** Wymagane są dowody Q1–Q4, działające publiczne Inquiry z walidacją Booking P0, zapis GSC z S4, zgodność zatwierdzonego SHA w GIT i preview oraz jawna zgoda na publikację i migrację. Niewyjaśniony DRIFT lub brak dowodu wymaganej bramki wstrzymuje przełączenie.

| ID | Cel | Zakres | Priorytet | Zależności | Kryteria akceptacji | Repo |
|---|---|---|---|---|---|---|
| R1 | Przełączyć domenę | Kontrolowane wdrożenie zatwierdzonego SHA i migracja DNS | P0 | GO | Źródło wdrożeniowe potwierdza SHA LIVE. Domena działa po HTTPS. Sprawdzono PL/EN, 301 i Inquiry. | T |
| R2 | Zamknąć wydanie | Post-Deployment Gate, monitoring, dokumentacja i cleanup | P0 | R1, S4 | Porównano LOCAL / GIT / LIVE, sprawdzono zmienione ścieżki, integracje, zgody, pomiary, sitemap i indeksowanie. Zapisano wyniki i zakończono cleanup z zachowaniem możliwości powrotu. | T |

Rollback wymaga osobnej zgody. Po przywróceniu według Q4 ponownie sprawdzić publiczne adresy, przekierowania i Booking.

## Zależności zewnętrzne

**NAKU Booking** odpowiada za Django i dane operacyjne. Integracja korzysta z istniejącego formularza bez nowego API i synchronizacji baz.

- **P0** Przywrócenie publicznego Inquiry oraz serwerowa walidacja zgodności Guest Spot i lokalizacji.
- **P1** Walidacja ID wzoru z URL i zapis kontekstu w istniejącym opisie, formularz, błędy i potwierdzenie PL/EN, wybór Instagram DM lub e-mail oraz link powrotny.
- **P2** Wiarygodna historia statusów i Instagram Messaging API.

**NAKU SHOP** (`AgaKub/naku-online-shop`) odpowiada za produkt, cenę, checkout, płatność, zamówienie i dane sprzedaży.

- [#75 Global Font PL/EN](https://github.com/AgaKub/naku-online-shop/issues/75) — wspólny krój, decyzja Nadii.
- Sprzedaż voucherów — zidentyfikować istniejące zadanie przed ewentualnym utworzeniem nowego Issue.
- [#14 Instagram Feed](https://github.com/AgaKub/naku-online-shop/issues/14) — wzorzec wizualny I3.
- [#32 SEO](https://github.com/AgaKub/naku-online-shop/issues/32) — obowiązkowa referencja S1.

## Otwarte decyzje i weryfikacje

- **OPEN · Q2** Dokładna mapa dotychczasowych URL i mechanizm wykonania HTTP 301. Obsługę root, www i parametrów trzeba potwierdzić na hostingu.
- **OPEN · I3** Automatyczne odświeżanie Feed. Start obejmuje tylko zatwierdzone buildy. GitHub Actions, Deploy Hook i dodatkowy harmonogram pozostają bez akceptacji. Ewentualna automatyzacja może publikować wyłącznie zatwierdzony kod.
- **OPEN · I4** Docelowe URL produktu PL/EN. Atrybucja do zakupu pozostaje niezweryfikowana.
- **Warunkowe · Q1 / Q4** Render Static Site jest preferowany. Alternatywa tylko po niespełnieniu wymagań. Koszty, limity, izolacja preview, DNS, wpływ na inne witryny i rollback wymagają dowodów.
- **Do weryfikacji · I1 / I3 / S2 / S3** Kamera i udostępnianie na urządzeniach mobilnych, ponowne użycie aplikacji Meta, uprawnienia, sekret i miniaturki, własność i możliwość użycia Pixela Tattoo. Rezygnacja z dodatkowego CMP zależy od pozytywnej weryfikacji własnego mechanizmu zgód.
- **Do ustalenia · F3 / C1–C4 / Q3** Logo i krój Nadii, akcenty i kontrast, proporcje, odstępy i breakpointy, szczegóły podstron, miejsce portfolio w Designs oraz odpowiedzialność i częstotliwość aktualizacji katalogu.
