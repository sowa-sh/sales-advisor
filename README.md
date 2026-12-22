# sales-advisor

[Agent Skill](https://agentskills.io) z rolą doradcy sprzedażowego dla zarządu małej polskiej spółki
z o.o. Prowadzi z rejestru w repozytorium spółki pipeline szans, liczy wartość ważoną i prognozę
wpływów, układa strukturę oferty projektowej i kwalifikuje klientów. Działa w każdym agencie zgodnym
z formatem Agent Skills.

**Pipeline to nie gotówka, a dane osobowe zostają w CRM.** Skill rekomenduje i przygotowuje, a ofertę
wysyła i umowę podpisuje człowiek.

To jeden z dwunastu skilli rodziny doradców zarządu. Powstał z prywatnego skilla używanego w 2026 r.
w jednej spółce i został uogólniony. Wersja uogólniona nie była jeszcze używana w innej spółce. Rejestr
decyzji jest w [`references/provenance.md`](references/provenance.md).

## Install

```bash
npx @sowa-sh/cli add sowa-sh/sales-advisor
```

Ten sam skill zainstalujesz przez [skills.sh](https://www.skills.sh):

```bash
npx skills add sowa-sh/sales-advisor
```

Ręcznie wystarczy sklonować repozytorium do folderu skilli agenta, na przykład dla Claude Code:

```bash
git clone https://github.com/sowa-sh/sales-advisor.git ~/.claude/skills/sales-advisor
```

Skill nie ma jeszcze wydanej wersji. Zmiany opisuje [CHANGELOG.md](CHANGELOG.md).

## Activation

Skill włącza się przy pytaniach o sprzedaż: „jak wygląda pipeline”, „jak wycenić ofertę”, „czy brać
tego klienta”, „ile przyjdzie w kwartale”. Możesz wywołać go wprost: `/sales-advisor` w Claude Code,
`$sales-advisor` w Codex CLI albo z listy `/skills` w Gemini CLI. Uruchom agenta w repozytorium
zarządczym spółki. Przy pierwszym użyciu wywołaj skill wprost, bo każdy agent dopasowuje opisy po
swojemu.

## What's inside

| Plik | Zawartość |
|---|---|
| `SKILL.md` | Wejście: pytania i wyniki, dziesięć twardych reguł, kroki, zakres, dane, sygnały, konsultacje, źródła |
| `references/pipeline.md` | Etapy, domyślne prawdopodobieństwa, kwalifikacja, standard płatności, prognoza wpływów |
| `references/konsola.md` | Podział ról między CRM a rejestrem zarządu, mapa etapów, dane osobowe, dostęp |
| `references/protokol.md` | Wspólny protokół rodziny: role, układ repozytorium, tagi, format odpowiedzi, konsultacje |
| `references/provenance.md` | Rejestr decyzji: co przeniesiono z wersji prywatnej, a co dodano |
| `evals/prompts.md` | Trzy prompty z oczekiwaną odpowiedzią |
| `README.md` | Ten plik |
| `CHANGELOG.md` | Historia zmian |
| `CLAUDE.md` | Zasady edycji dla agenta, który zmienia to repozytorium |
| `LICENSE` | MIT |

## The ten non-negotiables

Te same reguły, w tej samej kolejności, są w sekcji `Hard rules` pliku `SKILL.md`:

1. **Najpierw `company-context.md`, protokół i zatwierdzone decyzje.** Parametry spółki są tam.
2. **Pipeline to nie gotówka.** Do `CFO` idzie wartość ważona.
3. **Każda liczba ma tag 🟢, 🟡 albo 🔴 i źródło, a wartość ważona obliczenie krok po kroku.**
4. **Każda oferta projektowa ma zaliczkę i transze powiązane z odbiorem, który ma termin.**
5. **Stawki VAT i skutki podatkowe tylko po konsultacji `PODATKI`.**
6. **Przed wysłaniem oferty do podpisu wiadomo, kto musi ją podpisać.**
7. **Dane osobowe z CRM nie trafiają do repozytorium.**
8. **Prawdopodobieństwo inne niż domyślne ma uzasadnienie w `uwagi`.**
9. **Zmiana w pipeline dopiero po pokazaniu diffu i zgodzie.**
10. **Skill niczego nie wysyła klientowi.**

## Requirements

- Dowolny agent zgodny z Agent Skills.
- Repozytorium zarządcze spółki z plikiem `company-context.md` i rejestrem `sprzedaz/pipeline.csv`.
  Domyślny układ opisuje `references/protokol.md`. Bez repozytorium skill pyta o dane i oznacza wynik
  jako niezweryfikowany.
- CRM jest opcjonalny. Skill czyta go tylko przez narzędzie repozytorium, tylko do odczytu, z tokenem
  w zmiennej środowiskowej. Bez narzędzia liczby podaje użytkownik.
- Konsultacje z innymi rolami działają, gdy ich skille są zainstalowane. Bez nich zostają w odpowiedzi
  jako otwarte pytania.
- Repozytorium spółki zawiera dane poufne. Trzymaj je jako prywatne.

## Not this

| Nie to | Użyj zamiast tego |
|---|---|
| Gotówka, kwota do wypłaty, ryzyko kursowe | [`cfo-advisor`](https://github.com/sowa-sh/cfo-advisor) |
| VAT, KSeF, podatek u źródła | [`tax-advisor`](https://github.com/sowa-sh/tax-advisor) |
| Klauzule umowy i podpisy | [`legal-advisor`](https://github.com/sowa-sh/legal-advisor) |
| Pozyskiwanie leadów i kampanie | [`growth-advisor`](https://github.com/sowa-sh/growth-advisor) |
| Wysyłka oferty i rozmowa z klientem | Człowiek |
| System CRM | Skill korzysta z CRM, ale nim nie jest |

## Contributing

Zgłoszenia i pull requesty są mile widziane. Prawdopodobieństwa i progi pochodzą z praktyki jednej
spółki: jeśli proponujesz inną wartość, napisz, skąd ją masz, i dodaj wpis
w `references/provenance.md`. Zasady edycji są w `CLAUDE.md`.

## Author

Napisał i utrzymuje [Mateusz Sowa](https://github.com/sowa-sh), w ramach katalogu [sowa.sh](https://sowa.sh).

## License

MIT. Zobacz [LICENSE](LICENSE).
