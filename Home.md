# Obsidian Vault Git Watcher

A small native macOS menu bar app that watches your Obsidian vaults (or any git
repositories) and reminds you to commit and push once you've stopped editing.

![Settings, Vaults tab: four vaults with their live status and the selected vault's settings](https://github.com/roypadina/ObsidianVaultGitWatcher/raw/main/docs/screenshots/vaults.png)

## In short

- Waits until a vault has been quiet for a while (default 1 hour), then shows a reminder
  with the changed files: **Commit**, **Snooze** or **Skip**.
- Dismissed? The next reminder comes at your daily reminder time (default 10:00).
- Commit & push in one click; a failed push is reported and shown until it's fixed.
- Any number of vaults, each with its own schedule and git settings, in a native Settings
  window. Changes apply immediately.

## Get started

```bash
brew install --cask roypadina/tap/obsidian-vault-git-watcher
```

Open the app, click **+** in Settings and choose your vault folder (a git repository with
a remote). Details: [Installation](Installation) · [Usage](Usage) · [Settings](Settings).

## Support

Obsidian Vault Git Watcher is free and open source. If it keeps your notes safely pushed,
a coffee on Ko-fi keeps the next tool coming — optional and always appreciated.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)
