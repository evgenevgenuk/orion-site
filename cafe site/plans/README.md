# План виправлень — сайт кафе «Зерно»

Аудит unslop · canon `public-2026.11.06-1` · checksum `2ff9cedd3abd8868acb8ea7c4fffa3b32cd6ed6971788ad3aca4a1a8d19ab78f` · теми: copy, interface, process (remote, не локальна копія) · детектор unslop 1.0.3.
Дані прогону: `.canon/route.json`, `.canon/detect.json`.

## Порядок виконання
| # | План | Правило | Статус | Прапорці | Коміт |
|---|------|---------|--------|----------|-------|
| 001 | [Кольори в токени](001-color-tokens.md) | B-1 | done 2026-11-28 (без git — бекап ~/.claude/backups/cafe-site-2026-11-28-1105) | TOUCHES-DS | — |
| 002 | [Відступ від краю на телефоні](002-mobile-edge-padding.md) | J-3a | done 2026-11-28 (без git — бекап ~/.claude/backups/cafe-site-2026-11-28-1105) | — | — |
| 003 | [Зона натиску меню на телефоні](003-touch-targets.md) | KR-3 | done 2026-11-28 (без git — бекап ~/.claude/backups/cafe-site-2026-11-28-1105) | — | — |
| 004 | [Назва страви двічі](004-duplicate-captions.md) | DEC-1 | done 2026-11-28 (без git — бекап ~/.claude/backups/cafe-site-2026-11-28-1105) | — | — |
| 005 | [Чорні рамки](005-lines-and-borders.md) | DEC-2, DEC-3 | done 2026-11-28 (без git — бекап ~/.claude/backups/cafe-site-2026-11-28-1105) | — | — |

001 першим: план 005 спирається на токен `--color-line`.
Виконання: `unslop execute plans/NNN-*.md` (по одному, в окремому worktree).
