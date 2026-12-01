# Emotion Canon v1.0 — Kicia i Miś

Don't mess with Kicia · Kura Software Enterprise

**Status: ZATWIERDZONY I ZWERYFIKOWANY — Emotion Canon v1.0, 01.12.2026.** Wszystkie 12 plansz wgrano na main w commicie `a4859dfd6f52e95f8760630299eadbc5eb530d5e`. Porównanie rozmiarów i identyfikatorów Git blob SHA-1 z przygotowanym archiwum ZIP: 12/12 zgodnych bajtowo. Wszystkie pliki WebP, 1536 × 1087 px. Bez zmian nazw, obrazów i kolejności bez wyraźnej zgody autora.

Nadrzędny kanon wyglądu: [CHARACTERS.md](../CHARACTERS.md) i [kicia-mis-canon.webp](../kicia-mis-canon.webp). Plansze emocji uzupełniają go o mimikę, gesty i pozy, nie zastępują pierwotnego wzoru. Zachować te same postacie, ich proporcje, rysy i bazowe stroje. Drobne różnice skali lub kreski ujednolicić przy przygotowaniu sprite'ów; nie nadpisywać referencji.

## Spis 12 plansz

| Plansza | Kicia | Miś | Emocje od lewej do prawej |
| --- | --- | --- | --- |
| 01 | [kicia-emotions-01.webp](kicia-emotions-01.webp) | [mis-emotions-01.webp](mis-emotions-01.webp) | Neutral, Joy, Excitement, Affection, Pride |
| 02 | [kicia-emotions-02.webp](kicia-emotions-02.webp) | [mis-emotions-02.webp](mis-emotions-02.webp) | Surprise, Curiosity, Confusion, Uncertainty, Embarrassment |
| 03 | [kicia-emotions-03.webp](kicia-emotions-03.webp) | [mis-emotions-03.webp](mis-emotions-03.webp) | Sadness, Regret, Disappointment, Loneliness, Tiredness |
| 04 | [kicia-emotions-04.webp](kicia-emotions-04.webp) | [mis-emotions-04.webp](mis-emotions-04.webp) | Anger, Irritation, Jealousy, Pout, Disgust |
| 05 | [kicia-emotions-05.webp](kicia-emotions-05.webp) | [mis-emotions-05.webp](mis-emotions-05.webp) | Fear, Anxiety, Stress, Relief, Determination |
| 06 | [kicia-emotions-06.webp](kicia-emotions-06.webp) | [mis-emotions-06.webp](mis-emotions-06.webp) | Shyness, Playfulness, Mischief, Suspicion, Flirty |

30 stanów na postać (wliczając Neutral), łącznie 60 wariantów. Wszystkie pliki mają pozostać w formacie WebP, pod podanymi nazwami, bez rekompresji. Są to pełne plansze koncepcyjne, nie gotowe indywidualne sprite'y.

## Wgranie — zakończone

Rozpakować dont-mess-with-kicia-emotion-references-v1.zip. Wgrać bezpośrednio wszystkie 12 plików WebP do tego katalogu (nie ZIP i nie dodatkowy folder). Commit na main: `docs: add Kicia and Mis emotion reference sheets [skip ci]`. Po wgraniu sprawdzić nazwy, liczbę, rozmiary i zgodność z paczką. Nie usuwać README.md. 

## Użycie

Przed pracą nad ilustracjami gry odczytać kanon bazowy oraz właściwą planszę emocji; stosować wspólne angielskie identyfikatory stanów według tabeli. Zachować oryginalne grafiki. Po rozpoczęciu implementacji przenieść referencje do dokumentacji repozytorium gry. Nie rozpoczynać implementacji na podstawie samego przygotowania katalogu.

[Issue #7](https://github.com/Sohrom/Sohrom/issues/7).
