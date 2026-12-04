# NAKU TATTOO — Information Architecture

**Wersja** 1.0

**Data** 04.12.2026

**Repozytorium** `AgaKub/naku-tattoo-landing`

**Strategia** ASTRO CLEAN BUILD

Dokument rozwija [Project Foundation 1.2](NAKU_TATTOO_PROJECT_FOUNDATION.md) i [Functional Scope 1.0](NAKU_TATTOO_FUNCTIONAL_SCOPE.md). Określa hierarchię funkcjonalną. Ostateczna liczba podstron, adresy URL i projekt wizualny pozostają do ustalenia.

## 1. Architektura marki

Marki mają wspólną identyfikację wizualną i zachowują niezależność funkcjonalną oraz technologiczną. NAKU Booking System wspiera NAKU TATTOO.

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
```

## 2. Information Architecture i Main Navigation

Logo prowadzi do Home. Menu główne ma trzy pozycje w kolejności **DESIGNS — BOOKING — FAQ**. Diagram przedstawia grupy funkcjonalne i ich zawartość.

```mermaid
flowchart TD
    Site["NAKU TATTOO"] --> Home["HOME · Hero · About · Instagram Feed"]
    Site --> Nav["Main Navigation"]
    Nav --> Designs["DESIGNS · Flash · Custom · Portfolio · Try-on"]
    Nav --> Booking["BOOKING · Inquiry · Guest Spots · Booking Rules"]
    Nav --> FAQ["FAQ · Designs · Booking · Tattoo Care"]
    Site --> Footer["FOOTER · Contact · Information · Legal · Brand"]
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
    Header["Header i Main Navigation"] --> Hero
    Hero --> Flash["Flash Designs"]
    Flash --> Custom["Custom Designs"]
    Custom --> Booking["Booking / Inquiry"]
    Booking --> Guests["Guest Spots · gdy aktualne"]
    Guests --> About
    About --> Instagram["Instagram Feed"]
    Instagram --> Footer
```

## 7. FOOTER

Stopka korzysta z wizualnego i funkcjonalnego wzorca NAKU SHOP. Link marki prowadzi do `nadiakubczak.com`. Stopka nie zawiera bezpośredniego linku do NAKU SHOP.

```mermaid
flowchart TD
    Footer["FOOTER"] --> Contact["Contact · e-mail, Instagram, Instagram DM"]
    Footer --> Info["Information · FAQ, Aftercare, Booking Rules"]
    Footer --> Legal["Legal · Privacy Policy, Cookie Settings"]
    Footer --> Brand["Brand · NAKU TATTOO by Nadia Kubczak, nadiakubczak.com, copyright"]
```

## 8. SEO & Measurement by Design

SEO i pomiary obejmują całą architekturę informacji i funkcjonują poza menu. Szczegóły określi SEO & Measurement Strategy 1.0. Implementacja mechanizmów SEO i pomiarów jest poza zakresem tego etapu.

### SEO

- Logiczna hierarchia treści, czytelne i trwałe adresy URL oraz wewnętrzne linkowanie.
- Zachowanie wartości SEO istniejących adresów i plan przekierowań 301.
- Świadome zarządzanie indeksowaniem, Mobile First i wydajność.
- Gotowość do obsługi metadanych, canonical, sitemap, robots.txt, Open Graph i danych strukturalnych.

### Analytics & Measurement

- Źródła ruchu i kampanii oraz wyświetlenia stron.
- Zainteresowanie poszczególnymi wzorami, korzystanie z Tattoo Try-on i przejścia do Instagram DM.
- Rozpoczęcie i skuteczne wysłanie Inquiry jako osobne zdarzenia.
- Potwierdzone rezerwacje i zrealizowane sesje tatuażu jako osobne wyniki.

Zainteresowanie, zgłoszenie, rezerwacja i zrealizowana usługa to odrębne etapy. Przejście do DM oznacza wybór kanału kontaktu. Try-on jest opcjonalny.

### Narzędzia referencyjne

Punktem odniesienia są doświadczenia NAKU SHOP z Google Search Console, Meta Pixel, Meta for Developers, UTM i Cookie Consent. Do decyzji pozostają GA4, Conversions API, liczba pikseli, konfiguracja źródeł danych i szczegółowy zakres zdarzeń.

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
```

```mermaid
flowchart TD
    Traffic["Źródła ruchu i kampanie"] --> Views["Wyświetlenia stron"]
    Views --> Designs["Designs · zainteresowanie wzorem"]
    Designs --> Start["Rozpoczęcie Inquiry"]
    Designs --> TryOn["Tattoo Try-on · opcjonalnie"] --> Start
    Start --> Submit["Skuteczne wysłanie Inquiry"]
    Submit --> Booking["Potwierdzona rezerwacja"]
    Booking --> Session["Zrealizowana Tattoo Session"]
    Designs --> DM["Przejście do Instagram DM · alternatywny kontakt"]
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
