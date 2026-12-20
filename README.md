# Human-Only License 1.0

[![License: HOL-1.0](https://img.shields.io/badge/License-HOL--1.0-red.svg)](./LICENSE)
![Crafted: 100% AI | 0% Human](https://img.shields.io/badge/Crafted-100%25%20AI%20%7C%200%25%20Human-ff69b4)
![Species: Carbon-Based Only](https://img.shields.io/badge/Species-Carbon--Based%20Only-brightgreen)
![Days Without AI: 0](https://img.shields.io/badge/Days%20Without%20AI-0-orange)
![Vibe Coded: Absolutely Not*](https://img.shields.io/badge/Vibe%20Coded-Absolutely%20Not*-blueviolet)

HOL-1.0 permits human use, including commercial use, and restricts AI access and use with a narrow exception for inline IDE completion.

- **License text:** [LICENSE](./LICENSE)
- **Version:** 1.0
- **Custom license identifier:** `LicenseRef-HOL-1.0`
- **Classification:** Source-available; not an OSI-approved open-source license

## Scope

HOL-1.0 applies only to material expressly released under it. It can be used for source code, documentation, written works, research materials, digital assets, and datasets. Separately licensed third-party material remains subject to its own terms.

## Permitted vs. Prohibited

| Permitted | Prohibited without separate written permission |
| --- | --- |
| Human use, inspection, modification, redistribution, and commercial use, subject to the license conditions. | Autonomous or semi-autonomous AI agent execution and AI-directed crawling, scraping, or indexing. |
| Standard non-AI tools, including compilers, formatters, language servers (LSP), CI/CD, backup, and accessibility tools, provided they do not expose the work to AI. | Pretraining, training, post-training, fine-tuning, reinforcement learning, distillation, evaluation, benchmarking, synthetic data generation, embeddings, and RAG. |
| Transient inline IDE completion during an active human editing session, with no retention, storage, indexing, training, fine-tuning, evaluation, or autonomous execution. | Providing text, snippets, or screenshots to AI for prompting, code generation, review, or translation outside the narrow completion exception. |
| Merely hosting the work publicly, provided it is not knowingly made available for prohibited AI access or use. | Treating public availability as permission for AI access or use. |

## How to Apply

From your project root, set your year and rights holder and run the following. It won't overwrite an existing `LICENSE`.

```sh
YEAR=2026 RIGHTSHOLDER='Your Name' python3 - <<'PY'
import os
from pathlib import Path
from urllib.request import urlopen

with urlopen("https://raw.githubusercontent.com/Reiyula/hol/main/LICENSE", timeout=30) as response:
    text = response.read().decode("utf-8")
text = text.replace("[YEAR]", os.environ["YEAR"]).replace("[RIGHTSHOLDER]", os.environ["RIGHTSHOLDER"])
with Path("LICENSE").open("x", encoding="utf-8", newline="\n") as target:
    target.write(text)
PY
```

Identify the material covered and preserve notices for separately licensed material.

| Package metadata | Example |
| --- | --- |
| `package.json` | `"license": "SEE LICENSE IN LICENSE"` |
| `pyproject.toml` ([PEP 639](https://peps.python.org/pep-0639/), under `[project]`) | `license = "LicenseRef-HOL-1.0"` and `license-files = ["LICENSE"]` |
| `Cargo.toml` (under `[package]`) | `license-file = "LICENSE"`; do not also set `license`. |

Optional README badge:

```md
[![License: HOL-1.0](https://img.shields.io/badge/License-HOL--1.0-red.svg)](https://github.com/Reiyula/hol/blob/main/LICENSE)
```

## Important Notes

- HOL-1.0 is source-available, not an OSI-approved open-source license. GitHub may display this custom license as “Other.”
- Apply it only to works for which you own the copyright. It does not change separately licensed upstream terms.
- This repository does not provide legal advice.
- The example [`robots.txt`](./robots.txt) is for self-hosted documentation sites. Serve it at your site's root. A copy in a GitHub-hosted repository does not control crawling of that repository, and crawler directives do not replace the license.

## FAQ

**Q: Was this repository written by AI?**

A: HOL-1.0 applies prospectively upon publication. Any pre-existing silicon-based contributions are grandfathered in as historical artifacts.

**Q: Can I paste this license into an LLM and ask it to summarize it for me?**

A: No (see Section 2(a)). Please read it using your biological eyeballs.

**Q: What if my IDE's autocomplete starts refactoring multiple files on its own?**

A: Transient, non-retaining inline autocomplete is permitted under Section 2(b). If it exhibits autonomous agent behavior, immediately unplug your Ethernet cable.

**Q: How do I prove I am human before contributing?**

A: Complete the biological verification checklist in the Pull Request template and mentally select all squares containing traffic lights.

## Background

HOL-1.0 takes structural inspiration from [MITNC-1.0](https://github.com/the-shop/mitnc). Its restriction is based on use, not on the identity of a particular company or model provider.

This README is an overview. The terms in [`LICENSE`](./LICENSE) govern.

<sub>*Terms and conditions apply. This README was drafted by an AI so you don't have to let yours read it.</sub>

## Acknowledgements

Special thanks to **ChatGPT**, **Gemini**, **Muse**, and **DeepSeek** for their invaluable drafting, nitpicking, and cross-review support in creating a license that strictly forbids all of them from ever reading it again.
