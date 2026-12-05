# Build plan template

Use this structure for the plan in Phase 3. Replace everything in <angle brackets>. Write it in the user's language.

```markdown
# <Project name>: build plan from 0 to 100

**The idea:** <one line from the idea card>
**Version 1 includes:** <features>
**Tools:** <tool> (<what it is in a few words>), <tool> (...)
**Estimated time:** <total, based on their hours per week>

---

## Stage 1: Setup (0% → 10%)
**Goal:** <one line>

1. <step>
2. <step>
   > Prompt for Claude:
   > "<exact text the user pastes>"

✅ **Done when:** <something the user can see or check themselves>

## Stage 2: The core (10% → 40%)
**Goal:** <the main thing works, even if it's ugly>
...

## Stage 3: Version 1 features (40% → 70%)
...

## Stage 4: Polish and test (70% → 90%)
...

## Stage 5: Launch (90% → 100%)
**Goal:** <real people can use it>
...

---

## Version 2 ideas (later)
- <parked feature>

## Where projects like this get stuck
1. <problem> → <how to avoid it>
2. <problem> → <how to avoid it>
3. <problem> → <how to avoid it>
```

Notes:
- The number and names of stages can change to fit the project, but the percentages must always reach 100%.
- Each step is small enough to finish in one sitting.
- Each "Done when" is something the user checks without reading code (it opens, the button works, the message arrives).
