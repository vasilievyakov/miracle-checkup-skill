# Miracle Check-Up Skill

A health check skill for your [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills library. Detects broken references, missing dependencies, frontmatter issues, duplicate triggers, and dependency drift across all installed skills.

Think of it as a **linter for your skills** — it reads every SKILL.md, validates structural integrity, and reports what needs fixing. It does not auto-fix anything.

---

## Why This Exists

As your skills library grows past 10-15 skills, things break silently:

- A skill references a file you deleted last week
- Two skills register the same `/slash-command` and Claude picks randomly
- You renamed a dependency but forgot to update the skill that uses it
- A skill is missing `name:` in frontmatter and never auto-triggers
- The main file is named `skill.md` instead of `SKILL.md` and gets ignored

These issues don't cause errors. They cause **silent misbehavior** — skills that don't fire, paths that lead nowhere, drift that accumulates. `/checkup` makes them visible.

---

## Installation

Copy the skill folder to your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/vasilievyakov/miracle-checkup-skill.git

# Copy to your skills directory
mkdir -p ~/.claude/skills/skill-checkup
cp miracle-checkup-skill/SKILL.md ~/.claude/skills/skill-checkup/
```

Or manually: download `SKILL.md` and place it at `~/.claude/skills/skill-checkup/SKILL.md`.

Verify installation:
```
> /checkup --quick
```

You should see a report like:
```
48 skills. Library is healthy.

Checked in 5 seconds. No issues found.
```

---

## Usage

### Standard check (recommended)

```
/checkup
```

Runs Level 0 (binary) + Level 1 (structural) checks. Catches most real problems.

### Quick check

```
/checkup --quick
```

Binary checks only — do files exist? Are paths valid? Fast, no interpretation.

### Full audit

```
/checkup --full
```

Adds Level 2 semantic analysis: duplicate detection, description clarity, format compliance. Uses AI judgment, so results are marked as suggestions rather than facts.

### Single skill

```
/checkup my-skill-name
```

Checks one specific skill. Useful right after creating or editing a skill.

---

## What It Checks

### Level 0 — Binary Checks (always run)

These are deterministic, yes/no verifications. Results are **FACT**.

| # | Check | What it catches | Marker |
|---|-------|----------------|--------|
| 1 | **File dependencies exist** | Skill references `~/config/rules.json` but the file was deleted | `[x]` |
| 2 | **Cross-references are valid** | Skill mentions `/other-skill` but that skill doesn't exist | `[x]` |
| 3 | **Absolute paths are valid** | Skill hardcodes `/Users/john/...` but you're on a different machine | `[x]` |
| 4 | **File naming is correct** | Main file is `skill.md` instead of `SKILL.md` (case-sensitive) | `[!]` |

### Level 1 — Structural Checks (default mode)

Semi-structural validations. Still deterministic. Results are **FACT**.

| # | Check | What it catches | Marker |
|---|-------|----------------|--------|
| 5 | **Frontmatter is valid** | Missing `name:` or `description:` — skill won't auto-trigger | `[!]` |
| 6 | **Trigger uniqueness** | Two skills both claim `/deploy` — Claude picks unpredictably | `[!]` |
| 7 | **Drift detection** | Skill was last edited Jan 1, but its dependency changed Feb 15 | `[!]` |

### Level 2 — Semantic Analysis (--full only)

AI-assisted evaluation. Results are **SUGGESTION** — use judgment.

| # | Check | What it catches | Marker |
|---|-------|----------------|--------|
| 8 | **Duplicate detection** | Two skills do the same thing with different names | `[~]` |
| 9 | **Description clarity** | Description is too vague for Claude to know when to trigger | `[~]` |
| 10 | **Description format** | Description doesn't follow "Use when..." best practice | `[~]` |

---

## Reading the Output

### Healthy library

```
48 skills. Library is healthy.

Checked in 5 seconds. No issues found.
```

### Library with issues

```
Last checkup: 2026-02-20. Since then: +2 skills, -1 issue resolved, +3 new issues.

48 skills.
45 healthy. 2 need attention. 1 broken.

[x] /my-api-skill: dependency ~/config/api-keys.json not found
    -> Restore the file or update the path (line 34 in ~/.claude/skills/my-api-skill/SKILL.md)

[!] /deploy and /ship: duplicate trigger "/deploy"
    -> Rename one of the triggers to avoid ambiguity

[!] /data-processor: drift — dependency ~/schemas/v2.json modified 12 days after skill
    -> Review whether the schema change affects skill logic
```

### With --full suggestions

```
---
Suggestions (--full only):

[~] /summarize and /tldr: possible functional overlap (85% description similarity)
    -> Consider merging or clarifying boundaries

[~] /helper: description "Helps with things" is too vague for reliable auto-triggering
    -> Rewrite to: "Use when [specific condition] — [what it does]"
```

### Markers explained

| Marker | Level | Meaning | Action |
|--------|-------|---------|--------|
| `[x]` | FACT | Broken — something is missing or invalid | Fix required |
| `[!]` | FACT | Needs attention — drift, duplicates, format issues | Review recommended |
| `[~]` | SUGGESTION | AI recommendation — may or may not apply | Use judgment |

---

## History and Trends

Every run is saved to `~/.claude/checkup-history.json` (last 20 runs). When previous data exists, the report opens with a trend line:

```
Last checkup: 2026-02-15. Since then: +2 skills, -3 issues resolved, +1 new issue.
```

This lets you track library health over time without any external tooling.

### History file format

```json
[
  {
    "date": "2026-02-21",
    "mode": "default",
    "summary": {
      "total": 48,
      "healthy": 46,
      "attention": 2,
      "broken": 0
    },
    "issues": [
      {
        "skill": "my-skill",
        "level": "!",
        "message": "drift — dependency modified 12 days after skill"
      }
    ],
    "duration_seconds": 8
  }
]
```

---

## Proactive Reminders

The skill can nudge you when a check is overdue:

- **On session start**, if >14 days since the last `/checkup`:
  ```
  It's been 21 days since the last /checkup. Consider running a skills health check.
  ```

- **After creating a new skill**:
  ```
  New skill created. Run /checkup my-new-skill for a quick validation.
  ```

---

## Design Principles

### 1. Navigator, not autopilot

`/checkup` reports problems. It never modifies your files. You decide what to fix and how.

### 2. FACT vs SUGGESTION

Every finding is explicitly labeled. Level 0 and Level 1 results are deterministic facts — they can be mechanically verified. Level 2 results are AI suggestions — they require human judgment.

### 3. Healthy skills are silence

The report only lists problems. If you have 50 skills and 2 have issues, you see 2 lines — not 50 lines with 48 "OK" markers.

### 4. Care, not control

The tone is a calm doctor, not a drill sergeant. No all-caps warnings, no aggressive language. Problems are stated plainly with clear remediation steps.

### 5. Specificity

Not "problem in skill X". Rather: "file Y not found, line 34, action — restore the file or update the path in SKILL.md".

---

## Compatibility

- **macOS** and **Linux** (cross-platform `stat` with automatic fallback)
- **Claude Code** CLI (primary target)
- Works with any number of skills (tested with 48+)
- No external dependencies — uses only Claude Code built-in tools (Bash, Read, Grep, Glob)
- History file is plain JSON, human-readable and version-controllable

---

## Limitations

- **Structural only.** Checks file existence and format, not whether the skill actually works correctly at runtime.
- **No auto-fix.** By design. The user is always in control of changes.
- **Semantic checks (Level 2) are non-deterministic.** Different runs may produce slightly different suggestions. This is expected and labeled accordingly.
- **Self-referential blind spot.** The skill skips itself in semantic analysis to avoid circular evaluation. Binary checks still apply.

---

## FAQ

**Q: How often should I run `/checkup`?**
A: After creating or editing skills, and as a routine check every 1-2 weeks. The skill reminds you if it's been more than 14 days.

**Q: Can I run it automatically on a schedule?**
A: Not currently. It's designed as an interactive command. You could trigger it via a session-start hook, but the output is meant for human review.

**Q: What if I disagree with a `[~]` suggestion?**
A: Ignore it. Suggestions are non-binding AI opinions. Only `[x]` and `[!]` items indicate real structural problems.

**Q: Does it work with project-level skills (`.claude/skills/` in a repo)?**
A: It scans `~/.claude/skills/` (personal skills directory). To check project-level skills, you would need to adjust the scan path.

**Q: Will it break anything?**
A: No. It is read-only. The only file it writes to is `~/.claude/checkup-history.json`.

---

## Example: Real First Run

Here's the actual output from the first run on a library of 48 skills:

```
48 skills.
44 healthy. 4 need attention. 0 broken.

[!] /aqal-review: file named skill.md (lowercase) instead of SKILL.md, missing frontmatter
    -> Rename to SKILL.md and add name/description frontmatter

[!] /check-tutorial-updates: missing name: in frontmatter
    -> Add name: check-tutorial-updates to the YAML block

[!] Landing page counters don't match: total shows 47, actual is 48
    -> Update counters in skills-reference.html

[!] /transcript-to-proposal: stale file transcript-to-proposal.skill (12KB)
    -> False positive: file is a valid ZIP archive, not a stale artifact

Checked in 15 seconds.
```

The fourth item turned out to be a false positive — the `.skill` file was a valid ZIP package, not a stale artifact. This illustrates why the skill reports rather than auto-fixes: automated judgment has limits.

---

## Contributing

Issues and pull requests are welcome. If you find a check that produces false positives, or want to propose a new check, please open an issue describing:

1. What the check should detect
2. An example of the problem in the wild
3. Whether it's a FACT (deterministic) or SUGGESTION (AI judgment)

---

## License

MIT
