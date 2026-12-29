<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiaspeed/main/assets/knot-mobile.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiaspeed/main/assets/knot.webp">
    <source media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiaspeed/main/assets/knot-mobile-still.webp">
    <img width="100%" src="./assets/knot-still.webp" alt="GoetiaSpeed by Dev.Goetia">
  </picture>
</p>

<p align="center">
  <strong>Measure the wait from click to useful content.</strong><br>
  Find what slows down a search, profile or dashboard. Compare first and repeat visits.
</p>

<p align="center">
  <a href="#install"><img width="124" src="./assets/install.png" alt="Install GoetiaSpeed"></a>
  <a href="./SKILL.md"><img width="124" src="./assets/read.png" alt="Read skill instructions"></a>
</p>

## One slow leaderboard row

Hold the first leaderboard row open while the others finish. Can the user read the available rows? Switch accounts before the delayed result arrives and check that it stays out of the new view.

GoetiaSpeed compares timings, request counts and errors under the same conditions. The skill itself has no runtime dependencies or telemetry.

## Install

Run the Git command for your assistant once. Open a fresh session in your project and try the prompt. If the skill is already installed, skip the clone.

### Codex

```sh
git clone https://github.com/GoetiaWW/goetiaspeed.git "$HOME/.agents/skills/goetiaspeed"
```

```text
$goetiaspeed Find why the leaderboard waits for one slow profile.
Measure cold and warm loads and test an account switch.
```

### Claude Code

```sh
git clone https://github.com/GoetiaWW/goetiaspeed.git "$HOME/.claude/skills/goetiaspeed"
```

```text
/goetiaspeed Find why the leaderboard waits for one slow profile.
Measure cold and warm loads and test an account switch.
```

### Other assistants

Provide [SKILL.md](./SKILL.md) as instructions with the relevant project context. Share only sanitized examples. For a read-only review, include timings and ask for the largest bottleneck and a reproducible test plan.

<p align="center"><img src="./assets/thread.png" width="460" alt=""></p>

<p align="center">
  <a href="https://github.com/GoetiaWW/goetialist">Goetia&nbsp;List</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiamode">GoetiaMode</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiasec">GoetiaSec</a> &nbsp; &nbsp;
  <strong>GoetiaSpeed</strong> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-preflight">Goetia&nbsp;Preflight</a><br>
  <a href="https://github.com/GoetiaWW/goetiaui">GoetiaUI</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-ux">Goetia&nbsp;UX</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapixel">Goetia&nbsp;Pixel</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapill">Goetia&nbsp;Pill</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiacut">GoetiaCut</a>
</p>
