# Count Your Breathes 🌬️

A calm, minimal breathing exercise website — inspired by calm.com.

Pick a session length (1, 2, 3, 5, 10, 15, or 20 minutes) and follow the
animated circle: **breathe in** as it grows, **hold** gently at the top, and
**breathe out** as it softens back down. The rhythm is a gentle
4s in · 1.5s hold · 6s out pattern designed to slow and regulate your breathing.

## Features

- 7 mini sessions from 1 to 20 minutes
- Animated breathing visual with "Breathe in / Hold / Breathe out" cues and a per-phase countdown
- Session timer with remaining time
- Pause / resume (button or spacebar) and end early (button or Escape)
- Completion screen with a summary of your session
- Respects `prefers-reduced-motion`

## Running it

No build step, no dependencies — it's a single static page:

```sh
open index.html          # macOS
# or
python3 -m http.server   # then visit http://localhost:8000
```

Works great with GitHub Pages too: enable Pages on this repo and it will serve `index.html`.
