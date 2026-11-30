# Handoff  (updated 2026-11-24)

## Graphify (standard in every project, to cut token usage)
- At the start of every session, use the Graphify knowledge graph before reading files. Query it with `/graphify` or the graphify MCP tools (`query_graph`, `get_neighbors`, `shortest_path`) and open only the files it points to.
- If `graphify-out/` is missing, build it:
  - Mac (Claude Code): `uv tool install graphifyy && graphify install` once, then run `/graphify .` in this repo
  - Claude app: run `graphify .` here, then add the MCP server `uvx --from "graphifyy[mcp]" graphify-mcp`
  - Cloud session: `pip install graphifyy`, then `graphify .`
- Rebuild the graph after big changes. `graphify-out/` is generated, so keep it out of git.

## What this repo is
Free, MIT-licensed AI skills for tax, money, jobs, creators and crypto in India, Canada and the US. 28 skills in 9 plugins. Works in Claude Code, the Claude app, Codex, Gemini, Cursor and Copilot. Goal: GitHub stars and an application to Claude for Open Source.

## Layout
- plugins/<plugin>/skills/<skill>/SKILL.md - the skills; scripts/ beside them hold the calculators
- .claude-plugin/marketplace.json, plugins/*/.claude-plugin/plugin.json - Claude Code marketplace
- AGENTS.md - entry point for non-Claude agents
- examples/*.csv - sample inputs the scripts and CI run on
- tools/build.py - embeds each script into its SKILL.md (`<!-- embed: path -->`) and writes the skill tree into README.md and AGENTS.md
- site-src/*.html - website page bodies; tools/build_site.py wraps them into docs/*.html (shared head, nav, footer)
- docs/ - GitHub Pages site (Hallmark Dusk theme: glass panels on slate, fog photograph behind the home hero, hotlinked from Wikimedia with credit in the footer): site.css, tokens.css, base.css, calc.js (browser ports of the calculators), site.js, fonts/, img/, media/
- tools/check_site.py - compares calc.js with the Python scripts on 1,500 random cases
- .github/workflows/check.yml - CI; yearly-update.yml opens a rules-update issue every Jan 5

## Commands
- after editing a skill or script: `python3 tools/build.py`
- after editing site-src: `python3 tools/build_site.py`
- check everything: `python3 tools/build.py --check && python3 tools/build_site.py --check && python3 tools/check_site.py && claude plugin validate .`
- design lint: `node ~/.claude/skills/hallmark/scripts/sloplint.mjs docs/{index,india,canada,us,creators,crypto}.html --genre modern-minimal --render`

## Conventions
- Commits authored as `ronitgupta43-ops <ronitgupta43@gmail.com>`, with NO Co-Authored-By line.
- Simplest working code (ponytail). Skill name must equal its folder name.
- The claude.ai upload keeps only SKILL.md, so scripts must stay embedded (build.py does it).
- Never invent numbers on the site; every figure comes from the scripts or official 2026 limits.
- Website: no eyebrows or all-caps labels, every animation has a reduced-motion fallback.

## Done recently
- New skill: india-rsu-foreign-stocks (vest perquisite, 24-month rule, 12.5% LTCG, Schedule FA, Form 67, FAST-DS until 31 Dec 2026)
- New skills: canada-first-home (down payment, CMHC, stress test, ON/Toronto LTT) and money/debt-payoff (avalanche vs snowball)
- Six-page website (home, india, canada, us, creators, crypto) with live calculators, video and photos
- Crypto plugin (crypto-portfolio: CA/IN/US tax from exchange CSVs, no API keys)
- Creator plugin (writer, plan, brand deals)
- Promo reels: tax-regime video (docs/media) and a 20s reel with Runway pictures (not in repo)

## Next / open
- Claude for Open Source application (Nov 2026): applying under "apply anyway" with country-skills first and canada-tax-toolkit second. Biggest gap vs the rules is outside contributors: steer people to the good first issues (UK #1, Australia #3, UAE #4)
- Promotion: posted on r/ClaudeAI, BuildWithClaude and r/SideProject (7.4k views, mostly Canada). r/opensource needs a 1-year-old account; finance subs ban self-promotion. Next: r/coolgithubprojects, r/ClaudeCode, Show HN, dev.to
- Awesome lists: PRs open on travisvn/awesome-claude-skills#1406 and BehiSecc/awesome-claude-skills#1199 (2026-11-05). ccplugins has pull requests turned off. Issue open on ComposioHQ/awesome-claude-skills
- From Nov 15 (repo 14 days old): hesreallyhim/awesome-claude-code via its issue form only, never a PR. At 20 stars: heilcheng/awesome-agent-skills. Later: VoltAgent/awesome-agent-skills (needs real usage)
- Rules change each January: follow the yearly-update issue checklist

## Gotchas
- Wix Madefor fonts: ₹ lives in the latin-ext files, so keep both unicode-range faces
- JS rounding must match Python's round-half-even (pyRound in calc.js)
- The cloud workspace can't reach Google Fonts, github.io or Runway downloads; fonts are self-hosted via npm fontsource
- CI runs Python 3.14: a bare % in an argparse help string crashes it, write "percent"
- pkill with a pattern that matches your own command kills the shell
