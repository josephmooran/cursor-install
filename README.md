# Cursor Setup on macOS

A step-by-step guide documenting how to install Cursor, configure the classic editor layout, install extensions, and clone a project repository on macOS.

---

## Overview

This repository captures the full setup workflow used to get Cursor running in a familiar VS Code–style environment, with the extensions and project access needed to start development.

| Section | What it covers |
| --- | --- |
| [Tools Installed](#tools-installed) | Apps and extensions added during setup |
| [Setup Steps](#setup-steps) | Ordered checklist from install to repo clone |
| [Issues & Fixes](#issues--fixes) | Problems encountered and how they were resolved |

---

## Tools Installed

| Tool | Purpose |
| --- | --- |
| **Cursor** | AI-powered code editor (VS Code–based) |
| **Claude extension** | Claude AI integration inside the editor |
| **Codex extension** | OpenAI Codex integration inside the editor |
| **Git** | Clone and manage repositories (built into macOS / Xcode CLI tools) |

---

## Setup Steps

### 1. Install Cursor on macOS

1. Download Cursor from the [official website](https://cursor.com).
2. Open the installer and drag **Cursor** into **Applications**.
3. Launch Cursor from Applications.

> **Note:** On first launch, Cursor may open in **Agent View** instead of the classic editor. See [Issues & Fixes](#issues--fixes) below.

---

### 2. Switch to the Classic Editor Layout

Cursor defaults to a newer **Agent View** that does not show the standard Extensions panel or Activity Bar. To switch back to the familiar VS Code layout:

1. Look at the **top-right corner** of the Cursor window.
2. Click **Editor Window** ↗.
3. The UI instantly switches to the classic VS Code–style editor layout.

---

### 3. Open the Extensions Panel

Once in the classic Editor Window:

1. Press **`Cmd + Shift + X`**
2. The standard **Extensions** panel and **Activity Bar** appear on the left.

---

### 4. Install Extensions

From the Extensions panel, search for and install:

- **Claude** — Claude AI assistant for the editor
- **Codex** — OpenAI Codex assistant for the editor

Wait for each extension to finish installing before moving on.

---

### 5. Clone a Repository

1. Open the **Command Palette**: **`Cmd + Shift + P`**
2. Type **`Git: Clone`** and select it.
3. Paste the repository URL when prompted.
4. Choose (or create) a local folder to store the project.
5. When prompted, **open the cloned repository** in Cursor.

---

### 6. Document and Share

After setup is complete:

1. Record all steps, tools, and fixes (e.g. in Notion or similar).
2. Use that content to generate or update project documentation.
3. Commit and push changes to GitHub so the setup is versioned and shareable.

---

## Issues & Fixes

### Problem: Cursor opens in Agent View (no Extensions panel)

**Symptoms**

- After installing Cursor on macOS, the window shows **Agent View** instead of the standard editor.
- The **Extensions** panel and **Activity Bar** are missing.
- Extensions cannot be installed from this view.

**Solution**

1. Click **Editor Window** ↗ in the **top-right corner** of the screen.
2. Confirm the layout switches to the classic VS Code–style editor.
3. Press **`Cmd + Shift + X`** to open Extensions and continue setup.

**Context:** This fix was identified with guidance from Gemini; switching to Editor Window is the reliable way to access the full VS Code–compatible UI.

---

## Quick Reference

| Action | Shortcut |
| --- | --- |
| Open Extensions | `Cmd + Shift + X` |
| Open Command Palette | `Cmd + Shift + P` |
| Clone a repo | Command Palette → `Git: Clone` |
| Switch to classic editor | Top-right → **Editor Window** ↗ |

---

## Repository

This documentation lives in:

**https://github.com/josephmooran/cursor-install**

---

## Summary Checklist

- [x] Installed Cursor on macOS
- [x] Switched from Agent View to classic Editor Window
- [x] Opened Extensions panel (`Cmd + Shift + X`)
- [x] Installed Claude extension
- [x] Installed Codex extension
- [x] Cloned a repository via Command Palette (`Git: Clone`)
- [x] Opened the repo in the chosen local folder
- [x] Documented the process and committed to GitHub
