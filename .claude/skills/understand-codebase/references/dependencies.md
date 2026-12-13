# Dependencies and invocation

Use project-local `.claude/skills/` (Claude Code) or `.agents/skills/` (Codex). Resolve actual installed versions and read only resources needed for the phase. The uploaded `doc-and-modernize` is bundled unchanged, including both upstream reference files. Install remaining upstream skills directly using `README_CODEBASE.md`. No custom installer. Review third-party instructions and scripts before granting execution permissions. Record actual versions and retain any Skills CLI lock file.

| Phase | Upstream | Use |
|---|---|---|
| Map | [acquire-codebase-knowledge](https://github.com/github/awesome-copilot/tree/main/skills/acquire-codebase-knowledge) | Compact: scanner and investigation references only; full: native skill and seven working docs. Python 3.8+ and Git. |
| Write | [documentation-writer](https://awesome-copilot.github.com/skill/documentation-writer/) | Explanation/Reference audience: backend developer. Approved templates govern outline; preserve native approval gates. |
| Trace / verify | [doc-and-modernize](https://github.com/github/awesome-copilot/tree/main/skills/doc-and-modernize) | Bundled original from user ZIP. Use only local-first Documentation-mode guidance, specifically the subsystem deep-dive, citations and confidence assessment. Scope to one flow. Do not run the full original architecture-document workflow, do not use Modernization mode. No executable scripts in the supplied archive. |
| Domain (optional) | [domain-modeling](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling) | Only resolved terminology and ambiguity review; no invented ADRs. |
| Align (optional) | [grill-with-docs](https://github.com/mattpocock/skills) + [grilling](https://github.com/mattpocock/skills) | User explicitly invokes when needed; scope to unresolved intent. |

The orchestrator deliberately adapts the original Documentation-mode investigation rather than invoking its broad output contract. Read only that section of the bundled `SKILL.md`; the migration references are retained for upstream fidelity, not needed by this workflow. The evidence packet is internal working material, not a third final document. Use the agreed Vietnamese Overview and DD templates. Do not contact remotes, create repository agent instructions, execute builds or tests, or disclose secrets while investigating. Local Git reads are allowed.

`documentation-writer` must not re-discover the repository or replace the two approved templates. Evidence and scope are its inputs. If native dispatch unavailable, follow installed instructions only where permitted; never impersonate a missing skill. Local fallback requires user permission and must be labeled. Optional skills may be skipped; note that in state rather than blocking. No BMad, uv, Teach, GSD or feature-implementation skills needed.

Project reference discovery, local fingerprinting and cross-checking are handled by the orchestrator and output contract. No additional skill, runtime or network access is required for Markdown/TXT inputs; unreadable formats are recorded as limitations.
