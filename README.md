# Agents Plugins Marketplace

Portable Agent Plugins 1.0 skills for VS Code, GitHub Copilot, and AI chats.

[English](#english) | [Polski](#polski)

---

## English

### Plugins

| Plugin | Identifier | What it does | Docs |
|---|---|---|---|
| **Second Brain** | `second-brain@agents-plugins-marketplace` | Turns any empty folder into a 5-folder Second Brain with onboarding, cited knowledge compilation, project tracking, health checks, and plain writing. | [EN](plugins/second-brain/README.md) · [PL](plugins/second-brain/README.pl.md) |
| **Decide First** | `decide-first@agents-plugins-marketplace` | Clarifies requirements before work starts (facts, assumptions, max 5 questions, 5 acceptance scenarios) and audits finished specs like a hostile contractor. | [EN](plugins/decide-first/README.md) · [PL](plugins/decide-first/README.pl.md) |
| **UI Unslop** | `ui-unslop@agents-plugins-marketplace` | Review and improve AI-generated interfaces. Fix misleading feedback, clutter and unclear labels while preserving brand identity and accessibility. | [EN](plugins/ui-unslop/README.md) · [PL](plugins/ui-unslop/README.pl.md) |

### Add this marketplace in VS Code

1. Open **VS Code** -> **Agent Customizations** (`Chat: Open Agent Customizations`).
2. Go to **Browse -> Configure Marketplaces -> Add Marketplace** and enter:

```text
Marcin-Duszynski/agents-plugins-marketplace
```

3. Install the plugin you need (`second-brain`, `decide-first` or `ui-unslop`), or open a plugin's README above for ChatGPT / Microsoft Copilot setup.

<details>
<summary>Alternative: VS Code <code>settings.json</code></summary>

```json
{
  "chat.plugins.marketplaces": [
    "Marcin-Duszynski/agents-plugins-marketplace"
  ]
}
```

</details>

---

## Polski

### Pluginy

| Plugin | Identyfikator | Co robi | Dokumentacja |
|---|---|---|---|
| **Second Brain** | `second-brain@agents-plugins-marketplace` | Zamienia dowolny pusty folder w 5-folderowy Second Brain z onboardingiem, kompilacją notatek ze źródłami, prowadzeniem projektów, audytem i prostym pisaniem. | [PL](plugins/second-brain/README.pl.md) · [EN](plugins/second-brain/README.md) |
| **Decide First** | `decide-first@agents-plugins-marketplace` | Doprecyzowuje wymagania przed startem prac (fakty, założenia, maks. 5 pytań, 5 scenariuszy odbioru) i sprawdza gotowe specyfikacje oczami złośliwego wykonawcy. | [PL](plugins/decide-first/README.pl.md) · [EN](plugins/decide-first/README.md) |
| **UI Unslop** | `ui-unslop@agents-plugins-marketplace` | Sprawdza i poprawia interfejsy wygenerowane przez AI. Upraszcza układ i teksty, zachowując styl marki i dostępność. | [EN](plugins/ui-unslop/README.md) · [PL](plugins/ui-unslop/README.pl.md) |

### Dodaj marketplace w VS Code

1. Otwórz **VS Code** -> **Agent Customizations** (`Chat: Open Agent Customizations`).
2. Wejdź w **Browse -> Configure Marketplaces -> Add Marketplace** i wpisz:

```text
Marcin-Duszynski/agents-plugins-marketplace
```

3. Zainstaluj wybrany plugin (`second-brain`, `decide-first` lub `ui-unslop`). Instrukcje dla ChatGPT i Microsoft Copilot znajdziesz w dokumentacji pluginu powyżej.

---

## License

MIT — see [LICENSE](LICENSE).
