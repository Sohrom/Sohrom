# KSE — Development Board

![Kura Software Enterprise](assets/brand/banner.webp)

**Od ziarna do wdrożenia.** Centralna roadmapa dokumentacyjna KSE. Aktualizacja: 26.12.2026. Nie jest to natywna tablica GitHub Projects.

## Aktualny stan

| Projekt | Stan | Zakres |
| --- | --- | --- |
| Trasa | STABLE 5.4 | QA-179: zbiorcza akceptacja 15/15; [publiczne wydanie](https://github.com/Sohrom/Kura-Software-Enterprise/releases/tag/trasa-stable) |
| KokoKod | STABLE 3.4.1 | QA-114: zbiorcza akceptacja; [publiczne wydanie](https://github.com/Sohrom/Kura-Software-Enterprise/releases/tag/kokokod-stable) |
| Don't Mess with Kicia | ALPHA 0.1.3 — w trakcie | P01 zakończony; P02 — projekt sceny rozdziału I. Prywatna kompilacja #9; ostatnie pełne QA menu i dźwięku #6 (9/9 OK), [zgłoszenie #7](https://github.com/Sohrom/Sohrom/issues/7) |
| Infrastruktura KSE | Zakończony etap | Prywatne OTA trzech projektów, rozdzielenie kanałów testowych i stabilnych; QA instalacji potwierdzone |

## Backlog — zatwierdzone koncepcje

| Pomysł | Status |
| --- | --- |
| [Szablony wiadomości](https://github.com/Sohrom/Sohrom/issues/2) | Zatwierdzona koncepcja |
| [Lab](https://github.com/Sohrom/Sohrom/issues/3) | Zatwierdzona koncepcja — multitool Android: intencje, diagnostyka, czujniki, terminal; przyszłe ADB/root |
| [QRa](https://github.com/Sohrom/Sohrom/issues/8) | Zatwierdzona koncepcja — kreator kodów QR i wizytówek |
| [Pic’owanko](https://github.com/Sohrom/Sohrom/issues/9) | Zatwierdzona koncepcja — aparat referencyjny, przed/po, GIF-y i kreatywna podwójna ekspozycja |
| [MAJA_CORE](https://github.com/Sohrom/Sohrom/issues/10) | Zatwierdzona koncepcja — osobisty asystent Android — ciągłość zatwierdzonego kanonu postaci KSE |
| [KSE Control Center](https://github.com/Sohrom/Sohrom/issues/11) | Zatwierdzona koncepcja — mobilny panel GitHub |

Lab łączy dawny Intent Tester z pomysłami KokoLab i KokoInspector; nie są to oddzielne projekty. 14.12.2026 autor zatwierdził wszystkie sześć koncepcji w backlogu do przyszłej realizacji. Pic’owanko obejmuje kreatywną podwójną ekspozycję z maskowaniem jasności; MAJA_CORE kontynuuje zatwierdzony kanon postaci. Szczegółowe specyfikacje i kryteria przyszłego QA są w zgłoszeniach #9 i #10; szczegóły niespodzianek pozostają prywatne. Kolejność, MVP i rozpoczęcie implementacji wymagają osobnej decyzji.

Szczegóły dalszego rozwoju i zgłoszenia aplikacji pozostają w ich prywatnych repozytoriach. Historyczne otwarte zadania wymagają indywidualnego rozliczenia; nie oznaczają automatycznie błędów w bieżącym STABLE.

## Pomysły zamknięte / włączone do innych projektów

| Pomysł | Status | Decyzja autora |
| --- | --- | --- |
| [Rejestrator czasu pracy kierowcy](https://github.com/Sohrom/Sohrom/issues/1) | Zamknięty — włączony funkcjonalnie do Trasy | 13.12.2026: obecne funkcje rejestrowania pracy w Trasie zaspokajają potrzeby autora; osobna aplikacja nie będzie rozwijana. Zachowano historię pomysłu. |

### Projekty sprzętowe KSE — 2027

| Projekt | Cel / stan |
| --- | --- |
| [ULO REBORN](https://github.com/Sohrom/ULO-Reborn) | Przywrócenie funkcjonalności i niezależnej infrastruktury. |
| [i-SOBOT EVOLVED](https://github.com/Sohrom/i-SOBOT-Evolved) | Modernizacja, sterowanie i integracja AI. |
| [ROBO-Q REVIVED](https://github.com/Sohrom/ROBO-Q-Revived) | Reaktywacja i nowoczesne sterowanie. |
| [GALAXY TREND RESURRECTED](https://github.com/Sohrom/Galaxy-Trend-Resurrected) | Samsung Galaxy Trend Plus GT-S7580: reanimacja sprzętu, lekki Android, root i optymalizacja; diagnostyka w toku. [Zgłoszenie #12](https://github.com/Sohrom/Sohrom/issues/12). |

Repozytoria prywatne. Projekty badawczo-rozwojowe; bez deklaracji terminu wydania.

## Organizacja pracy

Backlog → Do wykonania → W trakcie → Testowanie → Zakończone.

1. Uzgodnienie zakresu.
2. Implementacja na gałęzi roboczej.
3. Kontrola CI, podpisu i regresji.
4. Testy na urządzeniu, raport i poprawki.
5. Odrębna akceptacja STABLE, dokumentacja i publikacja.

[Standard KSE](AGENTS.md) · [Księga znaku](BRAND.md) · [Zgłoszenia](https://github.com/Sohrom/Sohrom/issues)

[Historia roadmapy do 05.12.2026](https://github.com/Sohrom/Sohrom/blob/4608bab8b9b48824b19a5d9ec094a8d3b0630dcb/ROADMAP.md) — zachowany pełny poprzedni zapis decyzji, raportów i zadań.
