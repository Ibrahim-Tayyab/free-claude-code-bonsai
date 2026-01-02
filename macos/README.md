# Free Claude Code Setup With Bonsai AI - macOS Guide

![Claude Code macOS Setup](../images/macos_setup_banner.png)

**Date**: December 27, 2025  
**Author**: Ibrahim Memon (Code with I.T)

## 🧠 How to Use Claude Code for FREE using Bonsai CLI on macOS

This guide explains step-by-step how to use Claude Code for free using the Bonsai CLI — without any API key or paid subscription.

Bonsai provides access to frontier AI models (including Claude) in stealth mode, where model names are hidden to ensure unbiased evaluation.

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed on your Mac:

1.  **Node.js (v18 or higher recommended)**
    *   **Option 1 (Recommended - Homebrew)**: If you have Homebrew installed, simple run:
        ```zsh
        brew install node
        ```
    *   **Option 2 (Installer)**: Download the macOS Installer (.pkg) from the [official Node.js website](https://nodejs.org/).

2.  **npm** (Comes with Node.js)
3.  **Terminal**: Use the specific **Terminal** app, **iTerm2**, or **Warp**.

### Check versions
Open your terminal and run:

```zsh
node -v
npm -v
```

---

## 📦 Step 1: Install Bonsai CLI

Install the Bonsai CLI globally using npm. You might need to use `sudo` if you encounter permission errors, but it's often not required with Homebrew setups.

```zsh
npm install -g @bonsai-ai/cli
```
*If that fails with permission errors, try:* `sudo npm install -g @bonsai-ai/cli`

**Verify installation:**

```zsh
bonsai --version
```

---

## 🔐 Step 2: Login to Bonsai

Authenticate your terminal with your Bonsai account:

```zsh
bonsai login
```

**What happens?**
1.  Your default web browser (Safari/Chrome/Arc) will open.
2.  Log in or sign up for Bonsai.
3.  Your terminal session becomes authenticated.

---

## ▶️ Step 3: Start Claude Code (FREE)

Start Claude Code directly from your Mac terminal:

```zsh
bonsai start claude
```

**What this command does:**
*   Launches a Claude Code session.
*   Automatically assigns a frontier model.
*   Runs in stealth mode.
*   **No API key required**.

---

## 🚪 Step 4: Logout (Optional)

Logout from Bonsai anytime:

```zsh
bonsai logout
```

---

## ✅ Final Thoughts

Using Claude Code with Bonsai CLI is one of the best free methods to experience advanced AI models on macOS without paying for APIs.

**Highly recommended for:**
*   Students
*   Developers
*   YouTubers
*   Hackathon participants

---
**Happy Coding! 🚀🤖**

*Created by **Ibrahim Memon** for the [**Code with I.T**](https://www.youtube.com/@codewithi.t) channel.*
