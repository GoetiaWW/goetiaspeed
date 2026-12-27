# GoetiaSpeed

An AI coding skill for speeding up searches, leaderboards, profiles and dashboards. It follows a click from the screen to the data source, finds what blocks the first useful result, and tests the fix.

[Read the skill](SKILL.md) · [Claude Code](#claude-code) · [Codex](#codex) · [Other assistants](#other-assistants)

## Claude Code

Run once with Git installed.

```sh
git clone https://github.com/GoetiaWW/goetiaspeed.git "$HOME/.claude/skills/goetiaspeed"
```

In your project, try this request.

```text
/goetiaspeed Make the leaderboard show verified names as they arrive. Test with a slow first row and a server switch.
```

## Codex

```sh
git clone https://github.com/GoetiaWW/goetiaspeed.git "$HOME/.agents/skills/goetiaspeed"
```

Start a fresh session in your project.

```text
$goetiaspeed Find why opening a profile takes so long. Compare first and repeat visits, then verify the fix.
```

## Other assistants

Use [SKILL.md](SKILL.md) in an agent that supports the Agent Skills format, or attach the file with the relevant code and sanitized timings. For a read-only review, ask for the largest bottleneck and a reproducible test plan.

## Example test

Hold the first row's response open while the next rows finish. Check that those rows appear in place. Switch accounts before the held request completes and confirm the old result never appears in the new view.

The skill consists of instructions. It has no runtime dependencies and sends no telemetry.
