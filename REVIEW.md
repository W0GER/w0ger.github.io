# Review instructions

`CLAUDE.md` has the rules. This file says how much each breach matters. Don't
restate `CLAUDE.md` in findings; name the section.

## What Important means here

Mark a finding Important only when it would:

- **Break the build or deploy**: invalid Jekyll or Liquid, bad front matter
  or YAML, or a `_config.yml`, `Gemfile` or `.ruby-version` change that breaks
  `bundle exec jekyll build`. The deploy runs on every push to `main` and on a
  daily schedule, so a bad merge also breaks the next scheduled run.
- **Break what readers see**: a broken internal link, image path or permalink,
  a post that vanishes or moves URL, or broken navigation, feeds or
  `llms.txt` (`CLAUDE.md` → Image Conventions, Configuration).
- **Break the Netlify build**: changes that work with `Gemfile` but not
  `Gemfile.netlify` or `_config_netlify.yml`.
- **Leak something**: a token, key or personal data in the repo, in a post, or
  in a workflow. The jekyll-github-metadata token must come from secrets.
- **Weaken the deploy**: workflow changes that widen `permissions`, drop the
  `concurrency` group, or make the deploy skip its build.

Anything else that breaks a `CLAUDE.md` rule (front matter conventions, image
conventions, theme overrides) is a Nit unless it also does one of the above.

## Nits

Style, wording, tone, post content opinions, naming and refactoring are Nit at
most. **Report at most 5 Nits per review**, the ones most worth fixing.

## Do not report

CI already catches these, or they aren't ours:

- Markdown formatting and line length in `_posts`, `_pages`, `_projects` and
  other `_` folders (the Housekeeping workflow's "Markdown linting" job)
- Spelling in any `.md` file (its `spellchecking` job; unknown words go in
  `cSpell.json`)
- Lockfile contents (`Gemfile.lock`) and the generated `_site` folder
- Version bumps from Dependabot, unless they change what the site does
