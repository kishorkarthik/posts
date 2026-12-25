---
title: "Setting Up My Machine"
slug: "setting-up-my-machine"
date: "2026-12-02"
description: "Windows 11 + Ubuntu on WSL2 + VS Code. Windows handles the desktop. Ubuntu is where I do most of my development."
tags:
  - AI
  - Gemma 4 
  - WSL2
  - Windows
  - Linux
---

Back in October, I attended a term-break workshop, "Ollama for Beginners: Running Open-Source LLMs Locally," by Dr. Anamika Chhabra. I'd already been running [Gemma 4 E2B](https://ollama.com/library/gemma4) locally, but wasn't sure my laptop was really up to it.

At least 200 students from across India joined on Google Meet. We began by installing [Ollama](https://ollama.com/) from the terminal, and when the instructor asked who was on Linux, roughly two-thirds were. So was the instructor.

I knew many workstations run Linux, and that macOS has a similar terminal. My [laptop](https://www.amazon.in/HP-i5-13420H-Windows-Office24-fa2196TX/dp/B0G2R8YYXZ/) had come with Windows 11 Home. It felt like a good time to rethink my setup.

## Windows Subsystem for Linux

WSL gave me Linux without dual booting or managing a virtual machine myself. One command in PowerShell installs it:

```bash
wsl --install
```

With WSL2, I got Ubuntu with its own filesystem, a real Linux kernel, and a Bash shell with tools like `grep`, `sed` and `awk`. My projects now live in `~/projects`, apart from a few Windows-native ones, and Windows files are still reachable under `/mnt/c/Users/<UserName>/`.

The [WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) lets VS Code use all of this as a full development environment, which is pretty fun.

## Development Tools

WSL2 can run Windows executables, but I prefer to install my development tools natively inside Ubuntu:

```bash
# Essential utilities and version control
sudo apt update
sudo apt install -y curl tree git gh

# Python package and project manager
curl -LsSf https://astral.sh/uv/install.sh | sh

# Node.js version manager
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc

# Node.js
nvm install 26.13.1
```

## Claude Code, Codex and Ollama

[Gemma 4 E4B](https://ollama.com/library/gemma4) is now my daily driver for local inference. My context length defaulted to 4K, where tool calling failed, so I'm experimenting with 64K. You can change it in Ollama's settings from the system tray.

Ollama runs on Windows, at [localhost:11434](http://localhost:11434/). With mirrored networking, WSL2 should reach it at the same address, but mine couldn't:

```bash
curl http://localhost:11434/api/tags
# curl: (7) Failed to connect to localhost port 11434 after 1 ms: Could not connect to server
```

Using the Windows host IP worked, so I pointed Claude Code and Codex there:

```bash
export ANTHROPIC_BASE_URL="http://172.24.160.1:11434"
export CODEX_OSS_BASE_URL="http://172.24.160.1:11434/v1"
```

Exports only last for the current shell session, so I saved these in `ollama.sh` and sourced it from `.bashrc`.

## Putting It Together

Getting Windows and WSL2 to cooperate took some trial and error, and I didn't want to solve the same problems twice. My setup guides, dotfiles and scripts now live in [kishorkarthik/machine-setup](https://github.com/kishorkarthik/machine-setup/), so I know exactly where to look.
