[English](README.md) | [Polski](README.pl.md)

# Second Brain (`second-brain@agents-plugins-marketplace`)

Zamień dowolny pusty folder w przenośny, 5-folderowy Second Brain w VS Code z GitHub Copilot.

## Skille w `second-brain`

| Skill | Kiedy używać |
|---|---|
| `brain-onboard` | Zakładanie nowego folderu Second Brain lub aktualizacja Twojego profilu |
| `brain-ingest` | Kompilowanie notatek z `inbox/` w powiązane strony w `knowledge/` |
| `brain-query` | Zadawanie pytań na podstawie `knowledge/` z cytowaniem źródeł i jawną listą luk |
| `brain-project` | Uruchamianie lub aktualizowanie lekkiego projektu w `projects/` |
| `brain-check` | 5-punktowy audyt struktury `knowledge/` i `projects/` bez modyfikowania plików |
| `unslop` | Usuwanie AI-owych klisz, żeby notatki, podsumowania i aktualizacje brzmiały jak napisane przez człowieka |

## Instalacja w VS Code (3 kroki, bez terminala)

### Krok 1: Dodaj marketplace w VS Code

1. Otwórz **VS Code**.
2. Otwórz edytor **Agent Customizations** (z menu widoku Chat albo z Command Palette: `Chat: Open Agent Customizations`).
3. Wejdź w **Browse** -> **Configure Marketplaces** -> **Add Marketplace**.
4. Wpisz nazwę tego repozytorium:

```text
Marcin-Duszynski/agents-plugins-marketplace
```

### Krok 2: Zainstaluj `second-brain`

1. W **Agent Customizations -> Browse** znajdź **second-brain** (`second-brain@agents-plugins-marketplace`).
2. Kliknij **Install**.

### Krok 3: Otwórz pusty folder i uruchom `brain-onboard`

1. W VS Code wybierz **File -> Open Folder...** i wskaż nowy, pusty folder (np. `my-second-brain`).
2. Otwórz **Copilot Chat**.
3. Wpisz:

```text
Run brain-onboard to set up my Second Brain.
```

`brain-onboard` tworzy strukturę 5 folderów, włącza obsługę zagnieżdżonych plików `AGENTS.md` w `.vscode/settings.json`, przeprowadza Cię przez krótkie ustawienie profilu i proponuje opcjonalne 2-minutowe ćwiczenie na dwóch przykładowych notatkach.

## Obszary wiedzy (`knowledge/`)

Tematy zapisuj w `knowledge/<area>/<topic>.md`, na przykład `knowledge/delivery/uat-planning.md`. Główny plik `knowledge/index.md` zawiera listę obszarów. Każdy obszar ma własny `index.md` z linkami do tematów. Nazwy katalogów obszarów są po angielsku i powstają dopiero wtedy, gdy są potrzebne (nie podczas startowego setupu). Istniejące strony w katalogu głównym `knowledge/` zostają na miejscu, dopóki nie zatwierdzisz ich przeniesienia.

## Ćwiczenie krok po kroku

Przejdź przez [Ćwiczenie krok po kroku](docs/step-by-step-lab.pl.md) (~25 minut, bez terminala), aby przećwiczyć wszystkie sześć skilli na dołączonych przykładowych notatkach.
