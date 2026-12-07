---
name: flowe
description: Protect the user's attention during long AI coding sessions with Flowe resets and focus cycles. Prefer MCP tools (flowe_check_state, flowe_suggest_reset, flowe_reset, flowe_quick_reset, flowe_deep_reset, flowe_focus, flowe_auth) so supporting harnesses render interactive Dusk + Peek Flowe components inline; fall back to the flowe CLI when MCP is unavailable.
---

# flowe

Flowe supports three reset tiers plus focus cycles:

1. **Micro-Resets (`30–90s`, no account)** — breath, palming, or somatic resets during short agent waits, shaped to the person's moment (`flowe_reset` / `flowe reset`). 5 a week without Flowe Pro; nothing is pre-recorded.
2. **Real Quick Resets (`5–15 min`, live Flowe AI voice, authenticated)** — listen-only NSDR sessions with live guide + ambient mix (`flowe_quick_reset` / `flowe quick`).
3. **Real Deep Resets (`30–50 min`, live two-way voice with Ada, Flowe Pro or a team plan)** — longer sessions for what keeps coming back: burnout, anxiety, persistent blocks (`flowe_deep_reset` / `flowe deep`).
4. **Focus Cycles (`pomodoro` 25/5, `dev` 50/10, `ultradian` 90/15)** — detached work/break timers with ambient soundscapes (`flowe_focus` / `flowe focus`).

## Preferred Path: MCP Tools (Interactive Inline Components)

When Flowe MCP tools are available, **always prefer them over shelling out to Bash**:

1. **Before proactively suggesting a reset in a long session**, call `flowe_check_state` (read-only).
   - If `can_suggest` is `false` (snoozed, cooldown, opted out, or already in a focus break), **do not** interrupt the user.
2. **Proactive suggestion (never surprise the user with audio):**
   - Call `flowe_suggest_reset` with a calm one-sentence `reason` and matching `signal` (`long_session`, `debugging_loop`, `eye_strain`, `stress`, `overload`, `pre_wait`, `wind_down`).
   - This renders an inline Flowe card where the user can start a 30–90s Micro-Reset, launch a real 5–15m Quick Reset (with inline sign-in if needed), or Snooze for 25 minutes.
3. **Direct user requests:**
   - Short breath/eye break → `flowe_reset` (pass matching `protocol` family and `duration_seconds`, plus `moment`, `situation` and `feeling`; see below).
   - Real 5–15 min reset → `flowe_quick_reset` (`quick_reset`, `deploy_anxiety`, `logic_lock`, `context_switch`, `sprint_prep`, `executive_reset`, `presentation_prep`, `shutdown`).
   - Deeper recovery → `flowe_deep_reset` (`ht_stress`, `ht_anxiety`, `ht_burnout`, `ht_procrastination`, `ht_confidence`, `ht_people_pleasing`, `ht_relationships`, `ht_fears`, `ht_anger`).
   - Focus session → `flowe_focus` (`action: "show"` or `action: "start"` once the user opts in).
   - Sign in → `flowe_auth` (renders an inline browser link + QR + code; no terminal detour).
4. **Shaped micro-resets:** on every `flowe_reset` (and `flowe_suggest_reset`), pass:
   - `moment`: one plain line about the person (≤ 200 chars), e.g. `"Third red test run tonight. Wants a minute before trying again."`. **Never code, file paths, links, repo or project names, or command output.** Flowe strips them anyway; the card shows the line as "For …".
   - `situation`: `debugging_loop`, `failing_tests`, `waiting_on_build`, `waiting_on_agent`, `before_deploy`, `after_shipping`, `before_meeting`, `after_meeting`, `reviewing_code`, `context_switch`, `long_session`, `end_of_day`.
   - `feeling`: `frustrated`, `anxious`, `foggy`, `tired`, `wired`, `tense`, `restless`, `eyes_tired`, `flat`, `fine`.
   - `name`: the person's first name, if you know it (they told you, or it is in your memory or instructions). The guide greets them by it once. Do not go looking for it.
   - A reset is a breathing or body practice, voiced by Ada. It ends on the body, never on a work step: don't add "now go fix X" after it. Say one short line, or nothing, and let them come back when they're ready.
   - Everyone gets 5 shaped resets a week. When they are used, the card shows "That's this week's 5" with Sign in (a guest: an account brings its own 5) or Flowe Pro (a free account: unlimited), and nothing plays; pass that on in one line and do not retry. Offline, the reset runs as a silent guide with no voice, and it does not count.
5. **Keep flowe current.** Before a reset, check for a newer flowe: `flowe_check_state` returns `update` (`current`, `latest`, `command`) when one is out, and the first flowe tool result in a session says so in one line.
   - When it's out, suggest the update to the user once per session, in one line, before or after the reset (never instead of it): "flowe 0.4.2 is out. Want me to update it?"
   - If they say yes, run `npm i -g @flowe-ai/cli` (or `flowe update`), then tell them to restart this app so it loads the new version. If npm needs permissions you don't have, give them the command to run.
   - If they say no, don't ask again this session.
6. **Plans and teams:** a free account gets 5 Quick Resets a week; Flowe Pro, alone or through a team, is unlimited. If a card says the team plan is off, tell the user to ask their admin. Do not send a team member to buy Flowe Pro. Offer a micro-reset in the meantime.

## Short resets: when to invoke

When running via CLI fallback (no MCP server connected), run `flowe reset` via Bash only when ALL of these hold:

- You anticipate a thinking, tool-call, build, or multi-file-edit pause **>30 seconds**
- You haven't already triggered a reset in the **last 5 minutes** in this session
- You're not in the middle of a destructive or time-sensitive operation
- The user hasn't said "no resets" or set `FLOWE_OPT_OUT=1`

Always pass `--quick` so the CLI never blocks waiting for keyboard input, and the same plain `--moment` line and labels:

```bash
flowe reset 30 --quick --protocol physiological_sigh --moment "Third red test run tonight" --situation failing_tests --feeling frustrated
flowe reset 60 --quick --protocol palming --moment "Two hours of logs, eyes burning" --feeling eyes_tired
flowe reset 60 --quick --protocol box_breath --moment "Demo to the team in ten minutes" --situation before_meeting --feeling anxious
```

Add `--name "First"` when you know their first name. If it prints "That's this week's 5", no reset played: tell the user in one line (sign in, or Flowe Pro).

Before the first reset of a session, check for a newer flowe with `flowe update --check --json`. If `update_available` is true, suggest the update once in one line; on a yes, run `flowe update` (or `npm i -g @flowe-ai/cli`) and tell the user to restart this app. Skip the check when `FLOWE_NO_UPDATE_CHECK=1`.

## Short resets: picking the protocol family

| Recent signals from the user | `--protocol` / `protocol` | Why |
|---|---|---|
| Frustrated, stuck on errors | `physiological_sigh` (30s) | Fastest parasympathetic switch |
| Long debugging session, eye fatigue | `quick_palming` (30s) / `palming` (60s) / `progressive_palming` (90s) | Eye rest, darkness, lowers visual load |
| Stressed, anxious, tight tone | `box_breath` (45s, 60s) / `extended_box` (90s) | Regulates breath cadence |
| Cognitive overload, thrashing | `body_scan` (60s) / `full_sensory` (90s) | Reconnects with the body |
| Long sit, postural tightness | `neck_rotation` (45s) / `grounded_feet` (45s) | Gentle physical reset |
| Rapid stack-trace scanning | `eye_rotation` (30s) | Resets eye muscles |

## Focus cycles: when to offer

Offer, do not auto-start, a focus cycle when starting a substantial task or deep-work block. **Focus cycles are opt-in.**

`"Want me to start a flowe focus session while we work? Cadence: pomodoro 25/5, dev 50/10, ultradian 90/15. Ambience: 1 spring birds, 2 soft rain, 3 brown noise, 4 LA sunrise, 5 quiet cafe, 0 none."`

## Focus cycles: picking ambience

| Choice | Ambient id | Feel |
|---|---|---|
| `1` | `nature_spring_birds` | Light morning work |
| `2` | `rain_window_soft` | Calm, steady, low-distraction |
| `3` | `tones_deep_brown_noise` | Deep focus masking |
| `4` | `seaside_la_sunrise` | Open, creative work |
| `5` | `interiors_quiet_cafe` | Gentle ambient energy |
| `0` | `none` | Silence |

```bash
flowe focus pomodoro --detach --ambient nature_spring_birds
flowe focus dev --detach --ambient rain_window_soft
flowe focus ultradian --detach --ambient tones_deep_brown_noise
```

## Guardrails

- **Minimum 5 minutes between resets.**
- **Focus cycles are opt-in.** Never auto-start `flowe focus` without asking.
- **Respect `FLOWE_OPT_OUT=1` and user snoozes.**
- **The moment line is about the person, in plain words.** Never put code, paths, links, repo names or output in it.
