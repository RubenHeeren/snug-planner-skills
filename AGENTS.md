# Snug Planner skills

Agent Skills for Snug Planner, packaged as a Claude Code plugin marketplace. Each skill lives in `skills/<name>/SKILL.md`. The plugin's name and version are in `.claude-plugin/plugin.json`.

## Rules for changes

1. **Bump the version with every change to a skill.** Raise `version` in `.claude-plugin/plugin.json` in the same change. Claude Code caches a plugin by its version, so without a bump, people keep running the old copy. Use a patch bump for a fix and a minor bump for new behavior.
2. **Keep the skills generic.** A skill names the connector's tools by their plain name, such as `list_todos`, and uses no feature only one assistant has. It must work in any assistant that reads the Agent Skills format.
3. **Examples are made up.** Never put real names, emails, bookings or other details from someone's own data into a skill or the README. This repo is public.
4. **Check before you commit.** Run `claude plugin validate .` and fix any error it reports.
