# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of browser games built as single self-contained HTML files. Each file includes all HTML, CSS, and JavaScript inline — no build tools, no dependencies, no bundler. Open any file directly in a browser to play.

## GitHub Workflow

**Commit and push after every meaningful unit of work** — new features, bug fixes, new files, and significant edits all warrant their own commit. Never leave work uncommitted. The goal is that the GitHub repo always reflects the current state so no progress is ever lost.

```bash
git add <file>
git commit -m "short description of what changed and why"
git push
```

Commit message rules:
- Use present tense, imperative mood ("add", "fix", "update" — not "added" or "adding")
- Be specific: `fix snake collision when hitting bottom wall` not `fix bug`
- One logical change per commit — don't bundle unrelated edits

Remote: https://github.com/katlinji-ca/browser-games
Git identity: `user.email = kellypop@live.com`, `user.name = katlinji-ca`

## Architecture

Every game follows the same single-file pattern:

- **Rendering** — HTML5 Canvas only. No image files. All sprites are drawn programmatically using `ctx` primitives (rects, arcs, lines).
- **Game loop** — `requestAnimationFrame` with delta-time (`dt`) passed to all update functions.
- **Input** — Raw `keydown`/`keyup` events stored in a `keys` object; mouse position tracked via `mousemove`.
- **No classes for simple games** — `tictactoe.html` and `snake.html` use plain functions and state objects. `shooter.html` uses ES6 classes for the enemy hierarchy.

### shooter.html specifics

- `Enemy` is the base class; `Grunt`, `Flanker`, `Sniper`, and `Boss` extend it.
- Global arrays `bullets[]` and `particles[]` are managed each frame — items are spliced out when expired or collided.
- `game.state` drives the main loop: `menu → playing → level_clear → game_over`.
- Level configs live in the `LEVELS` array at the top — add/modify waves there.
- `game.fastBullets` flag is checked in the bullet spawn path to scale enemy bullet speed for level 4+.
