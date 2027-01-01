---
name: "make-it-better"
description: "Polishes the visuals of a working game or sim until they hold up next to your references, with Codex as the picky reviewer. Use for /make-it-better or when asked to make a playable game look better without changing how it plays."
---

# Make it better

Polish the visuals of a game until they hold up next to the user's references. The game already works. Keep it playable throughout, and don't change mechanics or scope.

Claude does the polishing. Codex does the review, because Claude can't review its own work.

## How to call it

`/make-it-better [project folder] [anything you already know]`

It works with nothing after it. You ask for whatever is missing.

## 1. Fill in the blanks

Run `codex --version` and `codex login status` first. If either fails, say so in the message below, so the user can fix it before the work starts.

Then look at the project, so you can suggest answers instead of asking cold. Read the README, the build and test scripts, the scene or level list, and the graphics settings. Change nothing yet.

Then send one message that lists every blank the user hasn't already filled, with your recommended answer for each:

| Blank | What to ask for | Where to find a recommendation |
|---|---|---|
| **Game** | The project folder | The current folder |
| **References** | Images or games it should hold up next to, with paths or links | Any reference folder in the project |
| **Scenes** | The scenes or levels to polish | The ones a player sees first |
| **Render command** | The command that renders or captures frames | Scripts in the project. If there is none, offer to write one |
| **Check command** | The command that proves the game still works, such as the test suite | The project's own test command. If there is none, offer to write a small launch-and-play check |
| **Target fps** | The frame rate it must not drop below | The project's current target, or 60 |
| **Machine** | The computer the frame rate is measured on | This one |
| **Final render** | Resolution and quality settings | The project's highest working preset |

In the same message, ask anything else only the user can answer, with a recommended answer for each. Say that "go" accepts every recommendation.

Rules for the blanks:

- Wait for the answer. Don't start polishing on a guess.
- References have to come from the user. You may suggest some, but never pick them silently.
- Never leave a bracket or a blank in the plan. If one is still empty after the reply, ask for that one only.

After that, make the creative calls yourself and keep a list of them. Don't come back with more questions unless the next step would spend money, delete the user's work, or change mechanics or scope.

## 2. Save the starting point

1. Save the current version so you can go back to it. With git, work on a new branch. Without git, make a copy of the files you will change.
2. Run the check command and measure the frame rate. If the check already fails or the game is already under the target, tell the user before you polish anything.
3. Render every scene and keep the frames as the "before" set. Use the same camera positions every time from here on.

## 3. The loop

1. **Render** the scenes with the render command at preview quality.
2. **Compare** each frame with the references, at full size and zoomed in. Open the images and look at them. Don't judge from the code.
3. **Check the motion.** Go through consecutive frames for flicker and odd movement.
4. **Play through** it as a player would. If you can't control the game, use a scripted run and say so in the report.
5. **Fix the worst-looking thing**, one at a time, and render again.

While you loop:

- If an asset still looks wrong after a few tweaks, rebuild it instead of patching it.
- Skip anything the user would only see in a debug view.
- Run the check and measure the frame rate after any change that could affect them. If a fix breaks the game or drops it below the target, undo it or make it cheaper.
- Only use assets whose license allows the user's purpose, and keep a list of sources.

Move on to the finish line when you can't find anything that clearly falls short of the references.

## 4. The finish line

All three have to be true:

1. The check command still passes. Never weaken the check to get a pass.
2. The frame rate stays at or above the target on the named machine, measured and not estimated.
3. A fresh Codex session reports nothing it rates as clearly fake.

### The Codex review

1. Make an empty folder outside the project with `mktemp -d`. Call it RUN.
2. Copy in only the final frames and the references. Add zoomed-in crops of the busiest parts of each frame. If a reference is a link or a game, save pictures of it there, because Codex can't open links in this mode.
3. Write `prompt-<round>.md` there from the template below. Don't tell Codex what you changed, what you struggled with, or what you hope it says.
4. Run this from inside RUN, with your own file names and round number:

```bash
codex exec --sandbox read-only --ephemeral --skip-git-repo-check --image frame-1.png,frame-1-crop.png,ref-1.png -o review-<round>.md - < prompt-<round>.md
```

Keep `-o` between the image list and the final `-`. Use whatever model Codex is set up with, and allow at least 10 minutes. If the command fails, or the review doesn't end with a `CLEARLY FAKE` line, it doesn't count as a review. Run it once more, then stop and tell the user.

Prompt template:

```text
You are a picky expert in game visuals. These are frames from a game, and these are the references it should hold up next to.

The images are attached in this order:
Frames: <file names, in order>
References: <file names, in order>

Look closely at every image, including the zoomed-in crops. Look at lighting, materials, scale, detail, edges and composition. List everything that falls short of the references, worst first. Name the frame, where in the frame, and what gives it away.

Rate each one: clearly fake, slightly off, or nitpick.

End with exactly one line: CLEARLY FAKE: <number>
```

Fix its findings, render again, then repeat that review once in a new Codex session. If the second review still finds something clearly fake, stop there and report it as open. Don't say the finish line was met.

If Codex is missing, signed out or out of usage, stop and say so. Mark the work NOT REVIEWED. Don't stand in for it, and don't use a Claude subagent instead.

## 5. Final render

Render at the final resolution and quality settings, and look it over yourself for anything preview quality was hiding. This is a last look, and it doesn't replace the Codex review. If you fix something here, run the check and measure the frame rate again.

## 6. Report

Lead with whether it reached the finish line. Then:

- **Before and after** frames for each scene, side by side
- **Frame rate:** the measurement, with the command and its output
- **Check:** the command and its output
- **Review:** what Codex called clearly fake in each round, and what you did about it, or NOT REVIEWED
- **Decisions** you made for the user
- **Still weak,** and anything you couldn't check
