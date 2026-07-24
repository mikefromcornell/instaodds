# InstaOdds — Pot Odds Training Lab

## Concept & Vision

A focused, high-intensity training app for mastering odds calculations—especially pot odds for poker. The core experience is rapid-fire practice with instant visual feedback, building muscle memory for split-second decisions at the table. Clean, distraction-free interface that gets out of your way.

**Core Philosophy:** Learning happens through repetition with immediate feedback. Every wrong answer teaches instantly. Every correct answer reinforces pattern recognition.

## Design Language

**Aesthetic:** Poker HUD meets flashcard app. Dark, focused, minimal chrome. High contrast for quick scanning.

**Colors:**
- Background: `#0d1117` (GitHub dark)
- Surface: `#161b22`
- Border: `#30363d`
- Primary: `#58a6ff` (blue — interactive elements)
- Success: `#3fb950` (correct answers)
- Danger: `#f85149` (wrong answers)
- Warning: `#d29922` (close answers)
- Text: `#c9d1d9`
- Muted: `#8b949e`

**Typography:**
- Numbers/Data: `JetBrains Mono` — monospace for fast digit scanning
- Body: `Inter` — clean readability

**Motion:** 
- Answers snap in with 100ms transitions
- Correct answers pulse green briefly
- Wrong answers shake subtly
- Score counters animate on change
- Timer creates urgency without being stressful

## Layout & Structure

**Single-page app with tabs/sections:**

1. **Hero** — Minimal. App name, tagline, quick-start button
2. **Pot Odds Game** — Main training mode
3. **Ratio Trainer** — Pure odds ratio practice
4. **Implied Odds** — Advanced scenarios
5. **Reference** — Quick cheat sheets
6. **Stats Dashboard** — Progress tracking

## Features & Interactions

### 1. Pot Odds Game (Core Feature)
**The Loop:**
1. Show a scenario: "Pot is $X, opponent bets $Y"
2. Player calculates pot odds
3. Multiple choice answers presented
4. Instant feedback: correct/incorrect with explanation
5. Next question auto-loads after 1.5s (or skip button)

**Difficulty Modes:**
- **Beginner:** Round numbers, no implied odds, pot+bet always clean
- **Intermediate:** Odd amounts, multi-street scenarios
- **Advanced:** Implied odds, reverse implied odds, complex stacks

**Answer Types:**
- Express as ratio (3:1)
- Express as percentage (25%)
- "Call or Fold?" decision

### 2. Ratio Trainer
Pure ratio calculation practice:
- Show X:Y format
- Player converts to percentage (or vice versa)
- Timed rounds: 60 seconds, see how many you can get right

**Key Ratios to Memorize:**
- 1:1 = 50%
- 2:1 = 33%
- 3:1 = 25%
- 4:1 = 20%
- 5:1 = 17%
- 6:1 = 14%

### 3. Implied Odds Trainer
**Scenarios include:**
- Current pot + potential future wins
- Discounted outs (opponent won't always fold)
- Reverse implied odds (you hit but lose more)

### 4. Instant Feedback System
**On Correct:**
- Green highlight
- "+1" animation
- Streak counter increments
- Satisfying subtle sound (optional)

**On Incorrect:**
- Red highlight + shake
- Show correct answer immediately
- Brief explanation: "The pot was $X, they bet $Y, so pot odds are X+Y:Y = (X+Y)/Y:1"
- Streak resets
- Option to see the math breakdown

### 5. Practice Modes
- **Solo:** Self-paced, no pressure
- **Timed:** 60 or 120 second rounds
- **Challenge:** 10 questions, track accuracy %
- **Marathon:** Endless until you miss 3

### 6. Progress Tracking
- Questions answered
- Accuracy percentage
- Current streak / best streak
- Breakdown by difficulty
- Breakdown by type (ratio, percentage, call/fold)

## Component Inventory

### Scenario Card
- Pot amount (large, prominent)
- Bet amount
- Opponent action description
- Your stack (for implied odds)
- Clean card design with subtle border

### Answer Button
- States: default, hover, selected, correct, incorrect
- Monospace font for numbers
- Clear tap target (min 48px height)
- Show both ratio and percentage when relevant

### Feedback Overlay
- Appears inline after answer
- Shows correct calculation
- Explains the decision
- Auto-dismisses or click to continue

### Streak Counter
- Prominent display
- Fire emoji for streaks > 5
- Animates on increment
- Shows "Best: X" below

### Timer (optional)
- Circular progress indicator
- Changes color as time runs low
- Pause option available

## Technical Approach

- Single HTML file with embedded CSS/JS
- No build step required
- LocalStorage for saving progress/stats
- Mobile-responsive for phone practice
- Keyboard shortcuts for power users (1-4 for answers, Space for next)

## Key Scenarios to Include

### Beginner
- $100 pot, $50 bet → 3:1 (33%)
- $200 pot, $100 bet → 3:1 (33%)
- $50 pot, $25 bet → 3:1 (33%)
- $100 pot, $100 bet → 2:1 (50%)
- $200 pot, $200 bet → 2:1 (50%)

### Intermediate
- $87 pot, $43 bet
- $124 pot, $67 bet
- $215 pot, $118 bet
- Include "what's the minimum equity needed to call?"

### Advanced
- $100 pot, $75 bet, you have $300 behind (implied)
- $200 pot, $150 bet, opponent has $500 behind
- Multi-way pots with different stack sizes
