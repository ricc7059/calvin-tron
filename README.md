# CALVIN-TRON

**A 2-year General Physical Preparedness program for the next generation.**

Built for: Calvin Ricci · Age 9 (start) to Age 11 (completion)
Program start: Monday, April 27, 2026
Program end: Sunday, April 23, 2028
Total: 104 weeks · 728 days · 8 phases · 3 training days/week

---

## What This Is

CALVIN-TRON is a mobile-first progressive web app delivering a complete 2-year bodyweight GPP program for a 9-year-old beginner. Single HTML file, no dependencies, no backend. All completion data stored in localStorage.

The entire program is bodyweight and treadmill only — no external loading of any kind. The focus is building fundamental movement patterns, cardiovascular base, and a love of training over two years. Named after Calvin Ricci, with Transformers and Teen Titans energy.

---

## v2.0 Changes (April 2026)

- **All buttons now functional** — rebuilt with global action registry (reg/go pattern). Previous version had broken onclick handlers due to function serialization issues.
- **Kid-friendly redesign** — Bangers display font, larger tap targets, encouraging language throughout, confetti celebrate animation on session completion.
- **Full session modals** — Strength modal shows all 5 movements with complete modification ladders (YOU ARE HERE indicator). Treadmill modal shows walk, run, and cool-down blocks. Jump rope modal with tips.
- **Day preview from Week view** — tap any day card to open a session preview with working View Session buttons.
- **Confetti celebration** — fires on every completed session checkbox.
- **Clean JS** — no template literals, no emoji in JS strings, full ES5-compatible for maximum browser compatibility.

---

## Weekly Schedule

| Day | Session |
|-----|---------|
| Monday | Strength + Jump Rope (~25 min) |
| Tuesday | Rest |
| Wednesday | Treadmill Day (~20-25 min) |
| Thursday | Rest |
| Friday | Strength + Jump Rope (~25 min) |
| Saturday | Rest |
| Sunday | Rest |

---

## Phase Structure — 8 Phases x 13 Weeks

| Phase | Weeks | Dates | Age | Name |
|-------|-------|-------|-----|------|
| 1 | 1-13   | Apr 27 - Jul 26, 2026        | 9    | Learn the Moves      |
| 2 | 14-26  | Jul 27 - Oct 25, 2026        | 9-10 | Build                |
| 3 | 27-39  | Oct 26, 2026 - Jan 24, 2027  | 10   | Level Up             |
| 4 | 40-52  | Jan 25 - Apr 25, 2027        | 10   | Athletic Foundation  |
| 5 | 53-65  | Apr 26 - Jul 25, 2027        | 10-11| Intermediate         |
| 6 | 66-78  | Jul 26 - Oct 24, 2027        | 11   | Strength Development |
| 7 | 79-91  | Oct 25, 2027 - Jan 23, 2028  | 11   | Advanced Bodyweight  |
| 8 | 92-104 | Jan 24 - Apr 23, 2028        | 11   | Peak GPP             |

---

## Strength Sessions (Mon + Fri)

### Rep Prescription by Phase

| Phase | Squat | Push-Up | Crunch | Burpee | Pull | Jump Rope |
|-------|-------|---------|--------|--------|------|-----------|
| 1 | 2x8  | 2x6  | 2x10 | 2x5  | 2x6 | 2x1 min, rest 1 min |
| 2 | 3x10 | 3x8  | 3x12 | 3x6  | 3x6 | 2x1 min, rest 1 min |
| 3 | 3x12 | 3x10 | 3x15 | 3x8  | 3x8 | 2x2 min, rest 90s   |
| 4 | 3x15 | 3x12 | 3x15 | 3x10 | 3x8 | 2x2 min, rest 90s   |
| 5 | 4x12 | 3x12 | 3x20 | 3x10 | 3x5 | 3x2 min, rest 60s   |
| 6 | 4x15 | 4x12 | 4x20 | 4x10 | 3x6 | 3x2 min, rest 60s   |
| 7 | 4x15 | 4x12 | 4x20 | 4x12 | 3x8 | 3x3 min, rest 45s   |
| 8 | 4x20 | 4x15 | 4x25 | 4x15 | 4x8 | 3x3 min, rest 45s   |

Session order: Warm-up jump rope (2 min) then A Squat, B Push-Up, C Crunch, D Burpee, E Pull, then Jump Rope finisher.

---

## Modification Ladders

Every movement has a 5-level progression. The app shows the current level with a YOU ARE HERE indicator. Modifications are the correct prescription, not a shortcut.

**Squat:** Sit-to-Stand from Chair > Box Squat with Pause > Full Bodyweight Squat > Squat with 2-Second Hold > Single-Leg Hold + Full Squats

**Push-Up:** Wall Push-Up > Incline Push-Up (bench) > Knee Push-Up > Full Push-Up > Push-Up Variations

**Crunch/Sit-Up:** Crunch (feet flat) > Crunch (feet elevated) > Full Sit-Up > Sit-Up with 1-Second Hold > Bicycle Crunch

**Burpee:** Step-Out Burpee > Burpee with Jump (no push-up) > Full Burpee > Full Burpee Building Reps > Full Burpee Max Effort

**Pull Movement:** TRX Row (easy) > TRX Row (harder) > Jumping Pull-Up > Full Pull-Up (attempt) > Strict Dead-Hang Pull-Ups

---

## Treadmill Sessions (Wednesday)

| Phase | Incline Walk | Run Prescription |
|-------|-------------|-----------------|
| 1-2 | 10 min, incline 6-7, 3.3 mph | 1 x 5 min, 0 incline, 5.5 mph |
| 3-4 | 8 min, incline 7, 3.3 mph   | 2 x 5 min, 0 incline, 5.5 mph, 2 min walk rest |
| 5-6 | 5 min, incline 7-8, 3.3 mph  | 3 x 5 min, 0 incline, 5.5-6.0 mph, 90s walk rest |
| 7-8 | 5 min, incline 8, 3.5 mph    | 15-20 min continuous, 0 incline, 5.5-6.0 mph |

All treadmill sessions end with 2 min easy jump rope cool-down.

---

## Jump Rope Progression

| Phase | Prescription |
|-------|-------------|
| 1-2 | 2 x 1 min, rest 1 min |
| 3-4 | 2 x 2 min, rest 90s   |
| 5-6 | 3 x 2 min, rest 60s   |
| 7-8 | 3 x 3 min, rest 45s   |

---

## Milestone Goals (Goals Tab)

| Goal | Description | Unlocks |
|------|-------------|---------|
| First Run! | 5-min run without stopping | Week 1 |
| First Full Push-Up | Chest to floor, full extension | Week 13 |
| First Jumping Pull-Up | Chin over bar, jump-assisted | Week 27 |
| First Full Burpee | The real one, full movement | Week 27 |
| Year 1 Complete! | Phase 4 done | Week 52 |
| Level 8 Incline Walk | Incline at 8 | Week 53 |
| First Strict Pull-Up | Dead hang, no jump | Week 66 |
| 20-Minute Run! | Continuous 20 min | Week 79 |
| CALVIN-TRON: ONLINE | Phase 8 complete, 2 years | Week 104 |

---

## App Features

- **Today view:** Current day session cards with completion checkboxes. Confetti fires on completion.
- **Week view:** 7-day layout, navigate any week. Tap any day card to open a full session preview modal with working buttons.
- **Plan view:** All 8 phases as collapsible accordion. Current phase auto-expanded. Each phase shows full prescription for every movement.
- **Goals view:** 9 milestone achievements with unlock status by week.
- **Strength modal:** All 5 movements with sets/reps, coaching notes, and 5-level modification ladder with YOU ARE HERE indicator and current-level description.
- **Treadmill modal:** Walk, run, and cool-down blocks with all specs.
- **Jump Rope modal:** Tips and prescription.
- **Power bar:** Tracks progress across 728 total program days.
- **Action registry:** All buttons use reg()/go() pattern — no function serialization issues.

---

## Equipment

- Peloton Tread (incline walk + run)
- TRX suspension system (pull movement ladder Levels 1-2)
- Pull-up bar (jumping pull-ups and strict pull-ups Levels 3-5)
- Jump rope
- Box or bench (squat and push-up modifications)
- No weights — bodyweight only for full 2 years

---

## Technical Notes

- Single HTML file, ~566 lines
- Zero external dependencies (Google Fonts CDN only: Bangers, Nunito, Share Tech Mono)
- All data via localStorage, key: calvin-tron-v1
- Mobile-first, 393px viewport target
- PWA-ready: apple-mobile-web-app-capable meta tag
- JavaScript: ES5-compatible, no template literals, no arrow functions in onclick-critical paths
- Action registry pattern: reg(fn) assigns a key, go(key) calls it — solves onclick serialization
- Gym mode: not applicable (bodyweight only program, no equipment variants needed)
- Storage key versioned (v1) — clean slate from any prior builds

---

## Credits

- Program design and app build: Claude (Anthropic), April 2026
- Built alongside Hybrid Gorilla 2.0

Calvin-Tron: ACTIVATE.
