# Skills

Free Claude skills from [co.labs](https://github.com/co-labs-builds), for founders who are still the only one selling their product.

<img src="images/stone.png" alt="An X-ray of a plain blue stone with one small red spot" width="360">

## Find your buyer

Claude interviews you about your product, researches your market, and builds you a report on who to sell to first.

It asks one question at a time: what you sell, who it has worked for, what changed for them, and what they'd tried before. Then it looks up the niches you could go after and what else those buyers spend money on.

Your report has:

- The niche to start with, and why
- A clear picture of your buyer
- What one more sale or win is worth to them
- How big each niche is
- What else they could buy to get the same result, with prices
- Five reasons they'd buy, with a hook for each
- What to test before you spend money on marketing

Expect 10 to 15 questions, then a few minutes of research. If you don't know an answer, say so. Claude will look for it, or turn it into something to test.

The research needs web search turned on in Claude. Without it you still get a report, but the market sizes and competitor prices may be missing.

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
