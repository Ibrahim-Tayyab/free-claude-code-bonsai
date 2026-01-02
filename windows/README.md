# Free Claude Code Setup With Bonsai AI - Windows Guide

![Claude Code Windows Setup](../images/windows_setup_banner.png)

**Date**: December 27, 2025  
**Author**: Ibrahim Memon (Code with I.T)

## 🧠 How to Use Claude Code for FREE using Bonsai CLI on Windows

This guide explains step-by-step how to use Claude Code for free using the Bonsai CLI — without any API key or paid subscription.

Bonsai provides access to frontier AI models (including Claude) in stealth mode, where model names are hidden to ensure unbiased evaluation.

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed on your Windows machine:

1.  **Node.js (v18 or higher recommended)**
    *   **Option 1 (Recommended)**: Download the Windows Installer (.msi) from the [official Node.js website](https://nodejs.org/).
    *   **Option 2 (Command Line)**: Open PowerShell as Administrator and run:
        ```powershell
        winget install OpenJS.NodeJS
        ```
2.  **npm** (This is installed automatically with Node.js)
3.  **Terminal**: You can use **Command Prompt (cmd)**, **PowerShell**, or **Windows Terminal**.

### Check your versions
Open your terminal (PowerShell or CMD) and run the following commands to verify installation:

```powershell
node -v
npm -v
```

---

## 📦 Step 1: Install Bonsai CLI

Install the Bonsai CLI globally using npm. This allows you to run the `bonsai` command from anywhere in your terminal.

```powershell
npm install -g @bonsai-ai/cli
```

**Verify installation:**

```powershell
bonsai --version
```

---

## 🔐 Step 2: Login to Bonsai

Authenticate your terminal with your Bonsai account.

```powershell
bonsai login
```

**What happens?**
1.  A browser window will open automatically.
2.  Log in with your email or sign up if you don't have an account.
3.  Once successful, your terminal receives an authentication token and logs you in.

---

## ▶️ Step 3: Start Claude Code (FREE)

Now you can start a coding session with Claude (via Bonsai).

```powershell
bonsai start claude
```

**What this command does:**
*   Launches a Claude Code session directly in your terminal.
*   Automatically assigns a frontier model to assist you.
*   Runs in **stealth mode** (the specific model version name might be hidden).
*   **No API key required** - it's completely free to use via Bonsai.

---

## 🚪 Step 4: Logout (Optional)

If you need to switch accounts or secure your terminal, you can logout anytime:

```powershell
bonsai logout
```

---

## ✅ Final Thoughts

Using Claude Code with Bonsai CLI is one of the best free methods to experience advanced AI models on Windows without paying for expensive API subscriptions.

**Highly recommended for:**
*   Students learning to code
*   Developers needing quick assistance
*   YouTubers creating content
*   Hackathon participants

---
**Happy Coding! 🚀🤖**

*Created by **Ibrahim Memon** for the [**Code with I.T**](https://www.youtube.com/@codewithi.t) channel.*
