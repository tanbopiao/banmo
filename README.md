# 班墨 (Banmo)

![upstream](https://github.com/FoundationAgents/MetaGPT) · license `MIT` · community preservation fork


> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
**A community revival of [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT) — where the community's fixes finally merge.**

> ### ⚠️ Successor notice — the upstream is alive again
>
> **MetaGPT has moved to the [FoundationAgents](https://github.com/FoundationAgents) organization and is under active development again** (commits resumed on `main`). Per this revival's community-first promise — *when the community has a living home, the revival folds in* — **Banmo now serves as a legacy-compatibility maintenance branch only**.
>
> **All new development, pull requests and bug reports should go to the upstream: [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT).** Banmo keeps the frozen snapshot buildable for users who depend on it, and the [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) roll stays up as a thank-you letter to the 181 contributors whose work waited in the queue.

> The name *Banmo* (班墨) honors Lu Ban and Mozi, the two master craftsmen of ancient China — and the Mohist school, history's first engineering organization bound by strict shared protocols. MetaGPT gave agents SOPs; Banmo keeps the workshop running. The upstream collected **154 open pull requests and 13 open issues**. The last merge on the main branch was **2026-01-21** — ten months of silence, with the community still filing fixes the very week this fork was cut. This fork exists to land them.

## Why this fork

MetaGPT was one of the defining multi-agent frameworks of its generation (71k+ stars) — assign roles to LLM agents and let them collaborate like a software company. Then the maintainers moved on. The community kept filing fixes: security patches for command injection and RCE, provider integrations, parser and terminal fixes — 154 pull requests waiting, the oldest since February 2024.

This revival fork picks up where upstream stopped:

| What's stuck upstream | What we do here |
| --- | --- |
| 8 unmerged security fixes (command injection #2067 #2026 #1983 #1940, RCE #1943, SSRF #1941, eval() #1946, AST guard #2176) | Land first — security debt is the first debt |
| 59 real bug fixes unmerged | Absorb with full attribution |
| 7 same-topic clusters (JSON escape repair ×7, terminal markers ×3, …) | One best implementation per cluster, all authors credited |
| 31 feature PRs (providers, tools, localization) | Evaluate and land per cluster |
| 14 large or vague proposals | Triage deep-read in phase two |
| 181 contributors unacknowledged | Full credit roll in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) |

## Governance

- **[Triage matrix](docs/TRIAGE-MATRIX.md)** — all 154 open upstream PRs dispositioned: security, fixes, clusters, features, docs, tests, refactors, observations, rejects. Only-increase, never overwrite.
- **[Absorption ledger](docs/ABSORPTION-LEDGER.md)** — every landed change mapped to its upstream source.
- **[ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md)** — all 181 contributors credited by name.
- **License**: MIT, unchanged from upstream (see [LICENSE](LICENSE), [NOTICE](NOTICE)).

## Contributing

Were your PRs or issues stuck upstream? They're dispositioned here. Open an issue referencing your upstream PR number and we'll prioritize it.

## What is MetaGPT?

Assign different roles to LLM agents to form a collaborative entity for complex tasks. See the [original README](docs/README-upstream.md).

---

*This fork is not affiliated with or endorsed by FoundationAgents. Original copyright preserved.*


## FAQ

**What is banmo?**
Banmo (banmo) is a community revival of [MetaGPT](github.com/FoundationAgents/MetaGPT) maintained by the tanbopiao preservation network, kept aligned with the network's curation standard and actively maintained.

**How does this relate to the upstream project?**
All credit for the original project belongs to the upstream authors. This repository preserves their work with attribution and license intact, and adds ongoing maintenance on top; it is not affiliated with or endorsed by the upstream project.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**What license does it use?**
The upstream MIT license is preserved as-is.

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->

## Agent 一键接入

```bash
# 安装与使用见 README 快速开始节
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
