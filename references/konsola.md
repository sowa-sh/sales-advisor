# CRM spółki a rejestr zarządu

Wiele spółek prowadzi leady i zapytania w osobnym narzędziu: w gotowym CRM albo we własnej konsoli
leadów. Ten plik mówi, co z niego trafia do repozytorium zarządczego, a co zostaje w narzędziu. Opis
pochodzi z praktyki autora z własną aplikacją jednej spółki. Nazwy etapów CRM są przykładowe: mapę
dla swojego narzędzia spółka zapisuje w `company-context.md` albo we własnej wersji tego pliku.

## Podział ról

- **CRM to narzędzie operacyjne.** Jest źródłem prawdy o pracy z leadem: etap, opiekun, wartość,
  follow-up, historia kontaktów.
- **`sprzedaz/pipeline.csv` to widok zarządu.** Trafiają tam tylko szanse istotne dla prognozy
  i decyzji: od rozmowy kwalifikacyjnej w górę oraz przetargi i szanse spoza CRM.
- **Wiersz przeniesiony z CRM ma w `uwagi` odwołanie**, na przykład `lead=<domena>` albo
  `brief=<pierwsze 8 znaków identyfikatora>`. Bez niego przy kolejnej aktualizacji nie da się
  dopasować wiersza do karty.
- **Lejek** (liczba kart w każdym etapie, suma dla każdej waluty) trafia jako tygodniowe agregaty do
  `sprzedaz/konsola.csv`. Właścicielem jest `SPRZEDAZ`, a `GROWTH` cytuje je przy ocenie kanału
  outbound.

## Etapy CRM a `etap` w `pipeline.csv`

| Etap w CRM (przykład) | `etap` w rejestrze | Do `pipeline.csv`? |
|---|---|---|
| nowy lead, kontakt nawiązany, odpowiedź | `lead` | nie, tylko agregaty lejka |
| zapytanie albo brief w toku | `lead` | nie, chyba że wartość przekracza próg reprezentacji łącznej albo klient jest strategiczny |
| wycena orientacyjna wysłana | `lead` | nie, chyba że jak wyżej |
| rozmowa kwalifikacyjna | `kwalifikacja` | **tak** |
| oferta ze stałą ceną wysłana | `oferta`; `negocjacje` i `umowa` rozróżnia tylko rejestr | **tak** |
| wygrana | `wygrana` i wpis w indeksie `umowy/klienci/` | **tak** |
| przegrana | `przegrana`; powód do `uwagi` | tak, jeśli wiersz już był |

Wartość z CRM trafia do `wartosc` i `waluta`. `wartosc_pln_netto` liczy się w rejestrze po kursie NBP
i oznacza 🟡. Brak wartości przy szansie po rozmowie kwalifikacyjnej to sygnał: szansa bez wyceny.

## Dane osobowe: co zostaje w CRM

- Do repozytorium **nie** kopiuj: osób kontaktowych (imiona, e-maile, profile), treści wiadomości,
  notatek, zrzutów ekranu ani adresów e-mail opiekunów. W rejestrze opiekun to rola albo inicjały.
- Nazwę firmy, domenę, rynek, wartość i etap można przenieść: to dane firmy, a nie osoby.
  Jednoosobowa działalność z imieniem i nazwiskiem w nazwie trafia do rejestru tylko jako domena.
- Do raportu tygodniowego i na kanał zarządu trafiają agregaty lejka i szanse z `pipeline.csv`, a nie
  lista leadów.
- Jeśli CRM usuwa stare leady, repozytorium nie może być kopią zapasową tych danych.

## Dostęp

- Skill czyta CRM tylko przez narzędzie repozytorium, jeśli takie jest, i tylko do odczytu. Narzędzie
  powinno zwracać to, co widać na tablicy etapów: liczby, sumy dla każdej waluty i karty bez danych
  osób kontaktowych.
- Token dostępu trzyma zmienna środowiskowa. Nie zapisuj go w repozytorium ani w odpowiedzi.
- Surowej odpowiedzi z CRM nie zapisuj do repozytorium. Zapisuj tylko agregaty, po zgodzie
  użytkownika.
- Bez narzędzia poproś użytkownika o liczby dla każdego etapu i o listę szans po rozmowie
  kwalifikacyjnej, bez danych osób.
- Brak wiersza z bieżącą datą w `sprzedaz/konsola.csv` oznacza, że pobranie się nie udało. Odpowiedz
  🔴 „brak danych” i nie zgaduj.
- Jeśli narzędzie zwraca tylko część kart, liczby i sumy mogą być pełne, a lista nie. Napisz to
  w odpowiedzi.
