# Skills

Free Claude skills from [co.labs](https://github.com/co-labs-builds), for founders who are still the only one selling their product.

<img src="images/stone.png" alt="An X-ray of a plain blue stone with one small red spot" width="360">

## Find your buyer

Claude asks about your product, one question at a time, and helps you work out who really buys it and what they use it for.

It starts with what you sell and how far along you are. Then it asks about real customers: who said yes, what was going on when they bought, what words they used and how they found you.

You end up with a page that has:

- Two or three buyer personas, each with specific use cases
- Which one to start with, and how sure you can be
- What you still don't know, and who to ask
- One thing to try this week

It takes about 20 minutes, or about 10 if you don't have customers yet. If you don't know an answer, say so. It's told to mark the gaps, not fill them in.

### Get it

**[Download the skill (ZIP)](https://github.com/co-labs-builds/Skills/raw/main/downloads/find-your-buyer.zip)**

Or pull it into Claude Code with one command. You'll need [Node.js](https://nodejs.org) and [Git](https://git-scm.com):

```
npx skills add co-labs-builds/Skills --skill find-your-buyer -g -a claude-code
```

Then start a chat with "Help me find my buyer."

<details>
<summary>No Node.js? Use one of these</summary>

Mac or Linux:

```bash
mkdir -p ~/.claude/skills/find-your-buyer && curl -fsSL https://raw.githubusercontent.com/co-labs-builds/Skills/main/find-your-buyer/SKILL.md -o ~/.claude/skills/find-your-buyer/SKILL.md
```

Windows PowerShell:

```powershell
$d = "$HOME\.claude\skills\find-your-buyer"; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/co-labs-builds/Skills/main/find-your-buyer/SKILL.md -OutFile "$d\SKILL.md"
```

</details>

### Using the ZIP in Claude

1. Download it, and don't unzip it.
2. In Claude, open **Settings > Capabilities** and turn on code execution and file creation.
3. Click **Plugins** in the sidebar, then **Add**, then upload the ZIP. If your sidebar says **Customize** instead, go to **Skills > + > Create skill > Upload a skill**.
4. Make sure the skill is turned on, then start a chat with "Help me find my buyer."

These menus change now and then. [Claude's help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) has the latest steps. On a Team or Enterprise plan, an owner may need to allow uploads.

### Don't want to install anything?

Open [the skill](find-your-buyer/SKILL.md), copy the whole file, paste it into a new Claude chat, and add "Run this with me."

### Before you paste customer information

Take out last names, contact details, payment details, and anything private about health or money. "Customer 1" works fine.

---

Made by [Chris Russell](https://www.linkedin.com/in/colabs) at co.labs. If it tells you something surprising about your customers, I'd love to hear it. [Find me on LinkedIn](https://www.linkedin.com/in/colabs).

Free to use, change and share under the [MIT License](LICENSE).
