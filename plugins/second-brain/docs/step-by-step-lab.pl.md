[English](step-by-step-lab.md) | [Polski](step-by-step-lab.pl.md)

# Ćwiczenie krok po kroku: jak używać pluginu Second Brain

To samodzielne ćwiczenie przeprowadza przez wszystkie sześć skilli z `second-brain@agents-plugins-marketplace` w około 25 minut. Nie wymaga terminala ani znajomości programowania.

## Co przećwiczysz

| Krok | Skill | Co zrobisz | Czas |
|---|---|---|---:|
| 1 | `brain-onboard` | Utworzysz strukturę 5 folderów, ustawisz `system/about.md` i załadujesz 2 przykładowe notatki | 8 min |
| 2 | `brain-ingest` | Skompilujesz obie notatki do `knowledge/` i wyłapiesz sprzeczność dat | 5 min |
| 3 | `brain-query` | Zadasz pytanie z kilku notatek i sprawdzisz cytaty oraz sekcję `## Gaps` | 5 min |
| 4 | `brain-project` | Założysz lekki projekt i dopiszesz jedną decyzję | 5 min |
| 5 | `brain-check` | Uruchomisz audyt stanu `knowledge/` i `projects/` bez modyfikacji plików | 2 min |
| 6 | `unslop` | Przepiszesz napuszony komunikat na prosty, konkretny tekst | 2 min |

## Zanim zaczniesz

- Masz otwarty VS Code z zalogowanym GitHub Copilot Chat.
- Masz zainstalowany plugin `second-brain@agents-plugins-marketplace` (zobacz [README.pl.md](../README.pl.md)).
- **Zasada bezpieczeństwa danych:** używaj wyłącznie fikcyjnych notatek lub informacji dopuszczonych w Twojej organizacji dla wybranego modelu Copilot. Nie wklejaj poufnych danych klientów, wrażliwych danych osobowych ani haseł/kluczy.

---

## Krok 1: Utwórz folder z `brain-onboard`

1. W VS Code wybierz **File -> Open Folder...** i otwórz nowy, pusty folder (np. `my-second-brain`).
2. Otwórz **Copilot Chat** i wklej:

```text
Run brain-onboard to set up my Second Brain.
```

3. Przeczytaj komunikat o bezpieczeństwie danych, zanim odpowiesz na pytania o profil.
4. Wybierz **Path B (Short interview)** (albo wklej istniejący opis mocnych stron dla Path A) i odpowiedz na pytania Q1–Q4.
5. Przejrzyj proponowaną treść `system/about.md`. Wpisz `save`, dopiero gdy wszystko się zgadza.
6. Gdy Copilot zaproponuje **2-minutowe ćwiczenie na start**, potwierdź (`yes`).

### Sprawdź swój folder w VS Code Explorer

Powinny pojawić się:
- `AGENTS.md` (główna instrukcja)
- `.vscode/settings.json` z wpisem `"chat.useNestedAgentsMdFiles": true`
- `inbox/` z dwoma przykładowymi plikami:
  - `sample-meeting-notes-kickoff.md`
  - `sample-email-venue-update.md`
- `projects/index.md` i `projects/AGENTS.md`
- `knowledge/index.md`, `knowledge/log.md` i `knowledge/AGENTS.md`
- `outputs/`
- `system/about.md`, `system/brain.md`, `system/limits.md` i `system/raw/`

---

## Krok 2: Skompiluj skrzynkę z `brain-ingest`

1. W **Copilot Chat** wklej:

```text
Run brain-ingest on the sample notes in inbox/.
```

2. **Zatrzymaj się i przeczytaj plan.** Copilot wypisze, jakie strony chce utworzyć lub zaktualizować w `knowledge/`, i wskaże konflikt dat między dwiema notatkami:
   - Notatki z kickoffu: **wtorek przyszłego tygodnia** (budżet $4,500)
   - Mail z aktualizacją miejsca: **czwartek tego samego tygodnia** zamiast wtorku (wycena $4,200). `brain-onboard` wylicza konkretne daty w dniu uruchomienia ćwiczenia.
3. Odpowiedz `yes`, aby zatwierdzić plan.

### Co sprawdzić po kompilacji

- Otwórz nowe strony tematyczne w `knowledge/<area>/`:
  - Frontmatter YAML zawiera `status: draft`, `last_updated` i `sources`.
  - Fakty mają cytaty `[source: ...]`.
  - Konflikt dat jest oznaczony blokiem `> CONTRADICTION:` cytującym oba pliki, zamiast po cichu nadpisywać starszą datę.
  - Linki do innych stron są zwykłymi względnymi linkami Markdown (`[Nazwa strony](./nazwa-strony.md)`), które można kliknąć z Ctrl/Cmd w VS Code.
- Otwórz `knowledge/index.md`, indeks wybranego obszaru oraz `knowledge/log.md`. Indeksy linkują do nowego obszaru i tematów, a log odnotowuje operację.
- Sprawdź `inbox/` (teraz pusty) i `system/raw/` (przechowuje dwa oryginalne, niezmienione pliki).

---

## Krok 3: Zadaj pytanie z kilku notatek przez `brain-query`

1. W **Copilot Chat** wklej:

```text
Run brain-query: What is the current plan and budget for the quarterly offsite, where do my notes disagree, and what is still unresolved?
```

2. Przeczytaj odpowiedź na czacie, a potem otwórz nowy plik Markdown w `outputs/YYYY-MM-DD-...md`.

### Co sprawdzić po zapytaniu

- Każde stwierdzenie faktu ma cytat `[source: ...]`.
- Plik kończy się dwiema wymaganymi sekcjami:
  - `## What this is built on` — linki do stron w `knowledge/` i surowych źródeł.
  - `## Gaps` — jawna lista otwartych pytań (np. wymagania dietetyczne i udział osób zdalnych w popołudniowych warsztatach) zamiast zgadywania.
- `knowledge/log.md` nie zmienia się przy samym zapytaniu. Wpis `update` pojawia się tylko wtedy, gdy zatwierdzisz dopisanie syntezy z powrotem do `knowledge/`.
- Copilot pyta o zgodę, zanim zapisze nową syntezę w `knowledge/` — decyzja należy do Ciebie.

---

## Krok 4: Uruchom i zaktualizuj projekt z `brain-project`

Teraz poprowadź wyjazd kwartalny jako aktywny projekt w `projects/`.

### 4a. Start projektu

1. Wklej:

```text
Run brain-project to start a new project called Quarterly Offsite.
```

2. Odpowiadaj na krótkie pytania jedno po drugim. Zwróć uwagę, że przy niejasnej odpowiedzi Copilot dopyta raz (albo wpisze *„I don't know yet”* w **Open questions**).
3. Przejrzyj szkic `projects/quarterly-offsite/brief.md` i odpisz `save`.

### 4b. Zapisz jedną aktualizację

1. Wklej:

```text
Run brain-project to update Quarterly Offsite: Operations confirmed the proposed Thursday date in the sample venue email is final and vegetarian catering is booked. We still need to decide on hybrid streaming by Friday.
```

### Zatwierdzanie przeglądu dokumentu

Po przeczytaniu briefu lub datowanej notatki napisz: *„The documents look correct.”* Copilot wskaże ścieżki plików i zapyta, czy zmienić ich status na `reviewed`. Po potwierdzeniu zaktualizuje status, nie ruszając surowych notatek ani starszych wpisów w logu. Nie musisz ręcznie edytować YAML.

### Co sprawdzić po aktualizacji projektu

- `projects/quarterly-offsite/` zawiera `brief.md`, `log.md` oraz datowaną notatkę `YYYY-MM-DD-....md` ze statusem `for_review` (lub `reviewed` po Twoim potwierdzeniu).
- `projects/quarterly-offsite/log.md` ma najnowszy wpis na **górze**, z opisem **What changed** i **Why** (bez edytowania starszych wpisów).
- `projects/index.md` pokazuje zaktualizowaną datę i nagłówek.

---

## Krok 5: Audyt stanu z `brain-check`

1. Wklej:

```text
Run brain-check across my Second Brain.
```

### Co sprawdzić

- Raport dzieli znaleziska na `ERROR`, `WARN` i `Suggested next`.
- Wskazuje nierozwiązaną sprzeczność `> CONTRADICTION:` w `knowledge/`, nie edytując żadnych plików w `knowledge/` ani `projects/`.
- Kończy się przypomnieniem z `system/limits.md`: czysty audyt struktury **nie** dowodzi, że fakty są prawdziwe — ważne ustalenia zawsze weryfikuj w `system/raw/`.

---

## Krok 6: Przetestuj `unslop` na surowym tekście

`unslop` działa automatycznie przy tworzeniu notatek w `outputs/`, `projects/` i `knowledge/`. Możesz go też wywołać bezpośrednio na dowolnym tekście.

1. Wklej:

```text
Use unslop to rewrite this stakeholder update in plain English:
"In today's fast-paced environment, it is important to note that we are leveraging holistic synergies to seamlessly streamline our quarterly offsite paradigm. Not only have we elevated venue alignment, but we are also fostering transformative outcomes across the broader landscape."
```

### Co sprawdzić

- Przepisany tekst zaczyna się od konkretu, usuwa korporacyjne klisze (*leveraging, holistic, seamlessly, paradigm, landscape*) i zachowuje prosty, bezpośredni ton.

---

## Rozwiązywanie problemów

- **Copilot nie rozpoznaje `brain-onboard`:** otwórz **Agent Customizations -> Installed** w VS Code i upewnij się, że `second-brain` jest zainstalowany i włączony. Jeśli dopiero go zainstalowałeś, zrestartuj sesję Chat.
- **Zagnieżdżone pliki `AGENTS.md` są ignorowane:** sprawdź `.vscode/settings.json` i upewnij się, że zawiera `"chat.useNestedAgentsMdFiles": true`.
- **Chcesz później zaktualizować profil?** Uruchom `brain-onboard` ponownie w tym samym folderze — sprawdzi nieaktualne reguły, podsumuje `system/about.md` i zmieni tylko to, co zatwierdzisz.
- **Zaktualizowałeś plugin w istniejącym Second Brain?** Uruchom ponownie `brain-onboard` w tym folderze — porówna Twoje pliki instrukcji z nowymi szablonami i poprosi o zgodę przed zmianami.
