# NAKU TATTOO — PROJECT FOUNDATION

**Wersja** 1.4

**Data** 07.12.2026

**Projekt** NAKU TATTOO

**Repozytorium** `AgaKub/naku-tattoo-landing`

**Podstawa** NAKU TATTOO — AS-IS AUDIT 1.0, decyzje właścicielki projektu z 02.12.2026 oraz zatwierdzenie modelu LOCAL → GIT → LIVE oraz decyzja właścicielki o przyjęciu strategii ASTRO CLEAN BUILD

## 1. Cel i status

NAKU TATTOO ma być niezależną stroną poświęconą pracy tatuażowej Nadii i częścią spójnego wizualnie ekosystemu jej marek. Ekosystem ma wspierać Nadię w pracy twórczej i ograniczać jej obciążenie administracyjne oraz poznawcze.

AS-IS AUDIT 1.0 zakończono 02.12.2026. Właścicielka zatwierdziła architekturę ekosystemu, Astro i nadrzędne zasady projektowe. Dokument zapisuje te decyzje, preferencje techniczne oraz kwestie wymagające rozstrzygnięcia. Zatwierdzony kierunek stanowi podstawę do ustalenia zakresu NAKU TATTOO 1.0.

## 2. Zatwierdzone decyzje

### Architektura ekosystemu

| Adres lub system | Zatwierdzona rola |
| --- | --- |
| `nadiakubczak.com` | Nadrzędna marka artystyczna Nadii. |
| `nakutattoo.com` | Niezależna strona poświęcona tatuażom. |
| `nakushop.com` | Istniejący niezależny sklep internetowy. |
| Booking | System wspierający pracę tatuatorki. Szczegółowy zakres pozostaje do ustalenia. |

Trzy strony mają tworzyć spójny wizualnie ekosystem i zachować niezależność techniczną. Role domen opisują zatwierdzony kierunek. Hosting, DNS i szczegóły połączeń między usługami wymagają osobnych decyzji.

Voucher na tatuaż jest połączeniem biznesowym subbrandów. NAKU TATTOO przedstawia voucher i linkuje do produktu w NAKU SHOP. NAKU SHOP jest jedynym systemem sprzedażowym i źródłem danych o sprzedaży voucherów. Obie witryny zachowują niezależność technologiczną. Zasady pomiaru określa [SEO & Measurement Strategy 1.1](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md#9-voucher--połączenie-biznesowe-subbrandów).

### Strategia ASTRO CLEAN BUILD

Właścicielka zatwierdziła zastąpienie strategii ASTRO MIGRATION strategią ASTRO CLEAN BUILD. Nową stronę `nakutattoo.com` budujemy od podstaw w Astro, wykorzystując istniejące zasoby, treści, grafiki, wiedzę biznesową i sprawdzone standardy NAKU SHOP. Historyczny dług techniczny pozostaje poza zakresem nowej implementacji.

### Architektura NAKU TATTOO

- Frameworkiem NAKU TATTOO jest Astro.
- Strony korzystają ze wspólnego layoutu i komponentów w obrębie projektu.
- Design System NAKU TATTOO ma zachować spójność z pozostałymi stronami ekosystemu.
- **APPROVED.** Statyczne dane i treści są wersjonowane w repozytorium. Katalog wzorów ma jedno źródło danych, a jego aktualizacje trafiają na stronę przez build. Szczegóły określa [Astro Architecture TO-BE 1.0](NAKU_TATTOO_ASTRO_ARCHITECTURE.md#2-content--data--ssot).
- **APPROVED WARUNKOWO.** Render Static Site jest preferowanym hostingiem NAKU TATTOO. Przełączenie produkcji pozostaje **BLOCKED** do spełnienia [bramek wdrożenia](NAKU_TATTOO_ASTRO_ARCHITECTURE.md#10-hosting-dns--deployment).
- Projekt utrzymuje minimalną liczbę zależności. CMS, backend, baza danych i dodatkowy framework frontendowy wymagają uzasadnienia biznesowego.

### Wielojęzyczność i pomiary

- **Wielojęzyczność PL/EN — APPROVED.**
- **Strategia analityki i pomiarów — APPROVED.**

Zatwierdzone szczegóły dotyczące języków, SEO, Meta, pomiarów i zgód określa [SEO & Measurement Strategy 1.1](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md).

### Nadrzędne zasady

**AS SIMPLE AS POSSIBLE.**

Wybieramy najprostsze rozwiązanie, które spełnia uzgodnioną potrzebę. Każda funkcjonalność wymaga uzasadnienia biznesowego. Ocena obejmuje zarówno wdrożenie, jak i codzienną obsługę oraz utrzymanie.

**REUSE BEFORE CREATE.**

W pierwszej kolejności wykorzystujemy istniejące zasoby i sprawdzone rozwiązania. Ponowne użycie starego kodu jest opcjonalne i zależy od jego przydatności w nowej architekturze.

**LOW COGNITIVE LOAD BY DESIGN.**

Prostota obsługi jest równie ważna jak prostota technologiczna. Projekt oceniamy pod kątem liczby czynności, decyzji i powtarzalnych obowiązków po stronie Nadii. Kolejny krok, stan sprawy i odpowiedzialność powinny być łatwe do rozpoznania w codziennej pracy.

## 3. Preferencje techniczne

| Obszar | Preferencja i warunek zastosowania |
| --- | --- |
| Generowanie stron | Preferowanym trybem Astro jest generowanie statyczne (SSG). SSR jest dopuszczalny wyłącznie przy uzasadnionej potrzebie biznesowej. |
| Zależności i warstwy | W pierwszej kolejności korzystamy z możliwości Astro i przeglądarki odpowiednich do uzgodnionej funkcji. Każda dodatkowa zależność powinna mieć określoną rolę i uzasadnienie utrzymaniowe. |
| Wspólne elementy | Wewnątrz NAKU TATTOO używamy wspólnych layoutów i komponentów. Sposób utrzymania spójności Design Systemu między trzema niezależnymi stronami pozostaje do ustalenia. |

## 4. Standardy techniczne i organizacyjne

Przyjmujemy uniwersalne standardy wypracowane w NAKU SHOP. Zastosowanie reguł specyficznych dla e-commerce wymaga osobnego uzasadnienia względem zakresu NAKU TATTOO.

| Standard | Zastosowanie w NAKU TATTOO |
| --- | --- |
| KISS | Dobieramy najprostsze rozwiązanie spełniające potrzebę użytkownika i Nadii. |
| DRY | Wspólne layouty, komponenty i reguły utrzymujemy w jednym miejscu tam, gdzie są rzeczywiście współdzielone. |
| YAGNI | Nowe funkcje i warstwy wprowadzamy po potwierdzeniu potrzeby biznesowej. |
| SSOT | Katalog wzorów ma jedno źródło danych. Decyzje projektowe i stan wdrożenia mają jasno określone źródła. |
| Separation of Concerns | Rozdzielamy odpowiedzialności treści, prezentacji i integracji oraz określamy granice między stronami i Bookingiem. |
| Mobile First | Główne ścieżki projektujemy i weryfikujemy z uwzględnieniem korzystania na telefonie. |
| Accessibility | Uwzględniamy semantykę, czytelność, obsługę klawiaturą i dotykiem oraz dostępne komunikaty. |
| Security by Design | Uwzględniamy granice zaufania, minimalne uprawnienia i bezpieczną obsługę sekretów od początku prac. |
| Privacy by Design | Ograniczamy zakres zbieranych danych i ustalamy ich przepływy, uprawnienia oraz zasady zgody przed uruchomieniem funkcji. |
| SEO by Design | Uwzględniamy strukturę adresów, metadane, indeksowanie i zachowanie ważnych linków podczas zmian. |
| Inspect First | Przed zmianą sprawdzamy stan kodu, Git, dokumentacji i odpowiednich usług. Stan publiczny weryfikujemy osobno. |
| Controlled Changes | Ustalamy zakres i kryteria odbioru. Operacje na kodzie, danych lub infrastrukturze wykonujemy w granicach udzielonej zgody. |
| Test-before-deploy | Przed publikacją weryfikujemy zmieniane ścieżki, regresje i zatwierdzone kryteria odbioru. |
| Backup and rollback | Przed wydaniem ustalamy punkt odniesienia i sposób przywrócenia kodu oraz każdej konfiguracji objętej zmianą. |
| Clean Repository | Utrzymujemy czytelne repozytorium. Porządkowanie poprzedzamy inwentaryzacją, sprawdzeniem użycia i zatwierdzeniem zakresu. |

### Model pracy i publikacji LOCAL → GIT → LIVE

- **LOCAL** — rozwój i testowanie. Wersję ustalamy z lokalnego HEAD i stanu worktree. Utrzymujemy tylko gałęzie i worktree potrzebne do bieżącej pracy.
- **GIT** — wersjonowanie i zatwierdzone checkpointy. Wersję ustalamy bezpośrednio ze zdalnej gałęzi przeznaczonej do wydania.
- **LIVE** — niezależnie kontrolowana publikacja. Docelowo Auto-Deploy jest wyłączony. Wersję ustalamy ze źródła wdrożeniowego, które potwierdza SHA faktycznie opublikowanego wydania.

Commit, push i wdrożenie wymagają osobnych, jawnych zgód. Przed publikacją porównujemy cały zakres od aktualnego LIVE do zatwierdzonego SHA w GIT. Wdrażamy dokładnie ten SHA, a po publikacji potwierdzamy wdrożoną wersję i działanie zmienionych ścieżek.

Stan LOCAL, GIT i LIVE weryfikujemy niezależnie. Przy sprawdzeniu zapisujemy porównywane wersje, źródła odczytu i status:

- `SYNC` — sprawdzane wersje są zgodne z zatwierdzonym punktem odniesienia.
- `INTENTIONAL GAP` — potwierdzony i zaakceptowany odstęp, np. nowszy checkpoint w GIT oczekujący na publikację.
- `DRIFT` — potwierdzona, nieuzgodniona rozbieżność. Wstrzymujemy wydanie do jej wyjaśnienia.
- `UNKNOWN` — brakuje aktualnego dowodu potrzebnego do porównania.

Dla statycznego wydania Astro przed publikacją potwierdzamy możliwość przywrócenia poprzedniego, sprawdzonego buildu lub jego odtworzenia z zapisanego SHA. Jeśli wydanie zmienia konfigurację publikacji poza Git, zachowujemy jej poprzednią wersję. Przywrócenie na LIVE podlega osobnej zgodzie na wdrożenie.

## 5. Kwestie otwarte

| Obszar | Decyzja do podjęcia |
| --- | --- |
| Zakres NAKU TATTOO 1.0 | Jakie funkcje i ścieżki mają wejść do pierwszego wydania? |
| Praca Nadii i obsługa klientów | Jak wygląda przebieg od zainteresowania wzorem do obsługi zgłoszenia i które czynności warto uprościć? |
| Booking | Jaki zakres procesu ma obsługiwać system i jakie informacje mają trafiać do niego z NAKU TATTOO? |
| Zarządzanie treścią | Kto aktualizuje katalog i pozostałe treści oraz jak często? |
| Try-on | Jak adaptacja zachowa się na aktualnych urządzeniach mobilnych? Status **NOT VERIFIED**. |
| Hosting i DNS | Czy Render Static Site spełni bramki wdrożenia i jaka będzie docelowa konfiguracja DNS? |
| Chronione URL-e i przekierowania | Które istniejące adresy, w tym odnośniki z kampanii, należy zachować i dokąd mają prowadzić? |
| Szczegółowa architektura TO-BE | Jak po ustaleniu zakresu odwzorować strony, treści, komponenty i granice integracji? |
| Master Roadmap | Jaka jest kolejność etapów, ich zależności i kryteria zakończenia? |

## 6. Punkt odniesienia i dalsza praca

Raport AS-IS AUDIT 1.0 jest punktem odniesienia dla istniejących funkcji, integracji i ryzyk. Dotychczasową mapę projektu, mapę wdrożenia, stan i otwarte ścieżki opisują `PROJECT_MAP.md`, `DEPLOYMENT_MAP.md`, `CURRENT_STATE.md` i `OPEN_PATHS.md`. Foundation jest punktem odniesienia dla wcześniejszych obowiązujących decyzji i zatwierdzonej strategii ASTRO CLEAN BUILD.

Przy wcześniejszej weryfikacji lokalny `main` miał czysty stan roboczy i wskazywał `15ad15e`. Rzeczywisty zdalny `main` wskazywał `f70ad26`, jeden commit dalej. Porównanie wykonano bez synchronizacji. Wersję wdrożoną należy identyfikować osobno.

Business Process Audit zakończono w ograniczonym zakresie. Astro Migration Audit stanowi materiał referencyjny dla ASTRO CLEAN BUILD.

Dalsza kolejność prac obejmuje sześć etapów.

1. Functional Scope 1.0.
2. Design System.
3. Architektura Astro TO-BE.
4. Master Roadmap i GitHub Issues.
5. Kontrolowana implementacja.
6. Testy i PUBLIC LIVE.

Decyzje o implementacji, wydaniu i zmianach infrastruktury wymagają osobnego zatwierdzenia.
