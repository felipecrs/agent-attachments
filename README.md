# Agent attachments

Where my AI agents (Claude Code, Codex, etc.) upload screenshots and videos for GitHub issues and pull requests.

The GitHub API and MCP server can't upload files. `gh` can with `--attach`, but only to repositories you can push to, which leaves out pull requests from forks ([cli/cli#14302](https://github.com/cli/cli/issues/14302)). So agents attach the files to an issue here, where you can always push, and use the `user-attachments` URLs GitHub gives back anywhere else.

## Setup

You need [`gh`](https://cli.github.com) 2.99 or later, logged in.

1. Fork this repository and turn on issues, which forks have off:

   ```sh
   gh repo fork felipecrs/agent-attachments --clone=false
   gh repo edit "$(gh api user --jq .login)/agent-attachments" --enable-issues
   ```

2. Open the issue that holds the uploads. In a fresh fork it's issue 1:

   ```sh
   gh issue create -R "$(gh api user --jq .login)/agent-attachments" --title Uploads --body "Uploads used in other repositories. Don't close this issue or delete its comments."
   ```

3. Add the [instructions for your agent](#instructions-for-your-agent) to your agent's global instructions.

Your fork is public, so everything uploaded to it is too. The instructions keep agents from using it for private repositories.

## Instructions for your agent

Append this to the global instructions file of each agent you use: `~/.claude/CLAUDE.md` for Claude Code, `~/.codex/AGENTS.md` for Codex. Create the file if it doesn't exist.

````markdown
## Images and videos in GitHub issues and pull requests

- Upload images and videos with `gh --attach` on `gh issue create|edit|comment` or `gh pr create|edit|comment`. The GitHub API and MCP server can't upload files. Alt text goes after `#`: `--attach './after.png#After the change'`.
- `--attach` needs push access. When I can push to the target repository (`gh api repos/OWNER/REPO --jq .permissions.push`), attach there directly.
- When I can't and the target is public, upload to issue 1 of my public `agent-attachments` repository instead:

  ```sh
  repo="$(gh api user --jq .login)/agent-attachments"
  url=$(gh issue comment 1 -R "$repo" --attach './before.png#Before' --attach './after.png#After')
  gh api "repos/$repo/issues/comments/${url##*-}" --jq .body
  ```

  It prints one `![alt](https://github.com/user-attachments/assets/<id>)` line per file, ready for the target's body or comments.
- Don't give the upload comment a body that names or links the target: a link puts a "mentioned this" event on it.
- When the target is private and I can't push to it, ask me first: everything in the `agent-attachments` repository is public.
- Never delete the `agent-attachments` repository, its issue 1 or its comments: other repositories show files from them.
````
