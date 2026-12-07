# NAKU TATTOO — Information Architecture

**Wersja** 1.2

**Data** 07.12.2026

**Repozytorium** `AgaKub/naku-tattoo-landing`

**Strategia** ASTRO CLEAN BUILD

Dokument rozwija [Project Foundation 1.4](NAKU_TATTOO_PROJECT_FOUNDATION.md) i [Functional Scope 1.2](NAKU_TATTOO_FUNCTIONAL_SCOPE.md). Określa hierarchię funkcjonalną. Ostateczna liczba podstron, adresy URL i projekt wizualny pozostają do ustalenia.

## 1. Architektura marki

Marki mają wspólną identyfikację wizualną i zachowują niezależność funkcjonalną oraz technologiczną. NAKU Booking System wspiera NAKU TATTOO.

Voucher na tatuaż łączy subbrandy biznesowo. NAKU TATTOO przedstawia voucher i kieruje linkiem z UTM do produktu w NAKU SHOP, który obsługuje sprzedaż i stanowi źródło danych sprzedażowych. Pomiar Voucher Click opisuje [SEO & Measurement Strategy 1.1](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md#9-voucher--połączenie-biznesowe-subbrandów).

```mermaid
flowchart TD
    subgraph Umbrella["Umbrella Brand"]
        Nadia["nadiakubczak.com"]
    end
    subgraph Subbrands["Niezależne subbrands"]
        Tattoo["nakutattoo.com · Astro"]
        Shop["nakushop.com · Django"]
    end
    subgraph Systems["Supporting Systems"]
        System["NAKU Booking System"]
    end
    Nadia --> Tattoo
    Nadia --> Shop
    Tattoo --> System
    Tattoo -->|Voucher · link do produktu z UTM| Shop
```

## 2. Information Architecture i Main Navigation

Logo prowadzi do Home. Menu główne ma trzy pozycje w kolejności **DESIGNS — BOOKING — FAQ**. Diagram przedstawia grupy funkcjonalne i ich zawartość.

**APPROVED.** Jeden Voucher CTA jest dostępny w Home i Booking, poza menu głównym. Docelowy URL produktu pozostaje otwarty. Szczegóły określa [Astro Architecture TO-BE 1.0](NAKU_TATTOO_ASTRO_ARCHITECTURE.md#8-voucher).

```mermaid
flowchart TD
    Site["NAKU TATTOO"] --> Home["HOME · Hero · About · Instagram Feed"]
    Site --> Nav["Main Navigation"]
    Nav --> Designs["DESIGNS · Flash · Custom · Portfolio · Try-on"]
    Nav --> Booking["BOOKING · Inquiry · Guest Spots · Booking Rules"]
    Nav --> FAQ["FAQ · Designs · Booking · Tattoo Care"]
    Site --> Footer["FOOTER · Contact · Information · Legal · Brand"]
    Home --> Voucher["Wspólny Voucher CTA"]
    Booking --> Voucher
    Voucher -->|Link do produktu z UTM| Shop["NAKU SHOP"]
    Home --> Designs
    Home --> Booking
    Designs -->|Wspólna ankieta| Inquiry["Inquiry"]
    Booking --> Inquiry
    FAQ --> Aftercare["Aftercare"]
    Footer -->|Information| FAQ
    Footer -->|Information| Aftercare
    Footer -->|Information| Rules["Booking Rules"]
    Booking --> Rules
```

```mermaid
flowchart LR
    Logo --> Home
    Menu["Main Navigation"] --> Designs["DESIGNS"]
    Menu --> Booking["BOOKING"]
    Menu --> FAQ
```

## 3. DESIGNS

- **Flash Designs** obejmuje kolekcje, dostępne wzory, ceny, dostępność, Tattoo Try-on i przejście do Inquiry.
- **Custom Designs** obejmuje projekty indywidualne, inspiracje, przykłady realizacji, indywidualną wycenę i przejście do Inquiry.
- **Portfolio** jest integralną częścią Designs. Try-on służy przede wszystkim Flash Designs. Flash i Custom korzystają z tej samej ankiety Inquiry.

```mermaid
flowchart TD
    Designs["DESIGNS"] --> Flash["Flash Designs"]
    Designs --> Custom["Custom Designs"]
    Designs --> Portfolio
    Flash --> TryOn["Tattoo Try-on"]
    Flash --> Inquiry["Wspólna ankieta Inquiry"]
    Custom --> Inquiry
```

## 4. BOOKING

- **Inquiry** wykorzystuje istniejącą ankietę.
- **Guest Spots** mogą być prezentowane także na Home. Obie lokalizacje korzystają z jednego źródła danych.
- **Booking Rules** współdzielą treść z FAQ zgodnie z SSOT i DRY.

Preferowane kanały komunikacji to Instagram DM lub e-mail. Planowana integracja Instagram Messaging API i obsługa DM w panelu administracyjnym wymagają odrębnej inspekcji. Messaging API nie jest warunkiem rozpoczęcia budowy Astro.

```mermaid
flowchart TD
    Booking["BOOKING"] --> Inquiry["Inquiry · istniejąca ankieta"]
    Booking --> Guests["Guest Spots"]
    Booking --> Rules["Booking Rules"]
    Booking --> Voucher["Wspólny Voucher CTA"]
    Designs["Flash / Custom"] --> Inquiry
    Inquiry --> Communication["Communication · Instagram DM lub e-mail"]
    Communication --> Process["Booking Process"]
    Process --> Session["Tattoo Session"]
    Session --> Aftercare
```

## 5. FAQ

FAQ korzysta ze wzorca NAKU SHOP i jednego źródła pytań oraz odpowiedzi. Aftercare ma również niezależny link.

```mermaid
flowchart TD
    FAQ --> Designs["Designs · ceny, dostępność, modyfikacje, Custom Designs"]
    FAQ --> Booking["Booking · terminy, zadatek, zmiany terminu, czas sesji"]
    FAQ --> Care["Tattoo Care · przygotowanie, Aftercare, pielęgnacja"]
```

## 6. HOME

Schemat obejmuje zatwierdzone elementy funkcjonalne. Kolejność, proporcje i wygląd sekcji pozostają elastyczne. Guest Spots wyświetlają się, gdy są aktualne. About obejmuje tematyczny wycinek nadrzędnego About, a Instagram Feed korzysta ze wzorca NAKU SHOP.

```mermaid
flowchart TD
    Home["HOME"] --> Header["Header i Main Navigation"] --> Hero
    Hero --> Flash["Flash Designs"]
    Flash --> Custom["Custom Designs"]
    Custom --> Booking["Booking / Inquiry"]
    Booking --> Guests["Guest Spots · gdy aktualne"]
    Guests --> About
    About --> Instagram["Instagram Feed"]
    Instagram --> Footer
    Home --> Voucher["Wspólny Voucher CTA"]
```

## 7. FOOTER

Stopka korzysta z wizualnego i funkcjonalnego wzorca NAKU SHOP. Link marki prowadzi do `nadiakubczak.com`.

```mermaid
flowchart TD
    Footer["FOOTER"] --> Contact["Contact · e-mail, Instagram, Instagram DM"]
    Footer --> Info["Information · FAQ, Aftercare, Booking Rules"]
    Footer --> Legal["Legal · Privacy Policy, Cookie Settings"]
    Footer --> Brand["Brand · NAKU TATTOO by Nadia Kubczak, nadiakubczak.com, copyright"]
```

## 8. SEO & Measurement by Design

SEO i pomiary obejmują całą architekturę informacji i funkcjonują poza menu. Zatwierdzony standard języków, SEO, Meta, pomiarów i zgód określa [SEO & Measurement Strategy 1.1](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md). Implementacja mechanizmów SEO i pomiarów jest poza zakresem tego etapu.

### SEO

- Logiczna hierarchia treści, czytelne i trwałe adresy URL oraz wewnętrzne linkowanie.
- Zachowanie wartości SEO istniejących adresów i plan przekierowań 301.
- Świadome zarządzanie indeksowaniem, Mobile First i wydajność.
- Gotowość do obsługi metadanych, canonical, sitemap, robots.txt, Open Graph i danych strukturalnych.

### Analytics & Measurement

NAKU TATTOO mierzy aktywność marketingową według [zatwierdzonego słownika zdarzeń](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md#7-zdarzenia-marketingowe-i-utm). Inquiry Click, Instagram DM Click i Voucher Click mierzą intencję. Zapisane zgłoszenia, potwierdzone rezerwacje i zrealizowane sesje są [wynikami operacyjnymi Booking](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md#8-booking--granica-pomiarowa). Potwierdzone zakupy voucherów wykazuje NAKU SHOP.

### Meta i zakres startowy

Oddzielne źródła danych Meta dla NAKU TATTOO i NAKU SHOP są zatwierdzone. GA4 i Conversions API pozostają poza zakresem startowym. Szczegółowa konfiguracja i uprawnienia wymagają weryfikacji zgodnie ze [strategią Meta](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md#6-meta).

### Privacy by Design

Pomiary uwzględniają wymagania dotyczące prywatności i zgód oraz zasadę minimalizacji danych. Zdarzenia marketingowe nie mogą zawierać danych osobowych ani treści ankiety Inquiry.

## 9. Customer Journey i Measurement Journey

FAQ i funkcje wspierające są dostępne niezależnie od etapu ścieżki. Aftercare jest dostępne samodzielnie i po zakończeniu sesji.

```mermaid
flowchart TD
    Flash["Flash Designs"] --> Inquiry
    Flash --> TryOn["Tattoo Try-on · opcjonalnie"] --> Inquiry
    Custom["Custom Designs"] --> Inquiry
    Inquiry --> Communication["Communication · Instagram DM lub e-mail"]
    Communication --> Booking["Booking Process"] --> Session["Tattoo Session"] --> Aftercare
    Voucher["Voucher CTA · Home i Booking"] -->|Link do produktu z UTM| Shop["NAKU SHOP · zakup vouchera"]
```

Pełną [Customer Measurement Journey](NAKU_TATTOO_SEO_MEASUREMENT_STRATEGY.md#customer-measurement-journey) określa strategia. Poniższy diagram pokazuje granice pomiaru dla ścieżek Inquiry, DM i Voucher.

```mermaid
flowchart TD
    subgraph Tattoo["NAKU TATTOO · zdarzenia marketingowe"]
        Page["Page View"] --> Inquiry["Inquiry Click"]
        Page --> DM["Instagram DM Click"]
        Page --> Voucher["Voucher Click"]
    end
    Booking["NAKU Booking System · zbiorcze wyniki operacyjne"]
    Shop["NAKU SHOP · dane sprzedaży voucherów"]
```

## 10. Zasady nadrzędne

- AS SIMPLE AS POSSIBLE, KISS, DRY, YAGNI i SSOT.
- Mobile First, LOW COGNITIVE LOAD BY DESIGN i REUSE BEFORE CREATE.
- Separation of Concerns i Accessibility by Design.
- Security by Design i Privacy by Design.
- SEO by Design i Measurement by Design.
- Spójność z NAKU SHOP i Umbrella Brand.
- LOCAL → GIT → LIVE.

## 11. Dalsza kolejność prac

1. Zatwierdzenie Information Architecture 1.0.
2. Design System 1.0.
3. SEO & Measurement Strategy 1.0.
4. Astro Architecture TO-BE.
5. Master Roadmap i GitHub Issues.
6. Kontrolowana implementacja Astro.
7. Testy i odbiór.
8. PUBLIC LIVE.

## 12. Granice tego etapu

Etap obejmuje wyłącznie dokumentację. Decyzje implementacyjne, instalacja Astro, konfiguracja Meta, SEO i analityki oraz zmiany DNS, hostingu i GitHub Pages pozostają poza zakresem. Model LOCAL → GIT → LIVE wymaga osobnych zgód na commit, push i wdrożenie.
