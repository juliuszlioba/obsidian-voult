---
category: "Web quality"
kind: "Skill"
summary: "Check accessibility, responsive layouts, and loading performance."
source: "https://github.com/GoogleChrome/modern-web-guidance"
---

[[Index|← Skill library]]

up-to-date advice from the people who make the browsers

- Why AI for design still builds things the old way: the models learned from a huge amount of old website code
- Over 200 guides, kept up to date by the Chrome team with help from the Edge and Firefox teams, covering text that's easy to read, sites that work for everyone, fast loading and privacy
- In Google's tests on Claude Code with Opus 5.5, the agent got these details right 54% of the time without the skill and 94% with it
- On our app, it found text that was too faint and no menu at all on smaller screens, then fixed them and listed every change
- The two lines to add to your CLAUDE.md or AGENTS.md so the agent actually uses it every time

## Source

https://github.com/GoogleChrome/modern-web-guidance

## Install

```
npx modern-web-guidance@latest install
```

## Basic use

```
use $modern-web-guidance to check this whole app
```