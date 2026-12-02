# team v0.1.9

Council-style codebase-assessment plugin for Claude Code, Codex, and Cursor. Its 6 skills route a codebase or question through 11 agent definitions and return a reviewed technical assessment.

## Architecture

Six shared skills provide the full council and focused reviews:

- `team`: assess the current directory, a named codebase, or a question.
- `research`, `technical`, `skeptics`: run the corresponding committee.
- `consensus`: collect explicitly requested outside-model opinions.
- `doubt`: challenge a current approach.

Use the namespaced entry point exposed by the runtime, such as `/team:team` or
`/team:consensus`. The `skills/` definitions own each protocol.

## The team

| Committee | Seats |
|-----------|-------|
| **Research** | recon, scout |
| **Technical** | architect, greybeard, safety, tester |
| **Skeptics** | breaker, cynic |
| **Legal check** | legal (standalone) |
| **Chair** | executive |
| **Polish** | editor |

The 11-seat council runs its committees in parallel, with the legal check alongside them. Each committee chair synthesizes its seats. The executive sees the committee reports plus the legal list, not eleven separate voices.

## Plugin Structure

```
.claude-plugin/          Claude plugin and marketplace metadata
.codex-plugin/           Codex plugin metadata
.cursor-plugin/          Cursor plugin metadata
agents/                  11 agent definitions
  executive.md           Chair, synthesis
  editor.md              Post-verdict humanize
  recon.md               Internal codebase map
  scout.md               External prior art scan
  legal.md               IP, licensing, red-flag check (standalone)
  architect.md           Codebase fit
  greybeard.md           Old-engineer review of scaling and ops
  safety.md              Failure recovery, fallbacks
  tester.md              Verification, regression
  breaker.md             Adversarial attack on the assessment
  cynic.md               Pre-mortem, kill criteria, devil's advocate
skills/                  6 skill entry points
  team/                  Full council protocol and scope routing
  technical/             Technical committee only
  skeptics/              Skeptics committee only
  research/              Research phase only
  consensus/             Read-only second opinions from external models
  doubt/                 Targeted challenge to a current approach
scripts/banner.sh        ASCII banners
```

## Council protocol rules

1. Facts outrank precedent. Precedent outranks taste.
2. Every criticism must include a concrete failure mode.
3. Cynic must always dissent (absorbs the catfish role).
4. Editor is post-verdict only.
5. Dissenting opinions are always preserved.
6. Consultants are best-effort. Skill works fine when external models are unreachable.
7. Paid outside-model consultants require explicit external-consult or fan-out authorization. Installed provider CLIs may provide them, but Team retains a native fallback.
8. Consensus uses native Claude Code, Grok, Ollama Cloud, Muse Code, or Claude Code configured
   separately for Z.ai. A missing or failed outside voice stays unavailable;
   no API, gateway, or alternate provider silently replaces it. Native read-only
   agents can support the council when outside routes are unavailable, but are
   not evidence of an outside-model consultation. See [the consensus protocol](skills/consensus/SKILL.md)
   for route discovery and provider/model provenance.

## Development

The plugin has no build step. After editing its Markdown or package metadata, run:

```sh
python3 -B -m unittest discover -s tests -v
bash -n scripts/banner.sh
```

The package tests cover runtime manifests, skill inventory, and outside-model
consultation guidance. They do not call providers or establish live authentication.
The banner script uses `pyfiglet`, `toilet`, or `figlet` when available and falls
back to plain text.
