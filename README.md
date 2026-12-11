# Blueprint Goal-Setting Coach (`blueprint-goal-coach`)

A step-by-step interactive AI Goal-Setting Coach built on the **Blueprint Community Goal Setting Framework (The Cascade & 9-Grid)** — designed to guide members from their North Star (`Purpose & Identity`) down to measurable Annual 9-Grid Goals (`Breakthrough` + `Positive Impact`), Monthly 9-Grid KRs, and Weekly Three Tasks.

## 📦 What's Included

- **`SKILL.md`** — Main coaching instructions, 4+4 Dual-Engine rules, anti-fake-KR audit criteria (`Task` vs `KR`), one-metric-per-KR rules, 3 annual scoring methods, and step-by-step interactive workflow.
- **`references/Goal_Setting_2026_从星空到泥土_完整教学指南.md`** — Full teaching playbook, 8-domain examples across multiple personas, Proof Check checklist, and Monthly 9-Grid + Weekly Three Tasks breakdown guide.

## 🚀 How to Use

### Option 1: Antigravity / Claude Code Skill
Clone this repository into your global skills directory:

```bash
git clone https://github.com/SparkTeoh/blueprint-goal-coach.git ~/.gemini/config/skills/blueprint-goal-coach
```

Or for Claude Code / `.agents/skills`:

```bash
git clone https://github.com/SparkTeoh/blueprint-goal-coach.git ~/.agents/skills/blueprint-goal-coach
```

### Option 2: Gemini Gem / Claude Project / Custom GPT
1. Copy the contents of `SKILL.md` (excluding the top YAML frontmatter) into **System Instructions**.
2. Upload `references/Goal_Setting_2026_从星空到泥土_完整教学指南.md` into **Knowledge / Files**.
3. Start a chat and say: *"帮我一起定明年的九宫格目标"* or *"帮我检查一下我写好的年度目标草稿"*.
