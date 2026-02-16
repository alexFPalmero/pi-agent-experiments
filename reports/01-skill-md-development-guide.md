# Report 1: How to Develop SKILL.md Files for Pi Agent

## What is a SKILL.md?

A SKILL.md is a structured Markdown file with YAML frontmatter that extends an AI coding agent's capabilities. It follows the **Agent Skills** open standard (agentskills.io) and works across multiple AI tools: Pi Agent, Claude Code, Cursor, Codex CLI, Amp, and Droid.

The core idea is **progressive disclosure**: metadata is always loaded (~100 tokens), full instructions load only when invoked (<5,000 tokens recommended), and reference files load only when needed. This prevents context window bloat.

---

## Anatomy of a SKILL.md

### 1. Frontmatter (YAML)

The YAML block between `---` markers contains metadata:

```yaml
---
name: my-skill-name
description: What this skill does and when to use it. Include keywords users naturally say.
license: Apache-2.0
compatibility: Requires Xcode 16+, swift 6.0+
metadata:
  author: Your Name
  version: "1.0.0"
---
```

**Required fields:**
- `name` (1-64 chars): Lowercase letters, numbers, hyphens only. No leading/trailing/consecutive hyphens.
- `description` (1-1024 chars): Critical field. The AI reads this to decide when to invoke the skill. Include both what it does AND when to use it.

**Optional fields:**
| Field | Purpose |
|---|---|
| `license` | License identifier (e.g., "Apache-2.0") |
| `compatibility` | Environment requirements (1-500 chars) |
| `metadata` | Key-value map (author, version, etc.) |
| `allowed-tools` | Space-delimited list of pre-approved tools |
| `disable-model-invocation` | `true` = manual-only via `/skill-name` |
| `user-invocable` | `false` = Claude-only, hidden from `/` menu |
| `argument-hint` | Autocomplete hint (e.g., `[file-path]`) |
| `model` | Override model for this skill |
| `context` | `fork` = run in isolated subagent context |
| `agent` | Subagent type when using `context: fork` |
| `hooks` | Lifecycle hooks scoped to skill |

### 2. Body (Markdown)

The body contains instructions, examples, and references. **Keep it under 500 lines** to minimize context usage.

### 3. Directory Structure

```
skill-name/
├── SKILL.md              # Required -- main instructions
├── references/           # Optional -- loaded on-demand
│   ├── REFERENCE.md
│   └── domain-topic.md
├── scripts/              # Optional -- executable code
│   └── helper.py
├── assets/               # Optional -- static resources (not loaded into context)
│   └── templates/
└── examples/             # Optional -- sample outputs
    └── sample.md
```

**Do NOT include:** README.md, INSTALLATION_GUIDE.md, CHANGELOG.md, or any auxiliary documentation files.

---

## The Three-Level Loading Model

| Level | What Loads | Token Budget | When |
|---|---|---|---|
| **Metadata** | `name` + `description` | ~100 tokens | Always in context |
| **Instructions** | Full SKILL.md body | <5,000 tokens recommended | When skill is invoked |
| **Resources** | Files in `references/`, `scripts/`, `assets/` | As needed | When explicitly referenced |

This design is critical: the AI always knows your skill exists (level 1) but does not waste context until it is actually needed (levels 2-3).

---

## Core Principles for Writing Skills

### Principle 1: Concise is Key

The context window is a shared resource. The AI is already very smart -- only add context it does not have. Prefer concise examples over verbose explanations.

**Bad:**
```markdown
## How to Create a View
When you want to create a view in SwiftUI, you need to define a struct that conforms
to the View protocol. The View protocol requires a body property that returns some View.
This body property is a computed property that uses a result builder...
```

**Good:**
```markdown
## SwiftUI Views
Use `@Observable` (not `ObservableObject`) with `@State` (not `@StateObject`):
```swift
@Observable class Model { var name = "" }
struct MyView: View {
    @State var model = Model()
    var body: some View { Text(model.name) }
}
```

### Principle 2: Set Degrees of Freedom

Choose the right level of prescriptiveness:

- **High freedom** (text guidance): Multiple valid approaches, context-dependent decisions. Example: architecture recommendations.
- **Medium freedom** (pseudocode/patterns): A preferred pattern exists but some variation is acceptable. Example: naming conventions with examples.
- **Low freedom** (specific scripts/code): Operations are fragile, consistency is critical. Example: exact Package.swift structure.

### Principle 3: Focus on What the AI Gets Wrong

Do not teach the AI things it already knows well. Focus on:
- Outdated patterns it defaults to (training data bias)
- APIs it hallucinates
- Nuances specific to your domain
- Platform-specific gotchas

---

## Skill Writing Process

### Step 1: Define the Scope
What does the skill cover? What does it NOT cover? A focused skill is better than a bloated one.

### Step 2: Identify the Knowledge Gaps
What does the AI consistently get wrong in this domain? Test with prompts and catalog the failures.

### Step 3: Plan the Structure
- Main SKILL.md: Core rules, patterns, and quick-reference examples (<500 lines)
- References: Deep-dive topics loaded on demand
- Scripts: Deterministic operations that should not be left to AI interpretation

### Step 4: Write with Progressive Disclosure
Put the most critical rules first. Link to reference files for depth:

```markdown
## Navigation
Use `NavigationStack` (not `NavigationView`). For complex routing patterns,
see [NAVIGATION.md](references/NAVIGATION.md).
```

### Step 5: Test and Iterate
Run the skill against real prompts. If the AI still makes mistakes, strengthen the relevant instructions. If a section is never referenced, remove it.

---

## String Substitutions

Skills support dynamic values in the body:

| Variable | Description |
|---|---|
| `$ARGUMENTS` | All arguments passed when invoking |
| `$ARGUMENTS[N]` or `$N` | Specific argument by index |
| `${CLAUDE_SESSION_ID}` | Current session ID |

---

## Invocation Control Matrix

| Setting | User Can Invoke | AI Can Invoke | Use Case |
|---|---|---|---|
| (default) | Yes | Yes | Standard skill |
| `disable-model-invocation: true` | Yes | No | Manual-only workflows |
| `user-invocable: false` | No | Yes | Background knowledge |

---

## Distribution

Skills can live at different levels:

| Scope | Location | Priority |
|---|---|---|
| Enterprise | Managed settings | Highest |
| Personal | `~/.claude/skills/skill-name/SKILL.md` | High |
| Project | `.claude/skills/skill-name/SKILL.md` | Medium |
| Plugin | `<plugin>/skills/skill-name/SKILL.md` | Lowest |

When skills share the same name, higher-priority scopes win.

---

## Checklist for a Complete Skill

- [ ] Frontmatter has `name` and `description` (both required)
- [ ] Description includes keywords users naturally say
- [ ] Main SKILL.md is under 500 lines
- [ ] Instructions total under 5,000 tokens
- [ ] No README.md, CHANGELOG.md, or auxiliary docs
- [ ] Reference files are linked with clear descriptions of when to load them
- [ ] Scripts are self-contained with helpful error messages
- [ ] Assets are not loaded into context (used only in output)
- [ ] Tested against real prompts with iterative refinement
