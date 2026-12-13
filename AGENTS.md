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

## Utrzymanie porządku w repozytoriach

- Po zatwierdzeniu wydania rozlicz powiązane Issues i PR na podstawie rzeczywistego zakresu, historii commitów oraz wyników QA. Nie pozostawiaj zakończonych etapów jako aktywnych zadań, ale nie zamykaj niepotwierdzonych kryteriów ani odłożonych prac. Zachowuj opis historyczny i przyczynę zamknięcia; nie oznaczaj administracyjnego zamknięcia jako osobnego testu fizycznego.
- Przed usunięciem gałęzi sprawdź jej końcowy SHA, osiągalność z zachowywanych referencji, otwarte PR, zależności workflow, manifestów dystrybucji i tagów. Zachowaj main, aktywne gałęzie QA oraz gałęzie potrzebne do odtworzenia zatwierdzonych wydań. Nie wymuszaj scalenia, nie przepisuj historii i nie usuwaj tagów tylko dla porządku.
- Rozbieżność main i ostatniego wydania TESTING oceniaj według zmian, a nie samej liczby commitów. Przed kolejną implementacją potwierdź aktualną bazę kodu, konfigurację budowania i dystrybucji oraz rosnący versionCode. Nie publikuj APK z powodu samego porządkowania dokumentacji.
- W publicznych Issues, README, Release i innych opisach nie umieszczaj danych pracy ani szczegółów sekretów. Zgłoszenia wymagające prywatnych materiałów diagnostycznych należy obsłużyć w odpowiednim prywatnym repozytorium.

## Oficjalna dystrybucja — odrębna akceptacja STABLE

- Publiczny katalog: https://github.com/Sohrom/Kura-Software-Enterprise. KokoKod i Trasa są zarejestrowane. Przy pierwszym stabilnym wydaniu nowej aplikacji zapytaj autora raz, czy włączyć ją do katalogu. Później nie pytaj ponownie.
- Kompletne QA potwierdza testowany zakres, ale nie jest automatycznie zgodą na publiczne STABLE. Publikuj dopiero po wyraźnej akceptacji autora dla danego wydania. Nie myl udanego CI z QA. Nie publikuj wersji testowych, wycofanych, eksperymentalnych ani niezatwierdzonych.
- Po QA i odrębnej akceptacji STABLE w zarejestrowanym projekcie uzupełnij prywatny `distribution/stable.json` dokładnym run ID, artifact ID i SHA-256 archiwum, SHA commita, wersją i versionCode, nazwą artefaktu i APK, wynikiem QA oraz zwięzłym publicznym opisem. Ustaw security_reviewed=true tylko po faktycznej kontroli bezpieczeństwa wydania. Brak bezpiecznego APK, tokenu lub artefaktu blokuje publikację, lecz nie zmienia rzeczywistego statusu QA. Nie wymagaj ponownej zgody, jeśli autor już wyraźnie dopuścił dane wydanie STABLE.
- Commit aktualizujący `distribution/stable.json` na main NIE może zawierać [skip ci] (wyjątek od reguły dokumentacyjnej). Uruchamia wyłącznie workflow publikacji; nie przebudowuje APK. Sprawdź przebieg publikacji i dostępność publicznego APK, zanim zadeklarujesz sukces.
- Prywatny workflow pobiera wyłącznie dokładny artefakt QA, sprawdza hash, podpis, pakiet, wersję oraz brak trybu debug. Publikuje do osobnego stabilnego wydania per aplikacja, weryfikuje zdalne pliki, aktualizuje README i dopiero wtedy usuwa wcześniejszy APK oraz checksumę z publicznego wydania. Zachowaj prywatną historię, podpis i dane. Artefakty Actions wygasają, więc do długoterminowej archiwizacji trzeba używać trwałych prywatnych Releases.
- Token KSE_DISTRIBUTION_TOKEN: dostęp wyłącznie do publicznego repozytorium, Contents read/write, w Secrets zarejestrowanego prywatnego repozytorium; nigdy nie umieszczaj go w kodzie, logach ani na czacie. Nie kopiuj do publicznego katalogu prywatnego kodu, map obfuskacji, kluczy, raportów QA ani szczegółów wewnętrznych. APK nie daje gwarancji ochrony przed dekompilacją.

## Kanon graficzny gry Don't mess with Kicia

Przy każdej pracy nad grą, również w nowej sesji, odczytaj [zatwierdzony kanon Kici i Misia](docs/dont-mess-with-kicia/CHARACTERS.md) oraz oryginalną kartę referencyjną wskazaną w tym dokumencie. Obraz jest nadrzędny wobec opisów. Zachowuj wygląd i wzajemne proporcje postaci, a zmieniaj jedynie stroje, mimikę, pozy i inne elementy potrzebne w scenie. Nie zastępuj kanonu nową generacją. Po założeniu repozytorium gry skopiuj dokument i niezmienioną kartę, a w jego AGENTS.md zapisz ten obowiązek. Jeśli obraz nie jest dostępny, poproś o oryginał zamiast odtwarzać go z pamięci. Autor zatwierdził realizację 01.12.2026. Aktualnym źródłem roboczym jest [prywatne repozytorium gry](https://github.com/Sohrom/Dont-mess-with-Kicia), jego AGENTS.md oraz lokalna dokumentacja kanonów. Kopie publiczne zachować bez zmian do decyzji autora. ALPHA 0.1.3 jest w prywatnych testach; brak publicznej dystrybucji.

### Biblioteka emocji i rang

Przy pracy nad mimiką, pozami i reakcjami bohaterów korzystaj także z [Emotion Canon v1.0](docs/dont-mess-with-kicia/emotions/README.md) oraz odpowiednich plansz WebP (12/12 zweryfikowanych, 30 stanów na postać). Nie zmieniaj źródłowych plansz ani kolejności stanów bez zgody autora. Bazowa karta postaci pozostaje nadrzędna. Przy implementacji zachowaj również [zatwierdzony kanon 21 rang gracza](docs/dont-mess-with-kicia/PLAYER-RANKS.md) 1:1. Przy zakładaniu repozytorium gry przenieś oba kanony wraz z plikami referencyjnymi.

### Kanon fabularny gry

02.12.2026 zatwierdzono piąty kanon — Story & Gameplay Canon v1.0. Przed każdą pracą nad grą odczytaj prywatne repozytorium Sohrom/Dont-mess-with-Kicia, jego AGENTS.md oraz docs/story/README.md, SCENARIO.md i MECHANICS.md. Rozwijać rozdziały w uzgodnionym zakresie, zachowywać wszystkie zatwierdzone kanony. Nowe założenia tylko po zgodzie autora. Nie publikować fabuły, dialogów, rozwiązań i sekretów na publicznym profilu.

## Prywatne TESTING / publiczne STABLE

Prywatne automatyczne aktualizacje OTA nie są publiczną dystrybucją. Zachowuj rozdzielenie kanałów, certyfikaty i dane użytkownika. KokoKod: TESTING to wariant lekki, STABLE to pełny samodzielny instalator. Nie publikuj lekkiego wariantu publicznie. Publiczne opisy mogą wskazywać wyłącznie liczbę i enigmatyczny charakter easter eggów zaakceptowane przez autora; bez nazw, aktywacji, lokalizacji ani szczegółów technicznych.
