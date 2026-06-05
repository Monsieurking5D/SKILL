# Skills Inventory — pour copier sur autre PC

Date: 2026-06-05
Source PC: ~/.claude/skills + ~/.agents/skills

---

## SOURCE 1 — `~/.claude/skills/` (skills installés manuellement)

### Top-level (standalone)
- delegate-task
- frontend-design
- hallmark
- notebooklm
- prompt-master
- skill-discovery
- ui-ux-pro-max
- websites-100-audit

### Suite SEO (31)
- seo
- seo-audit
- seo-backlinks
- seo-cluster
- seo-competitor-pages
- seo-content
- seo-content-brief
- seo-dataforseo
- seo-drift
- seo-ecommerce
- seo-firecrawl
- seo-flow
- seo-geo
- seo-google
- seo-hreflang
- seo-image-gen
- seo-images
- seo-local
- seo-maps
- seo-page
- seo-plan
- seo-programmatic
- seo-schema
- seo-sitemap
- seo-sxo
- seo-technical

### ecc/ (set complet ECC — ~80)
agent-introspection-debugging, agent-sort, ai-regression-testing, android-clean-architecture,
angular-developer, api-design, backend-patterns, clickhouse-io, code-tour, coding-standards,
compose-multiplatform-patterns, configure-ecc, continuous-learning, continuous-learning-v2,
council, cpp-coding-standards, cpp-testing, csharp-testing, dart-flutter-patterns,
database-migrations, django-patterns, django-tdd, django-verification, dmux-workflows,
dotnet-patterns, e2e-testing, error-handling, eval-harness, fastapi-patterns,
frontend-design-direction, frontend-patterns, frontend-slides, fsharp-testing, golang-patterns,
golang-testing, hookify-rules, iterative-retrieval, java-coding-standards, jpa-patterns,
kotlin-coroutines-flows, kotlin-exposed-patterns, kotlin-ktor-patterns, kotlin-patterns,
kotlin-testing, laravel-patterns, laravel-plugin-discovery, laravel-tdd, laravel-verification,
make-interfaces-feel-better, mcp-server-patterns, motion-ui, mysql-patterns, nestjs-patterns,
perl-patterns, perl-testing, plankton-code-quality, postgres-patterns, prisma-patterns,
production-audit, python-patterns, python-testing, quarkus-patterns, quarkus-tdd,
quarkus-verification, react-patterns, react-performance, react-testing, rust-patterns,
rust-testing, skill-scout, skill-stocktake, springboot-patterns, springboot-tdd,
springboot-verification, strategic-compact, tdd-workflow, ui-to-vue, verification-loop,
windows-desktop-e2e

---

## SOURCE 2 — `~/.agents/skills/` (Matt Pocock set; symlinkés dans .claude)

- caveman
- diagnose
- grill-me
- grill-with-docs
- handoff
- improve-codebase-architecture
- notebooklm
- prototype
- setup-matt-pocock-skills
- tdd
- to-issues
- to-prd
- triage
- write-a-skill
- zoom-out

> Note: dans ~/.claude/skills ces noms sont des symlinks vers ~/.agents/skills.
> Sur le nouveau PC, copier ~/.agents/skills d'abord, puis recréer les symlinks
> (ou simplement copier le contenu réel).

---

## SOURCE 3 — Plugins (NE PAS copier en fichiers — réinstaller)

Installés via marketplace `/plugin`. Réinstaller sur le nouveau PC:
- vercel (claude-plugins-official)
- supabase (claude-plugins-official)
- caveman (marketplace caveman)
- claude-plugins-official (discord, imessage, telegram, hookify, mcp-server-dev, plugin-dev, etc.)

---

## COMMANDES COPIE (PowerShell, vers lecteur ex. E:\skills-backup)

```powershell
$dst = "E:\skills-backup"
New-Item -ItemType Directory -Force "$dst\claude-skills"
New-Item -ItemType Directory -Force "$dst\agents-skills"

# Copier le contenu RÉEL (résout les symlinks)
robocopy "$env:USERPROFILE\.claude\skills" "$dst\claude-skills" /E /SL:0 /XJ
robocopy "$env:USERPROFILE\.agents\skills" "$dst\agents-skills" /E
```

## RESTAURATION sur nouveau PC

```powershell
robocopy "E:\skills-backup\agents-skills" "$env:USERPROFILE\.agents\skills" /E
robocopy "E:\skills-backup\claude-skills" "$env:USERPROFILE\.claude\skills" /E
# Puis réinstaller les plugins via /plugin dans Claude Code
```
