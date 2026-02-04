# Code Guardian Skill

Anti-footgun protocol for AI-assisted coding. Prevents common AI coding failures: wrong assumptions, over-engineering, dead code, scope creep, sycophantic agreement, and silent modifications.

This skill provides PRE-FLIGHT and POST-FLIGHT checklists that guide AI assistants to write better, simpler code.

## Who this is for

- Teams using AI coding assistants who want to prevent common pitfalls
- Developers who value simplicity over unnecessary abstraction
- Anyone who's been burned by AI-generated code that grew out of control

## How to Use This Skill

### Option A: Using skills.sh (recommended)

Install this skill with a single command:

```bash
npx skills add https://github.com/ak68a/code-guardian-skill --skill code-guardian-skill
```

Then use the skill in your AI agent:
> Use the code-guardian skill before implementing this feature

### Option B: Claude Code Plugin

#### Personal Usage

1. Add the marketplace:

```bash
/plugin marketplace add ak68a/code-guardian-skill
```

2. Install the Skill:

```bash
/plugin install code-guardian@code-guardian-skill
```

#### Project Configuration

To automatically provide this Skill to everyone working in a repository, configure the repository's `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "code-guardian@code-guardian-skill": true
  },
  "extraKnownMarketplaces": {
    "code-guardian-skill": {
      "source": {
        "source": "github",
        "repo": "ak68a/code-guardian-skill"
      }
    }
  }
}
```

### Option C: Manual install

1. Clone this repository
2. Install or symlink the `code-guardian-skill/` folder following your tool's official skills installation docs
3. Use your AI tool and ask it to use the "code-guardian" skill

## What This Skill Offers

### PRE-FLIGHT Checks (Before Coding)

- **Assumption Check**: Surface implicit assumptions before implementing
- **Ambiguity Detection**: Stop and clarify when multiple interpretations exist
- **Scope Confirmation**: Explicitly state what will and won't be touched
- **Simplicity-First Design**: Default to the simplest solution

### POST-FLIGHT Checks (After Coding)

- **Line count sanity**: Could this be 50% shorter?
- **Dead code scan**: Unused functions, imports, variables?
- **Scope drift**: Did anything change outside the stated scope?
- **Comment integrity**: Were unrelated comments modified?
- **API consistency**: Does this match existing codebase patterns?

### Anti-Patterns to Avoid

| Pattern | Instead |
|---------|---------|
| Adding abstraction "for flexibility" | Add it when actually needed |
| Creating generic APIs for specific problems | Write the specific solution first |
| Multiple files when one suffices | Start with one file, split when painful |
| Agreeing with questionable user direction | Push back with concrete reasons |

### Commands

Users can invoke anytime:
- **`cg pre`** - Run pre-flight checklist before coding
- **`cg post`** - Run post-flight checklist after coding
- **`cg simplify`** - Attempt minimal rewrite of last implementation
- **`cg scope`** - Report what was/wasn't touched
- **`cg assumptions`** - Surface all implicit assumptions

## Skill Structure

```text
code-guardian-skill/
  SKILL.md
  references/
    review-checklist.md - Detailed post-implementation review checklist
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This skill is open-source and available under the MIT License. See [LICENSE](LICENSE) for details.
