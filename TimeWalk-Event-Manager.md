# TimeWalk Event System – Spec (v0.1)

## User Stories / Scenarios

- **Ships in the Harbor**
  - Ships appear at 6:00 AM, begin moving at 7:00 AM, and disappear at sunset.
- **Crickets Chirping**
  - Crickets begin chirping at sunset and stop at sunrise. Times shift automatically with season/date.
- **The Great Fire of 1776**
  - Fires ignite and rage through Manhattan on the night of Sept 28, 1776, starting at 9:10 PM, progressing through specific areas over time.

---

## Core Features

### Central Event Manager

- Single manager (Blueprint/C++) processes all registered events per frame.
- Objects do **not** poll time-of-day independently.

### Event Registration

- Any object can register timed events (appearance, disappearance, actions).
- Events attach Blueprint or Unreal Object handlers.

### Scheduling

- Events specify:
    - Absolute times (e.g., "Sept 28, 1776, 9:10 PM")
    - Variable times (e.g., "sunrise", "sunset", or dynamic offsets by season/date)
- Central system resolves dynamic times each simulated day.

### Actions

- Supported: Spawn/despawn, move, trigger Blueprint logic, start audio/FX (e.g., fire, crickets).
- Examples: Ship movement, ambient sound triggers, progressive fire outbreak.

### Performance

- Central manager evaluates all events per frame.
- Only fires events relevant to the current time.
- Optimized using sorted/timed lists or equivalent efficient structure.

### Extensibility

- Supports arbitrary triggers, conditional logic, and event sequences.

### Debug/Control

- Manual override and visualization for debugging, timeline scrubbing, and cinematic use.

---

_Ready for more user stories, requirements, or clarifications._