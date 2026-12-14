[English](README.md) | [Polski](README.pl.md)

# UI

Oceń zrzut ekranu lub popraw istniejący interfejs. Skill sprawdza, czy proponowana zmiana ułatwi użytkownikowi wykonanie zadania. Jeśli ekran działa dobrze, może zostawić go bez zmian.

## Jak zacząć

[Dodaj marketplace](../../README.md#polski) i zainstaluj `ui@agents-plugins-marketplace`. Otwórz projekt w VS Code i poproś Copilot Chat o ocenę lub poprawki.

> Użyj ui-unslop do oceny zrzutu ekranu finalizacji zamówienia. Wyjaśnij, co może utrudnić zakup. Nie zmieniaj plików.

> Użyj ui-unslop, żeby poprawić formularz importu. Zachowaj kolory marki. Sprawdź obsługę klawiaturą i porównaj widok mobilny przed zmianą i po niej.

W czacie bez obsługi pluginów załącz [SKILL.md](skills/ui-unslop/SKILL.md), [pliki z regułami](skills/ui-unslop/references) i zrzut ekranu bez danych poufnych. Sam zrzut nie wystarczy do sprawdzenia działania kontrolek.

## Jak sprawdzić wyniki

Uruchom [zestaw Wazy dla ui-unslop](../../evals/ui-unslop/eval.yaml) z głównego katalogu repozytorium marketplace. Oczekiwane zachowanie znajdziesz w opisach scenariuszy.

```bash
waza preflight --workspace
waza run ui-unslop
```

Inspiracją był tekst [LLM UI Smells & How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) autorstwa birep. Skill korzysta z lokalnych reguł.
