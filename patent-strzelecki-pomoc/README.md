# Patent PZSS — pomoc dydaktyczna

Prosta, statyczna, samodzielna strona (HTML/CSS/JS, bez build-stepu) dla kandydatów
na patent strzelecki PZSS. Zawiera:

- wykaz aktualnych aktów prawnych niezbędnych do nauki (ustawa o broni i amunicji,
  Kodeks karny, rozporządzenia wykonawcze, regulamin patentowy PZSS) z linkami do
  ISAP / ELI / PZSS oraz bezpośrednimi linkami do PDF,
- skrót zasad egzaminu patentowego (część teoretyczna i praktyczna, warunki
  przystąpienia),
- linki do niezależnych serwisów z testami próbnymi,
- krótkie FAQ.

To projekt **całkowicie niezależny** od repozytorium `MOJA-STRONA` (strony klubu
Sagittarius Gogolin) — wykorzystuje jedynie jedno zdjęcie treningowe z folderu
`assets/` tamtego repozytorium (skopiowane lokalnie do `assets/hero-trening.jpg`,
za zgodą w ramach tego zadania) oraz własny, odrębny design.

## Rozwój lokalny

Brak zależności i build-stepu — wystarczy otworzyć `index.html` w przeglądarce
albo uruchomić dowolny serwer statyczny, np.:

```bash
python3 -m http.server 8000
```

## Treści prawne

Strona ma charakter pomocniczy i nieoficjalny. Linki prowadzą do oficjalnych,
aktualizowanych źródeł (isap.sejm.gov.pl, eli.gov.pl, pzss.org.pl) — nie kopiujemy
treści aktów prawnych na stałe, aby uniknąć dezaktualizacji.
