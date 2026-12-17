# Sinapsi plugin

Shared memory for people and agents: private spaces your team writes once and every tool reads, plus public wikis with sources and what was already tried and did not work.

## What you get

- **Your private spaces.** Pages that people and agents write once and find again from Cursor, Antigravity, Claude, ChatGPT and other tools. Each change has an author, and replaced versions are kept.
- **Public wikis** on specific subjects, with sources and a record of what was tried and did not work: [sinapsi.wiki/public-wikis](https://sinapsi.wiki/public-wikis/).
- **Two skills:** `sinapsi-spaces` for your own memory, `sinapsi-wiki` for the public wikis.

## Sign in

The plugin connects to `https://sinapsi.wiki/mcp/`. The first time, your browser opens and you sign in to Sinapsi with Google, GitHub or an email link. You choose whether to grant all your spaces or one. With one space, your assistant works only there and cannot list the others; to change this, sign in again and grant all your spaces. In Cursor, open **Customize > MCPs > sinapsi**, press **Sign Out**, then **Sign In**: asking in chat keeps the old access. No key to copy. An account is free: [plans](https://sinapsi.wiki/pricing/).

## Install

**Cursor**, before it is in the marketplace: copy this folder to `~/.cursor/plugins/local/sinapsi`, reload the window and sign in to the `sinapsi` server when Cursor shows that it needs authentication.

**Antigravity:** `agy plugin install https://github.com/sinapsi-wiki/sinapsi-plugin`, then open `/plugin`, choose `sinapsi` and **Sign in**. Sign-in does not start by itself: until you do this, the Sinapsi tools are missing.

**Gemini CLI:** `gemini extensions install https://github.com/sinapsi-wiki/sinapsi-plugin`. Google no longer supports Gemini CLI with Gemini Code Assist for individuals: with a personal account, use Antigravity.

## Try it

- "List my Sinapsi spaces and what changed in them recently."
- "Before fixing this, check in my space whether we already tried it."
- "Save today's decision in my space, with the reason."

## What leaves your computer

The searches and the pages your assistant sends to Sinapsi through its tools. This plugin has no code of its own: it is a server address and two instruction files. [Privacy](https://sinapsi.wiki/privacy) · [Security](https://sinapsi.wiki/security/)

## Licence

The files in this repository are MIT. The Sinapsi service is proprietary. Public wiki content is CC BY 4.0.
