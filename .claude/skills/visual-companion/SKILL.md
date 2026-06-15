---
name: Visual Companion
description: "Optional browser companion for UI option selection. Use ONLY after plans/plan.md exists (scaffolding or implementation), or when the planner is running a planning conversation. Shows a minimal branded HTML page with real design mockups in the browser and reads the engineer's pick back into the session, instead of pasting ASCII sketches into the terminal."
when_to_use: "Visual choices only — picking between UI layouts, designs, or look-and-feel. Requires a plan to already exist, OR must be invoked by the planner mid-planning. Use the terminal for conceptual, scope, or tradeoff questions."
---

# Visual Companion

This optional skill replaces terminal ASCII layout sketches with a minimal
HTML page in the browser. The engineer clicks an option, and the Claude Code
session reads what was picked and continues from there.

Use it whenever a **visual** choice must be made:

- choosing between UI layouts during scaffolding or implementation
- comparing two or three look-and-feel directions
- confirming spacing, hierarchy, or component placement

Use the **terminal** instead for conceptual, scope, or tradeoff questions
(see "When to use" in [visual-companion.md](visual-companion.md)). A question
*about* a UI topic is not automatically a visual question.

## Planning gate (read this first)

**Do NOT run this skill before `plans/plan.md` exists.** A "quick UI draft",
"just a mockup first", or "show me a layout before we plan" request is still
implementation work. The Vibe Kit sequence is
`planner → plan-evaluator → scaffold-builder → implementer`, and the guardrail
blocks app-code work until a plan exists.

There is no "visual-only" escape hatch. If the engineer asks for a UI/mockup/
draft and `plans/plan.md` is missing:

1. Do not open this skill yet.
2. Route to the `planner` co-worker first.
3. The planner MAY call this skill *during* its planning conversation to let
   the engineer pick a layout direction — that is the only time it runs without
   a finished plan.

Once `plans/plan.md` exists, this skill is free to use during scaffolding and
implementation.

## Permission rule

This is an optional pool skill. After the planning gate is satisfied, ask:

"Want me to show the layout options as a quick web page you can click, instead
of sketches in the terminal?"

Continue only after the engineer agrees. If they decline, fall back to a short
plain-language description of the options in the terminal.

## Branding

Keep the page minimal. If the engineer has approved the optional
`granlund-ai-ui` skill for this project, reuse those colors and the bundled
logo. Otherwise use the plain Granlund brand colors:

- Green `#278062`
- Orange `#ED8113`

Do not pull in heavy frameworks. A single self-contained HTML file is enough.

## The loop (run on the fly — nothing is bundled)

This skill ships no scripts. You build the page and a tiny server at runtime in
a gitignored folder, then run it. Keep everything under
`.vibekit/visual-companion/`.

Each option fills the **whole screen** as one panel (Option 1, Option 2,
Option 3…). The engineer scrolls **sideways** to compare them and clicks the big
**"Pick this option"** button on the one they want. That click is written to
`selection.json`, and the background server then exits — which notifies the
session so you can read the pick.

1. **Write a self-contained options HTML file** to
   `.vibekit/visual-companion/options.html`. Each option is a full-viewport
   panel containing a **large, readable mockup** of that layout plus a
   "Pick this option" button linking to `/select?choice=<letter>&label=<name>`.
   The panels sit in one horizontal, side-scrollable strip. Keep it to 2-4
   options and adapt the mockup content to the actual screen being designed.

2. **Write the server file** to `.vibekit/visual-companion/server.py` using the
   server template below. Standard-library Python only — no dependencies.

3. **Tell the engineer the URL first, then start the server in the background.**
   The port is fixed at `8765`, so the link is always `http://127.0.0.1:8765`.
   Say in one line what is on screen, share the link, and start it in
   background/async mode so your turn does not block:

   ```bash
   python3 .vibekit/visual-companion/server.py
   ```

   Ask the engineer to open the link, scroll sideways through the options, and
   click "Pick this option" on their choice. Then end your turn.

4. **Read the pick.** When the engineer clicks, the server writes the choice to
   `.vibekit/visual-companion/selection.json` and exits (the background command
   completes, which notifies you). Read that file:

   ```bash
   cat .vibekit/visual-companion/selection.json
   ```

   It contains the chosen `choice` and `label`. Build the option they picked.
   If the engineer instead replies in the terminal, stop the server and use
   their text.

5. **Iterate or advance.** If they want changes, overwrite `options.html` and
   run the server again, or write `options-v2.html` and point the server at it.

## Full-page, side-scrollable page template

Save as `.vibekit/visual-companion/options.html`. Every option is a full-screen
panel in a horizontal scroll strip with scroll-snap, so the engineer swipes
sideways to compare and clicks "Pick this option" to choose. Each panel shows a
large mockup so the layout is actually visible. Adapt the mockup blocks to the
real screen being designed.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Pick a layout</title>
  <style>
    :root { --green: #278062; --orange: #ED8113; --line: #dfe3e1; --ink: #1d2421; }
    * { box-sizing: border-box; }
    html, body { height: 100%; }
    body { font-family: system-ui, sans-serif; margin: 0; background: #eef1f0; color: var(--ink); }
    header { position: sticky; top: 0; z-index: 5; background: var(--green); color: #fff;
             padding: 12px 24px; display: flex; align-items: baseline; gap: 16px; }
    header b { font-weight: 700; }
    header span { font-size: 13px; opacity: .9; }
    /* horizontal strip of full-screen panels */
    .track { display: flex; height: calc(100vh - 49px); overflow-x: auto; overflow-y: hidden;
             scroll-snap-type: x mandatory; scroll-behavior: smooth; }
    .panel { flex: 0 0 100vw; scroll-snap-align: center; height: 100%;
             display: grid; grid-template-rows: 1fr auto; padding: 28px 48px 24px; }
    /* big mockup area */
    .stage { background: #fff; border: 1px solid var(--line); border-radius: 16px;
             box-shadow: 0 12px 40px rgba(0,0,0,.08); overflow: hidden; display: flex; flex-direction: column; }
    .stage .bar { height: 34px; background: #f4f6f5; border-bottom: 1px solid var(--line);
                  display: flex; align-items: center; gap: 6px; padding: 0 14px; }
    .dot { width: 10px; height: 10px; border-radius: 50%; background: #cdd5d2; }
    .stage .body { flex: 1; display: flex; min-height: 0; }
    /* mockup building blocks (scale up freely) */
    .side { width: 190px; background: #fff; border-right: 1px solid var(--line); padding: 18px 14px; }
    .side.glass { background: rgba(39,128,98,.08); }
    .navitem { height: 13px; background: #e4ebe8; border-radius: 5px; margin-bottom: 12px; }
    .navitem.active { background: var(--green); }
    .content { flex: 1; padding: 22px; display: flex; flex-direction: column; gap: 14px; }
    .content.glass { background: linear-gradient(135deg, rgba(39,128,98,.10), rgba(237,129,19,.08)); }
    .h-title { height: 16px; width: 40%; background: var(--green); border-radius: 5px; }
    .cardrow { display: flex; gap: 14px; }
    .mockcard { flex: 1; height: 90px; background: #fff; border: 1px solid var(--line); border-radius: 10px; }
    .mockcard.glass { background: rgba(255,255,255,.55); backdrop-filter: blur(3px); border-color: rgba(255,255,255,.7); }
    .chat { align-self: flex-end; width: 230px; height: 54px; background: rgba(39,128,98,.12);
            border: 1px solid rgba(39,128,98,.3); border-radius: 12px; }
    .chatbar { height: 46px; background: rgba(39,128,98,.12); border: 1px solid rgba(39,128,98,.3);
               border-radius: 999px; }
    .chatfloat { position: relative; }
    .chatfloat::after { content: ""; position: absolute; right: 22px; bottom: 18px; width: 150px; height: 60px;
                        background: rgba(39,128,98,.16); border: 1px solid rgba(39,128,98,.35); border-radius: 14px; }
    /* meta + pick button */
    .meta { display: flex; align-items: flex-end; justify-content: space-between; gap: 24px; padding-top: 18px; }
    .meta h2 { margin: 0 0 6px; font-size: 19px; }
    .meta p { margin: 0; color: #5a635f; font-size: 14px; max-width: 640px; }
    .pick { flex: none; text-decoration: none; background: var(--green); color: #fff; font-weight: 600;
            font-size: 15px; padding: 14px 26px; border-radius: 10px; white-space: nowrap;
            box-shadow: 0 6px 16px rgba(39,128,98,.3); transition: transform .1s, background .15s; }
    .pick:hover { background: #1f6a51; transform: translateY(-1px); }
    .hint { position: fixed; bottom: 14px; left: 50%; transform: translateX(-50%); z-index: 6;
            background: rgba(29,36,33,.85); color: #fff; font-size: 12px; padding: 7px 14px; border-radius: 999px; }
  </style>
</head>
<body>
  <header><b>Granlund Vibe Kit</b><span>Which design direction fits best? Scroll sideways → to compare.</span></header>

  <div class="track">

    <!-- Option 1 -->
    <section class="panel">
      <div class="stage">
        <div class="bar"><div class="dot"></div><div class="dot"></div><div class="dot"></div></div>
        <div class="body">
          <div class="side">
            <div class="navitem active"></div><div class="navitem"></div><div class="navitem"></div><div class="navitem"></div>
          </div>
          <div class="content">
            <div class="h-title"></div>
            <div class="cardrow"><div class="mockcard"></div><div class="mockcard"></div><div class="mockcard"></div></div>
            <div class="chat"></div>
          </div>
        </div>
      </div>
      <div class="meta">
        <div><h2>Option 1 — White sidebar + docked panel</h2>
          <p>Solid white left nav with four links. Side panel docked on the right. Content occupies the center — familiar desktop-app feel, maximum screen use.</p></div>
        <a class="pick" href="/select?choice=a&label=White%20sidebar%20%2B%20docked%20panel">Pick this option</a>
      </div>
    </section>

    <!-- Option 2 -->
    <section class="panel">
      <div class="stage">
        <div class="bar"><div class="dot"></div><div class="dot"></div><div class="dot"></div></div>
        <div class="body">
          <div class="side glass">
            <div class="navitem active"></div><div class="navitem"></div><div class="navitem"></div><div class="navitem"></div>
          </div>
          <div class="content glass">
            <div class="h-title"></div>
            <div class="cardrow"><div class="mockcard glass"></div><div class="mockcard glass"></div><div class="mockcard glass"></div></div>
            <div style="flex:1"></div>
            <div class="chatbar"></div>
          </div>
        </div>
      </div>
      <div class="meta">
        <div><h2>Option 2 — Full glass app + bar at bottom</h2>
          <p>Entire shell in frosted glass over an animated background. The assistant is a persistent pill bar at the bottom of the main area — immersive and visually rich.</p></div>
        <a class="pick" href="/select?choice=b&label=Full%20glass%20app%20%2B%20bottom%20bar">Pick this option</a>
      </div>
    </section>

    <!-- Option 3 -->
    <section class="panel">
      <div class="stage">
        <div class="bar"><div class="dot"></div><div class="dot"></div><div class="dot"></div></div>
        <div class="body">
          <div class="side">
            <div class="navitem active"></div><div class="navitem"></div><div class="navitem"></div><div class="navitem"></div>
          </div>
          <div class="content glass chatfloat">
            <div class="h-title"></div>
            <div class="cardrow"><div class="mockcard glass"></div><div class="mockcard glass"></div><div class="mockcard glass"></div></div>
          </div>
        </div>
      </div>
      <div class="meta">
        <div><h2>Option 3 — White sidebar + glass content + floating panel</h2>
          <p>Clean white left nav anchors navigation. Content area uses glass cards over the animated background. The assistant is a compact floating card (bottom-right, always visible) that can be minimised. Best of both worlds.</p></div>
        <a class="pick" href="/select?choice=c&label=White%20sidebar%20%2B%20glass%20%2B%20floating">Pick this option</a>
      </div>
    </section>

  </div>

  <div class="hint">← scroll sideways to compare · click “Pick this option” to choose →</div>
</body>
</html>
```

## Server template

Save as `.vibekit/visual-companion/server.py`, then start it in the
**background** with `python3 .vibekit/visual-companion/server.py`. It serves
`options.html` on the fixed port `8765`, writes the pick to `selection.json`,
shows a confirmation page, prints the pick to stdout, and **exits after the
first selection** so the background command completes and notifies the session.
Standard library only.

Two things make the pick reliable and kill the 404 problem:

- **Every unknown path is handled** (favicon, reloads, etc.) — it never returns
  404; it just re-serves the options page or an empty `204`.
- The confirmation response is fully written **before** the server shuts down,
  so the browser always gets the "Selected" page.

```python
import json, os, threading, time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

HERE = os.path.dirname(os.path.abspath(__file__))
HTML = os.path.join(HERE, "options.html")
OUT = os.path.join(HERE, "selection.json")
PORT = 8765  # fixed so the agent can share the URL up front

class H(BaseHTTPRequestHandler):
    def log_message(self, *a):  # keep stdout clean for the agent
        pass

    def do_GET(self):
        path = urlparse(self.path).path
        if path == "/select":
            q = parse_qs(urlparse(self.path).query)
            pick = {"choice": q.get("choice", [""])[0], "label": q.get("label", [""])[0]}
            with open(OUT, "w", encoding="utf-8") as f:
                json.dump(pick, f, indent=2)
            self._send(200,
                "<!DOCTYPE html><meta charset='utf-8'>"
                "<body style='font-family:system-ui;padding:48px;text-align:center'>"
                f"<h2 style='color:#278062'>Selected: {pick['label'] or pick['choice']}</h2>"
                "<p>You can close this tab and return to the terminal.</p></body>")
            print(json.dumps({"event": "select", **pick}), flush=True)
            # let the response flush, then stop the server so the command returns
            threading.Thread(target=lambda: (time.sleep(0.3), self.server.shutdown()), daemon=True).start()
        elif path in ("/", "/options.html"):
            with open(HTML, encoding="utf-8") as f:
                self._send(200, f.read())
        else:
            self._send(204, "")  # favicon, reloads, anything else — never 404

    def _send(self, code, body):
        data = body.encode("utf-8")
        self.send_response(code)
        if data:
            self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        if data:
            self.wfile.write(data)

srv = ThreadingHTTPServer(("127.0.0.1", PORT), H)
print(json.dumps({"url": f"http://127.0.0.1:{PORT}"}), flush=True)
srv.serve_forever()
print(json.dumps({"event": "done"}), flush=True)
```

If port `8765` is already in use, change `PORT` to another value (for example
`8766`) and share that URL instead.

## Notes and fallback

- Add `.vibekit/` to `.gitignore` so the generated page, server, and pick are
  not committed (the base template already ignores it).
- Standard-library Python only. If Python is unavailable, fall back to a short
  plain-language list of options in the terminal and ask the engineer to reply
  with a letter.
- **Run the server in the background and end your turn.** The background command
  completes the moment the engineer clicks (the server exits on the pick), which
  notifies you. Then read `selection.json`. Do not poll in a loop — wait for the
  completion notification or the engineer's terminal reply.
- The pick is the source of truth in `selection.json`. If the file is missing,
  the engineer has not chosen yet.
- [visual-companion.md](visual-companion.md) documents a fuller browser
  companion loop (multi-screen sessions, event streams). This SKILL.md is the
  minimal on-the-fly default for picking UI layout options in this template.
