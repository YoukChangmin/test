# Premium Minimal Fitness Gamification App — Product & UX Blueprint

## 1) Product North Star

**One-line identity**  
A premium minimalist fitness lifestyle app where real-world exercise raises your pet, unlocks symbolic boss achievements, and builds long-term consistency through calm collection loops.

**Emotional objective**  
Shift user motivation from **“I have to work out”** to **“I want to work out (for my companion).”**

**What this is not**
- Not a heavy RPG.
- Not a calorie planner.
- Not a gacha economy.
- Not a battle-farming game.

---

## 2) Experience Principles (Non-Negotiable)

1. **Exercise is always meaningful and deterministic.**
   - Workout completion directly grants stat growth.
2. **Randomness only lives in bonus rewards.**
   - Dice = excitement layer, never core progression.
3. **Scarcity creates intention.**
   - Gear Tickets are rare and tied to completion milestones.
4. **Calm UI, strong psychology.**
   - Black/white minimal visuals + soft accent cues.
5. **Identity over optimization.**
   - Users choose pets and routines based on self-image, not min-max.

---

## 3) Core Loop Architecture

### Macro loop
Exercise → Pet grows → Boss win rate improves → Boss clear (recognition) → Higher attachment → Continued exercise

### Daily loop
Open app → Complete light quests (5) → Get Dice each quest → Complete all 5 → Get 1 Ticket → Check pet/boss progress

### Weekly loop
Accumulate consistency → Complete weekly goals → Receive premium weekly bundle (Dice + Tickets + chance boost)

---

## 4) Stat Model (Fixed 4)

- **💪 STR (Strength):** attack power, explosive force  
  Exercises: push-up, squat, resistance/weights
- **❤️ VIT (Vitality):** endurance, HP/survival  
  Exercises: run, walk, stairs, cardio
- **⚡ DEX (Dexterity):** speed, reaction, turn priority  
  Exercises: jump rope, intervals, agility drills
- **🔮 INT (Functional Ability):** mobility, control, recovery, balance  
  Exercises: stretching, yoga, core, mobility

> INT is intentionally non-magical to drive under-practiced training behaviors (stretch/recovery/function).

---

## 5) Growth Rules & Economy

## 5.1 Deterministic growth from workouts
Each validated workout gives:
- **Target stat +N** (rule-based by workout type)
- **Pet EXP +M**

Example:
- Push-up session complete → STR +2, EXP +10
- 20-min run complete → VIT +2, EXP +10

## 5.2 Reward separation (strict)
- **Exercise completion:** direct stat/EXP only
- **Quest completion:** Dice only
- **Daily full completion (5/5):** Ticket x1

No mixed random growth from direct exercise.

---

## 6) Quest Design

## 6.1 Daily Quest System
- Exactly **5 quests/day**
- Must feel easy to start, low cognitive load
- No calories/macros/BPM complexity

### Daily quest pool (MVP minimum)
- **Strength:** push-up 30, squat 40, dumbbell 15 min
- **Vitality:** run 20 min, walk 5,000 steps, stairs 10 min
- **Dexterity:** burpees 20, jump rope 3 min, intervals 10 min
- **Functional:** stretch 10 min, core 5 min, yoga routine
- **Lifestyle:** drink 2L water, sleep 7h+, record workout, complete 2 workout types

### Daily rewards
- Per quest complete: 🎲 Dice x1
- Full 5/5 complete: 🎫 Gear Ticket x1

## 6.2 Weekly Quest System
Purpose: consistency, not intensity.

Examples:
- Exercise 5 days/week
- Push-up total 300 reps
- Total running 15km
- Stretching 5 times
- Complete all 4 stat types
- 3 consecutive active days
- Total workout time 3 hours

Weekly rewards (higher value than daily):
- 🎲 x3–5
- 🎫 x2
- Limited-time rare chance boost

---

## 7) Companion System

## 7.1 Starter selection (critical emotional hook)
Users select one of three pets based on identity, not power.

1. **🐺 Mongu (Sticky Rice Wolf)**
   - Motto: “Let’s run together!”
   - Theme: Cardio/Agility
   - Affinity: DEX + VIT
   - Evolution fantasy: Divine Beast

2. **🦖 Rex (Baby Dino)**
   - Motto: “Let’s get stronger!”
   - Theme: Strength/Power
   - Affinity: STR
   - Evolution fantasy: Dragon Form

3. **🐤 Popo (Lazy Fluffy Bird)**
   - Motto: “Let’s grow calmly.”
   - Theme: Balance/Functional
   - Affinity: INT + VIT
   - Evolution fantasy: Phoenix Form

## 7.2 Onboarding UX tone
- Premium minimal composition
- White base, micro-shadows, generous spacing
- Soft pastel accent per pet (not saturated)

---

## 8) Collection System (Gear-Only)

No monster collection. Collection object = **fitness gear**.

Categories:
- **Strength gear:** dumbbell, barbell, plates, lifting belt, wrist strap
- **Endurance gear:** running shoes, sports watch, water bottle
- **Functional/recovery gear:** yoga mat, band, foam roller, massage ball

Rarity (fixed 3):
- Common / Rare / Epic

No Legendary/Mythic/SSR tiers.

## 8.1 Duplicate logic
Duplicates convert to **Gear Essence**.

- Example: duplicate dumbbell → Essence +5

Essence usage (soft prestige only):
- Profile decoration
- UI theme/background unlocks
- Profile frame cosmetics
- Ticket crafting support

No power advantage from Essence.

---

## 9) Boss Battle System (Progress Checkpoints)

## 9.1 Design constraints
- Short, automatic, probability-based event
- No manual controls/PvP/turn combos/farming

## 9.2 Win-rate model
Displayed before challenge as **Win Rate %**.

Core formula concept:
- Compare pet stats vs boss stats by weighted importance
- Convert weighted gap into probability curve

Pseudo:
- score = Σ weight_i × (pet_i / boss_i)
- winRate = clamp(sigmoid(score adjusted), floor, ceiling)

## 9.3 5-stage boss map
1. **Slime** (first confidence win, Lv 3–5, 60–80%)
2. **Goblin** (first wall, Lv 7–10, 45–65%)
3. **Troll** (consistency check, Lv 12–15)
4. **Gargoyle** (balanced build check, Lv 18–20)
5. **Dragon** (symbolic long-term goal, Lv 25+, 30–50%)

Always-visible map:
- Slime ✓ / Goblin ✓ / Troll ✓ / Gargoyle 🔒 / Dragon 🔒

## 9.4 Boss rewards philosophy
Recognition, not power:
- Titles
- Badges
- Premium profile/background cosmetics
- Collection chance bonuses

---

## 10) UX Information Architecture (MVP)

Bottom nav (4 tabs):
1. **Home**
2. **Quest**
3. **Battle**
4. **Collection**

### Home
- Pet hero panel (name, level, mood)
- Today progress ring (0/5 quests)
- Primary CTA: “Start today’s first quest”
- Lightweight “next boss win rate” chip

### Quest
- Daily: 5 cards, one-tap start/check
- Weekly: cumulative bars with calm milestone markers

### Battle
- Boss progression map (5 stages)
- Selected boss detail: win rate %, recommended stats, challenge CTA

### Collection
- Gear catalog grid with rarity filter
- Duplicate/Essence conversion history
- Cosmetic unlock previews

---

## 11) Minimal UI System

## 11.1 Visual language
- Palette: white/black/grayscale + restrained soft accent
- Typography: strong hierarchy, low ornament
- Motion: subtle fade/scale, no explosive VFX

## 11.2 Component behavior
- Cards: rounded, generous whitespace, one main action
- Progress: ring/bar monochrome with accent highlights
- Feedback: gentle haptics + concise microcopy

## 11.3 Tone of voice
- Calm, supportive, non-judgmental
- “Small wins matter” framing
- Avoid militaristic or guilt-inducing copy

---

## 12) Starter Pet Selection Screen — Full UX Spec

## 12.1 Screen goal
Create immediate emotional attachment before system explanation.

## 12.2 Layout
- Header: “Choose Your Companion”
- Subtext: “Who will grow with you?”
- Horizontal card carousel (3 pets)
- Sticky bottom CTA: “Start Journey” (enabled after selection)

## 12.3 Pet card structure
- Pet illustration (center)
- Name + subtitle
- One-line emotional motto
- Two small affinity stat chips
- Soft aura accent (blue/red/yellow-green)

## 12.4 Interaction
- Tap selects card (subtle scale + border emphasis)
- Long-press optional: short personality preview
- Swipe between cards with snap points
- CTA remains disabled until choice made

## 12.5 Microcopy examples
- Mongu: “Run Together”
- Rex: “Grow Stronger”
- Popo: “Move Calmly”

No numeric min-max hints on this screen.

---

## 13) Habit Psychology Mapping

- **Cue:** daily 5-quest clarity
- **Action:** low-friction, quick-start tasks
- **Reward:** dice drip + full-completion ticket cliff
- **Investment:** pet growth, catalog depth, boss map progression

Anti-fatigue safeguards:
- Cap reward noise
- Keep battle frequency low/moderate
- Prioritize predictable exercise-to-growth trust

---

## 14) Metrics Framework (MVP)

Primary metrics:
- D1/D7/D30 retention
- Daily quest completion rate (5/5)
- Weekly quest completion rate
- Days active per user/week
- Boss attempt rate & clear rate by stage
- Ticket spend rate / collection revisit frequency

Guardrail metrics:
- Session fatigue (time spikes without completion)
- Perceived pressure score (in-app survey)
- Drop-off after first failed boss attempt

---

## 15) Rollout Plan

Phase 1 (MVP):
- 3 starter pets, 4 stats, daily/weekly quest, dice/ticket, 5 bosses, gear catalog

Phase 2:
- Cosmetic theme expansion via Essence
- More gear entries and seasonal non-power collections

Phase 3:
- Personalized quest balancing by adherence patterns
- Advanced recovery prompts tied to INT behaviors

---

## 16) Final Product Statement

This product turns exercise into an emotionally meaningful ritual:
- You are not grinding workouts.
- You are raising a companion.
- You are proving growth through calm, visible milestones.

That is the retention engine.
