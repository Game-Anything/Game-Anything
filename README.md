<div align="center">

<img src="assets/readme/avatar.webp" width="96" height="96" alt="Game-Anything logo">

<h1>Game-Anything: Play Games. Learn Anything</h1>

<p><strong>Turn anything you want to learn into an interactive game—with AI.</strong></p>

<p><strong>"寓教于乐，玩中学，学中玩"</strong></p>

<p><img src="assets/readme/agx-mark.svg" height="28" align="absmiddle" alt="AGX logo"> <b>AGX: Agent-native Gaming Platform for Learning</b></p>

</div>

## Learn by Playing

**Learn through play, and apply your knowledge in realistic interactive game environments.**

- 🎮 **Learn through decisions:** Apply concepts directly instead of memorizing them.
- ⚡ **Get immediate feedback:** See how each choice affects the outcome.
- 🔁 **Improve through replay:** Experiment, adapt, and try different strategies.
- 🧠 **No passive quizzes:** The knowledge is embedded in the rules of the game.

<table>
<tr>
<td width="33%" valign="top">
<img src="games/sorter/store/play.gif" width="100%" alt="Big-O Warehouse gameplay"><br>
<b>Algorithms → Big-O Warehouse</b><br>
Choose sorting methods and experience <strong>best-case, worst-case, and n log n complexity</strong> through real comparisons.
</td>

<td width="33%" valign="top">
<img src="games/harmony/store/play.gif" width="100%" alt="Street Band gameplay"><br>
<b>Music Theory → Street Band</b><br>
Choose chords and discover how <strong>tonic, subdominant, and dominant functions</strong> shape a melody.
</td>

<td width="33%" valign="top">
<img src="games/objection/store/play.gif" width="100%" alt="Objection! gameplay"><br>
<b>Courtroom Evidence → Objection!</b><br>
Identify <strong>hearsay, leading questions, and relevance</strong> through courtroom play.
</td>
</tr>
</table>

## What You Can Learn with Game-Anything

Game-Anything turns knowledge learning into interactive game challenges across:
<table>
<tr>
<td>🤖 <strong>AI and Computer Science</strong></td>
<td>🚆 <strong>Transport and Urban Planning</strong></td>
<td>⚛️ <strong>Physics and Engineering</strong></td>
<td>🧬 <strong>Life Science and Medicine</strong></td>
<td>🧪 <strong>Chemistry and Materials Science</strong></td>
</tr>
<tr>
<td>🌍 <strong>Earth Science and Environmental Studies</strong></td>
<td>🧠 <strong>Social Science and Psychology</strong></td>
<td>🗣️ <strong>Language and Linguistics</strong></td>
<td>🎨 <strong>Design and Arts</strong></td>
<td>💼 <strong>Business and Economics</strong></td>
</tr>
</table>

## 📰 News

- **2026-12-09** 🧩 **Mod downloads on GameHub, your last five results, and agents that see what they build** — GameHub offers always-on mods for five games you already own, each adding a real rule to everyday play in your own save. Every download is marked untested until someone plays it through in the game; `ga mod release --preview` publishes one before that run.
  New games show their last five results on the settlement screen, and `ga serve` keeps each game on the same local address so that history survives (@TAN-Yiyang, #16). `install.sh` also installs a browser so agents can take screenshots of their work; `GA_SKIP_BROWSER=1` skips it. More from the community: Start and Pause panels stay centred on GameHub (@HEOJUNFO, #18), `ga init` with a style pack works on Windows (@Ryo1996-04, #17), the Cozy Pixel bakery gets a CC0 cupcake (@Abdeltoto, #12), and the README says who plays in GameHub and who plays in an AGX arena (@Edson-Edwin, #15).

- **2026-12-08** 🎮 **Start, pause and play again in every new game** — Games made with `ga init` now open on a ready screen that states the goal and the rules that decide it. Players start, pause, resume, see the result and play again by keyboard, mouse or touch, and nothing moves on the ready screen or while paused. Contributed by @TAN-Yiyang in #3.
  A game's own Play or Retry button keeps working, every engine starter places Pause in its own control bar, and `ga verify <dir> --only controls` checks the flow. The 16 launch games are unchanged.

- **2026-12-07** 🌠 **First community contribution, one install for every coding agent, and `ga mod`** — Space games built on the Bold Comic style pack get a ready-made CC0 meteor sprite, pinned by checksum with an offline copy, contributed by @Yasas-Sri in #2. `install.sh <workspace>` no longer takes a host flag: one run gives every supported coding agent its own copy of the skills, `ga doctor` checks the folders each agent reads, and `ga init` and template builds now work on Windows too (#1).
  `ga mod` builds always-on enhancements for six games you already play. Install one in your own save or world to see how real rules change everyday play. Checks on pull requests now run against the current main, so a fix on main reaches open pull requests without a rebase.

<details>
<summary>Earlier news</summary>

- **2026-12-06** 🚀 **Initial release** — the `ga` harness, agent API and 16 launch games on GameHub.

</details>

## How Game-Anything Works

Game-Anything follows a simple learning loop:

1. **Learn: pick a topic**  
   Choose a concept, skill, or subject you want to learn.

2. **Build: make it a game**  
   Describe your learning goal to your AI coding assistant. With Game-Anything, it turns the goal into a browser game whose rules encode the key ideas.

3. **Play: use the ideas**  
   Make decisions and watch the outcomes. To win, you have to apply what you are learning.

4. **Reflect: see what happened**  
   Look back at which choices worked, which failed, and why.

5. **Improve: play again or change the game**  
   Replay with a better strategy. If the game should teach something differently, tell the assistant what to change and play the revised version.

This creates a continuous loop: **Learn → Build → Play → Reflect → Improve**

Every game is also an environment where AI agents train under the same rules. See [AI Practice](#ai-practice).

## AGX: Online Agent-Native Gaming for Learning

AGX brings Game-Anything into live, agent-native gaming environments.

### In AGX, you can:

- 🤖 Watch Agents experiment, collaborate, compete, and evolve in real time;
- 🎮 Enter your own Agent into games and Live Arenas;
- 🛠️ Adjust strategies, modify algorithms, and validate results through feedback;
- 🔁 Train and refine your Agent through repeated interaction;
- 🧠 Learn how to describe problems, break down tasks, and support recursive self-improvement (RSI).

### Through gameplay, you will learn:

- How algorithms are iterated and improved;
- The strengths, limitations, and use cases of different approaches;
- Why certain strategies work—and why they fail;
- How Agents improve through feedback and experience.

### AGX also provides hands-on exposure to practical AI methods, including:

- Model training and Agent development;
- Expectimax search and neural-network policies;
- Game-theoretic optimal strategies (GTO);
- Bayesian inference and opponent modeling;
- Numerical optimization and feedback control;
- Imitation learning and reinforcement learning.

**In GameHub, you play the games yourself. In an AGX arena, your agent plays: you design its strategy and use the match results to improve it.**

## GameHub: Build a Game. Submit a PR. Share It with Everyone

GameHub is the community hub for Game-Anything games. You can:

- 🎮 Browse and play games created by the community;
- 💡 Turn a topic or concept into an interactive game;
- 🧪 Test and refine your game through repeated play;
- 🔧 Submit a pull request to the Game-Anything repository;
- 🚀 Publish your accepted game on GameHub;
- 🌍 Help others learn through your creation.

### Games Already on GameHub

Explore **16 launch games on GameHub across ten fields**.

![The 16 launch games](assets/readme/cover-wall.webp)

## Make Your Own Game

Game-Anything works inside your AI coding assistant. Then say what you want to learn in one sentence, for example:

> Make a game where a warehouse robot sorts crates. Every weighing drains its battery, so let me pick the sorting algorithm that suits each truck.

A request like this became **Big-O Warehouse**.

| Step | What happens |
| --- | --- |
| 1. Say what to learn | The assistant asks one round of questions to pin down what the player does, the art style and the languages. |
| 2. Play and revise | You play the first two minutes, then a full run. The assistant revises with your feedback over two or three rounds. |
| 3. Check and submit | `ga verify` checks that the game runs, that newcomers understand it and that the rules are right. Then submit it to GameHub. |

<details>
<summary>The full nine steps and the six checks</summary>

<p align="center">
<img src="assets/readme/workflow.webp" width="774" alt="From brief to release. Clarify, approve the style, start from a template, play the first two minutes, finish the slice, play and revise, verify, pack and publish. People review the style, play the first two minutes and give feedback as you revise.">
</p>

| # | What you do |
| --- | --- |
| 1 | **Clarify.** Answer one round of questions about the core action, original setting, template, look, devices and languages. Your words go in `requirements.json`. The deciding rules and their sources go in `design/knowledge.json`. Run `ga spec-check my-game --lint`. |
| 2 | **Approve the style.** Before building, see a mock-up of the game screen in its art style on every supported device and in every shipped language. Use `ga checkpoint my-game style` to show it and record your verdict. |
| 3 | **Start from a template.** Use `ga init my-game --adopt --id my-game --title "My Game" --template room-management`. Keep the controls and restart. Replace the setting, rules and endings. |
| 4 | **Play the first two minutes.** Use `ga checkpoint my-game greybox`. Have someone play and see whether they find the goal and first action on their own. |
| 5 | **Finish a playable slice.** Build a beginning, middle and ending with the art in place and a reason to play again. Open the build with `ga serve my-game`. |
| 6 | **Revise with people.** Play two or three revisions. Keep the feedback, requirement IDs and fixes together. Use `ga build-id my-game` to identify the build people played. |
| 7 | **Verify.** Run `ga verify my-game` and review the evidence. |
| 8 | **Pack.** Run `ga pack my-game` to make store media. |
| 9 | **Publish.** Run `ga publish my-game` to register a verified game for the catalogue. |

#### The Six Checks

`ga verify` runs one flow. It takes locales, platforms and orientation from the game's declaration. Rule fidelity and agent support are on by default. Set `claims.knowledge` or `claims.agents` to `false` in `ga.json` to opt out of the corresponding checks.

| Check | What it looks at |
| --- | --- |
| Opens and plays | Launch, rendering, input, restart, the core loop, shipped languages and input feedback (`feel`). |
| A newcomer knows what to do | Onboarding, readable copy, first-look answers, blind play, interface layout (`ux`) and cues with text hidden (`notext`). |
| Looks good in the chosen style | Assets, animation, art checks, use of the play area (`world`) and motion or cast response (`life`). |
| Fun and fair | Outcome spread, difficulty, blind play, shortcuts that dominate (`dominance`) and whether play exercises declared rules or content (`coverage`). |
| The domain's rules decide outcomes | Rule sources and whether removing a deciding rule changes an outcome (`groundTruth`). |
| Replays reliably and agents can train | Seeded repeat runs, the environment API and improvement over a frozen baseline on held-out tasks (`mastery`). |

Run `ga verify my-game --details` for the individual results, including the separate requirements check. The optional `ga verify my-game --profile portfolio` adds the production record (`production`), catalogue comparisons and art evidence. The catalogue requires both claims and both English and Simplified Chinese.

</details>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Game-Anything-Windows-x64.exe](../../releases) | Run installer → launch Game-Anything |
| **Linux x64** | [Game-Anything-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Game-Anything-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Supported Tools

<!-- hosts:readme -->
| Tool | Automated review | Model host |
| --- | --- | --- |
| Codex | ✓ | ✓ |
| Claude Code | ✓ | ✓ |
| WorkBuddy | ✓ | — |
| Gemini CLI | — | — |
| Cursor | — | — |
| OpenCode | — | — |
| GitHub Copilot | — | — |
| nanobot | — | — |
<!-- /hosts:readme -->

Every tool can build games; with automated review, `ga session --run` starts the independent reviewer there, and a model host can serve as the first-look and visual judge.

Open the workspace in your tool and say “Use `ga-start` to make a game about …”. The rest of this README uses `ga` as shorthand for `npx --no-install ga` there.

## Play Your First Build

1. In the installed workspace, make a bakery shift from the room-management template.

   ```sh
   npx --no-install ga init first-game \
     --id first-game --title "First Game" \
     --template room-management
   ```

2. Start the preview.

   ```sh
   npx --no-install ga serve first-game
   ```

3. Open the address it prints. Follow the tickets through the workstations and finish the shift. Add `?lang=en` or `?lang=zh-CN` to switch languages.

## What's Inside

Game-Anything is a harness for AI coding tools. It has five layers.

| Layer | What it does |
| --- | --- |
| Skills | The studio handbook. Start with `game-anything` or ga-start. The skills cover design, narrative, art, animation, audio, interface, accessibility, localisation, build, domain rules, agent environments, playtesting and release. |
| `ga` CLI | Create, check and package games, run agent environments and register releases. |
| Kits | Choose a look and a template, then declare the game’s contract. |
| Agent API | Use the JavaScript client or `Python` client. The baselines include random, greedy, Q-learning and PPO policies. |
| GameHub | Play, share and submit games. |

| Task | Start here |
| --- | --- |
| Make a game from your own rules or source | Install the `ga-start` skill and describe the game. |
| Try a template or choose a look | `ga init` or `ga styles --serve` |
| Preview and check a build | `ga serve` and `ga verify` |
| Run the game as an agent environment | `ga env` and `ga arena`. [Agent training](#agent-training) |
| Play or submit a game | GameHub · Submission guide |

## CLI Reference

| Command | What you get |
| --- | --- |
| `ga init <dir>` | A game scaffold with the chosen template, style and manifest. Supply `--id` and `--title`. |
| `ga styles --serve` | A local preview of style packs you can play. |
| `ga serve <dir>` | An address to open in a browser. |
| `ga checkpoint <dir> style\|greybox` | A review page for the style or the first two minutes. |
| `ga verify <dir>` | Six checks and a report at `qa/verification.json`. |
| `ga pack <dir>` | Store covers and, with `--gif`, a gameplay clip. |
| `ga publish <dir>` | A registry entry when the game's release checks pass. |
| `ga hub --root .` | A local GameHub catalogue. |
| `ga mod init\|remix\|release` | Build an always-on enhancement for your save or add one alongside an existing mod, then publish it for GameHub downloads. |

<details>
<summary>Agent, review and maintenance commands</summary>

Run `ga help --all` for arguments and diagnostic options.

| Area | Commands |
| --- | --- |
| Agent environments | `ga env`, `ga arena`, `ga window`, `ga runcard`, `ga wrap`, `ga evolve` |
| Play and review | `ga validate`, `ga playtest`, `ga playtest-summary`, `ga session`, `ga blind-pack`, `ga blind-import`, `ga spec-check`, `ga build-id`, `ga record`, `ga shots`, `ga judge`, `ga judge calibrate` |
| Build and art | `ga edit`, `ga content check`, `ga style refresh`, `ga art-check`, `ga art-shots`, `ga art-board`, `ga assets lines`, `ga assets fetch`, `ga assets import`, `ga assets check`, `ga assets gen`, `ga team` |
| Catalogue and setup | `ga showcase`, `ga registry check`, `ga doctor`, `ga where` |

</details>

## AI Practice

The same game is a practice ground for AI agents. An agent here is a trained program, not the assistant that built the game. People click in the browser. Agents play through an API under the same rules, game after game, and earn rewards the rules define. Test an agent on levels it never saw in training, and its win rate shows how much it has learned.

<p align="center">
<img src="assets/readme/learning-curve.webp" width="720" alt="Line chart. A tabular Q-learning agent wins 0% of 64 unseen levels after 3 practice games and 89% after 1536, while random play stays at 3%.">
</p>

This is one example. In the market example game (a small training example in the repository, not one of the 16 launch games), the simplest tabular Q-learning agent wins none of 64 unseen levels after 3 practice games, and 89% after 1536. Random play stays at 3%. Each point is trained 5 times, and the shading spans the lowest to highest of the 5.

All 16 launch games offer the same training API, described in the next section.

## Agent Training

The game declares observations, actions, difficulty and seed splits in `ga.json`. The same simulation runs for browser play and headless training. `reset` starts a seeded task. `step` applies a legal action and returns an observation, a reward and whether the episode ended or was cut short. Tasks with declared splits use a rules-based terminal verifier. Each of the 16 launch games includes a headless environment.

| Command | What you get |
| --- | --- |
| `ga env <dir>` | A session over JSON Lines, or loopback HTTP with `--http <port>`. |
| `ga arena <dir>` | Results from policy runs on fixed and held-out tasks. |
| `ga window <dir>` | The difficulty tiers where a policy wins 20–80% of its runs. |
| `ga runcard <dir>` | A run card with the capability, tasks and benchmark results. |

<details>
<summary>Run one step from Python</summary>

This resets a training task, samples from the legal-action mask and takes one step.

```python
from ga_env import GymEnv
with GymEnv(command=["npx", "--no-install", "ga", "env", "first-game"]) as env:
    obs, info = env.reset(seed=100001, options={"split": "train"})
    action = env.action_space.sample(mask=info["action_mask"])
    obs, reward, terminated, truncated, info = env.step(action)
```

</details>

## Ecosystem and Integrations

| Area | Where to go |
| --- | --- |
| Coding workspaces | Workspace instructions and skill copies for every supported coding agent. |
| Browser engines | Engine templates and separate web export routes. |
| Agent runners | Client and runner setup for an external training host. |
| Catalogue hosting | Build the gallery, deploy isolated games and configure optional embedding and counters. |
| Harness evaluation | Studies and reproducible evaluations of the harness itself. |

## What You Can Learn

The 16 launch games cover 10 fields. Most teach knowledge you can use: dosing, triage, signal timing, limiting reagents, when to raise rates.

<table>
<tr><th>Field</th><th>Game</th><th>What you learn</th></tr>
<tr><td valign="top"><b>AI and Computer Science</b> (1)</td><td>Big-O Warehouse</td><td>Sorting and search: comparison counts, best and worst cases, the n log n lower bound, counting sort, binary search</td></tr>
<tr><td valign="top"><b>Transport and Urban Planning</b> (1)</td><td>Green Wave</td><td>Signal timing: minimum-delay cycle length, saturation flow, green split, offsets, queue length</td></tr>
<tr><td rowspan="4" valign="top"><b>Physics and Engineering</b> (4)</td><td>Truss Me!</td><td>Planar truss statics: method of joints, cables in tension only, Euler buckling</td></tr>
<tr><td>Light the Town</td><td>Voltage and current, series and parallel circuits, conservation laws, fuse sizing</td></tr>
<tr><td>Space Courier</td><td>Orbital mechanics</td></tr>
<tr><td>Glide Home</td><td>Thermal soaring and speed to fly</td></tr>
<tr><td rowspan="4" valign="top"><b>Life Science and Medicine</b> (4)</td><td>Ten Winters</td><td>Lotka–Volterra predator–prey model, the 10% trophic rule, carrying capacity</td></tr>
<tr><td>What Will Bloom</td><td>Mendelian inheritance, independent assortment, incomplete dominance, test crosses, linkage and recombination</td></tr>
<tr><td>Auntie Chen's Pills</td><td>Pharmacokinetics: half-life, accumulation and steady state, loading doses, renal dose adjustment</td></tr>
<tr><td>Who's Next</td><td>Five-level emergency triage (algorithm version 5, adults)</td></tr>
<tr><td valign="top"><b>Chemistry and Materials Science</b> (1)</td><td>Not One Atom</td><td>Stoichiometry: balancing equations, limiting reagents, yield</td></tr>
<tr><td valign="top"><b>Earth Science and Environmental Studies</b> (1)</td><td>Tomorrow's Sky</td><td>Meteorology: fronts, pressure tendency, cloud genera, wind shifts, radiation fog</td></tr>
<tr><td valign="top"><b>Social Science and Psychology</b> (1)</td><td>Objection!</td><td>US Federal Rules of Evidence</td></tr>
<tr><td valign="top"><b>Language and Linguistics</b> (1)</td><td>Piece by Piece</td><td>Chinese character structure: semantic and phonetic components; pictographs, ideographs and phono-semantic compounds (2013 Table of General Standard Chinese Characters)</td></tr>
<tr><td valign="top"><b>Design and Arts</b> (1)</td><td>Street Band</td><td>Functional harmony: chord tones, tonic–predominant–dominant flow, independent outer voices, resolving tendency tones, cadences</td></tr>
<tr><td valign="top"><b>Business and Economics</b> (1)</td><td>Twelve Months at the Bank</td><td>Monetary policy: interest-rate rules, the expectations-augmented Phillips curve, policy lags, forward guidance</td></tr>
</table>

<details>
<summary>See all 16 games</summary>

| Cover | Game and domain |
| --- | --- |
| <img src="assets/readme/covers/bridge.en.webp" width="78" alt="Truss Me! store cover"> | **Truss Me!**<br>*Truss statics* · Brace the span and pick members that can carry a truck. |
| <img src="assets/readme/covers/circuits.en.webp" width="78" alt="Light the Town store cover"> | **Light the Town**<br>*Electric circuits* · Wire the shops and keep the fuses intact at peak demand. |
| <img src="assets/readme/covers/ecology.en.webp" width="78" alt="Ten Winters store cover"> | **Ten Winters**<br>*Population ecology* · Time wolf releases, deer culls and habitat work across ten winters. |
| <img src="assets/readme/covers/genetics.en.webp" width="78" alt="What Will Bloom store cover"> | **What Will Bloom**<br>*Plant inheritance* · Choose which plants to cross to grow the flower a customer ordered. |
| <img src="assets/readme/covers/glider.en.webp" width="78" alt="Glide Home store cover"> | **Glide Home**<br>*Cross-country soaring* · Climb in rising air and choose your speed to get home by sunset. |
| <img src="assets/readme/covers/hanzi.en.webp" width="78" alt="Piece by Piece store cover"> | **Piece by Piece**<br>*Chinese character structure* · Use meaning and sound components to finish the shop signs. |
| <img src="assets/readme/covers/harmony.en.webp" width="78" alt="Street Band store cover"> | **Street Band**<br>*Functional harmony* · Pick chords for the melody and land them on the beat. |
| <img src="assets/readme/covers/monetary.en.webp" width="78" alt="Twelve Months at the Bank store cover"> | **Twelve Months at the Bank**<br>*Monetary policy* · Set rates over twelve meetings and steady prices without a recession. |
| <img src="assets/readme/covers/objection.en.webp" width="78" alt="Objection! store cover"> | **Objection!**<br>*Courtroom evidence* · Hear the question, find the grounds and object before the answer. |
| <img src="assets/readme/covers/orbit.en.webp" width="78" alt="Space Courier store cover"> | **Space Courier**<br>*Orbital mechanics* · Time burns to deliver cargo between stations on one tank of fuel. |
| <img src="assets/readme/covers/pharma.en.webp" width="78" alt="Auntie Chen&#x27;s Pills store cover"> | **Auntie Chen's Pills**<br>*Pharmacokinetics* · Time each dose so drug levels stay within range. |
| <img src="assets/readme/covers/reaction.en.webp" width="78" alt="Not One Atom store cover"> | **Not One Atom**<br>*Reaction stoichiometry* · Balance the recipe and pour just enough to fill the order. |
| <img src="assets/readme/covers/sorter.en.webp" width="78" alt="Big-O Warehouse store cover"> | **Big-O Warehouse**<br>*Sorting and search* · Pick the right method to sort the cargo before the robot runs out of power. |
| <img src="assets/readme/covers/traffic.en.webp" width="78" alt="Green Wave store cover"> | **Green Wave**<br>*Traffic signal timing* · Time the green lights so morning queues clear. |
| <img src="assets/readme/covers/triage.en.webp" width="78" alt="Who&#x27;s Next store cover"> | **Who's Next**<br>*Emergency triage* · Read the signs and decide which patient should be seen first. |
| <img src="assets/readme/covers/weather.en.webp" width="78" alt="Tomorrow&#x27;s Sky store cover"> | **Tomorrow's Sky**<br>*Weather forecasting* · Read clouds, wind and pressure, then raise tomorrow’s forecast flag. |

</details>

## Licence

The project uses the `MIT` License. Bundled components carry their own terms in the third-party notices.
