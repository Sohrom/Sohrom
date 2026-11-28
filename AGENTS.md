# Standard utrzymania Kura Software Enterprise

Autor: Robert Kurzyński (Sohrom). Oficjalna nazwa marki: Kura Software Enterprise ..by Sohrom.

## Obowiązkowy przebieg zmian

1. Przed modyfikacją sprawdź aktualny stan gałęzi domyślnej, dokumentację projektu, instrukcje AGENTS.md, ostatnią wersję, wynik kompilacji i dostępne raporty testowe. Nie opieraj się na starym kontekście, gdy można sprawdzić źródło.
2. Wprowadzaj wyłącznie zamówione zmiany. Zachowuj zgodność aktualizacji, podpisy, pakiety, dane użytkownika, integracje i dotychczasowe funkcje. Nie zmieniaj numeru wersji wbrew decyzji autora.
3. Razem ze zmianami aktualizuj README.md, CHANGELOG.md, dokumentację techniczną, opis instalacji, integracji, instrukcje budowania i dokumenty wersji, jeśli są istotne. Utrzymuj historię; nie usuwaj starych wpisów. W aplikacji zachowaj uzgodnioną treść historii zmian, w tym dyskretne wpisy o ukrytych funkcjach.
4. Przy wydaniu sprawdź faktyczny status CI, link do kompilacji, artefakt APK, podpis według istniejących procedur i rozróżnij wersję źródłową od ostatniej zatwierdzonej. Test fizyczny zapisuj dopiero po rzeczywistym raporcie użytkownika. Poprawki przy tym samym numerze wersji rozróżniaj numerem kompilacji i SHA commita.
5. Po istotnej zmianie, wydaniu, nowym projekcie, zmianie technologii, zakresu lub statusu uzupełnij publiczne README repozytorium Sohrom/Sohrom. Drobne wewnętrzne poprawki nie wymagają przepisywania profilu, jeśli opis pozostaje aktualny. Nie publikuj niepotwierdzonych informacji, danych klientów, sekretów, kluczy, szczegółów easter eggów ani prywatnego kodu. Nie zmieniaj widoczności repozytoriów bez zgody.
6. Zweryfikuj zapis zmian we wszystkich dotkniętych repozytoriach. Zmiany wyłącznie dokumentacyjne oznacz [skip ci]; nie generuj niepotrzebnych APK. Jeśli brakuje dostępu lub kompilacja jest w toku, podaj rzeczywisty stan i nie deklaruj sukcesu.

## Nowe projekty

Przy tworzeniu nowego repozytorium przygotuj spójne README.md (cel, funkcje, stan, autor, technologie, instalacja, obsługa, integracje, budowanie i testy), CHANGELOG.md, AGENTS.md z odsyłaczem do niniejszego standardu, a w miarę potrzeb dokumentację techniczną, raporty testów i instrukcję podpisu bez sekretów. Dodaj nowy projekt do publicznego profilu z opisem dopasowanym do jego widoczności. Licencję i publikację kodu ustal z autorem; nie zakładaj publicznej licencji.

## Identyfikacja i styl

Stosuj [BRAND.md](BRAND.md) oraz oryginalne [zasoby marki](assets/brand/). Nie przerysowuj znaku ani typografii na oko. Zachowuj charakterystyczny styl KSE: techniczny, rzetelny, praktyczny, z humorem i kurzym pazurem. Na profilu przedstawiaj rolę Sohroma oraz wsparcie AI uczciwie. Opisy mają być czytelne, aktualne i użyteczne, nie tylko dekoracyjne.

Standard obowiązuje przy pracach nad projektami KSE wykonywanych w przyszłych sesjach; nie oznacza samoczynnego monitorowania GitHuba w tle.

## Zarządzanie zadaniami i zmianami

- Nowe pomysły zapisuj jako Issues w Sohrom/Sohrom; błędy i zmiany istniejących aplikacji w ich właściwych repozytoriach. Przed utworzeniem sprawdzaj duplikaty. Zgłoszenie backlogu nie jest zgodą na implementację.
- Istotne zmiany kodu: powiązane zgłoszenie, osobna gałąź, Pull Request z zakresem i planem testów. Ustal z autorem etap akceptacji przed scaleniem do main. Nie deklaruj niezależnej recenzji, jeżeli jej nie było. Zwykłe aktualizacje dokumentacji mogą być commitowane bezpośrednio z [skip ci].
- Statusy: Backlog → Do wykonania → W trakcie → Testowanie → Zakończone. Nie oznaczaj prac jako zakończonych przed potwierdzeniem wymaganych testów; w razie błędu wróć do realizacji. Zapisuj rzeczywiste wyniki i identyfikatory kompilacji.
- Zamykaj Issue po zakończeniu zakresu i aktualizacji dokumentacji. Uzupełniaj ROADMAP.md, profil i statusy zgłoszeń przy istotnych zmianach. Szczegóły prywatnych projektów pozostają w prywatnych repozytoriach. Jeśli właściciel utworzy natywną tablicę GitHub Projects, można powiązać z nią istniejące Issues; ROADMAP.md nie udaje takiej tablicy.
