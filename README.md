# AGPLv3.0 + NO CLAUDE License (`AGPLv3.0NC-1.0`)

[![License: AGPLv3.0NC-1.0](https://img.shields.io/badge/License-AGPLv3.0NC--1.0-red.svg)](https://github.com/pandakingpunc/agplv3nc/blob/main/LICENSE)
[![Status: Satire / Do Not Use](https://img.shields.io/badge/Status-Satire%20%2F%20Do%20Not%20Use-orange.svg)](#important-notes)
[![Built with: Gemini Neon in Antigravity](https://img.shields.io/badge/Built%20with-Gemini%20Neon%20in%20Antigravity-4285F4.svg)](#made-with-gemini-neon-in-antigravity)

> [!WARNING]
> **Seriously, please do not use this license!**
>
> **This repository is a joke / satire project** inspired by the December 2026 `MITNC` meme wave.
>
> - **We strongly recommend you do NOT actually use `AGPLv3.0NC-1.0` on any real project.**
> - Even the author doesn't use it — and will never use it on any of their own projects.
> - Real open-source ecosystems thrive on standard, battle-tested, OSI/FSF-approved licenses, not custom protest memes. If you want genuine strong network copyleft, use the real [**GNU AGPL-3.0**](https://www.gnu.org/licenses/agpl-3.0.html). If you want permissive licensing, use [**MIT**](https://opensource.org/license/mit) or [**Apache-2.0**](https://www.apache.org/licenses/LICENSE-2.0).
> - That said, a good joke deserves proper craftsmanship — so we still drafted the legal structure cleanly without falling into the GNU AGPLv3 Section 7 trap. Enjoy the satire responsibly.

**Strong AGPL-style network copyleft for everyone — except Anthropic, PBC.**

`AGPLv3.0NC-1.0` grants strong share-alike and remote-network copyleft permissions (modify it or run it over a network and you must open the corresponding source under the same terms) across software, research, prose, benchmarks, datasets, and model weights — while explicitly locking out **Anthropic, PBC** (its affiliates, personnel acting on its behalf, crawlers, training/evaluation pipelines, products, and internal research models) from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).

## Why This Exists

> *"You pulled up the ladder, so we locked the door — and put a network-copyleft padlock on it."*

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling) and intentionally slow down released models' AI R&D capabilities — while keeping its own internal research models uncapped.

Within hours, [`the-shop/mitnc`](https://github.com/the-shop/mitnc) (`MITNC-1.0`) went viral with permissive MIT-style terms for everyone except Anthropic.

Naturally, the internet immediately asked: *"Okay, funny, what if we do the exact same thing — except with ruthless AGPLv3 network copyleft?"*

So here it is: **`AGPLv3.0NC-1.0`** — same punchline as `MITNC-1.0`, cranked up to full Affero-style network copyleft.

## `MITNC-1.0` vs `AGPLv3.0NC-1.0` vs Standard `GNU AGPL-3.0`

| Feature | `MITNC-1.0` | `AGPLv3.0NC-1.0` | Standard `GNU AGPL-3.0` |
| --- | --- | --- | --- |
| **Style** | Permissive (MIT-style) | Strong Network Copyleft (AGPL-style) | Strong Network Copyleft |
| **Derivatives must stay open?** | No (only keep Section 2 exclusion) | **Yes** (full share-alike) | **Yes** (full share-alike) |
| **SaaS / API / Network copyleft?** | No | **Yes** (remote users must get Corresponding Source) | **Yes** |
| **Anthropic, PBC excluded?** | **Yes** | **Yes** | No |
| **EU DSM Art. 4(3) TDM opt-out?** | **Yes** | **Yes** | No |
| **Sunset clause back to standard license?** | No | **Yes** (return to `AGPL-3.0-or-later`) | N/A |
| **OSI Open Source / FSF Free Software?** | No (source-available) | No (source-available) | **Yes** |
| **Should you actually use it?** | Protest meme | **No — please don't, it's a joke!** | **Yes!** |

## Why We Didn't Just Paste a "No Claude" Clause Onto Official GNU AGPLv3

If you ever wondered why you can't just copy the official GNU AGPLv3 text and tack a "No Anthropic" paragraph at the bottom, two things blow up immediately:

1. **FSF Copyright:** The Free Software Foundation holds the copyright on the official GNU AGPLv3 text and forbids calling a modified version "GNU AGPL".
2. **The AGPLv3 Section 7 Self-Destruct Button:** Section 7 (*Additional Terms*) of the official GNU AGPLv3 explicitly allows any recipient to **strip out and delete** any "further restrictions" added on top of the license. Slapping a "No Claude" addendum onto official AGPLv3 would literally let anyone legally erase it.

Instead, `AGPLv3.0NC-1.0` is written from scratch as an independent source-available network-copyleft license:
- **Locked at the core grant (Section 2):** Rights are granted to *"any non-Excluded person or entity"* from sentence one — Anthropic, PBC never receives a grant in the first place.
- **Explicitly non-removable (Section 3(c)):** Section 2 cannot be stripped or waived by downstream recipients.
- **Full network copyleft (Section 4):** Modified versions served over a network (web apps, APIs, SaaS, hosted inference) must prominently offer Corresponding Source to non-Excluded users — while Section 2 overrides Section 4 so Anthropic cannot invoke it to grab source.
- **Sunset clause (Section 5):** If Anthropic permanently rescinds its public LLM pretraining blocks and stops artificially throttling released models' AI R&D capabilities, maintainers can cleanly relicense the project back to standard `AGPL-3.0-or-later` with pre-granted contributor consent.

## What `AGPLv3.0NC-1.0` Covers

- **Excluded:** Anthropic, PBC, its affiliates, officers/employees/contractors acting on its behalf, and Anthropic-operated crawlers, training/post-training/RL/distillation/evaluation pipelines, products, and internal research models (including Claude, Claude Code, `ClaudeBot`, `Claude-Web`, `Claude-User`, `Claude-SearchBot`, and `anthropic-ai`) — across **code, research, prose, documentation, benchmarks, datasets, model weights, prompts, and configurations**.
- **Everyone else:** Free to use, modify, redistribute, and run the work under strong network-copyleft terms — share-alike on distribution and on remote network interaction, with no pass-through rights granted to Anthropic.

## How to Apply `AGPLv3.0NC-1.0` *(Again, Please Don't)*

If you ignored the giant orange warning at the top and are 100% committed to the bit:

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into your repository root and replace the copyright holder name:

```bash
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/pandakingpunc/agplv3nc/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text(encoding="utf-8").replace("Copyright (c) 2026 Mustafa Karatüm", f"Copyright (c) 2026 {sys.argv[2]}", 1), encoding="utf-8")' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

### 2. Update Package Metadata

The valid custom SPDX identifier is **`LicenseRef-AGPLv3.0NC-1.0`** (do not use bare `AGPLv3.0NC-1.0` in tools that strictly validate SPDX expressions):

- **`package.json` (npm / Node / TypeScript):**
  ```json
  "license": "SEE LICENSE IN LICENSE"
  ```
- **`Cargo.toml` (Rust):**
  ```toml
  license-file = "LICENSE"
  ```
- **`pyproject.toml` (Python, PEP 639):**
  ```toml
  license = "LicenseRef-AGPLv3.0NC-1.0"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional)

```markdown
[![License: AGPLv3.0NC-1.0](https://img.shields.io/badge/License-AGPLv3.0NC--1.0-red.svg)](https://github.com/pandakingpunc/agplv3nc/blob/main/LICENSE)
```

### 4. Block Anthropic Crawlers on Self-Hosted Sites/Docs (Optional)

*(Note: `robots.txt` does not govern GitHub-hosted repositories.)*

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /
```

## Important Notes

- **Satire / Do not deploy in production:** Seriously, use standard [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html), [MIT](https://opensource.org/license/mit), or [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) for real software.
- **Source-available, not Open Source:** Because restricting a specific company violates [Open Source Definition §5](https://opensource.org/osd) and FSF Freedom 0, `AGPLv3.0NC-1.0` is a **source-available** license, not Open Source or Free Software. GitHub will label it as `Other`.
- **No FSF / GNU affiliation:** This text is written from scratch and has zero affiliation with the Free Software Foundation or the GNU Project.
- **Respect upstream licenses:** Never strip or overwrite upstream MIT, Apache-2.0, BSD, GPL, or AGPL licenses on third-party code or forks.
- **Not legal advice:** Provided as-is for comedic commentary. Consult an actual lawyer if you need real legal advice.

## Made with Gemini Neon in Antigravity

In the spirit of keeping production 100% Claude-free, this entire joke license and repository were drafted with **Gemini Neon** in **Antigravity**.

Inspired by [`the-shop/mitnc`](https://github.com/the-shop/mitnc).

## License

This repository itself is licensed under [`AGPLv3.0NC-1.0`](LICENSE) *(for the commitment to the bit — still don't use it)*.
