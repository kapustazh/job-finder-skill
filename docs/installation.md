# Install Agent Skills across clients

[English README](../README.md) · [Русский README](../README.ru.md) · [Deutsche README](../README.de.md)

Use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js 22.20 or
newer. It can install a repository's skills for one or more
[supported clients](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

## Install from any skill repository

Replace `OWNER/REPO` with the GitHub repository and run the command. The installer
lets you select skills and clients.

```sh
npx skills add OWNER/REPO
```

To see what's available or explicitly select skills, use these forms.

```sh
npx skills add OWNER/REPO --list
npx skills add OWNER/REPO --skill SKILL_NAME
npx skills add OWNER/REPO --skill FIRST_SKILL --skill SECOND_SKILL -a claude-code cursor
```

Run the command from the project where you need the skill. Add `-g` for availability
across your projects. For a private repository, use an account with repository
access and local Git, GitHub CLI or SSH authentication.
[Supported source formats](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#source-formats)

## Install from files you already have

With the same CLI, pass the path to a local skill folder.

```sh
npx skills add ./skills/job-finder-skill
```

For manual installation, place the whole skill folder in the
[skills directory for your client](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).
Keep `SKILL.md`, `references/` and `assets/` together. For a manual update, replace
the existing skill folder at the same location. Keep your personal profile and
application files in your separate private storage.

Open the skill by name in your client. Reload the client if the skill list
doesn't refresh. Search, document export, mail and tracking use the capabilities
available in that client. [Connections and storage](connections.md)
