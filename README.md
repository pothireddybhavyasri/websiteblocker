<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Website Blocker — Python Tkinter System Hosts File Focus Utility." width="100%">
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-Tkinter-007BA7?style=flat-square&labelColor=050505&logo=python&logoColor=F8FAFC">
  <img alt="OS" src="https://img.shields.io/badge/Cross-Platform-Windows%20%2F%20Unix-00A6D6?style=flat-square&labelColor=050505">
  <img alt="Branch" src="https://img.shields.io/badge/Source-pythoncode%20branch-8B5CF6?style=flat-square&labelColor=050505">
</p>

<h3 align="center">A cross-platform Python Tkinter productivity tool that blocks and unblocks distracting websites by managing system `hosts` file entries.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-cross-platform-hosts-control">Cross-Platform Hosts Control</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Staying focused during study or coding blocks is difficult when distracting websites are one browser tab away, and browser-only extensions are easy to disable or bypass across browsers.

Operating at the OS `hosts` file level enforces blocking across the entire system cleanly:

**How can a lightweight desktop app block and unblock multiple domains safely across Windows and Unix?**

---

## ◆ The solution

Website Blocker (`window.py`) provides a clean Tkinter interface for editing system `hosts` mappings safely:

- Automatic OS detection selecting `C:\Windows\System32\drivers\etc\hosts` on Windows (`os.name == 'nt'`) or `/etc/hosts` on Linux/macOS
- Comma-separated batch input supporting multiple websites in one click
- Duplicate-entry check before appending `127.0.0.1 <domain>` and `127.0.0.1 www.<domain>`
- Clean `Unblock` routine filtering out matching domain lines and truncating the file safely
- Explicit `PermissionError` guard alerting users via `messagebox.showerror` when elevated privileges are required

```text
Enter Comma-Separated Domains
       ↓
Resolve OS Hosts File Path
       ↓
Block -> Append 127.0.0.1 Redirects
       ↓
Unblock -> Filter Lines & Truncate
       ↓
Handle PermissionError Safely
       ↺
```

Implemented in `window.py` (alongside `pythonprojectppt.pptx`) on the `pythoncode` branch.

---

## ◆ How it works

<p align="center">
  <b>Enter Sites → Detect OS → Check Duplicates → Block / Unblock → Stay Focused</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Batch Domain Entry**

Parses comma-separated site names from the Tkinter `Text` box (`en1`).

</td>
<td width="33%" valign="top">

**Cross-Platform Path**

Automatically resolves Windows vs Unix `hosts` locations using `os.name`.

</td>
<td width="33%" valign="top">

**Dual Host Mapping**

Blocks both bare domains (`site.com`) and `www.` variants via `127.0.0.1`.

</td>
</tr>
<tr>
<td valign="top">

**Clean Unblocking**

Rewrites `hosts` without matching entries and truncates trailing bytes cleanly.

</td>
<td valign="top">

**Admin Privilege Guard**

Catches `PermissionError` and prompts the user to run with elevated permissions.

</td>
<td valign="top">

**Zero External Packages**

Runs purely on standard Python `os` and `tkinter`.

</td>
</tr>
</table>

---

## ◆ Cross-Platform Hosts Control

`window.py` combines a dark `#515151` `400x260` Tkinter window with safe file-rewrite mechanics:

- `block()` avoids duplicate entries by scanning existing `hosts` content before appending.
- `unblock()` seeks to `0`, preserves unrelated lines, and calls `host_file.truncate()`.

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/hosts-controller.svg" alt="Cross-Platform Hosts Engine" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/permission-ui.svg" alt="Block / Unblock Controls" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Website Blocker Workflow" width="100%">
</p>

Running as Administrator (Windows) or `sudo` (Linux/macOS) enables immediate system-wide blocking and clean restoration.

---

## ◆ Why Website Blocker

OS-level hosts redirection blocks distractions across every browser and app simultaneously without relying on browser extensions.

**One simple GUI. Batch domain control. Clean hosts restoration.**

---

## ◆ Product

### Tkinter Interface (`window.py`)

Dark `400x260` window with comma-separated domain input and `Block`/`Unblock` buttons.

### Hosts File Handlers (`block`, `unblock`)

Duplicate-safe append and truncate-safe removal with `PermissionError` dialog.

### Project Presentation (`pythonprojectppt.pptx`)

Slide deck summarizing project motivation and workflow on `pythoncode`.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Language | Python 3 |
| GUI Toolkit | Tkinter (`tk.Tk`, `Label`, `Text`, `Button`, `messagebox`) |
| System API | Python `os` module + OS `hosts` file (`127.0.0.1`) |
| Source Branch | `pythoncode` (`window.py`, `pythonprojectppt.pptx`) |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Website Blocker System Architecture" width="100%">
</p>

- Source code (`window.py`) and `pythonprojectppt.pptx` reside on the `pythoncode` branch.

---

## ◆ Local Setup & Usage

Checkout the `pythoncode` branch and launch with elevated/administrator permissions when modifying `hosts`:

```bash
git clone https://github.com/pothireddybhavyasri/websiteblocker.git
cd websiteblocker
git checkout pythoncode
# Run as Administrator on Windows or with sudo on Linux/macOS
python window.py
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/websiteblocker**](https://github.com/pothireddybhavyasri/websiteblocker)

---

## ◆ Built with purpose

> **Deep focus is easier when distractions are blocked consistently at the system level in one click.**

**Batch domains. Local hosts control. Distraction-free work.**
