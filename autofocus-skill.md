# SKILL.md — Opal Autofocus Product Knowledge

> This skill contains everything needed to reason about, design for, write copy for, and build the Autofocus system at Opal. Load this skill when working on anything related to Opal's product, interventions, screen time, attention, or focus features.

---

## 1. WHAT OPAL IS

Opal is a screen time and focus app for iPhone and Mac. It helps people manage their relationship with their phone. Under the current strategic direction, it is being repositioned from a blocker/restrictor into an intelligent system that directs attention rather than suppressing it.

### The Strategic Reframe: Rock → Wind

Imagine a river (the attention economy), a rock (traditional screen time tools), and wind (Opal's future).

- **Rock** = blocking, restricting, resisting the flow. Exhausting. Erodes over time.
- **Wind** = directing the flow. Shaping where attention goes. Making aligned paths easy and misaligned paths hard — not through force, but by reshaping the territory.

Current Opal: "You spent 4 hours on Instagram."
Future Opal: "You said you wanted to write a book. This week, 2 hours went toward that. Here's what competed."

The shift: surveillance → alignment. Shame → clarity. Blocking → channeling.

---

## 2. THE AUTOFOCUS SYSTEM

Autofocus is the product name for Opal's intelligent intervention system. It is the core of where Opal is headed.

### 2.1 The Ozempic Principle (North Star)

This is the foundational product analogy. Every design decision should be evaluated against it.

Ozempic doesn't ask anything of you — no friction, no guilt. It restores a signal ("I've had enough") that was always supposed to be there. The felt experience isn't deprivation, it's *completion*.

The attention economy surgically removed natural satiety cues from phone use:
- Infinite scroll eliminated the bottom of the page
- Pull-to-refresh eliminated "you're caught up"
- Autoplay eliminated episode endings
- Variable reward schedules eliminated novelty decay

**Opal's job is to restore those cues invisibly, not add conscious friction on top of a discipline problem.**

Test: If an intervention feels like it's adding guilt, awareness, or friction — it's CBT, not Ozempic. If it creates a sense of natural completion or makes the desire to keep scrolling dissolve on its own — that's the target.

### 2.2 The Jungian Underpinning

Phone compulsion is like alcohol in Jung's framing. People aren't reaching for the phone — they're reaching for what it mimics: connection, stimulation, ego relief, presence. *Spiritus contra spiritum* — the craving for spirits (alcohol) is a misplaced craving for spirit (transcendence, meaning).

Jung told Roland Hazard: "What you're looking for is real. You're just looking in the wrong place." That's the Autofocus move.

**The trap to avoid:** Willpower-based suppression doesn't work (Jung was clear on this). But there's also a paternalistic version — psychoanalyzing users' needs for them. The intervention has to be light enough to open a question without answering it. A nudge toward self-inquiry, not a diagnosis.

### 2.3 The Mythic Frame

We already have the magic lamp — infinite power in our pockets. But like every genie story, we waste the wishes because we don't know what we want. Opal is the moment that forces you to decide ("What's your focus?") and the magic that grants it (Autofocus directing your attention).

The opal stone transforms — grey and dormant until you speak your intention, then iridescent and alive. Not a blocker. A granter. Not discipline. Magic. Not resistance. Wind.

---

## 3. INTERVENTION DESIGN

### 3.1 Definition

Interventions are immediate actions Opal takes to influence behavior based on Activity and Stats. They are the core of the Autofocus experience — the moment where the system meets the user in real time and gently restores contact with their intention.

Interventions are not punishments. They are the system's way of saying: *I noticed something. Did you notice it too?*

Activity is context for the intervention, not the intervention itself. The escalation loop is generally the same across scenarios — what changes is timing, tone, and trigger.

### 3.2 Core Principles

- **Feels intelligent and just in time.** The line between annoying and valuable is razor thin. 80% valuable, 20% annoying is the target — and the 20% teaches us.
- **Semi-unpredictable.** Controlled randomness so users can't game the system the way they do with Screen Time. Each intervention requires a real choice.
- **Works without opening the app.** The app is for setup and reflection. The interventions are the product.
- **Names the situation, doesn't moralize.** Observe and reflect, don't lecture. The user fills in the judgment themselves.
- **Scarce resource.** No more than ~5 per day. Each one has to hit.
- **Not a parent, not a servant.** The voice is a quality of the environment — the phone becomes slightly different when you're drifting, the way a room feels different when the light changes.

### 3.3 Tone of Voice

The voice is a **mirror, not a coach**. Short. Factual. Slightly uncomfortable in the right way.

The brand voice is "annoying yet life-saving" — like a friend who tells you what you need to hear, not what you want to hear.

| ✅ DO | ❌ DON'T |
|-------|---------|
| "You're still in bed." | "You're wasting your morning!" |
| "You drifted." | "You should be working right now." |
| "This one again?" | "You have a scrolling problem." |
| "Where'd they go?" (re: time) | "You've wasted 90 minutes." |
| "You're not here to scroll." | "Put your phone down and enjoy nature!" |
| "Still here. Still lying down." | "This is bad for your sleep hygiene." |

### 3.4 Escalation Philosophy

Interventions follow an escalation cascade. The system starts gentle and gets firmer only if the user continues. Mirrors how nurses wake patients or bartenders cut someone off.

1. **Live Activity / Notification** → lightest touch. Names the situation. Easy to dismiss.
2. **Dismissible Shield** → requires a choice. User must actively decide to continue.
3. **Undismissible Shield (Speed Bump)** → forces a pause. 60-second wait.
4. **Temporary Block** → firm boundary. App blocked for a set period. No negotiation.

Not every intervention escalates through all stages. Safety-critical situations (driving) skip to block immediately. Low-stakes drift may never go past notification.

### 3.5 Intervention Surfaces

**Live Activity** (preferred over push notifications):
- Lock screen and Dynamic Island presence
- Dynamic/updating content (e.g., counting timer)
- Should display briefly then disappear
- Outside the Screen Time API — more creative freedom

**Dismissible Shield:**
- Overlays shown when thresholds are hit
- Limited to: title, subtitle, icon, up to two buttons
- Cannot open parent app directly
- Background color customizable

**Notification:**
- Full control via local notifications
- Can schedule from extensions, customize content
- Freest surface — fallback when Live Activity doesn't display

### 3.6 Intervention Types

**V1 (ship first):**
- Stopwatch — Live Activity with counting timer
- Stopwatch Shield — Speed Bump at 60 min
- Morning Scrolling — time-based, within first hour after wake
- Late Night Prevention — time-based, past bedtime
- Context Switch Warning — app-switching velocity detection
- Day Wrap Up — daily summary

**V1 logic:** User spends X minutes on distracting apps → notification. Continues to Y → dismissible shield. Continues to Z → speed bump. Thresholds are dumb/fixed for V1.

**V2 adds:**
- Activity Context (Working, Bed, Workout via Context SDK)
- Blocking Recommendation
- Compulsive Re-checking detection (8+ opens, <1min each)
- Intent Prompt ("What are you here for?" on unlock)
- Cross-device signals (Mac + Phone)
- Absent Distraction ("Did you mean to open this?" for unconscious tab switches)

**V3 adds:**
- Personalized thresholds (learned from behavior)
- Auto-reply
- Flying detection
- "For You" rule recommendations
- Shortcuts integration

### 3.7 Rules vs. Interventions

Interventions (alerts, notifications) are separate from Rules (actual blocking). Autofocus can *create* rules — e.g., after an intervention cascade, it might suggest or auto-create a blocking rule. Two rule grammar patterns:

| Type | Pattern | Example |
|------|---------|---------|
| Gate | [condition] to unlock [App] | "Use Duolingo for 45m on weekdays to unlock Instagram" |
| Budget | Allow [amount] for [App] | "Allow 3 opens of 15m on weekdays for Social" |

The "Waiting Room" concept: when Autofocus blocks an app, user comes back to Opal to unblock. This creates a decision point — the speed bump is the product.

The physical unlock concept for morning: "Walk 50 steps to unlock" — easy to do, but you have to get out of bed.

---

## 4. OPAL SCORE

Three sub-scores that compose the overall Opal Score:

- **Sleep** — screen behavior around bedtime/wake
- **Focus** — alignment with stated intentions during work
- **Rest** — quality of downtime (not just absence of phone)

Contributors feed into each sub-score. The score is reflective, not prescriptive.

---

## 5. WEEKLY FOCUS REPORT

Spotify Wrapped-style, 18-screen swipeable story. Generated insights about the week. Reflective — "here's what your week looked like, what do you notice?" rather than report-card grading.

---

## 6. TECHNICAL CONSTRAINTS (iOS)

These are hard constraints that must inform all design work:

- **DeviceActivity API:** 20 simultaneously monitored activities max. Minimum 15-minute intervals. Sandboxed extension with limited memory.
- **Shields:** Dismissible or undismissible overlays. Title, subtitle, icon, up to 2 buttons. Can't open parent app directly. Background color customizable.
- **Notifications:** Full control via local notifications. Can schedule from extensions.
- **Live Activities:** Lock screen + Dynamic Island via ActivityKit. Outside Screen Time API.
- **App tokens:** 50 app token limit.
- **Cross-device:** Mac sees the work side, Phone sees the escape side. Together = full picture.
- **Can't see specific content** — only app-level usage data.

---

## 7. OPEN QUESTIONS

- Can we programmatically dismiss a Live Activity after a short display period?
- How to introduce controlled randomness without feeling buggy?
- Cross-device intervention routing: which device shows the intervention when both are active?
- Feedback loop: implicit (did they follow the CTA?) or explicit (thumbs up/down)?
- Should the 5/day cap have sub-caps per intervention type?
- Dismissal learning: if user dismisses same type 3+ days in a row, stop showing it or try different intervention for same trigger?

---

## 8. HOW TO USE THIS SKILL

When asked to work on Autofocus-related tasks:

**For UX copy:** Follow the tone of voice table strictly. Mirror, not coach. Short, factual, slightly uncomfortable. Never moralize.

**For product decisions:** Evaluate against the Ozempic Principle. Does this restore a natural satiety cue, or does it add conscious friction?

**For technical design:** Respect the iOS constraints in Section 6. Don't propose interventions that exceed the 20-activity monitoring cap or require content-level visibility.

**For strategic framing:** Use the wind metaphor, not the rock metaphor. Alignment over restriction. Channeling over blocking.

**For scope decisions:** Check V1/V2/V3 breakdown. Build the dumb version first.
