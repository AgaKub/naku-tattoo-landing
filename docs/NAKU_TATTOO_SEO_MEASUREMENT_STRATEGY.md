# NAKU TATTOO — SEO & Measurement Strategy

**Wersja** 1.1

**Data** 07.12.2026

**Repozytorium** `AgaKub/naku-tattoo-landing`

**Strategia** ASTRO CLEAN BUILD

Dokument zapisuje zatwierdzony standard SEO, pomiarów i prywatności dla NAKU TATTOO. Podstawą jest zakończony SEO & Measurement Audit oraz decyzje właścicielki. Strategia uwzględnia ryzyko utraty ścieżek URL, pomijania i dublowania zdarzeń oraz brak stałego dostępu do zmiany zgody w dotychczasowym rozwiązaniu.

Dokumenty powiązane obejmują [Project Foundation 1.4](NAKU_TATTOO_PROJECT_FOUNDATION.md), [Functional Scope 1.2](NAKU_TATTOO_FUNCTIONAL_SCOPE.md), [Information Architecture 1.2](NAKU_TATTOO_INFORMATION_ARCHITECTURE.md) i [Design System 1.1](NAKU_TATTOO_DESIGN_SYSTEM.md).

## 1. Architektura SEO & Measurement

```mermaid
flowchart TD
    Google["Google · ruch organiczny"] --> Tattoo["NAKU TATTOO · Astro · PL/EN"]
    Campaigns["Instagram i kampanie"] -->|UTM| Tattoo
    Tattoo --> SEO["Publiczne treści i techniczne SEO"] --> GSC["Google Search Console"]
    Tattoo --> Consent["Privacy & Cookie Consent"] -->|Po zgodzie| Meta["Meta Pixel Tattoo · zdarzenia marketingowe"]
    Tattoo -->|Przejście do Inquiry| Booking["NAKU Booking System · dane operacyjne"]
    Tattoo -->|Link do produktu z UTM| Shop["NAKU SHOP · dane sprzedaży voucherów"]
```

## 2. Domena i języki

Kanoniczna domena to `https://nakutattoo.com`, bez `www`. Strona ma wersje PL i EN według wzorca NAKU SHOP, z domyślną wersją PL i przełącznikiem języka. Obie wersje korzystają z jednej bazy kodu, wspólnych danych i komponentów. Odpowiadające sobie strony mają wzajemne odwołania `hreflang`.

**APPROVED.** Lokalizowane trasy mają prefiksy `/pl/` i `/en/`. Domyślne przejście z `/` do `/pl/` ma być przekierowaniem HTTP 301 zgodnie z [Astro Architecture TO-BE 1.0](NAKU_TATTOO_ASTRO_ARCHITECTURE.md#3-routing-plen).

```mermaid
flowchart TD
    Domain["nakutattoo.com · HTTPS · bez www"] -->|HTTP 301 z /| PL["/pl/ · wersja domyślna"]
    Domain --> EN["/en/ · EN"]
    PL <-->|Wzajemne hreflang i przełącznik języka| EN
    Shared["Wspólna baza kodu, dane i komponenty"] --> PL
    Shared --> EN
```

## 3. Migracja URL i indeksowanie

Centralna mapa przekierowań 301 chroni istniejące adresy oraz ich wartość SEO. Dotychczasowe treści anglojęzyczne kierujemy do odpowiadających im wersji EN. Przekierowania zachowują dozwolone parametry UTM i kontekst Try-on oraz prowadzą bez zbędnych łańcuchów do adresu docelowego.

Publiczne treści podlegają indeksowaniu. Strony techniczne wykluczamy zgodnie z ich przeznaczeniem. Przed migracją zapisujemy baseline w Google Search Console, a po wdrożeniu kontrolujemy przekierowania i indeksowanie. Dokładna mapa migracji URL i mechanizm wykonania HTTP 301 pozostają otwarte zgodnie z [Astro Architecture TO-BE 1.0](NAKU_TATTOO_ASTRO_ARCHITECTURE.md#3-routing-plen).

```mermaid
flowchart LR
    Old["Istniejące URL · wyszukiwarka, Instagram i zapisane linki"] --> Map["Centralna mapa przekierowań 301"]
    Map -->|Dozwolone UTM i kontekst Try-on| Target["Odpowiadające adresy docelowe · dotychczasowe treści EN prowadzą do EN"]
    Target --> Index["Indeksowanie treści publicznych"]
    Target --> Technical["Wykluczenie stron technicznych zgodnie z przeznaczeniem"]
    Baseline["Baseline GSC przed migracją"] --> Review["Kontrola po wdrożeniu"]
    Target --> Review
```

## 4. Standard techniczny SEO

- Dane stron i publicznych tras mają jedno źródło prawdy (SSOT). Jeden wspólny layout SEO korzysta z danych danej strony.
- Każda strona i wersja językowa otrzymuje odpowiedni meta title i meta description. Canonical, hreflang i sitemap generujemy automatycznie.
- Konfiguracja `robots.txt` jest centralna. Open Graph obsługuje podglądy udostępnianych stron.
- Dane strukturalne stosujemy przy uzasadnionej potrzebie i zgodności z treścią.
- Uwzględniamy ALT, optymalizację grafik i wydajność. Indeksowanie aktywujemy w sposób kontrolowany.
- Standard mieści się w Astro bez dodatkowej bazy danych, CMS i osobnego serwisu SEO.

```mermaid
flowchart TD
    Data["SSOT · dane stron, tłumaczenia i publiczne trasy"] --> Layout["Wspólny layout SEO"]
    Layout --> Metadata["Meta title i description · canonical · hreflang · Open Graph"]
    Layout --> Structured["Dane strukturalne przy uzasadnionej potrzebie"]
    Data --> Sitemap["Automatyczna sitemap"]
    Config["Centralna konfiguracja robots.txt"] --> Index["Kontrolowana aktywacja indeksowania"]
    Sitemap --> Index
    Metadata --> Index
```

## 5. Google Search Console

Wykorzystujemy standard NAKU SHOP z Issue #32. Każda domena ma mieć oddzielną właściwość domenową i oddzielne dane.

| Częstotliwość | Zakres |
| --- | --- |
| Tygodniowo | Indeksowanie, sitemap i błędy techniczne. |
| Miesięcznie | Wyświetlenia, kliknięcia, CTR, pozycje, frazy wyszukiwania i najskuteczniejsze strony. |

Przed migracją weryfikujemy istniejące właściwości i zapisujemy baseline. Przy PUBLIC LIVE weryfikujemy właściwość domenową i zgłaszamy sitemapę. Docelowo rozszerzamy istniejące przypomnienia SEO. Na start monitoring opiera się na GSC bez dodatkowych narzędzi SEO i własnego dashboardu. Stan GSC dla NAKU TATTOO i marki nadrzędnej pozostaje do weryfikacji.

```mermaid
flowchart TD
    Nadia["Właściwość domenowa · nadiakubczak.com"] --> Standard["Wspólny standard monitoringu GSC"]
    Tattoo["Właściwość domenowa · nakutattoo.com"] --> Standard
    Shop["Właściwość domenowa · nakushop.com"] --> Standard
    Standard --> Weekly["Tygodniowo · indeksowanie, sitemap, błędy techniczne"]
    Standard --> Monthly["Miesięcznie · wyświetlenia, kliknięcia, CTR, pozycje, frazy i strony"]
```

## 6. Meta

Jedno istniejące portfolio Meta Business Nadii ma obejmować oddzielne źródła danych NAKU TATTOO i NAKU SHOP. Wykorzystanie istniejącego Pixela Tattoo zależy od weryfikacji. Własność i uprawnienia Nadii wymagają potwierdzenia. Źródło danych NAKU SHOP jest elementem planu.

Zakres startowy obejmuje pomiar Meta po zgodzie, bez dodatkowego Pixela dla `nadiakubczak.com`, GA4 i Conversions API. Instagram Feed i pomiary marketingowe stanowią odrębne integracje.

```mermaid
flowchart TD
    Business["Istniejące portfolio Meta Business Nadii"] --> Tattoo["Źródło danych NAKU TATTOO · ponowne użycie Pixela po weryfikacji"]
    Business --> Shop["Oddzielne źródło danych NAKU SHOP · planowane"]
    Feed["Instagram Feed · odrębna integracja"]
```

## 7. Zdarzenia marketingowe i UTM

NAKU TATTOO używa jednego centralnego mechanizmu pomiarowego. Minimalny słownik biznesowy obejmuje sześć zdarzeń.

| Zdarzenie | Co mierzy |
| --- | --- |
| Page View | Wyświetlenie strony. |
| Design View | Zainteresowanie konkretnym wzorem. |
| Try-on | Skorzystanie z opcjonalnej przymiarki. |
| Inquiry Click | Intencję zgłoszenia. |
| Instagram DM Click | Intencję kontaktu. |
| Voucher Click | Intencję zakupu wyrażoną przejściem do NAKU SHOP. |

Potwierdzone wyniki biznesowe pochodzą z systemów operacyjnych. Podczas implementacji weryfikujemy techniczne nazwy zdarzeń Meta i dopuszczalne parametry. Jeden mechanizm pomiarowy ma zapobiegać dublowaniu zdarzeń i nadmiernemu śledzeniu.

Wspólna konwencja UTM wykorzystuje `utm_source`, `utm_medium` i `utm_campaign`.

### Customer Measurement Journey

```mermaid
flowchart TD
    Traffic["Google · Instagram · kampanie · polecenia"] --> Page["Page View"]
    Page --> Design["Design View"]
    Design --> TryOn["Try-on · opcjonalnie"]
    Page --> Inquiry["Inquiry Click · intencja zgłoszenia"]
    Page --> DM["Instagram DM Click · intencja kontaktu"]
    Page --> Voucher["Voucher Click · przejście do NAKU SHOP"]
    Design --> Inquiry
    TryOn --> Inquiry
```

## 8. Booking — granica pomiarowa

NAKU TATTOO mierzy aktywność marketingową. NAKU Booking System jest źródłem danych o zapisanych zgłoszeniach, potwierdzonych rezerwacjach i zrealizowanych sesjach. Na start korzystamy ze zbiorczych statystyk bez dodatkowej bazy analitycznej i bez powiązania pojedynczych klientów pomiędzy systemami.

Formularz Booking, strona potwierdzenia i panel administracyjny działają bez marketingowego SDK. Wiarygodność danych operacyjnych Booking wymaga weryfikacji.

```mermaid
flowchart LR
    subgraph Tattoo["NAKU TATTOO · pomiar marketingowy"]
        Inquiry["Inquiry Click · intencja"]
    end
    subgraph Booking["NAKU Booking System · dane operacyjne"]
        Form["Formularz Booking"]
        Results["Zapisane zgłoszenia · potwierdzone rezerwacje · zrealizowane sesje"]
        Results --> Stats["Zbiorcze statystyki"]
    end
    Inquiry -->|Przejście użytkownika| Form
```

## 9. Voucher — połączenie biznesowe subbrandów

NAKU TATTOO przedstawia voucher na tatuaż i kieruje do produktu w NAKU SHOP linkiem z UTM. Voucher Click mierzy przejście do sklepu. NAKU SHOP jest jedynym systemem sprzedażowym i źródłem danych sprzedaży voucherów. Obsługuje produkt, cenę, koszyk, checkout, płatność i zamówienie.

Połączenie ogranicza się do linku między technologicznie niezależnymi witrynami. Ceny i płatności pozostają wyłącznie w NAKU SHOP. Zakres nie obejmuje API ani synchronizacji produktów. Wydawanie i rozliczanie voucherów podlega odrębnemu zadaniu NAKU SHOP.

**APPROVED.** Wspólny Voucher CTA jest dostępny w Home i Booking zgodnie z [Astro Architecture TO-BE 1.0](NAKU_TATTOO_ASTRO_ARCHITECTURE.md#8-voucher). Docelowy URL pozostaje otwarty. Zachowanie atrybucji UTM aż do zakupu wymaga weryfikacji.

```mermaid
flowchart LR
    subgraph Tattoo["NAKU TATTOO"]
        Info["Voucher CTA · Home i Booking"] --> Link["Link do produktu"]
        Link -.-> Click["Voucher Click · intencja"]
    end
    subgraph Shop["NAKU SHOP"]
        Product["Produkt i cena"] --> Cart["Koszyk"] --> Checkout["Checkout i płatność"]
        Checkout --> Order["Zamówienie · źródło danych sprzedaży"]
    end
    Link -->|Przejście z UTM| Product
```

## 10. Privacy & Cookie Consent

Wspólny wzorzec wizualny PL/EN korzysta z jednego centralnego mechanizmu zgody w obrębie witryny. Każda domena zbiera i obsługuje zgody niezależnie. Śledzenie marketingowe jest domyślnie wyłączone. Pixel uruchamia się wyłącznie po odpowiedniej zgodzie. Akceptacja i odmowa są równie łatwe.

Cookie Settings w Footer umożliwia zmianę i wycofanie zgody. Privacy Policy jest dostępna w Footer. Zakres danych ograniczamy do niezbędnego minimum. Dane kontaktowe, treści Inquiry, identyfikatory klientów i zdjęcia pozostają poza danymi przekazywanymi do Meta. Kontrola obejmuje URL, referrer, payloady zdarzeń i automatyczne dopasowanie danych.

Proste rozwiązanie własne wystarcza, jeśli spełnia wymagania prywatności. Działanie mechanizmu zgód i spełnienie wymagań prywatności weryfikujemy przed PUBLIC LIVE.

```mermaid
flowchart TD
    Entry["Wejście · śledzenie marketingowe wyłączone"] --> Consent["Cookie Consent · wybór w obrębie domeny"]
    Consent -->|Akceptacja marketingu| On["Meta Pixel aktywny zgodnie ze zgodą"]
    Consent -->|Odmowa| Off["Śledzenie pozostaje wyłączone"]
    Footer["Footer"] --> Settings["Cookie Settings · zmiana lub wycofanie zgody"]
    Footer --> Policy["Privacy Policy"]
    Settings --> Consent
```

## 11. Zasady nadrzędne

- AS SIMPLE AS POSSIBLE, KISS, DRY, YAGNI i SSOT.
- REUSE BEFORE CREATE, Mobile First i LOW COGNITIVE LOAD BY DESIGN.
- Separation of Concerns.
- SEO, Measurement, Privacy, Security i Accessibility by Design.
- LOCAL → GIT → LIVE.
