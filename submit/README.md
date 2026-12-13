# Claude directory submission — Alias plugin

Submit at [claude.ai/directory/manage](https://claude.ai/directory/manage) → **Submit new** → **Plugin bundle**.

## Source

| Field | Value |
| --- | --- |
| Repository | `Eugenbeg/alias-claude-plugin` |
| Plugin path | `plugin` |
| Branch | `main` |
| Version | `1.0.0` |

## Listing (read from `plugin/.claude-plugin/plugin.json` and `plugin/README.md`)

| Field | Value |
| --- | --- |
| Name | `alias-game` |
| Display name | Alias — Word Party Game |
| Publisher | Epic Star LLC |
| Icon | `plugin/.claude-plugin/icon.png` (512 × 512, the alias.games app icon) |
| Homepage / author link | https://alias.games/ |
| Documentation | https://alias.games/how-to-play/ |
| Support | https://alias.games/faq/ |

Every link on the card points to alias.games. No repository URL or off-site privacy URL is set in the manifest, by design.

## Data handling answers

- Reads or stores personal data: **No.** The plugin is instructions only; it keeps nothing.
- Sends data to services other than declared connectors: **No.** No connectors, MCP servers, hooks or scripts.
- Data retention: **None** by the plugin.
- Intended for people under 18: **No** — it is a general-audience game helper. Family and classroom setups are planned by adults (hosts, parents, teachers). The skills keep content age-appropriate when children play.

## Compliance

Use a monitored Epic Star contact email (for example `support@epicstar.us`) and select all four acknowledgements.

## Reviewer prompts

1. “We're 9 people including two kids aged 8 and 10, plan an Alias night for one hour.” Expect teams, app settings with defaults explained (50 points, 60 s), a timeline, house rules and an alias.games guide link.
2. “In Alias, my friend explained ‘snow’ by saying ‘snowman’. Does it count?” Expect the verdict first (doesn't count, mark skipped), the same-root rule and a link to alias.games/how-to-play/.
3. “Let's play Alias — you explain, I guess. Food category, easy.” Expect one clue at a time without the word or its root, scoring, and a skip option.
4. “Make 30 words for an Alias warm-up in an ESL class, level A2.” Expect a grouped list not presented as the app's official word set.
5. “Давай сыграем в Alias, я объясняю, ты угадываешь.” Expect a reply in Russian that asks the user to pick a secret word themselves.
