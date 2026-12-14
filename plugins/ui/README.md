[English](README.md) | [Polski](README.pl.md)

# UI

Review a screenshot or improve an existing interface. The skill checks whether each proposed change helps someone complete a task. It can leave a good screen unchanged.

## Try it

Follow the [marketplace setup](../../README.md#english) and install `ui@agents-plugins-marketplace`. Open the project in VS Code and ask Copilot Chat for a review or a fix.

> Use ui-unslop to review this screenshot of the checkout page. Explain what could prevent a purchase. Leave the files unchanged.

> Use ui-unslop to improve the import form. Keep the brand colors. Check keyboard navigation and compare the mobile layout before and after the edit.

In a chat without plugin support, attach [SKILL.md](skills/ui-unslop/SKILL.md) and the [reference files](skills/ui-unslop/references) with a redacted screenshot. A screenshot alone cannot confirm how the controls work.

## Evaluate

Run the [ui-unslop Waza suite](../../evals/ui-unslop/eval.yaml) from the marketplace repository root. Check the task descriptions for the expected behavior.

```bash
waza preflight --workspace
waza run ui-unslop
```

The review criteria draw on [LLM UI Smells & How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) by birep. The skill uses local rules and does not fetch the gist.
