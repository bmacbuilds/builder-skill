# Builder

**Build an AI agent for a real business, right in your Claude chat: tested on the business's own example, with a
person's yes before anything goes out, and ready to hand over.** Free and open source, for Claude. Version 1.5.5.

Paste this link into Claude. That's all: no install, no sign-up. Claude asks about one business, yours or a client's,
then builds its first AI agent with you, tests it on a real example and hands it over, in about 15 minutes.

Builder asks for the business, the job and one real example, and shows you a first draft on that example. Then it
asks once for what the draft was missing and writes the business's brain: what it does, its customers, how it
talks, its rules and its people. Then it builds the agent, tests it with you on the same example, and hands it over:

- **The agent.** In Claude Code it offers to add the agent to your folder's skills, so you run it by typing its
  command. In the Claude app it is a ZIP the business uploads, and in a chat with no files (ChatGPT, or a phone) it
  is text to paste into a Project. The agent reads the business's brain first, drafts its work, and asks a person
  before anything is sent, posted, paid or deleted. In a folder, all of a business's agents read one brain, and
  an agent offers to save what you tell it there.
- **Its card:** its name, its job, what it reads, what it asks approval for, and when it should run.
- **Three install lines** for whoever will use it.

No sign-up and nothing sent to us. Builder needs Claude with code execution on (Settings), so it can check the agent
and hand you the ZIP. It is offered in the Claude app and in Claude Code, and it is tried there on the day this
release is published.

<!-- directory:start (written by scripts/sync.py) -->
<!-- directory:end -->

## Install, update and remove

To start without installing, you can share the link with Claude: that way is tried on the day this release is
published. Install Builder to have `/builder` ready in Claude Code, or keep it in the Claude app.

To hear about new versions, choose **Watch**, then **Custom**, then **Releases** at the top of
[the repository](https://github.com/bmacbuilds/builder-skill). A star helps other people find it.

<details>
<summary><b>Claude Code plugin</b></summary>

Type these two lines in Claude Code:

```text
/plugin marketplace add bmacbuilds/builder-skill
/plugin install builder@builder-skill
```

Then type `/builder`. If another skill already uses that name, type `/builder:builder` instead.

**Update:** `claude plugin update builder@builder-skill`. **Remove:**
`claude plugin uninstall builder@builder-skill`. Nothing you made with it is ever touched.

</details>

<details>
<summary><b>Install script (Mac, Linux, Windows)</b></summary>

**Mac or Linux.** Paste this into Terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/bmacbuilds/builder-skill/v1.5.5/install.sh | bash
```

**Windows.** Paste this into PowerShell:

```powershell
irm https://raw.githubusercontent.com/bmacbuilds/builder-skill/v1.5.5/install.ps1 -OutFile "$env:TEMP\builder-install.ps1"; powershell -ExecutionPolicy Bypass -File "$env:TEMP\builder-install.ps1"
```

You can read the [Mac and Linux installer](https://github.com/bmacbuilds/builder-skill/blob/v1.5.5/install.sh) or the
[Windows installer](https://github.com/bmacbuilds/builder-skill/blob/v1.5.5/install.ps1) first. Each adds Builder's own folders to
your Claude Code skills and changes nothing else, and never replaces a skill that is not Builder without asking you.

Then open Claude Code and type `/builder`.

**Update** to this version, 1.5.5 (Mac or Linux):

```bash
curl -fsSL https://raw.githubusercontent.com/bmacbuilds/builder-skill/v1.5.5/install.sh | bash -s -- --update
```

On Windows, add ` -Update` to the end of the Windows install line.

**Another skill already uses `/builder`?** Install Builder as `/bmac-builder` instead:

```bash
curl -fsSL https://raw.githubusercontent.com/bmacbuilds/builder-skill/v1.5.5/install.sh | bash -s -- --name bmac-builder
```

On Windows, add ` -Name bmac-builder` to the end of the Windows install line.

**Remove it.** Nothing you made with it is ever touched.

```bash
curl -fsSL https://raw.githubusercontent.com/bmacbuilds/builder-skill/v1.5.5/uninstall.sh | bash
```

On Windows, run [uninstall.ps1](https://github.com/bmacbuilds/builder-skill/blob/v1.5.5/uninstall.ps1) the same way as the installer.

</details>

<details>
<summary><b>Copy the folder</b></summary>

```bash
git clone https://github.com/bmacbuilds/builder-skill.git
mkdir -p ~/.claude/skills && cp -R builder-skill/builder ~/.claude/skills/
```

To use it in one project only, copy the same folder into that project's `.claude/skills/` folder instead.

**Update:** copy it again from the newest release. **Remove:** delete the `builder` folder.

</details>

<details>
<summary><b>Keep it in the Claude app</b></summary>

Claude can't save a skill to your account by itself, so you add it once:

1. Download [builder.zip](https://github.com/bmacbuilds/builder-skill/releases/download/v1.5.5/builder.zip).
2. In Claude, open **Customize → Skills → Upload** and choose that file.

On a phone, you can instead start a new chat, paste that link, say "Download this and install it as a skill",
then tap Save. It does not update itself: to update it, do the same with the newest builder.zip. To remove it,
delete it in Claude's skill settings.

</details>

<details>
<summary><b>Keep it in ChatGPT</b></summary>

On a ChatGPT Business, Enterprise, Healthcare or Edu plan, ChatGPT takes the same builder.zip: open **Plugins**, the
**Skills** tab, then **Add → Upload from your computer**, and choose the file. ChatGPT checks it first; most skills
are ready right away. OpenAI does not offer skill uploads on Free, Plus or Pro yet ([OpenAI's page](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)): there,
paste this page's link into a new chat whenever you want Builder.

</details>

## The rules it follows

- Every agent it builds drafts, and a person approves before anything is sent, posted, paid or deleted.
- It never invents a fact about the business: what the brain does not say is missing, and the agent says so.
- It asks before it installs anything, and says what and where.
- You create every account and key. It never types a password or a card, and no agent it builds asks for one.

## What it runs, sends and fetches

- **Runs:** with code execution, your AI writes the agent's files, checks them with a small Python 3 helper that comes
  with the skill, and makes the ZIP. Without it, it gives you the files to put in a folder yourself.
- **Sends:** nothing to us. Builder has no server, no account, no analytics and no tracking. What you type goes only
  to the AI app you use, as it always does.
- **Fetches:** when you start it from the link, your AI app opens this repository's files on GitHub. The
  install script downloads the release from GitHub. The helper it runs makes no network requests.
- **The agents it builds** draft for a person's approval and never send, post, pay or delete on their own.

## Free and open source

Built by **[Brian MacDonald](https://github.com/bmacbuilds)**. [MIT license](https://github.com/bmacbuilds/builder-skill/blob/v1.5.5/LICENSE) · [Third-party notices](https://github.com/bmacbuilds/builder-skill/blob/v1.5.5/NOTICE)

Builder is free. Any usage limits or plan requirements are those of Claude. This project is not affiliated with
Anthropic; Claude is a trademark of its owner.

## More free skills

The same author's other free skills, each in its own repository.

- **[App Cloning](https://github.com/bmacbuilds/app-cloning-skill)**: Turns an idea, an app you like, or screenshots into a working, tested first version.
- **[Closer](https://github.com/bmacbuilds/closer-skill)**: Runs a small sales team: leads from public listings, cold email drafted for your yes, follow-ups, proposals and the forecast.
- **[Founder](https://github.com/bmacbuilds/founder-skill)**: Tests a business before you launch it: a board, simulated buyers, pricing, a CFO and a business plan with a verdict.
- **[Funder](https://github.com/bmacbuilds/funder-skill)**: Takes a startup from idea to a funded round: market size, the model, the plan and deck, and investors ranked by fit.
- **[Instagram](https://github.com/bmacbuilds/instagram-skill)**: Runs your Instagram with you: reels, captions, carousels, stories, your week, comments and DMs. It writes; you post.
- **[LinkedIn](https://github.com/bmacbuilds/linkedin-skill)**: Runs your LinkedIn with you: posts in your own voice, comments, replies, your profile, carousels and DMs.
- **[Owner](https://github.com/bmacbuilds/owner-skill)**: Helps run a small business: cash and payroll, bills, invoices, the month-end close, leads, contracts and hiring; nothing sent without your yes.
- **[Reel Editor](https://github.com/bmacbuilds/reel-editor-skill)**: Turns a video of yourself talking into a finished vertical reel, with captions in your own words.
- **[Trader](https://github.com/bmacbuilds/trader-skill)**: Trading research and hypothetical planning in Claude Code, with paper orders only, never live. Not investment advice.
- **[YouTube](https://github.com/bmacbuilds/youtube-skill)**: Runs your channel with you: scripts with a scored hook, the title and thumbnail, an edit list, Shorts and chapters.
