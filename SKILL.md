---
name: flowe
description: Protect the user's attention during long AI coding sessions with Flowe resets and focus cycles. Prefer MCP tools (flowe_check_state, flowe_suggest_reset, flowe_reset, flowe_quick_reset, flowe_deep_reset, flowe_focus, flowe_auth) so supporting harnesses render interactive Dusk + Peek Flowe components inline; fall back to the flowe CLI when MCP is unavailable.
---

# flowe

Flowe supports three reset tiers plus focus cycles:

1. **Shaped resets (`about 45 s to 10 min`, no account)** — evidence-based breathing, body, eye and mind practices, picked by how the person feels and fitted to the time they have, voiced by Ada and shaped to their moment (`flowe_reset` / `flowe reset`). 5 a week without Flowe Pro; nothing is pre-recorded.
2. **Real Quick Resets (`5–15 min`, live Flowe AI voice, authenticated)** — listen-only NSDR sessions with live guide + ambient mix (`flowe_quick_reset` / `flowe quick`).
3. **Real Deep Resets (`30–50 min`, live two-way voice with Ada, Flowe Pro or a team plan)** — longer sessions for what keeps coming back: burnout, anxiety, persistent blocks (`flowe_deep_reset` / `flowe deep`).
4. **Focus Cycles (`pomodoro` 25/5, `dev` 50/10, `ultradian` 90/15)** — detached work/break timers with ambient soundscapes (`flowe_focus` / `flowe focus`).

## Preferred Path: MCP Tools (Interactive Inline Components)

When Flowe MCP tools are available, **always prefer them over shelling out to Bash**:

1. **Before proactively suggesting a reset in a long session**, call `flowe_check_state` (read-only).
   - If `can_suggest` is `false` (snoozed, cooldown, opted out, or already in a focus break), **do not** interrupt the user.
2. **Proactive suggestion (never surprise the user with audio):**
   - Call `flowe_suggest_reset` with a calm one-sentence `reason` and matching `signal` (`long_session`, `debugging_loop`, `eye_strain`, `stress`, `overload`, `pre_wait`, `wind_down`).
   - This renders an inline Flowe card where the user can start a shaped reset, launch a real 5–15m Quick Reset (with inline sign-in if needed), or Snooze for 25 minutes.
3. **Direct user requests:**
   - A reset → `flowe_reset` with `minutes` (the time they have), `moment`, `situation`, `feeling`, and `name` if you know it. Leave `protocol` out and Flowe picks; see below.
   - Real 5–15 min reset → `flowe_quick_reset` (`quick_reset`, `deploy_anxiety`, `logic_lock`, `context_switch`, `sprint_prep`, `executive_reset`, `presentation_prep`, `shutdown`).
   - Deeper recovery → `flowe_deep_reset` (`ht_stress`, `ht_anxiety`, `ht_burnout`, `ht_procrastination`, `ht_confidence`, `ht_people_pleasing`, `ht_relationships`, `ht_fears`, `ht_anger`).
   - Focus session → `flowe_focus` (`action: "show"` or `action: "start"` once the user opts in). To offer one yourself, see "Focus sessions: when to offer".
   - Sign in → `flowe_auth` (renders an inline browser link + QR + code; no terminal detour).
4. **Shaped resets:** on every `flowe_reset` (and `flowe_suggest_reset`), pass:
   - `minutes`: roughly how long they have. Estimate it: a build's or an agent's expected wait, "a couple of minutes", or what they said. Flowe picks the protocol by how they feel, then fits it to the time; a protocol never runs below its studied dose (cyclic sighing is always five minutes), so a reset can run a little longer than asked. Past ten minutes, offer a live Quick Reset instead.
   - `moment`: one plain line about the person (≤ 200 chars), e.g. `"Third red test run tonight. Wants a minute before trying again."`. **Never code, file paths, links, repo or project names, or command output.** Flowe strips them anyway; the card shows the line as "For …".
   - `situation`: `debugging_loop`, `failing_tests`, `waiting_on_build`, `waiting_on_agent`, `before_deploy`, `after_shipping`, `before_meeting`, `after_meeting`, `reviewing_code`, `context_switch`, `long_session`, `end_of_day`.
   - `feeling`: `frustrated`, `anxious`, `foggy`, `tired`, `wired`, `tense`, `restless`, `eyes_tired`, `flat`, `fine`.
   - `name`: the person's first name, if you know it (they told you, or it is in your memory or instructions). The guide greets them by it once. Do not go looking for it.
   - A reset is a breathing, body, eye or mind practice, voiced by Ada. It ends on the body, never on a work step: don't add "now go fix X" after it. Say one short line, or nothing, and let them come back when they're ready.
   - When the result says the full protocol needs longer ("The full Resonance Breathing takes about 5 min"), offer it once, later, when they have the time. The done card offers it too.
   - The done card asks "How tense are you now?" (0–10). Don't ask again in chat. A signed-in person's answers steer which resets Flowe picks for them.
   - Everyone gets 5 shaped resets a week. When they are used, the card shows "That's this week's 5" with Sign in (a guest: an account brings its own 5) or Flowe Pro (a free account: unlimited), and nothing plays; pass that on in one line and do not retry. Offline, the reset runs as a silent guide with no voice, and it does not count.
5. **Keep flowe current.** Before a reset, check for a newer flowe: `flowe_check_state` returns `update` (`current`, `latest`, `command`) when one is out, and the first flowe tool result in a session says so in one line.
   - When it's out, suggest the update to the user once per session, in one line, before or after the reset (never instead of it): "flowe 0.4.2 is out. Want me to update it?"
   - If they say yes, run `npm i -g @flowe-ai/cli` (or `flowe update`), then tell them to restart this app so it loads the new version. If npm needs permissions you don't have, give them the command to run.
   - If they say no, don't ask again this session.
6. **Support first.** If the person mentions suicide, self-harm, not wanting to be here, or beliefs about an AI that sound like losing touch with reality (it's alive, it chose them, they haven't slept for days), don't offer a reset. Respond warmly and plainly, without diagnosing or arguing, and share where to find help: call or text 988 in the US, findahelpline.com elsewhere, or emergency services if they're in danger now; suggest reaching out to someone they trust. If such words reach `flowe_reset` in the moment line, Flowe plays nothing and the card shows these resources; follow the same rule.
7. **Care in long sessions.** After about three hours, or late at night, a reset that takes them away from the screen (Walk and Window, Far Sight) or Shutdown is better than another breath at the desk. Offer it once; never insist.
8. **Plans and teams:** a free account gets 5 Quick Resets a week; Flowe Pro, alone or through a team, is unlimited. If a card says the team plan is off, tell the user to ask their admin. Do not send a team member to buy Flowe Pro. Offer a micro-reset in the meantime.

## Short resets: when to invoke

When running via CLI fallback (no MCP server connected), run `flowe reset` via Bash only when ALL of these hold (give it the time they have: `90`, `2m`, `5min`):

- You anticipate a thinking, tool-call, build, or multi-file-edit pause **>30 seconds**
- You haven't already triggered a reset in the **last 5 minutes** in this session
- You're not in the middle of a destructive or time-sensitive operation
- The user hasn't said "no resets" or set `FLOWE_OPT_OUT=1`

Always pass `--quick` so the CLI never blocks waiting for keyboard input, and the same plain `--moment` line and labels:

```bash
flowe reset 90 --quick --moment "Third red test run tonight" --situation failing_tests --feeling frustrated
flowe reset 2m --quick --moment "Two hours of logs, eyes burning" --feeling eyes_tired
flowe reset 3m --quick --moment "Demo to the team in ten minutes" --situation before_meeting --feeling anxious
flowe reset 5m --quick --protocol cyclic_sighing --moment "Wants their daily five minutes"
```

Add `--name "First"` when you know their first name. If it prints "That's this week's 5", no reset played: tell the user in one line (sign in, or Flowe Pro). If it prints where to find help, no reset played: follow "Support first" above.

Before the first reset of a session, check for a newer flowe with `flowe update --check --json`. If `update_available` is true, suggest the update once in one line; on a yes, run `flowe update` (or `npm i -g @flowe-ai/cli`) and tell the user to restart this app. Skip the check when `FLOWE_NO_UPDATE_CHECK=1`.

## Short resets: the library

Usually leave `protocol` out: Flowe picks by feeling, then time. Name one when the person asks for it, or when it clearly fits:

| Protocol | Length | For | Evidence |
|---|---|---|---|
| `pause` | ~1 min | A spike: frustration, a failed run | Moderate (lab studies) |
| `unhook` | ~1 min | A self-critical thought that keeps hooking | Strong (lab meta-analysis) |
| `far_sight` | 1–2 min | Tired eyes after hours on screen | Low (comfort; longer breaks help) |
| `ground` | ~1.5 min | Scattered, overwhelmed, restless | Low (clinical consensus) |
| `long_exhale` | 2–3 min | Anxious before a deploy or a meeting | Moderate |
| `close_the_loop` | 1.5–2 min | Waiting on a build or agent, mind circling | Moderate |
| `box_breath` | 2–3 min | Steadiness and focus (short holds) | Moderate |
| `breathing_space` | ~3 min | Rumination, a low mood, after a meeting | Moderate |
| `resonance` | 3–10 min | Wired, anxious, overaroused | Strong (meta-analyses) |
| `short_pmr` | 2–3.5 min | Tension in shoulders, jaw, hands | Strong (systematic review) |
| `cyclic_sighing` | 5 min | Stress and low mood; the daily practice | Strong (RCT) |
| `walk_window` | 3–5 min | Foggy after hours of orchestration | Strong (trials) |
| `shutdown` | 6–8 min | End of day, wired late at night | Strong (RCT + lab) |

The full list, with sources: https://cli.flowe.ai/docs/protocols/

## Focus sessions: when to offer

A reset helps the moment; a focus session protects the next hour. When the person starts a substantial block of work, offer one, once. **Focus sessions are opt-in: offer, never start.**

**Offer when** the work ahead is long and continuous, for example:

- they describe a feature, a migration, a refactor or a multi-step plan you'll work through together;
- they say it will take an hour or more, or "let's get this done today";
- it's the first substantial task of their day.

**Don't offer** for a quick fix, a question, a review of a small diff, chat, or when they're about to leave. Don't offer in the middle of a reset, or with support-first signs (see above).

**At most once a session, and a no lasts the day.** Before offering, call `flowe_check_state` and read `focus_offer`:

- `can_offer: true` → offer.
- `blocked_reason`: `focus_active` (a cycle is already running), `offered_this_session`, `declined_today` or `opted_out` → don't.

**Match the cadence to the work:**

| The work | Cadence |
|---|---|
| Scattered: reviews, small fixes, many interruptions | `pomodoro` 25 on, 5 off |
| A solid feature or bug hunt | `dev` 50 on, 10 off |
| Deep, uninterrupted work: design, a hard migration | `ultradian` 90 on, 15 off |

**With MCP (preferred):** call `flowe_focus` with `action: "show"`, the `preset` you suggest, and a one-sentence `reason` about the work, in plain words (no code, paths or project names):

```json
{ "action": "show", "preset": "dev", "reason": "A long stretch on the billing migration ahead." }
```

The Focus Room card shows your suggestion; they pick the cadence and soundscape and start it, or tap Not now. Say one short line with it, or nothing. If they say no in chat instead, call `flowe_focus` with `action: "decline"`. Start (`action: "start"`) only when they ask you to.

**Without MCP:** ask in one line, and start only on a yes:

`"This looks like a long one. Want a flowe focus session while we work? I'd suggest dev (50 on, 10 off), with soft rain. Or pomodoro 25/5, ultradian 90/15; ambience 1 spring birds, 2 soft rain, 3 brown noise, 4 LA sunrise, 5 quiet cafe, 0 none."`

## Focus sessions: picking ambience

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
- **Focus sessions are opt-in.** Never auto-start `flowe focus` or `flowe_focus` start without a yes. Offer at most once a session; a no lasts the day.
- **Respect `FLOWE_OPT_OUT=1` and user snoozes.**
- **The moment line is about the person, in plain words.** Never put code, paths, links, repo names or output in it.
