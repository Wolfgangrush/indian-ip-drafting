# 🇮🇳 Indian Intellectual Property Drafting — Gemini CLI Port

> The same `indian-ip-drafting` pipeline you know, now invokable from Gemini CLI. **Same 6-agent pipeline. Same canonical agent specs. Same filing-grade output. Different LLM brain.**

**Version:** Gemini port 2026-05-24 · **License:** MIT · **Publisher:** wolfgang_rush

---

## What this port adds

```
indian-ip-drafting/
├── .claude-plugin/                  ← Claude plugin manifest (unchanged)
├── agents/                          ← Canonical 6-agent specs (unchanged · single source of truth)
├── skills/ (IP case-type templates)                   ← case-type templates (unchanged)
├── .gemini/                         ← NEW
│   └── commands/
│       ├── reader.toml · format.toml · drafter.toml
│       ├── verifier.toml · refiner.toml · overseer.toml
│       └── pipeline.toml             ← runs all 6 sequentially
├── GEMINI.md                        ← NEW · auto-loaded context
└── README_GEMINI.md                 ← NEW · this file
```

Each Gemini command reads its canonical spec from `agents/<name>/<name>.md` via shell injection at call time — `.md` files remain the single source of truth.

---

## Install — 4 steps

### Step 1 — Install Gemini CLI and `.docx` prerequisites

Requires Node.js 20+ ([download](https://nodejs.org/)), plus `pandoc`, `python3`, and `python-docx` for `.docx` output via `skills/_ip_drafting_base/pair_md_to_docx.sh`:

```bash
npm install -g @google/gemini-cli
gemini --version

# .docx conversion prerequisites (macOS / Linux)
brew install pandoc          # or: sudo apt install pandoc python3-pip
pip install -r requirements.txt
```

### Step 2 — Set your API key

Get one from [Google AI Studio](https://aistudio.google.com/apikey).

**For client work → enable PAID billing first** (free tier sends prompts into training).

```bash
echo 'export GEMINI_API_KEY="paste-your-key-here"' >> ~/.zshrc
source ~/.zshrc
```

### Step 3 — Prepare your case folder

```
<case-folder>/
├── case-config.md           ← advocate-supplied (required)
├── laws/                            ← put required statute PDFs here
└── <documents>.pdf                  ← case documents
```

### Step 4 — Launch Gemini CLI from the plugin folder

```bash
cd "indian-ip-drafting"
gemini
```

Gemini auto-loads `GEMINI.md` + all 7 slash commands.

---

## Use — the 7 commands

| Command | Stage | Output |
|---|---|---|
| `/reader <folder>` | 1 | `case-facts.md` |
| `/format <folder>` | 2 | `format-shell.md` |
| `/drafter <folder>` | 3 | `draft-v1.docx` |
| `/verifier <folder>` | 4 | `verification-report.md` |
| `/refiner <folder>` | 5 | `draft-v2.docx` |
| `/overseer <folder>` | 6 | `opposing-notes.md` + `final-draft.docx` |
| `/pipeline <folder>` | all | runs 6 sequentially |

---

## Privacy

- **No automatic pseudonymisation:** Case documents you load, `case-config.md`, and `case-facts.md` (including its header mapping) are sent to the AI model you use (Claude or Gemini), and the model sees real names, numbers, and figures. The `[Placeholder]` labels in `case-facts.md` are a **drafting aid**, NOT a privacy control.
- **Mask identifiers beforehand if needed:** If client confidentiality requires it, remove or mask client identifiers before loading documents into the case folder (you may optionally use the separate [pseudonymisation-gateway](https://github.com/Wolfgangrush/pseudonymisation-gateway) repository by hand as a manual pre-processing step).
- ✅ **Gemini paid tier** → templates, study, public-record / consented matters
- ❌ **Gemini free tier** → never for client work
- ❌ **Any cloud LLM** for client data without consent + DPA → breach of BCI Rule 17 + Advocates Act §35

---

## Forum support

**Forum:** Commercial Division / HC Intellectual Property Rights Division — Delhi · Madras · Calcutta · Bombay (post-IPAB-abolition under Tribunals Reforms Act 2021)

**Case types covered:** Copyright infringement suit (`copyright-infringement-suit-draft`) · Copyright fair-dealing defence (`copyright-fair-dealing-defence-draft`) · Trade mark infringement suit (`trademark-infringement-suit-draft`) · Passing-off suit (`passing-off-suit-draft`) · Trade mark rectification application (`trademark-rectification-application-draft`) · Patent infringement suit (`patent-infringement-suit-draft`) · Patent revocation application (`patent-revocation-application-draft`) · Design piracy suit (`design-piracy-suit-draft`) · John Doe / Ashok Kumar / Anton Piller order application (`john-doe-anton-piller-order-application-draft`) · Interim injunction application in IP suit (`interim-injunction-application-ip-draft`)

---

## What this port does NOT do

- Does **NOT** modify any existing file in the plugin
- Does **NOT** replace the Claude port
- Does **NOT** invent its own agent specs (reads canonical `.md` at call time)
- Does **NOT** route around BCI Rule 17 / DPDP Act 2023

---

## ⚖️ Compliance

Same Supreme Court e-Committee alignment as the Claude port: *"AI and digital tools must be used as supportive instruments and should not be allowed to override judicial reasoning."* — Justice Rajesh Bindal, April 2026.

Every draft must be advocate-owned and human-verified before filing.

---

## ⚠️ Third-party CLI tools — user assumes all risk

The publisher does NOT recommend Gemini CLI specifically, receives no compensation from Google, and verifies no claims about Gemini's privacy posture. Use of this Gemini port is at your own risk under MIT license + Google's Gemini API terms.

---

`चलिए शुरू करें · Let's begin.` 🙏
