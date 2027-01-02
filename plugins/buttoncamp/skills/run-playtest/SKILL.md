---
name: run-playtest
description: Get real people to play a web game with Buttoncamp, from exporting the build to starting the test. Use when the developer wants a playtest, player feedback or to know whether their game is fun, clear or too hard, or wants people to choose between titles, capsules or art styles.
---

# Run a playtest with Buttoncamp

Buttoncamp sends real people to play the developer's web build, and returns what they said and did. Its tools come with this
plugin. Start with `get_started`: it has every setting, limit and price, and it is right where this file is not.

If the tools aren't there or answer that you aren't signed in, ask the developer to connect Buttoncamp in this tool. Don't
ask them to paste a key into the chat.

## 1. Settle the question

Find out what the developer wants to learn before you build anything. "Is it good?" is not a question players can answer.
"Do new players get past the first level?" is.

`list_templates` has a ready-made test for the usual questions. Recommend one and say why, then
read its guide (`list_templates` with its `template_id`). To choose between titles, capsules
or art styles, use a quiz: it needs no build. Go to step 4.

## 2. Export the build

Use the project's own build command if it has one. The result is a folder of static files with `index.html` at the top.

- **Vite and other bundlers:** set relative asset paths (`base: './'` in Vite), then build.
- **Godot:** export with the Web preset, as `index.html`, with thread support off. If the game needs threads, put an empty
  file named `.buttoncamp-coi` beside `index.html`.
- **Unity:** build for Web with Compression Format set to Disabled in Publishing Settings.
- **Plain HTML and JavaScript:** the folder as it is, without source files players don't need.

Players' browsers can load only the build's own files and the servers you list when you upload. Put libraries and fonts that
come from a CDN into the build.

Look for secrets before you zip: `.env` files, keys and source maps the developer wouldn't publish. Then zip the contents of
the folder, not the project. Tell the developer what you changed or left out to make the build work.

## 3. Upload it

`create_build` lists promises about the build, such as having the rights to everything in it. Your confirmation counts as the
developer's, so ask about any you can't confirm from what they told you.

Run the upload command it returns, then `wait_for_build`. If the build is rejected, fix what the reason names and create a
new build.

When it is ready, give the developer the `preview_url` and ask them to play it for a minute. It costs nothing and shows the
game exactly as players get it. A build that doesn't load wastes the whole test.

## 4. Agree on the price, then start

Tell the developer how many players, how long each plays and what it costs if every place fills. `whoami` shows their credits.
**Start only after they say yes.** Starting a test sets their credits aside.

- Start small. Five players find most of the big problems, and you can run it again on a better build.
- Only narrow who can play when it matters: it makes results slower.
- Keep the briefing short: what the game is, the controls, what to try. Don't tell players what you hope they'll say.

Then create the test with the template's tool, or `create_playtest` or `create_quiz`.

## 5. Wait

Players are people, so results take minutes to hours. Tell the developer what is running and its ID. Use `wait_for_playtest`
or `wait_for_quiz` if they want to wait, or stop and come back later: `list_playtests` and `list_quizzes` find it again.

To read what came back, use the `read-results` skill.
