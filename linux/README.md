# Free Claude Code Setup With Bonsai AI - Linux Guide

![Claude Code Linux Setup](../images/linux_setup_banner.png)

**Date**: December 27, 2025  
**Author**: Ibrahim Memon (Code with I.T)

## 🧠 How to Use Claude Code for FREE using Bonsai CLI on Linux

This guide explains step-by-step how to use Claude Code for free using the Bonsai CLI — without any API key or paid subscription.

Bonsai provides access to frontier AI models (including Claude) in stealth mode, where model names are hidden to ensure unbiased evaluation.

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed on your Linux machine (Ubuntu, Debian, Fedora, Arch, etc.):

1.  **Node.js (v18 or higher recommended)**
    *   **Ubuntu/Debian**:
        ```bash
        sudo apt update
        sudo apt install nodejs npm
        ```
    *   **Fedora**:
        ```bash
        sudo dnf install nodejs npm
        ```
    *   **Arch Linux**:
        ```bash
        sudo pacman -S nodejs npm
        ```
    *   *Alternative (Recommended for all distros)*: Use **nvm** (Node Version Manager) to install the latest version easily.

2.  **Any Terminal**: Bash, Zsh, Fish, etc.

### Check versions
Open your terminal and run the following commands to verify installation:

```bash
node -v
npm -v
```

---

## 📦 Step 1: Install Bonsai CLI

Install the Bonsai CLI globally using npm. You might need `sudo` depending on how your Node.js is configured.

```bash
sudo npm install -g @bonsai-ai/cli
```
*(If you are using nvm, you do not need `sudo`)*

**Verify installation:**

```bash
bonsai --version
```

---

## 🔐 Step 2: Login to Bonsai

Authenticate your terminal with your Bonsai account:

```bash
bonsai login
```

**What happens?**
1.  A browser window opens (if you are on a desktop environment).
2.  If you are on a headless server, follow the instructions in the terminal to authenticate via a URL.
3.  Log in or sign up.
4.  Your terminal gets authenticated automatically.

---

## ▶️ Step 3: Start Claude Code (FREE)

Start Claude Code using Bonsai:

```bash
bonsai start claude
```

**What this command does:**
*   Launches a Claude Code session.
*   Automatically assigns a frontier model.
*   Runs in stealth mode (model name hidden).
*   **No API key required**.

---

## 🚪 Step 4: Logout (Optional)

Logout from Bonsai anytime:

```bash
bonsai logout
```

---

## ✅ Final Thoughts

Using Claude Code with Bonsai CLI is one of the best free methods to experience advanced AI models on Linux without paying for APIs.

**Highly recommended for:**
*   Students
*   Developers & Sysadmins
*   YouTubers
*   Hackathon participants

---
**Happy Coding! 🚀🤖**

*Created by **Ibrahim Memon** for the [**Code with I.T**](https://www.youtube.com/@codewithi.t) channel.*
