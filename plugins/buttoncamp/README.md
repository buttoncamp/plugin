# Buttoncamp for coding agents

Your AI has never had fun. Buttoncamp is the people who have. They play your web game and say what they think, and your agent
takes notes.

This plugin connects your agent to Buttoncamp and teaches it two things:

- **`run-playtest`**: export your game, upload it, pick a test and start it once you agree to the price.
- **`read-results`**: turn what players said and did into what to change, then test the change.

## Install

You need a Buttoncamp account: [sign up as a game developer](https://buttoncamp.com/go/signup?as=studio).

**Claude Code**

```sh
claude plugin marketplace add buttoncamp/plugin
claude plugin install buttoncamp@buttoncamp
```

Then type `/mcp`, choose buttoncamp and sign in.

**Codex**

```sh
codex plugin marketplace add buttoncamp/plugin
codex plugin add buttoncamp@buttoncamp
```

Then sign in with `codex mcp login buttoncamp`.

**Cursor and other agents**

Connect the server as in [the docs](https://buttoncamp.com/docs), then add the skills:

```sh
npx skills add buttoncamp/plugin
```

Then ask your agent: "Get five people to play this game and tell me where they get stuck."

## What it connects to

One server, `https://app.buttoncamp.com/mcp`. Nothing runs on your computer apart from the upload command, which your agent
runs in its own shell to send your build. Your agent sends us the builds and images you upload and the tests you create, and
reads back their results.

Tests cost credits, which only you can buy. The skills tell your agent to say the price and wait for your yes before it starts
one. How we use what you upload is in the
[Developer Services Agreement](https://buttoncamp.com/developer-services-agreement) and the
[Privacy Policy](https://buttoncamp.com/privacy).

## Help

Write to [support@buttoncamp.com](mailto:support@buttoncamp.com). This repository is a copy of a folder in Buttoncamp's own, so
please send problems there rather than as pull requests. The plugin is under the [MIT license](LICENSE). It doesn't cover the
Buttoncamp service, name or logo.
