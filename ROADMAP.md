# KSE — Development Board

![Kura Software Enterprise](assets/brand/banner.webp)

**Od ziarna do wdrożenia.** Centralna roadmapa KSE, powiązana z rzeczywistymi zgłoszeniami GitHub Issues. To widok dokumentacyjny, nie natywna tablica GitHub Projects. Aktualizacja: 29.11.2026.

| Status | Znaczenie |
| --- | --- |
| Backlog | Pomysł do rozważenia, bez zgody na implementację |
| Do wykonania | Zakres uzgodniony z autorem |
| W trakcie | Trwa realizacja |
| Testowanie | Oczekiwanie na weryfikację i raport |
| Zakończone | Zakres wykonany, udokumentowany i zaakceptowany zgodnie z wymaganiami |

## Backlog

| Projekt | Zgłoszenie | Stan |
| --- | --- | --- |
| Rejestrator czasu pracy kierowcy | [#1](https://github.com/Sohrom/Sohrom/issues/1) | Pomysł, odłożony |
| Szablony wiadomości | [#2](https://github.com/Sohrom/Sohrom/issues/2) | Pomysł |
| Intent Tester | [#3](https://github.com/Sohrom/Sohrom/issues/3) | Pomysł |

### Planowane usprawnienia istniejących aplikacji

| Projekt | Pomysł | Zgłoszenie | Stan |
| --- | --- | --- | --- |
| — | — | — | Brak kolejnych uzgodnionych usprawnień w backlogu |

Z pięciu pomysłów wybranych 29.11.2026 archiwum Trasy i zapis godzin zatwierdzono w QA-057; pasek postępu Trasy zatwierdzono w QA-055; szybkie poziomy przybliżenia zatwierdzono w QA-053, a inteligentne wspomaganie skanowania zatwierdzono w QA-054. Zakres pozostałych zmian do uzgodnienia. Szczegóły w prywatnych repozytoriach.

## Do wykonania / W trakcie / Testowanie

| Praca | Status |
| --- | --- |
| — | Brak aktywnych prac w tej sekcji |

Trzy pomysły na nowe aplikacje pozostają w backlogu.

## Zakończone

| Praca | Wynik |
| --- | --- |
| Trasa 2.6.1 (#12) — godziny odhaczenia i większe Opcje | QA-057: 23/23 testów OK; zatwierdzona, brak uwag; [Trasa #4](https://github.com/Sohrom/Trasa/issues/4) |
| Trasa 2.6 (#11) — archiwum | Zakończone — regresja archiwum zatwierdzona na 2.6.1 (#12) w QA-057; [Trasa #3](https://github.com/Sohrom/Trasa/issues/3) |
| Trasa 2.5.1 (#10) — sygnalizacja ukończenia trasy | QA-056: 10/10 testów OK; zatwierdzona, 0 zgłoszonych błędów, brak uwag; [Trasa #6](https://github.com/Sohrom/Trasa/issues/6) |
| Trasa 2.5 (#9) — pasek postępu | QA-055: 12/12 testów OK; zatwierdzona, 0 zgłoszonych błędów |
| KokoKod 2.4 (#35) — inteligentne wspomaganie skanowania | QA-054: 20/20 testów OK; zatwierdzona, 0 zgłoszonych błędów |
| KokoKod 2.3 (#34) — szybkie poziomy zoomu | QA-053: 14/14 testów OK; zatwierdzona, wszystkie poziomy aktywne na urządzeniu testowym |
| KokoKod 2.2 (#33) — kopiowanie i historie | QA-052: 36/36 testów OK; zatwierdzona, 0 zgłoszonych błędów |
| KokoKod 2.1.2 (#32) | 24/24 testów OK; zatwierdzona |
| Trasa 2.4.4 (#8) | 27/27 testów OK; zatwierdzona |
| [Identyfikacja wizualna i profil KSE #4](https://github.com/Sohrom/Sohrom/issues/4) | Zakończone |
| [QA-051 #5](https://github.com/Sohrom/Sohrom/issues/5) | 51/51 testów OK |

Szczegółowe zgłoszenia dotyczące wydań i testów aplikacji są w ich prywatnych repozytoriach.

## Organizacja pracy

1. Zgłoszenie i uzgodnienie zakresu.
2. Gałąź robocza i implementacja.
3. Pull Request, kontrola zakresu i kompilacja zgodnie z konfiguracją projektu.
4. Testy na urządzeniu, raport i poprawki.
5. Akceptacja wydania, dokumentacja i aktualizacja profilu.

Patrz [AGENTS.md](AGENTS.md) i [BRAND.md](BRAND.md). Żaden nowy projekt nie jest jeszcze w implementacji.

*Nie każdy pomysł musi zostać wydziobany. Każde wdrożenie powinno zostać sprawdzone pazurem.*
