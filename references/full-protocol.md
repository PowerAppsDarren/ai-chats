# AI-Chats Protocol v3.2 — Full Reference

This is the detailed reference for edge cases and background. For the actionable workflow, see `../SKILL.md`.

---

## Protocol Scope

The AI-Chats protocol is **MANDATORY** for ALL AI coding assistants: Claude Code, Gemini CLI, Qwen CLI, Kilo Code Extension, Codex Extension, and any other tool. Every AI-assisted development session must be documented in `.ai-chats/`.

---

## Filename Convention — Detailed Rules

### Pattern
```
[Model-Name-Version]--[NN].md
```

### Rules
1. **No spaces** — replace all spaces with dashes (`-`)
2. **Double dash** (`--`) before sequence number — clearly separates model from number
3. **Always include version** — no exceptions
4. **Include variants** if applicable: `Turbo`, `Pro`, `Ultra`, `Coder`
5. **Two-digit sequence** — `00` through `99`
6. **Consistent naming** — same model always uses the same identifier

### Why These Rules Matter
- Shell scripts break with spaces (require constant quoting)
- URLs become ugly with `%20` encoding
- Cross-platform issues between Windows/Mac/Linux
- Double dash visually distinguishes model name from sequence

### Special Characters in Model Names
| Character | Replacement |
|-----------|-------------|
| Space | `-` (dash) |
| `/` | `-` (dash) |
| `:` | `-` (dash) |
| `*` | `-star` |

### Complete Model Identifier Reference

| Tool | Model | Identifier |
|------|-------|-----------|
| Claude Code | Opus 4.6 | `Opus-4.6` |
| Claude Code | Sonnet 4.6 | `Sonnet-4.6` |
| Claude Code | Haiku 4.5 | `Haiku-4.5` |
| Gemini CLI | Gemini 2.5 Pro | `Gemini-Pro-2.5` |
| Gemini CLI | Gemini 2.0 Flash | `Gemini-Flash-2.0` |
| Gemini CLI | Gemini 1.5 Ultra | `Gemini-Ultra-1.5` |
| Qwen CLI | Qwen 2.5 | `Qwen-2.5` |
| Qwen CLI | Qwen 2.5 Coder | `Qwen-2.5-Coder` |
| Qwen CLI | Qwen 72B | `Qwen-72B` |
| GPT | GPT-4o | `GPT-4o` |
| GPT | GPT-4 Turbo | `GPT-4-Turbo` |
| GPT | GPT-3.5 Turbo | `GPT-3.5-Turbo` |
| DeepSeek | DeepSeek V3 | `DeepSeek-V3` |
| DeepSeek | DeepSeek Coder V2 | `DeepSeek-Coder-V2` |

For unlisted models: include version, no spaces, use dashes, double dash before sequence.

---

## Folder Naming Convention

```
.ai-chats/YYYY-MM-DD-XX-description/
```

| Part | Format | Example |
|------|--------|---------|
| Year | `YYYY` (4 digits) | `2026` |
| Month | `MM` (2 digits) | `02` |
| Day | `DD` (2 digits) | `26` |
| Sequence | `XX` (2 digits) | `01` |
| Description | kebab-case, 2-3 words | `docker-setup` |

### Determining Sequence Number
1. List all folders in `.ai-chats/` for today's date
2. Next number = count + 1, zero-padded to 2 digits
3. If no folders exist for today, start at `01`

### Topic Matching
When checking if an existing folder matches the current session:
- Use fuzzy matching — don't create duplicates for similar topics
- Read existing `--00.md` files if the description is ambiguous
- Prefer reusing an existing folder over creating a near-duplicate

---

## `--00.md` Summary File — Full Structure

```markdown
# AI Chat Session: [Topic]
- **Date:** YYYY-MM-DD HH:MM
- **Model:** [Exact Model Name/Version]
- **Topic:** Brief description
- **Tool:** Claude Code / Gemini CLI / Qwen CLI / etc.
- **Project:** Project name
- **Exchange Count:** Total number of exchange files

## Summary
- High-level overview of what was discussed
- Main objectives and goals
- Key decisions made
- Overall outcome

## Technical Details
- Technologies used
- Frameworks and libraries
- APIs and services
- Configuration changes
- Dependencies added/removed
- Files created/modified (list with paths)

## Lessons Learned
- What worked well
- What didn't work
- Debugging insights
- Performance discoveries

## Next Steps
- Unfinished tasks
- Future improvements
- Follow-up questions

## Exchange Index
- [01 - Brief Description](./Model--01.md)
- [02 - Brief Description](./Model--02.md)
- [03 - Brief Description](./Model--03.md)
```

---

## Exchange Files — What to Include

Exchange files (`--01` and up) contain **one conversation exchange**:

```markdown
# Exchange NN: [Brief Description]
- **Timestamp:** YYYY-MM-DD HH:MM

## User Input
[Full user message including code, errors, context]

## AI Response
[Complete AI response text]
```

### "Verbatim" Definition (v3.2 Clarification)
- **Required**: Full user input text + full AI response text
- **Optional**: Tool call JSON, function results, raw file contents read during the exchange
- **Rationale**: Including every tool call and file read creates 50KB+ files that obscure the actual conversation. Preserve the dialogue; include tool details only when they add diagnostic or educational value.

---

## Multi-Model Collaboration

When multiple AI models work in the same session folder:
1. Each model creates its **own** files (own `--00.md` and exchange files)
2. Models should **read** other models' files for context before starting
3. Models can **reference** work done by other models
4. The folder becomes a comprehensive record of collaborative work

---

## Auto-Create Behavior

If `.ai-chats/` does **not** exist in a repo:
- Create it immediately
- Do NOT warn, do NOT ask permission — just create it
- Copy `README.md` from `~/.claude/.ai-chats/README.md`
- Create `INDEX.md` from the template

This is a non-negotiable auto-fix defined in the global `CLAUDE.md`.

---

## Search and Discovery

```bash
# Search all AI chats for a keyword
grep -r "database migration" .ai-chats/

# Find sessions by date
ls .ai-chats/2026-02-*/

# Search for specific errors
grep -r "TypeError" .ai-chats/ --include="*.md"

# Find what a specific model worked on
find .ai-chats -name "Gemini*--*.md"
```

---

## Version History

| Version | Key Change |
|---------|-----------|
| v1.0 | Single file per session — led to huge files |
| v2.0 | Folder per session, single file per model — led to summarization |
| v3.0 | Split files (--00 summary + --01+ exchanges) — solved verbatim problem |
| v3.2 | Added mandatory INDEX.md for cross-session discovery |

The split-file structure in v3.0+ prevents context pressure that causes AI models to summarize instead of preserving verbatim content.
