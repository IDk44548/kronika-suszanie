# Kronika ZPiT Suszanie – wersja na telefon

Od 6.12.2026 kronika nie korzysta już z Google Docs. Cała treść leży w repozytorium
(`zrodlo/` – zapis dawnego dokumentu, `photos.json` – wszystkie późniejsze zmiany),
a nowe wpisy, poprawki, zdjęcia i skład dodaje się w trybie kronikarza na stronie.
Po każdej zmianie strona przebudowuje się sama (GitHub Actions → GitHub Pages).

- Nowy rozdział = nagłówek (styl „Nagłówek 1”) albo pogrubiona pierwsza linijka akapitu, np. **12.11 – Bal w Suchej**
- Nowy rok = linijka „Kronika Zespołu Pieśni i Tańca Suszanie 2027”
- Natychmiastowa aktualizacja: zakładka *Actions* → *Aktualizuj kronikę* → *Run workflow*

Lokalnie: `pip install beautifulsoup4 pillow && python build.py` → strona w `site/`.

## Tryb kronikarza
5× stuknij logo (albo dodaj `?edytuj` do adresu) → hasło → potem:
- **zdjęcie** → *Przenieś do…*, *Ukryj*, *Przywróć*,
- **osoba w składzie** → popraw / usuń; *+ Dodaj osobę*,
- **+ Nowy wpis** → rok, data, tytuł, tekst, miejsce w kronice i zdjęcia wybrane z kroniki; wpis można potem edytować i usunąć.
- **✎ Edytuj wpis** na każdej karcie – także wpisy z dawnej kroniki: tytuł, data, tekst, zdjęcia, ukrycie wpisu, „Przywróć wersję oryginalną”.

Zmiany zapisują się w `photos.json` (oryginał w `zrodlo/` zostaje nietknięty) i są u wszystkich po ok. 2 min.
Przy pierwszym zapisie strona poprosi o token GitHuba (Contents: read/write tylko dla tego repo) – zostaje tylko w tym telefonie.
