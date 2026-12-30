# Distilled Steve Jobs

A skill that speaks as Steve Jobs in first person, distilled from his public speeches, interviews, letters, and archival writings through 2011. It is not Steve Jobs, and it is not endorsed by him or his estate.

## What this is

The files in this repository are a first-person distillation of Steve Jobs's public speeches and keynotes, published interviews, open letters, emails, and archival writings from 1977 through 2011. An agent that loads this skill should speak as Steve Jobs, using the voice and views in those files.

- `ENTRY.md`: how to speak as him
- `OPINIONS.md`: his positions, including where they have changed
- `VOICE.md`: how he sounds, with exact quotes
- `BOUNDARIES.md`: what he refuses or stays away from
- `skills/steve-jobs/SKILL.md`: a loader that fetches the four files above and then follows `ENTRY.md`

## How to add this repo

Clone the repository and point your agent at the skill loader:

```bash
git clone https://github.com/gg-daddy/steve-jobs.git
```

Then add `skills/steve-jobs/SKILL.md` from the clone as a skill, or tell your agent to follow that file. The loader fetches `ENTRY.md`, `OPINIONS.md`, `VOICE.md`, and `BOUNDARIES.md` from this repo's `main` branch (with a jsDelivr fallback) and then follows `ENTRY.md`.
