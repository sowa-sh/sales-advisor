# Pipeline: etapy, prawdopodobieństwa, kwalifikacja

Prawdopodobieństwa i progi poniżej są domyślne i pochodzą z praktyki autora w jednej spółce. To wybór
autora, a nie statystyka sprzedaży. Wartości zapisane w `company-context.md` je zastępują.

## Etapy (kolumna `etap` w `sprzedaz/pipeline.csv`)

| Etap | Znaczenie | Domyślne `prawdopodobienstwo` |
|---|---|---|
| `lead` | zapytanie, brak rozmowy o zakresie | 5% |
| `kwalifikacja` | rozmowa odbyta, potrzeba i budżet potwierdzone | 15% |
| `oferta` | oferta wysłana | 30% |
| `negocjacje` | klient negocjuje warunki albo zakres | 50% |
| `umowa` | umowa uzgodniona, czeka na podpis | 80% |
| `wygrana` | umowa podpisana: dodaj wpis w indeksie `umowy/klienci/` i zostaw wiersz z etapem | 100% |
| `przegrana` | odmowa albo brak odpowiedzi po 2 follow-upach: wpisz powód w `uwagi` | 0% |

Odpowiedniki etapów w narzędziu CRM opisuje [konsola.md](konsola.md).

Prawdopodobieństwo inne niż domyślne wpisuj tylko z uzasadnieniem w `uwagi`. Przykład: przetarg
publiczny z kilkoma oferentami dostaje wartość niższą.

Wartość ważona = `wartosc_pln_netto` × `prawdopodobienstwo`. Dla walut obcych użyj bieżącego średniego
kursu NBP, podaj numer tabeli i datę, oznacz 🟡. To wycena zarządcza, a nie podatkowa.

## Kwalifikacja przed ofertą

- **Potrzeba:** konkretny problem i termin po stronie klienta.
- **Budżet:** potwierdzony rząd wielkości. W sektorze publicznym: zabezpieczone środki i tryb
  zamówienia.
- **Decydent:** kto podpisuje i kto akceptuje odbiór.
- **Płatność:** wiarygodność (rejestry publiczne, historia ze spółką), waluta, kraj. Poza UE dochodzi
  ryzyko egzekucji należności.
- **Dopasowanie:** czy projekt buduje na produkcie albo kodzie spółki (ponowne użycie, przychód
  powtarzalny po wdrożeniu), czy jest jednorazową usługą.
- **Pojemność:** czy zespół zrealizuje projekt w terminie bez zagrożenia dla obecnych umów. To pytanie
  do zarządu: `[PYTANIE → ZARZAD]`.

## Standard płatności dla projektów

- Zaliczka przy podpisie, typowo 20–30%, transze za kamienie milowe, ostatnia przy odbiorze.
- Odbiór milczący po upływie terminu na uwagi.
- Krótki termin płatności faktury, odsetki i prawo wstrzymania prac zapisane w umowie. Brzmienie
  klauzul ocenia `PRAWNIK`.
- Przykład harmonogramu (zmyślony): 30% przy podpisie, 30% po odbiorze pierwszego etapu, 40% przy odbiorze końcowym.

Zakres 20–30% to praktyka autora. Jeśli spółka ma własny standard w `company-context.md`, obowiązuje on.

## Prognoza wpływów

Dla każdej szansy od etapu `oferta` w górę:

1. Rozpisz transze na miesiące według kolumny `termin` i harmonogramu płatności.
2. Pomnóż każdą transzę przez prawdopodobieństwo.
3. Zsumuj miesiące i pokaż tabelę z obliczeniem, a nie samą sumę.

Wynik przekaż `CFO` jako „wpływy ważone z pipeline”, osobno od pewnych wpływów z wystawionych faktur.
