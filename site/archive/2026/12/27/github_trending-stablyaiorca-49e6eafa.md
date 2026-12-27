---
title: "stablyai/orca"
source: GitHub Trending
url: https://github.com/stablyai/orca
date: 2026-12-27
published_at: 2026-12-27T08:06:21.550536+00:00
tag: 工具开源
item_id: 49e6eafa72c1459e
---
# ![Orca](https://github.com/stablyai/orca/raw/main/resources/build/icon.png) Orca


  

  

  

  

  



[中文](https://github.com/stablyai/orca/blob/main/docs/readme/README.zh-CN.md) · [日本語](https://github.com/stablyai/orca/blob/main/docs/readme/README.ja.md) · [한국어](https://github.com/stablyai/orca/blob/main/docs/readme/README.ko.md) · [Español](https://github.com/stablyai/orca/blob/main/docs/readme/README.es.md) · [Français](https://github.com/stablyai/orca/blob/main/docs/readme/README.fr.md) · [Português](https://github.com/stablyai/orca/blob/main/docs/readme/README.pt.md) · [Türkçe](https://github.com/stablyai/orca/blob/main/docs/readme/README.tr.md) · [Русский](https://github.com/stablyai/orca/blob/main/docs/readme/README.ru.md) · [Українська](https://github.com/stablyai/orca/blob/main/docs/readme/README.uk.md)

Open source. Bring your own everything: your Claude Code or Codex, your local or remote machines, your tools. Ask from Slack or your phone. When it needs you, it's one tab away.

![Orca desktop app with bots, an agent chat, a diff and its changed files, and the Orca mobile app in front showing the same fix in a bot chat](https://github.com/stablyai/orca/raw/main/docs/assets/readme-hero.jpg)


| Ask a bot in Slack, Linear, or GitHub to fix a bug, and come back to a tested pull request. It runs on your own Claude Code or Codex. Open its work in Orca to review it or step in. [Overview](https://orca.dev/bots) · [Security](https://orca.dev/docs/bots/security) · [Docs →](https://orca.dev/docs/bots) | ![A bot in Orca that fixed a checkout bug with two workers, linked the pull request, and is waiting on a question under Needs you](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/bots.poster.jpg)  | 
| Run any agent in Chat UI or as the raw CLI, and move a conversation between the two without losing context. [Docs →](https://orca.dev/docs/agents/native-chat) | ![The same agent conversation in Chat UI and in the terminal, side by side](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/chat-or-terminal.poster.jpg)  | 
| Hand a big task to one agent. It splits the work, starts worker agents in their own workspaces, and brings their results back to you. [Docs →](https://orca.dev/docs/cli/orchestration) | ![A coordinator agent splitting a task between two worker agents and reporting their results](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/orchestration.poster.jpg)  | 
| Pair a Remote Orca Server, work on any SSH host, or give a worktree its own cloud VM. Your agents keep running when your laptop sleeps. [Docs →](https://orca.dev/docs/ways-to-run) | ![Choosing which machine a new worktree runs on, from this computer to an SSH host or a per-workspace environment](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/remote.poster.jpg)  | 
| Pair Orca with the mobile app to get pinged when an agent needs you, reply in chat, and keep work moving on any of your machines when you are away from your desk. [iOS App Store](https://apps.apple.com/us/app/orca-ide/id6766130217) · [Google Play](https://play.google.com/store/apps/details?id=dev.orca.app) · [Android APK 0.0.85](https://github.com/stablyai/orca/releases/download/android-v0.0.85/app-release.apk) · [Docs →](https://orca.dev/docs/mobile) | ![The Orca mobile app getting a notification that Claude needs input, opening the session, and replying so the agent opens the PR](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/mobile-companion.poster.jpg)  | 
| Review diffs, leave notes on exact changed lines, and send focused feedback back to an agent. [Docs →](https://orca.dev/docs/review/annotate-ai-diff) | ![A note on a changed diff line sent back to the agent](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/annotate-ai-diffs.poster.jpg)  | 
| Draft commit messages and pull requests from the diff, then send failing checks or PR review comments back to an agent to fix. [Docs →](https://orca.dev/docs/review/commit-push) | ![Drafting a commit and pull request, then sending a review comment back to the agent](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/git-integration.poster.jpg)  | 
| Quickly split tasks into isolated environments, so multiple agents can work side by side without interfering with each other. [Docs →](https://orca.dev/docs/model/worktrees) | ![Creating a new worktree with its own agent next to other running worktrees](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/parallel-worktrees.poster.jpg)  | 
| Click any element in Orca's browser to copy its HTML, styles, and selector, then paste it into your agent's chat. [Docs →](https://orca.dev/docs/browser/design-mode) | ![Picking a button in Orca's browser and sending it to the agent's chat](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/design-mode.poster.jpg)  | 
| See your GitHub, Linear and Jira tasks in one place, and start a workspace for each when you're ready to build. [Linear docs →](https://orca.dev/docs/review/linear) · [Jira docs →](https://orca.dev/docs/review/jira) | ![GitHub and Linear issues in Orca, with a workspace started from a Linear issue](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/github-linear-tasks.poster.jpg)  | 
| Anything you can do in Orca, your agents can do too: create worktrees, start workers, drive the browser and desktop apps, and schedule automations, all from the command line. [Docs →](https://orca.dev/docs/cli/overview) | ![An agent running orca worktree create to start a worker in a new worktree](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/orca-cli.poster.jpg)  | 
| Themes, editors, languages, and panels from the community, installed in a click. [Browse plugins →](https://orca.dev/plugins) | ![Installing the Orca Midnight theme from the plugin catalog](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/plugins.poster.jpg)  | 
| Put agents, terminals, browsers, and diffs side by side in split panes shaped to the task. [Docs →](https://orca.dev/docs/model/tabs-panes-splits) | ![Dragging tabs into split panes with an agent, browser, terminal, and diff](https://github.com/stablyai/orca/raw/main/docs/assets/readme-features/split-anything.poster.jpg)  | 

**Also in the box:**

- **[Bot Schedules & Triggers](https://orca.dev/docs/bots#put-it-on-a-schedule)**: run a bot every weekday at 9, or when a pull request opens, a check fails, or a webhook fires.
- **[Bot Memory in Markdown](https://orca.dev/docs/bots/security#what-you-can-review)**: a bot's soul and memory are plain Markdown files (`SOUL.md`, `MEMORY.md`) you can read and edit.
- **[Drag Files to Agents](https://orca.dev/docs/editing/file-explorer)**: drag files from the explorer, or images from your desktop, straight into an agent's prompt.
- **[Jump Anywhere](https://orca.dev/docs/model/quick-open)**: one shortcut jumps to any workspace or tab across every repo and host.
- **[Rich Previews](https://orca.dev/docs/editing/viewers)**: open images, PDFs, and Markdown right in the workspace, next to the agent that made them.
- **[Mobile Emulator](https://orca.dev/docs/cli/overview#mobile-emulator)**: run an iOS Simulator or Android emulator beside your agent, and let it tap, type, and check its own work.
- **[Dictation](https://orca.dev/docs/settings#voice)**: press a shortcut and talk. Orca types what you say into the agent's prompt or terminal.
- **[Usage & Accounts](https://orca.dev/docs/agents/usage-tracking)**: see how much of your agent limits you've used and when they reset, and switch accounts without logging out.
- **[Automations](https://orca.dev/docs/cli/automations)**: schedule prompts to run on any repo: nightly dependency bumps, weekly triage, flaky-test sweeps.
- **[Computer Use](https://orca.dev/docs/cli/computer-use)**: when there's no CLI or API, agents can see and drive desktop apps and external browsers.
- **And many, many more**: we ship daily, so this list is perpetually behind. The [changelog](https://github.com/stablyai/orca/releases) is the real feature list.

Works with **any CLI agent** — if it runs in a terminal, it runs in Orca.

 `Claude Code Codex Grok Cursor GitHub Copilot`
![Muse logo](https://github.com/stablyai/orca/raw/main/src/shared/agent-icons/muse.png)

 `Muse`
![DeepSeek Harness logo](https://github.com/stablyai/orca/raw/main/src/shared/agent-icons/dsh.png)

 `DeepSeek Harness`
![ZCode logo](https://github.com/stablyai/orca/raw/main/src/shared/agent-icons/zcode.png)

 `ZCode OpenCode MiMo Code`
![MiniMax Code logo](https://github.com/stablyai/orca/raw/main/src/shared/agent-icons/minimax-code.png)

 `MiniMax Code Amp`
![OpenClaude logo](https://github.com/stablyai/orca/raw/main/resources/openclaude-logo.png)

 `OpenClaude Antigravity Pi oh-my-pi Hermes Agent Devin Goose Auggie Autohand Code Charm Cline CodeBuddy Codebuff`
![Freebuff logo](https://github.com/stablyai/orca/raw/main/src/shared/agent-icons/freebuff.png)

 `Freebuff Command Code Continue Droid Kilocode Kimi Kiro Mistral Vibe`
![Qoder logo](https://github.com/stablyai/orca/raw/main/src/shared/agent-icons/qoder.png)

 `Qoder Qwen Code Rovo Dev+ any CLI agent`

- **[Download from orca.dev](https://orca.dev/download)**
- Or grab a build directly: [macOS Apple Silicon](https://github.com/stablyai/orca/releases/latest/download/orca-macos-arm64.dmg) · [macOS Intel](https://github.com/stablyai/orca/releases/latest/download/orca-macos-x64.dmg) · [Windows (.exe)](https://github.com/stablyai/orca/releases/latest/download/orca-windows-setup.exe) · [Linux AppImage](https://github.com/stablyai/orca/releases/latest/download/orca-linux.AppImage) · [All builds](https://github.com/stablyai/orca/releases/latest)

*Or via a package manager:*

```
# macOS (Homebrew)
# Always use the full name; bare `orca` is an unrelated Plotly cask.
brew install --cask stablyai/orca/orca
# Upgrade an existing install
brew upgrade --cask stablyai/orca/orca
# Release candidates (conflicts with the stable cask; uninstall it first)
brew install --cask stablyai/orca/orca@rc
# Arch Linux (AUR) — or stably-orca-git to build from source
yay -S stably-orca-bin
```
Pair with your desktop app to monitor and steer your agents from your phone.

- **iOS:** [Download on the App Store](https://apps.apple.com/us/app/orca-ide/id6766130217)
- **Android:** [Google Play](https://play.google.com/store/apps/details?id=dev.orca.app) · [Download APK 0.0.85](https://github.com/stablyai/orca/releases/download/android-v0.0.85/app-release.apk) · [Install guide](https://orca.dev/docs/android-apk)

- **Discord:** Join the community on **[Discord](https://discord.gg/fzjDKHxv8Q)**.
- **Twitter / X:** Follow **[@orca\_build](https://x.com/orca_build)** for updates and announcements.
- **WeChat:** [Join the Orca community on WeChat](https://orca.dev/wechat). If the group is full, check back in 24 hours.
- **Feedback & Ideas:** We ship fast. Missing something? [Request a new feature](https://github.com/stablyai/orca/issues).
- **Privacy:** See the [privacy & telemetry docs](https://orca.dev/docs/telemetry) for what anonymous usage data Orca collects and how to opt out.
- **Show Support:** [Star](https://github.com/stablyai/orca) this repo to follow along with our daily ships.

Want to contribute or run locally? See our [CONTRIBUTING.md](https://github.com/stablyai/orca/blob/main/.github/CONTRIBUTING.md) guide, and [ARCHITECTURE.md](https://github.com/stablyai/orca/blob/main/docs/ARCHITECTURE.md) for a map of the code.

![GitHub star history chart for stablyai/orca](https://github.com/stablyai/orca/raw/main/docs/assets/star-history.png)


Windows code signing sponsored/provided by [SignPath.io](https://signpath.io), certificate by [SignPath Foundation](https://signpath.org).

Orca is free and open source under the [MIT License](https://github.com/stablyai/orca/blob/main/LICENSE).
