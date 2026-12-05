# KSE — Development Board

![Kura Software Enterprise](assets/brand/banner.webp)

**Od ziarna do wdrożenia.** Centralna roadmapa KSE, powiązana z rzeczywistymi zgłoszeniami GitHub Issues. To widok dokumentacyjny, nie natywna tablica GitHub Projects. Aktualizacja: 05.12.2026.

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
| Trasa | 3.8.3 (30803) — STABLE | Udana, #46 | QA-074: 24/24 OK, brak uwag — STABLE opublikowana |
| Trasa | 3.9.9.2 (3090902) — kandydat | Udana, #80 | QA-083 oczekuje; CI 3244/3244; publiczna STABLE 3.8.3 |
| Trasa | Rozszerzone wyszukiwanie w archiwum | [#53](https://github.com/Sohrom/Trasa/issues/53) | Testowanie — łatka 3.9.1.2, PR #75 scalony, CI #51 SUCCESS, zakres QA-075 sprawdzony zbiorczo w QA-082 na #76; formalne rozliczenie oczekuje |
| Trasa | Nawigowanie do adresu w zablokowanej trasie i archiwum | [#59](https://github.com/Sohrom/Trasa/issues/59) | Testowanie — PR #76–77 scalone, CI #53 SUCCESS, zakres QA-076 sprawdzony zbiorczo w QA-082 na #76; formalne rozliczenie oczekuje |
| Trasa | Statystyki pracy | [#54](https://github.com/Sohrom/Trasa/issues/54) | Testowanie — łatka 3.9.3.1, PR #79 scalony, CI #55 SUCCESS, zakres QA-077 sprawdzony zbiorczo w QA-082 na #76; formalne rozliczenie oczekuje |
| Trasa | Raport PDF trasy lub punktu | [#55](https://github.com/Sohrom/Trasa/issues/55) | Testowanie — PR #92–93, #95, #97–98, #100–101 scalone, CI #74 SUCCESS, zakres QA-081 sprawdzony zbiorczo w QA-082 na #76; formalne rozliczenie oczekuje; emoji #94, ciemny PDF i baner #96, odstępy #99 |
| Trasa | Podsumowanie trasy | [#56](https://github.com/Sohrom/Trasa/issues/56) | Testowanie — PR #80 scalony, CI #56 SUCCESS, zakres QA-078 sprawdzony zbiorczo w QA-082 na #76; formalne rozliczenie oczekuje |
| Trasa | Wzory trasy i uwag | [#57](https://github.com/Sohrom/Trasa/issues/57) | Testowanie — łatka 3.9.5.5, PR #89 scalony, CI #65 SUCCESS, zakres QA-079 sprawdzony zbiorczo w QA-082 na #76; formalne rozliczenie oczekuje |
| Trasa | Automatyczne kopie | [#58](https://github.com/Sohrom/Trasa/issues/58) | Testowanie — PR #90–91 scalone, CI #67 SUCCESS, zakres QA-080 sprawdzony zbiorczo w QA-082 na #76; formalne rozliczenie oczekuje |

04.12.2026 — trzecia runda propozycji Trasy: 7 wybrano do dalszego opracowania, 4 odłożono, 9 odrzucono (R3-02 przeniesiono z odrzuconych do wybranych decyzją autora). Szczegóły i lista niepowielania w prywatnym rejestrze decyzji Trasy. Wszystkie siedem wybranych funkcji następnie zlecono i zaimplementowano w serii 3.9.x; cztery odłożone i dziewięć odrzuconych nie są aktywnymi zadaniami.

Z pięciu pomysłów wybranych 29.11.2026 archiwum Trasy i zapis godzin zatwierdzono w QA-057; pasek postępu Trasy zatwierdzono w QA-055; szybkie poziomy przybliżenia zatwierdzono w QA-053, a inteligentne wspomaganie skanowania zatwierdzono w QA-054. Pierwsza runda została zakończona. W drugiej rundzie (29.11.2026) autor wybrał 6 z 20 propozycji: 2 dla KokoKod i 4 dla Trasy, z poprawkami zapisanymi w zgłoszeniach. Pozostałe 14 odrzucono; nie stanowią backlogu. Szczegóły w prywatnych repozytoriach. T11 i T16 autor zlecił łącznie w Trasie 2.7; T20 autor zlecił w wersji 2.8; T17 autor zlecił w 2.9 wraz z naprawą edytora; K12 autor zlecił w KokoKod 2.5 wraz z turkusowym znacznikiem obecnie; K13 autor zlecił w KokoKod 2.6; po diagnostyce 2.6.1 i 2.6.2 świadomie anulował pomysł bez zatwierdzenia i zlecił powrót do 2.5.

**Trasa 3.9.8 — Testowanie:** [#102](https://github.com/Sohrom/Trasa/issues/102), PR #103 scalony, CI #75 SUCCESS (2866/2866 Chromium), druga runda kosmetyczna C31–C50: 16 zaakceptowanych (14 nowych, 2 zachowane), 4 odrzucone. Zakres sprawdzony zbiorczo w QA-082 na #76; STABLE bez zmian.

**Trasa 3.9.8.1 — QA fizyczne zaliczone:** [#104](https://github.com/Sohrom/Trasa/issues/104), PR #105 scalony, CI #76 SUCCESS (2932/2932 Chromium), odstępy filtrów archiwum i korekta C43. Raport autora QA-082: 348/348 OK w 16 sekcjach, 0 NOK/NT, brak uwag. Obejmuje zakresy QA-075–081 i obie rundy kosmetyczne na #76, nie oznacza osobnych testów wcześniejszych buildów. Formalne rozliczenie zgłoszeń pozostaje odrębnym etapem. STABLE bez zmian, zgodnie z decyzją o dalszej stabilizacji.

**Trasa 3.9.9 — Testowanie:** [#106](https://github.com/Sohrom/Trasa/issues/106), PR #107–108 scalone, CI #78 SUCCESS (2934/2934 Chromium). Jeden nadpisywany plik pełnej kopii Trasa.json; fizyczne QA-083 oczekuje. Seria 3.9.9.x wyłącznie stabilizacja, 4.0 jako docelowe wydanie finalne po pełnym QA i odrębnej decyzji autora. Publiczna STABLE bez zmian.

**Trasa 3.9.9.1 — Testowanie:** [#109](https://github.com/Sohrom/Trasa/issues/109), PR #110 scalony, CI #79 SUCCESS (3208/3208 Chromium). Odstępy przycisków i powrót z ręcznych podglądów JSON. QA-083 oczekuje; STABLE bez zmian.

**Trasa 3.9.9.2 — Testowanie:** [#111](https://github.com/Sohrom/Trasa/issues/111), PR #112 scalony, CI #80 SUCCESS (3244/3244 Chromium). Wycentrowany Usuń, margines banera 12 pt i LKRM 28 pt w PDF. QA-083 oczekuje; STABLE bez zmian.

## Do wykonania / W trakcie / Testowanie

**Trasa 3.5 — Zakończone:** [#45](https://github.com/Sohrom/Trasa/issues/45). Czytelne statusy i edytowalne uwagi w archiwum; #34, QA-071 13/13 OK, brak uwag — STABLE, opublikowana w oficjalnym katalogu.

**Trasa 3.6.1 — Zakończone:** [#47](https://github.com/Sohrom/Trasa/issues/47). Ręczny zapis fotografii z archiwum do galerii i dyskretny wskaźnik obecności zdjęć. PR #48–50 scalone; korekta pionowej osi godzin, ikon i kropek po zgłoszeniu autora. CI #37 udana, QA-072 14/14 OK, bez uwag. Issue #47 zamknięte; STABLE 3.6.1 opublikowana w oficjalnym katalogu.

**Trasa 3.7 — Zakończone:** [#51](https://github.com/Sohrom/Trasa/issues/51). Rozszerzenie menu fotografii archiwalnych o natywne udostępnianie pojedynczego zdjęcia bez wcześniejszego zapisu do galerii. PR #52 scalony; CI #38 udana. Zakres #51 zaliczony na 3.8 (#40), QA-073 31/31 OK; Issue zamknięte. Funkcja dostępna w STABLE 3.8.

**Trasa 3.8 — Zakończone:** [#60](https://github.com/Sohrom/Trasa/issues/60). 19 wybranych zmian kosmetycznych, 11 odrzuconych, 0 bez decyzji. PR #61 i #62 scalone; uzupełnienie tej samej wersji 3.8, CI #40 udana; QA-073 31/31 OK, bez uwag; #60 zamknięte, STABLE opublikowana. Siedem większych funkcji stanowiło kolejny zakres R3, zrealizowany następnie w serii 3.9.x.

**Trasa 3.8.1 — Zastąpiona:** [#63](https://github.com/Sohrom/Trasa/issues/63). Stałe kolumny metadanych archiwum i siedem ostatnich kolorów z szarym separatorem. PR #64 scalony; CI #41 udana, fizyczne QA oczekuje. STABLE 3.8 bez zmian. Fizyczny test: paleta OK, wyrównanie niezaliczone. Zakres poprawiony i zaliczony na 3.8.3 (#46, QA-074).

**Trasa 3.8.2 — Zakończone:** [#63](https://github.com/Sohrom/Trasa/issues/63). PR #65–67 scalone; buildy #42–43 zatrzymane przez test geometrii; #44 SUCCESS, Chromium 1000/1000, zakres #63 zaliczony w QA-074 na 3.8.3 (#46); Issue zamknięte.

**Trasa 3.8.3 — Zakończone:** [#68](https://github.com/Sohrom/Trasa/issues/68). Zestaw dokumentów jako ikona szablonu; sześć istniejących akcji w dymku po przytrzymaniu kafelka. PR #69–70 scalone; build #45 zatrzymany przez historyczny marker testu, #46 SUCCESS, Chromium 1096 asercji zaliczonych, QA-074: 24/24 OK, bez uwag; #68 zamknięte, STABLE opublikowana.

**Don't mess with Kicia — W trakcie: ALPHA 0.1.3 (#6).** [Prywatne repozytorium](https://github.com/Sohrom/Dont-mess-with-Kicia) · [#7](https://github.com/Sohrom/Sohrom/issues/7). Zgoda na realizację 01.12.2026, pełny kanon fabuły i mechanik zatwierdzony 02.12.2026. Menu 0.1.1 (#4) — 8/8 OK; menu i dźwięk 0.1.3 (#6) — 9/9 OK 03.12.2026. Pełna gra nadal w realizacji; nie jest wydaniem STABLE. Dalsza praca i szersze kryteria regresji w prywatnym repozytorium.

| Praca | Status |
| --- | --- |
| — | Brak aktywnych prac w tej sekcji |

Trzy pomysły na nowe aplikacje pozostają w backlogu; K13 świadomie anulowano z powodu ograniczeń publicznych API Androida i aparatu podczas skanowania; stabilność skanera ma pierwszeństwo przed dodatkową funkcją. K13 nie należy do backlogu; K12 zatwierdzono w QA-064 (13/13 OK). Pięć z sześciu wybranych usprawnień drugiej rundy zatwierdzono, jedno świadomie anulowano bez realizacji docelowej; druga runda zamknięta zakresowo. T11 i T16 zatwierdzono w QA-058; osobna łatka 2.7.1 zatwierdzona w QA-059, T20 w QA-060 na 2.8.1. Poprawka uwag 2.8.2 zaakceptowana w QA-061; T17 i naprawa błędu edytora zatwierdzone w QA-062. Trasa 2.9 (#18) była poprzednim stabilnym wydaniem; wszystkie cztery wybrane usprawnienia Trasy z drugiej rundy zakończone. Autor zlecił uproszczenie menu i edycję daty archiwalnej trasy, następnie wybrał numer głównego wydania 3.0 zamiast roboczej 2.9.1. QA-063: 49/49 OK, 0 błędów, 0 nietestowanych, 0 bez odpowiedzi. Trasa 3.0 (#20) zatwierdzona jako stabilne wydanie główne.

## Zakończone

| Praca | Wynik |
| --- | --- |
| Trasa 3.0.1 (#22) — wyrównanie odstępów checkboxów | QA-067: 6/6 OK, brak uwag; zatwierdzono; [Trasa #28](https://github.com/Sohrom/Trasa/issues/28) |
| Konserwacja CI KokoKod #41 i Trasa #21 — Node.js 24 | QA-066: 12/12 OK (6/6 każda aplikacja), brak uwag; zatwierdzono; [KokoKod #15](https://github.com/Sohrom/KokoKod/issues/15), [Trasa #26](https://github.com/Sohrom/Trasa/issues/26) |
| KokoKod 2.6–2.6.2 — K13 | Wycofane eksperymenty; [KokoKod #9](https://github.com/Sohrom/KokoKod/issues/9) — anulowane z powodu ograniczeń Androida i aparatu, priorytet stabilności; QA-065 anulowany, powrót do 2.5 (263), #40 udana |
| KokoKod 2.5 (#36) — K12 i turkusowe oznaczenie aktualnej wersji | QA-064: 13/13 OK; zatwierdzona, brak uwag; [KokoKod #8](https://github.com/Sohrom/KokoKod/issues/8) |
| Trasa 3.0 (#20) — uproszczenie menu i edycja daty w archiwum | QA-063: 49/49 OK; stabilne wydanie główne; [Trasa #23](https://github.com/Sohrom/Trasa/issues/23) |
| Trasa 2.9 (#18) — T17 i naprawa edytora | QA-062: 27/27 OK; finalna, stabilna; [Trasa #12](https://github.com/Sohrom/Trasa/issues/12), [Trasa #21](https://github.com/Sohrom/Trasa/issues/21) |
| Trasa 2.8.2 (#17) — czytelniejszy podgląd uwag | QA-061: zakres zaakceptowany zbiorczo; osobny błąd edytora w #21; [Trasa #19](https://github.com/Sohrom/Trasa/issues/19) |
| Trasa 2.8.1 (#16) — T20, wybór daty i kalendarz zgodny z motywem | QA-060: 18/18 OK (zbiorcze potwierdzenie autora); zatwierdzona; [Trasa #13](https://github.com/Sohrom/Trasa/issues/13) |
| Trasa 2.7.1 (#14) — uchwyty i uwagi tylko dla checkboxów | QA-059: 10/10 OK; zatwierdzona, brak uwag; [Trasa #15](https://github.com/Sohrom/Trasa/issues/15) |
| Trasa 2.7 (#13) — T11 i T16 | QA-058: 31/31 OK; zatwierdzona; [Trasa #10](https://github.com/Sohrom/Trasa/issues/10), [Trasa #11](https://github.com/Sohrom/Trasa/issues/11) |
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

Patrz [AGENTS.md](AGENTS.md) i [BRAND.md](BRAND.md). Don't mess with Kicia jest w trakcie rozwoju ALPHA 0.1.3.

*Nie każdy pomysł musi zostać wydziobany. Każde wdrożenie powinno zostać sprawdzone pazurem.*


## Numeracja wydań Trasy — decyzja autora
Runda R3 (siedem wybranych funkcji) pozostaje w serii 3.9.x. R3-01 rozpoczął serię od 3.9 (30900), build #47. Wszystkie siedem wybranych funkcji zostało wdrożonych, a zakres objęto raportem QA-082 na 3.9.8.1 (#76). Od 3.9.9 obowiązuje etap stabilizacji: 3.9.9.1, 3.9.9.2, 3.9.9.3 itd. wyłącznie poprawki istniejących funkcji, kosmetyka i optymalizacja. Aktualny kandydat to 3.9.9.2 (#80), QA-083 oczekuje. Ukończenie puli nie jest zgodą na wydanie 4.0: przejście do 4.0 wymaga odrębnej, wyraźnej decyzji autora. Dotychczasowe zasady QA i dystrybucji STABLE pozostają bez zmian. Decyzja dokumentacyjna, bez zmiany kodu, numeru aktualnego kandydata ani uruchamiania kompilacji.


Łatki czteroczłonowe Trasy: 3.9.1.1 nie zużywa numeru kolejnej funkcji (3.9.2). Nowe kody Android: 3090101 dla 3.9.1.1, 3090200 dla 3.9.2; szczegóły w AGENTS.md Trasy.
