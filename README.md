# Life Backcasting

Turn a future you want into a plan you can start. Life Backcasting is an open-source Agent Skill for personal and career decisions. It guides a conversation in your language and works backward from your chosen future to three actions for the next 90 days.

**[Guide en français](#guide-en-français)** · **[Read the skill](skills/life-backcasting/SKILL.md)** · **[MIT license](LICENSE)**

[skills.sh](https://www.skills.sh/altorru/life-backcasting-skill/life-backcasting) · [Skills Directory](https://www.skillsdirectory.com/skills/altorru-life-backcasting)

[![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/altorru-life-backcasting/badge)](https://www.skillsdirectory.com/skills/altorru-life-backcasting)

## What the interview looks like

The skill opens by asking your age, then asks what you want to change. It proposes a timeframe, explains its reasoning, and lets you adjust it. Once you agree on the destination, it works backward one milestone at a time.

For a two-year career change, you might work backward from a first role to a trial assignment, then to the first conversation with someone in that field. Milestones follow the project and can fall at different intervals.

## Install

### Terminal clients

The [Vercel Skills installer](https://github.com/vercel-labs/skills) can install the skill into a supported client. Run it from the project where you want the skill installed and choose your client.

```sh
npx skills add Altorru/life-backcasting-skill --skill life-backcasting
```

You can also copy the [`life-backcasting` folder](skills/life-backcasting/) into the project directory shown below.

| Client | Project path | Invoke |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/life-backcasting/` | `/life-backcasting` |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills/life-backcasting/` | Pick it via `$`, or type `$life-backcasting` |
| [Antigravity CLI](https://antigravity.google/docs/skills/?tab=cli) | `.agents/skills/life-backcasting/` | `/life-backcasting` |

### Web clients

Download the repository ZIP from **Code → Download ZIP** and extract it. Use the `skills/life-backcasting/` folder inside. If your client asks for a ZIP, compress that folder with its `SKILL.md` inside.

| Client | Import |
| --- | --- |
| [Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | Open **Customize → Skills** and upload the skill ZIP. |
| [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) | Open **Skills** and upload the skill if your plan and workspace allow it. |
| [Gemini](https://support.google.com/gemini/answer/17094296?hl=en) | Open **Customize → Skills** and import the file, folder or skill ZIP. |

If your chat app has no skill importer, paste the Markdown body of [`SKILL.md`](skills/life-backcasting/SKILL.md) into a new conversation and ask it to begin the interview. The install paths above follow the clients' documentation. This release has been checked against the [Agent Skills format](https://agentskills.io/specification). Live conversations across clients have yet to be verified.

Try asking **“Help me work backward from a future career I'd like to have.”**

## Guide en français

Life Backcasting est un skill de rétroplanning personnel et professionnel. Il commence par te demander ton âge, puis ce que tu veux changer. Il te propose un horizon que tu peux valider ou ajuster. Une fois la vision définie, il remonte avec toi de palier en palier jusqu'à aujourd'hui et propose trois actions pour les 90 prochains jours.

- **Claude Code, Codex ou Antigravity CLI** — Lance la [commande d'installation](#terminal-clients), puis sélectionne ton client.
- **Claude, ChatGPT ou Gemini web** — Suis le [guide d'import](#web-clients) selon les options proposées par ton compte. Tu peux aussi coller le corps du [`SKILL.md`](skills/life-backcasting/SKILL.md) dans une nouvelle conversation.

Pour commencer, demande **« Aide-moi à clarifier ma prochaine étape professionnelle et à remonter depuis le résultat que je vise. »**

Les retours et contributions sont les bienvenus. Pour signaler un problème, indique le client, le résultat attendu et un exemple fictif qui reproduit le comportement.
