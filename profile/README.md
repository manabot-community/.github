<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/manabot-community/.github/main/profile/manabot-lockup-dark.svg">
    <img alt="Manabot" src="https://raw.githubusercontent.com/manabot-community/.github/main/profile/manabot-lockup-light.svg" height="48">
  </picture>
</h1>

An open-source research stack and building-block library for **Magic: The Gathering** agents — published as two paired Python packages (MIT):

- **`managym`** — a deterministic Rust rules engine with typed card rules-program tokens, viewer-safe graph policy inputs, exact BLAKE3 replay, and the local **Academy** browser UI (no Torch, Gymnasium, or CUDA required).
- **`manabot`** — the reference self-play RL stack, belief and search modules, crossed-paired-deal evaluator, and open [experiment ledger](https://github.com/manabot-community/manabot/blob/main/experiments/ledger.tsv).

### Links

- **Repository:** [manabot-community/manabot](https://github.com/manabot-community/manabot)
- **Website & essays:** [manabot.gg](https://manabot.gg)
- **Live training curves & reports:** [lab.manabot.gg](https://lab.manabot.gg)
- **Community:** [Discord](https://discord.gg/f2YkMKequu)

### Quick start

Play against a bot, watch bot-vs-bot matches, or step through replays locally in **Academy**:

```bash
uv venv --python 3.13
uv pip install --python .venv/bin/python --only-binary :all: 'managym[academy]'
uv run --no-project managym academy
```
