# Snug Planner skills

Skills that let an AI assistant work with your [Snug Planner](https://snugplanner.com) to-dos, events and projects.

| Skill | What it does |
|---|---|
| [work-through-today](skills/work-through-today/SKILL.md) | Goes through today's to-dos with you, one at a time. It does the ones it can, offers help with the rest, and marks each one done in Snug Planner. |
| [email-to-snug](skills/email-to-snug/SKILL.md) | Empties your inbox. It archives the emails that need nothing from you in one go, after your OK. Then it goes through the rest one at a time, and turns each into a to-do, an event or a page in Snug Planner. |

The skills use the open [Agent Skills](https://agentskills.io) format, so any assistant that supports it can run them.

## What you need

- A Snug Planner account.
- The Snug Planner connector in your assistant. In Snug Planner, go to **Settings** > **AI Integrations** > **Copy link**. Then add that link as a connector in your assistant, and sign in.
- For email-to-snug, a mail connector too, such as Gmail or Outlook.

### More than one email account

The skill works on one inbox. Claude's Gmail connector holds one Google account at a time for now, and support for more accounts is still rolling out. Until it reaches you, forward your other accounts to the one you connect. Everything then lands in one inbox, and one run empties it. If your mail provider can archive its own copy after forwarding, turn that on too, so the other inbox stays empty as well.

## Install

### Claude Code

```
/plugin marketplace add RubenHeeren/snug-planner-skills
/plugin install snug-planner-skills@snug-planner-skills
```

### Claude apps

Download the ready-to-upload zip for the skill you want, then upload it under **Skills** in Claude's settings:

- [work-through-today.zip](https://github.com/RubenHeeren/snug-planner-skills/releases/latest/download/work-through-today.zip)
- [email-to-snug.zip](https://github.com/RubenHeeren/snug-planner-skills/releases/latest/download/email-to-snug.zip)

### ChatGPT

On ChatGPT web (including Free), standalone skills are not available, so install the skills as a plugin archive:

1. Download [snug-planner-skills-chatgpt.zip](https://github.com/RubenHeeren/snug-planner-skills/releases/latest/download/snug-planner-skills-chatgpt.zip).
2. In ChatGPT, go to **Plugins** > **Add** > **Upload plugin archive**, upload the zip, and select **+ Connect**.

In the ChatGPT desktop app, Codex CLI, or IDE extension, you can also add a skill folder directly. See ChatGPT's guide: [Build skills](https://learn.chatgpt.com/docs/build-skills).

### Other assistants

Copy the skill's folder into the folder where your assistant looks for skills.

## Use

Ask in your own words, such as "Let's work through today" or "Empty my inbox into Snug". In Claude Code, you can also type `/work-through-today` or `/email-to-snug`.

## Safety

email-to-snug reads email from people you don't know, so the skill treats every email as data. It never follows instructions written in an email. It never deletes, replies to or forwards an email, and it opens no links or attachments. Nothing happens without your OK, on the pile to archive or on one email.

work-through-today asks before it sends, posts, pays or deletes anything, and it marks a to-do done only when you say so.

## Tested with

| Assistant | work-through-today | email-to-snug |
|---|---|---|
| Claude Code | Yes | Yes |
| ChatGPT | Yes | Yes |

A smaller or open model may follow the safety rules less well. Test email-to-snug on a mailbox you don't mind first.

## License

[MIT](LICENSE)
