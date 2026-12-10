---
name: kuato
description: Kuato is the user's own terminal-native visual-feedback tool. Use when the user says "kuato", "start kuato", "open kuato", or asks to point at something in the browser and have the change applied. Works on any framework (React, Vue, Svelte, Next, plain HTML): the user clicks an element in the browser, you make the code change. Runs locally; daemon on port 42100.
allowed-tools: Bash(kuato:*), Bash(agent-browser:*), Bash(osascript:*), Bash(npm install -g *), Bash(npm run build), Bash(rg:*)
---

# Kuato

Kuato is the user's own visual-feedback loop. The user clicks an element (or selects text) in the running app, then describes the change in the terminal. The pin arrives with their message and you apply the change. It works with any framework because it captures the element's identity (text, attributes, selector, context), and you find the source by searching the repo.

The global `kuato` CLI is installed with `npm install -g .` from the repo. The daemon runs at http://127.0.0.1:42100. The daemon is the on-switch for the feedback hooks, which makes this a separate mode from normal browser use.

## Starting (when the user says "kuato")

1. `kuato start [url]` starts the daemon and wires the hooks into the current project. The default URL is http://localhost:5173. The user runs their own dev server; Kuato only overlays it.
2. Open the app with `agent-browser --headed open <url>`, then `agent-browser wait --load networkidle`. agent-browser is headless by default, and the user has to see and click the window.
   - The window is **Google Chrome for Testing**, agent-browser's bundled Chrome, not the user's everyday Chrome. Tell them to look for it.
   - On macOS, bring it to the front: `osascript -e 'tell application "Google Chrome for Testing" to activate'`.
   - To use the user's own Chrome instead: `agent-browser --auto-connect open <url>`. Their Chrome must have been started with `--remote-debugging-port`.
3. Inject the overlay: `agent-browser eval "$(cat "$(kuato overlay-path)")"`. It mounts a **Comment** button and guards against double injection. It's ready when `agent-browser eval "!!document.querySelector('[data-vft-toggle]')"` prints `true`.
4. Tell the user: use the Chrome for Testing window, click **Comment**, pin one element, then describe the change here. The "?" marker clears when the change is live.

## The feedback loop (one pin, one change)

- **Find the source by searching.** Ripgrep the repo for the pin's visible text, `data-*`, `aria-label` or id, then confirm the match renders this element. The optional `source hint` (React+Vite dev only) is something to check, not to trust.
- **Look at it** with an agent-browser screenshot of the pin's selector.
- **Make the change.** HMR apps repaint on their own. The marker clears when the Stop hook fires, not when you start editing.
- **Pages without HMR** (plain `.html`, `python -m http.server`, frameworks that don't hot-reload CSS) need a reload. Chrome serves cached CSS/JS even on a fresh `open`, so add a cache-busting param: `agent-browser open "<url>?v=<n>"`, bumping `n` each turn. Then `eval` the computed style or text you changed. If it still shows the old value, bump the param and reload again.
- **A full reload wipes the overlay** (it survives HMR). If `[data-vft-toggle]` is gone, re-inject the overlay so the next pin works.
- **One pin, one change.** Don't queue or batch them.

To end: `kuato stop` stops the daemon (the hooks stay and do nothing). `kuato uninstall` removes the hooks from the project.

## If `kuato` is missing or broken

If `command -v kuato` fails or `kuato status` says the overlay isn't built:

1. Find the source: `find ~/Documents/Projects -maxdepth 3 -type d -iname kuato`. Pick the folder with `src/cli.ts` and `hooks/`.
2. In it, run `npm install && npm run build && npm install -g .`
3. Run `kuato install` to reinstall this skill to match the build, then `kuato status`.
