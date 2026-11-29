# Contributing with Entire

This repository uses [Entire](https://docs.entire.com/) to capture coding-agent sessions and link them to Git commits. A checkpoint can include the session prompt, transcript, tool calls, and changed files, so keep secrets and sensitive information out of agent conversations.

## One-time setup

1. Install the Entire CLI using the [installation instructions](https://docs.entire.com/installation).
2. From the repository root, enable the Codex integration:

   ```sh
   entire enable -y --agent codex
   ```

   This configures the repository to capture Codex sessions. Entire stores shared project settings under `.entire/` and personal overrides in `.entire/settings.local.json`.

3. To use Entire-hosted features such as repository mirrors or account activity, authenticate:

   ```sh
   entire login
   ```

   Login is not needed just to capture local sessions and checkpoints.

## Capture a session

1. Start Codex from the repository root and work on your changes.
2. Stage and commit the changes as usual:

   ```sh
   git add <files>
   git commit -m "Describe the change"
   ```

3. When Entire asks whether to link the commit to the active session, choose **Yes**. Choose **Always** if you want future agent-assisted commits linked automatically.
4. Confirm the checkpoint was created:

   ```sh
   entire checkpoint list
   ```

Check `entire checkpoint list --outgoing` to see whether checkpoints are still waiting to sync. By default, Entire syncs them with the configured Git remote when you push. Check that destination first: checkpoints can contain prompts and transcripts, and a public remote makes them public too. To review the session before sharing it, use `entire checkpoint explain <checkpoint-id>`.

For setup details and other supported agents, see the [Entire quickstart](https://docs.entire.com/quickstart) and [agent integrations](https://docs.entire.com/agents/overview).
