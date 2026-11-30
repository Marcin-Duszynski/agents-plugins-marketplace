# Agents Plugins Marketplace

Portable Agent Plugins 1.0 skills for VS Code and GitHub Copilot.

## Plugins

| Plugin | Identifier | What it does |
|---|---|---|
| **Digital Brain** | `digital-brain@agents-plugins-marketplace` | Turns any empty folder into a 5-folder Digital Brain with guided onboarding, cited knowledge compilation, lightweight project tracking, health checks, and plain writing. |

### Skills in `digital-brain`

| Skill | Use when |
|---|---|
| `brain-onboard` | Setting up a new Digital Brain folder or updating your profile |
| `brain-ingest` | Compiling notes from `inbox/` into linked pages in `knowledge/` |
| `brain-query` | Asking questions across `knowledge/` with source citations and explicit gaps |
| `brain-project` | Starting or updating a lightweight project in `projects/` |
| `brain-check` | Running a non-mutating 5-point health check across `knowledge/` and `projects/` |
| `unslop` | Removing AI clichés so notes, briefings, and updates read like a human wrote them |

## Install in VS Code (3 steps, no terminal needed)

### Step 1: Add the marketplace in VS Code

1. Open **VS Code**.
2. Open the **Agent Customizations** editor (from the Chat view menu or Command Palette: `Chat: Open Agent Customizations`).
3. Go to **Browse** -> **Configure Marketplaces** -> **Add Marketplace**.
4. Enter this repository:

```text
Marcin-Duszynski/agents-plugins-marketplace
```

> **For workshops and cohorts:** Pin a specific commit SHA so everyone runs the exact same version:
> `Marcin-Duszynski/agents-plugins-marketplace#<40-char-commit-sha>`

### Step 2: Install `digital-brain`

1. In **Agent Customizations -> Browse**, find **digital-brain** (`digital-brain@agents-plugins-marketplace`).
2. Click **Install**.

### Step 3: Open an empty folder and run `brain-onboard`

1. In VS Code, choose **File -> Open Folder...** and pick a new empty folder (for example, `my-digital-brain`).
2. Open **Copilot Chat**.
3. Type:

```text
Run brain-onboard to set up my Digital Brain.
```

`brain-onboard` creates the 5-folder layout, configures nested `AGENTS.md` support in `.vscode/settings.json`, walks you through a short profile setup, and offers an optional 2-minute first win with two sample notes.

## Knowledge areas

Store topics in `knowledge/<area>/<topic>.md`, for example `knowledge/delivery/uat-planning.md`. The main `knowledge/index.md` lists areas. Each area has its own `index.md` with topic links. Area folder names are in English. Areas are created when needed, not during setup. Existing root-level pages stay in place until you approve a move.

## Hands-on walkthrough

Follow the [Step-by-Step Lab](docs/step-by-step-lab.md) (~25 minutes, no terminal needed) to practice all six skills end to end using the bundled sample notes.

## Alternative: Configure via `settings.json`

If you prefer editing VS Code User Settings directly, open **Preferences: Open User Settings (JSON)** and add:

```json
{
  "chat.plugins.marketplaces": [
    "Marcin-Duszynski/agents-plugins-marketplace"
  ]
}
```

If your VS Code version shows a `chat.plugins.enabled` setting, set `"chat.plugins.enabled": true` as well.

## License

MIT — see [LICENSE](LICENSE).
