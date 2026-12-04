# NAKU TATTOO — Functional Scope

**Wersja** 1.0

**Data** 04.12.2026

**Repozytorium** `AgaKub/naku-tattoo-landing`

## Architektura marki

| Marka lub system | Rola |
| --- | --- |
| `nadiakubczak.com` | Marka nadrzędna (Umbrella Brand). |
| `nakutattoo.com` | Niezależny subbrand oparty na Astro. |
| `nakushop.com` | Niezależny subbrand oparty na Django. |
| NAKU Booking System | System wspierający NAKU TATTOO. |

```mermaid
flowchart TD
    subgraph Umbrella["Umbrella Brand"]
        Nadia["nadiakubczak.com"]
    end
    subgraph Subbrands["Subbrands"]
        Tattoo["nakutattoo.com · Astro"]
        Shop["nakushop.com · Django"]
    end
    subgraph Systems["Supporting Systems"]
        BookingSystem["NAKU Booking System"]
    end
    Nadia --> Tattoo
    Nadia --> Shop
    Tattoo --> BookingSystem
```

## Strategia

Budujemy `nakutattoo.com` od podstaw w Astro zgodnie ze strategią **ASTRO CLEAN BUILD** przyjętą w [Project Foundation 1.2](NAKU_TATTOO_PROJECT_FOUNDATION.md). Wykorzystujemy istniejące zasoby, treści, grafiki, wiedzę biznesową i sprawdzone standardy NAKU SHOP.

## CORE

- **Designs**
  - **Flash Designs** obejmuje kolekcje, ceny, dostępność wzorów i Tattoo Try-on.
  - **Custom Designs** obejmuje projekty indywidualne, inspiracje i indywidualną wycenę.
- **Inquiry** wykorzystuje wcześniej przygotowaną ankietę. Preferowane kanały kontaktu to Instagram DM lub e-mail.
- **Booking** obejmuje obsługę zgłoszeń i rezerwacji.
- **FAQ** wykorzystuje wzorzec NAKU SHOP i ma ograniczać liczbę powtarzalnych pytań. Jest dostępne niezależnie od głównej ścieżki.

## SUPPORT

- **Home**
- **Portfolio**
- **Aftercare**
- **Guest Spots**
- **About** obejmuje tematyczny wycinek nadrzędnego About.
- **Instagram Feed** wykorzystuje wzorzec NAKU SHOP.
- **Contact** wykorzystuje wzorzec NAKU SHOP.

Shop pozostaje poza zakresem.

## Główna ścieżka klienta

Aftercare jest częścią ścieżki po sesji i jest dostępne samodzielnie. FAQ i pozostałe funkcje SUPPORT są również dostępne niezależnie od etapu ścieżki.

```mermaid
flowchart TD
    Designs["Designs (Flash / Custom)"] --> Inquiry --> Booking --> Session["Tattoo Session"] --> Aftercare
    subgraph Independent["Dostęp niezależny od głównej ścieżki"]
        Support["FAQ · Home · Portfolio · Aftercare · Guest Spots · About · Instagram Feed · Contact"]
    end
```

## Planowany rozwój

- Weryfikacja możliwości Instagram Messaging API.
- Powiązanie rozmów DM ze zgłoszeniami.
- Możliwość obsługi DM w panelu administracyjnym.
- Widoczność wiadomości wymagających odpowiedzi.

Integracja Messaging API nie jest warunkiem rozpoczęcia budowy Astro.

## Otwarte decyzje

- Liczba podstron, sekcje i nawigacja.
- Umiejscowienie Portfolio.
- Integracja Inquiry i Booking.
- Implementacja Try-on.
- Aktualizacja katalogu.
- Integracja Instagram Feed i DM.
- Hosting.
