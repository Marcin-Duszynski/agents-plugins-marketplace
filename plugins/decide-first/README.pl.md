[English](README.md) | [Polski](README.pl.md)

# Decide First (`decide-first@agents-plugins-marketplace`)

Zatrzymaj AI, zanim podejmie za Ciebie ciche decyzje biznesowe. Ten plugin oddziela fakty od założeń, ogranicza pytania do 5, tworzy półstronicowe zlecenie ze scenariuszami odbioru oraz sprawdza gotowe specyfikacje oczami złośliwego wykonawcy.

> **Bezpieczeństwo danych:** nie wklejaj danych osobowych, nazw klientów ani poufnych stawek do darmowego czatu. Do pracy na prawdziwych danych używaj wyłącznie planu biznesowego z polityką *zero data retention* i umową powierzenia (DPA), a do ćwiczeń zastąp dane opisem ogólnym (np. „dział 6 osób”, „współpracownik B2B”).

## Czym jest Agent Skill?

Agent Skill to wielokrotnego użytku folder z instrukcją (`SKILL.md` oraz opcjonalne pliki pomocnicze w `references/`), który uczy asystenta AI konkretnego procesu pracy. Zamiast za każdym razem wklejać długie prompty, instalujesz lub podpinasz skill raz i wywołujesz go po nazwie.

Traktuj oba te skille jako **punkt startowy**. Przetestuj je na poniższym ćwiczeniu, zobacz, jak działają, a potem dostosuj je do własnego procesu w firmie.

## Skille w `decide-first`

| Skill | Kiedy używać |
|---|---|
| `requirements-clarifier` | Doprecyzowanie krótkiego pomysłu lub zlecenia: rozdzielenie faktów od założeń, maks. 5 pytań do właściciela, półstronicowa specyfikacja i 5 scenariuszy odbioru (`Sytuacja -> Oczekiwany wynik`) |
| `hostile-contractor-review` | Szybki audyt gotowej specyfikacji, PRD lub zlecenia dla wykonawcy: sprzeczności, słowa-pułapki, ciche założenia i 3 ryzyka w pierwszym miesiącu |

Oba skille są napisane po angielsku i automatycznie **odpowiadają w języku tekstu wejściowego** (gdy napiszesz po polsku, odpowiedzą po polsku).

---

## Jak zacząć

> **Ważne przy ręcznym wgrywaniu plików (ChatGPT, Microsoft Copilot, Claude):** każdy skill składa się **zarówno** z pliku `SKILL.md`, **jak i** z zawartości folderu `references/` (`references/guide.md` lub `references/red-flags.md`). Zawsze wgrywaj **wszystkie pliki skilla wraz z folderem `references/`** — pominięcie `references/` obniża jakość wyniku przy dłuższych dokumentach.

### Ścieżka A: VS Code / GitHub Copilot (najprostsza, instalacja jednym kliknięciem)

1. Otwórz **VS Code** i przejdź do **Agent Customizations** (`Chat: Open Agent Customizations`).
2. Wybierz **Browse -> Configure Marketplaces -> Add Marketplace** i wpisz:

```text
Marcin-Duszynski/agents-plugins-marketplace
```

3. Znajdź **decide-first** (`decide-first@agents-plugins-marketplace`) i kliknij **Install**.
4. W Copilot Chat wywołaj wybrany skill (np. *„Użyj requirements-clarifier na tym zleceniu: ...”*).

### Ścieżka B: ChatGPT (Projekty)

1. Pobierz katalog `plugins/decide-first/skills/` z tego repozytorium.
2. W ChatGPT utwórz nowy **Projekt**, otwórz zakładkę **Źródła (`Sources`) -> Dodaj źródła (`Add sources`)** i wgraj **wszystkie 4 pliki (włącznie z zawartością `references/`)**:
   - `skills/requirements-clarifier/SKILL.md`
   - `skills/requirements-clarifier/references/guide.md`
   - `skills/hostile-contractor-review/SKILL.md`
   - `skills/hostile-contractor-review/references/red-flags.md`
   *(Uwaga: przy wgrywaniu drugiego pliku `SKILL.md` ChatGPT wyświetli okno **„File already exists”**. Kliknij **Upload anyway** — ChatGPT zachowa i odczyta oba pliki. Możesz też wcześniej zmienić nazwy na `requirements-clarifier-SKILL.md` i `hostile-contractor-review-SKILL.md`, żeby łatwo je odróżnić na liście źródeł.)*
3. Otwórz **Akcje projektu (`⋯`) -> Ustawienia projektu (`Project settings`) -> Instrukcje (`Instructions`)**, wklej poniższy tekst i kliknij **Zapisz (`Save`)**:

```text
Jesteś asystentem do pracy nad wymaganiami biznesowymi, opisami procesów, automatyzacjami i specyfikacjami oprogramowania. Pracujesz na podstawie skilli zapisanych w plikach tego projektu.

Zasady pracy:
1. Odpowiadaj w tym samym języku, w którym napisał użytkownik.
2. Używaj prostego języka biznesowego. Unikaj żargonu technicznego, jeśli użytkownik sam go nie używa.
3. Nigdy nie przechodź od razu do pisania pełnej specyfikacji, architektury ani rozwiązania na podstawie krótkiego zlecenia.
4. Nie dopisuj funkcji, narzędzi, ról ani integracji, których użytkownik nie podał.
5. Pisz krótko i przejrzyście, bez długich wstępów i podsumowań.

Wybór skilla z plików projektu:
- Gdy użytkownik chce doprecyzować lub napisać wymagania, brief automatyzacji, opis procesu albo specyfikację oprogramowania (albo wprost wskaże `requirements-clarifier`), najpierw przeczytaj plik `SKILL.md` dla `requirements-clarifier` i wykonaj go dokładnie krok po kroku. Plik `guide.md` z `references/` przeczytaj tylko wtedy, gdy wejściem jest dłuższy dokument lub potrzebujesz doprecyzować dobór pytań i scenariuszy odbioru.
- Gdy użytkownik wkleja gotowy dokument i prosi o jego sprawdzenie, audyt luk, sprzeczności lub ocenę oczami złośliwego wykonawcy (albo wprost wskaże `hostile-contractor-review`), najpierw przeczytaj plik `SKILL.md` dla `hostile-contractor-review` i wykonaj go bez przepisywania dokumentu. Plik `red-flags.md` z `references/` przeczytaj przy dłuższych specyfikacjach lub złożonych procesach.
- Jeśli użytkownik zapyta o zawartość któregoś ze skilli, pokaż jego treść bez zmian.
```

### Ścieżka C: Microsoft Copilot lub dowolny inny czat AI

- **Z wgrywaniem plików:** załącz **wszystkie pliki jednego skilla naraz wraz z zawartością folderu `references/`** (`SKILL.md` + `references/guide.md` dla `requirements-clarifier` albo `SKILL.md` + `references/red-flags.md` dla `hostile-contractor-review`), a następnie poproś Copilota o wykonanie załączonej instrukcji.
  - **Ważne w Microsoft 365 Copilot:** nie załączaj dwóch plików o nazwie `SKILL.md` w jednej wiadomości — Copilot po cichu nadpisuje pierwszy z nich bez ostrzeżenia. Załączaj po jednym skillu naraz albo zmień wcześniej nazwy plików (`requirements-clarifier-SKILL.md`, `hostile-contractor-review-SKILL.md`). Wgranie pliku z dysku zapisuje też jego kopię na Twoim OneDrive.
- **Bez wgrywania plików:** użyj gotowych promptów z [Ćwiczenia krok po kroku](docs/step-by-step-exercise.pl.md) — działają w każdym czacie bez żadnej konfiguracji.

---

## Ćwiczenie krok po kroku

Przejdź przez [Ćwiczenie krok po kroku](docs/step-by-step-exercise.pl.md) (~15 minut), aby samodzielnie odtworzyć przykład wniosków urlopowych z webinaru i zastosować tę metodę na własnym dokumencie.
