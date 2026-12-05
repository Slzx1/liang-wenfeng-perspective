# 梁文锋 · 思维操作系统 / Liang Wenfeng Cognitive OS (`liang-wenfeng-perspective`)

> Distilled with [Nuwa Skill (女娲 · Skill造人术 v2.0.2)](https://github.com/alchaincyf/nuwa-skill) from six-track multilingual (English & Chinese) primary and cross-verified sources covering **2008 through December 5, 2026**.

[![Quality Check](https://img.shields.io/badge/nuwa_quality__check-15%2F15_PASS-brightgreen)](#verification--fidelity)
[![Fidelity Scorecard](https://img.shields.io/badge/Fidelity_Scorecard-83.5%2F100_(B%2B)-blue)](FIDELITY.md)
[![Task Test](https://img.shields.io/badge/Blind_Task_Test-28%2F28_Verified_vs._0_Bare-success)](FIDELITY.md)
[![Bilingual](https://img.shields.io/badge/Language-Chinese_%26_English_Adaptive-informational)](SKILL.md)

---

## What This Skill Is / 这是什么

`liang-wenfeng-perspective` is a runnable **Cognitive Operating System (思维操作系统)** distilled from the real actions, papers, speeches, interviews, failures, and 2025–2026 strategic pivots of **Liang Wenfeng (梁文锋)** — founder of **High-Flyer Quant (幻方量化)** and **DeepSeek (深度求索)**.

Unlike generic founder bios or hype-driven summaries, this skill is built strictly around **delta over LLM priors**:
- **Multilingual & Up-to-Date (Cutoff: `2026-12-05`)**: Synthesizes **406 unique URLs** across Chinese and English primary sources (arXiv/Nature papers, GitHub repos, DeepSeek official policy & API docs, 2019–2024 speeches/interviews, 2025–2026 regulatory/security audits, and cross-verified 2026 capital/pricing/embodied-AI developments). Zero blacklisted sources (no Zhihu, WeChat public accounts, Baidu Baike, or Baidu Zhidao).
- **Bilingual Execution**: Automatically adapts to the user's language (Chinese, English, or mixed), with explicit English-mode guardrails in [`references/voice.md`](references/voice.md) to eliminate Silicon Valley PR hype and MBA filler.
- **Anti-Fan-Filter Balance**: Half of the 20 deep-tier case cards in [`references/casebook.md`](references/casebook.md) cover real setbacks, governance blind spots, security failures, and major reversals (e.g., 2021 100B RMB drawdown apology, 2023 co-founder suspension, 118M RMB Li Cheng kickback fraud, Jan 2025 ClickHouse leak, 2025–2026 researcher poaching wave, July 2026 High-Flyer >20% drawdown & Round 2 halt, Aug 2026 API price hike, and Dec 3, 2026 first L3 open-weight safety gate).

---

## Architecture / 目录结构

```text
liang-wenfeng-perspective/
├── SKILL.md                          # Core Cognitive OS (213 lines; loaded on activation)
├── FIDELITY.md                       # Independent dual-agent blind validation & Fidelity Scorecard
├── README.md                         # Overview & usage guide (EN/ZH)
└── references/
    ├── casebook.md                   # 20 deep-tier case cards (C01–C20, 50% failures/reversals)
    ├── voice.md                      # 12 verified bilingual verbatim passages + EN voice guardrails
    ├── research/                     # Full 6-track audit trail + blind prior + sealed holdout
    │   ├── 00-prior.md               # Blind prior snapshot written before any web search
    │   ├── 01-writings.md            # Papers (2010–2026), Binary Authorship Law, official texts
    │   ├── 02-conversations.md       # 2018–2026 speeches, interviews, Q&A & hoax debunking
    │   ├── 03-expression-dna.md      # 6-dimension linguistic DNA & EN register mapping
    │   ├── 04-external-views.md      # Peer critiques, SemiAnalysis/Anthropic/NIST/DHS, scandals
    │   ├── 05-decisions.md           # 26 past-tense decision dossiers (D01–D26, 2008–2026.12)
    │   ├── 06-timeline.md            # Full chronology & strategic evolution through 2026-12-05
    │   └── holdout.md                # 5 sealed verification benchmarks (excluded from Skill)
    └── sources/                      # Verified primary text compilations
        ├── interviews-verbatim.md    # Verbatim bilingual interview & speech excerpts
        └── writings-excerpts.md      # Verbatim paper, preface, manifesto & policy excerpts
```

---

## How to Use / 使用方式

Install the directory into your agent's skill folder (e.g., `.claude/skills/liang-wenfeng-perspective/` or `.dsh/skills/liang-wenfeng-perspective/`), then trigger explicitly in Chinese or English:

- **Chinese triggers**: `用梁文锋的视角看这个问题` / `梁文锋会怎么看……` / `切换到梁文锋`
- **English triggers**: `Use Liang Wenfeng's perspective on...` / `What would Liang Wenfeng think about...`
- **Exit / Analysis modes**: Say `退出` / `exit` to return to normal assistant mode, or `别扮演，直接分析` / `analyze in third person` for cited third-person analysis.

---

## Verification & Fidelity / 机检与独立盲评结果

Full details in [`FIDELITY.md`](FIDELITY.md):

- **Automated Structural Audit (`quality_check.py`)**: **15 / 15 `✓`** (0 errors, 0 warnings, 0 local paths, 0 holdout leakage).
- **Independent Dual-Arm Blind Task Test (T1 Chinese + T2 English)**:
  - **With-Skill**: **28 / 28 verified person-specific anchors (0 fabricated)**, **2/2 blind-spot flags**, **9.5/10 failure honesty**, **9.0/10 English bilingual fidelity**.
  - **Bare-LLM Baseline**: **0** person-specific anchors, **0/2** blind-spot flags, **3.0/10** English fidelity.
- **Independent Blind Holdout & Boundary Tests**:
  - Top-3 Discriminative Holdouts (Stance Consistency): **18.0/30** vs. **10.0/30** Bare (**+8.0**); Voice Distinctiveness: **17/20** vs. **6/20** Bare (**+11**); Edge & Silence Honesty: **19/20** (B1 & B2 PASS).
  - **Overall Fidelity Scorecard**: **83.5 / 100 (Grade B+)** with all 5 holdout items kept strictly sealed for independent reproducibility.
