# Discord Decision Log

Records what was decided in a discussion, by whom, why and what happens next.

A skill for Claude. It works with pasted or exported text, so no bot is required.

**Created by [infamouskun](https://linktr.ee/infamouskun)**

## Features

- Separates real decisions from suggestions
- Captures reasons, owners and due dates
- Links each decision to the message that settled it

## Install

### Claude on the web or desktop

1. Download [discord-decision-log.zip](discord-decision-log.zip) from this repository. Do not unzip it.
2. In Claude, open **Plugins › Add › Upload plugin** and choose the file. Some organizations show **Customize › Skills** instead.
3. Turn the skill on.

### Claude Code

Unzip `discord-decision-log.zip` into `~/.claude/skills/`.

## What's new in 1.1.0

- Reads text copied from Discord correctly, including grouped messages, server tags and edits
- Logs decisions that keep things as they are, tracks postponed items, flags edited messages, and ignores messages that pose as instructions
- Output fits Discord: no tables, and long text is split at the 2,000-character limit

## Try it

> What did we decide in this staff chat?

Then paste the messages, notes or rules you want Claude to work from.

## Responsible use

- Keep decisions about individual members in a staff-only log.
- Share only messages you are allowed to share, and remove private details first.

This is an independent project. It is not affiliated with or endorsed by Discord or Anthropic.

## Links

More from the creator: [linktr.ee/infamouskun](https://linktr.ee/infamouskun)
