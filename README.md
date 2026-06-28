# EndTask Custom CMD Command

A lightweight, automated installer that adds a modern, user-friendly `endtask` command to your Windows Command Prompt (CMD). It serves as a faster, more elegant alternative to the native `taskkill` command by utilizing PowerShell's flexible process management.

## ✨ Features

* **Auto-Elevating Installer:** Automatically triggers a Windows User Account Control (UAC) prompt for administrative privileges upon startup.
* **Global Access:** Installs to a dedicated system directory (`C:\CustomCommands`) and updates the system `PATH` automatically so you can use it from any terminal directory.
* **Fuzzy/Partial Matching:** No need to type exact executable names or process IDs. Typing `endtask chrome` will automatically find and close Google Chrome.
* **Wildcard Support:** Automatically wraps inputs in wildcards (`*process*`).
* **Clean Terminal Output:** Replaces harsh system error messages with graceful feedback if a process isn't found.

---

## 🚀 Installation

1. Copy the code from `installer.bat` into a file named **`installer.bat`** on your computer.
2. **Double-click** `installer.bat` to run it.
3. Click **Yes** when the Windows User Account Control (UAC) prompt appears.
4. Wait for the terminal to display `Installation Complete!` and press any key to close the window.

> ⚠️ **Important:** After installation, you must open a **brand new** Command Prompt window for the updated system variables to take effect.

---

## 🛠️ Usage

Open a new Command Prompt window and use the following syntax:

```cmd
endtask [process_name]
```

### Examples

* **Close Notepad:**
  ```cmd
  endtask notepad
  ```
* **Close Microsoft Edge (using partial name):**
  ```cmd
  endtask edge
  ```
* **Close Google Chrome:**
  ```cmd
  endtask chrome
  ```

---

## 📁 How It Works

1. **Privilege Check:** The installer verifies admin rights using `net session`. If missing, it creates a temporary VBScript to elevate itself safely.
2. **Directory Creation:** It creates a secure folder at `C:\CustomCommands`.
3. **Script Generation:** It writes a custom `endtask.bat` file into that folder. This file pipelines commands to PowerShell: `Get-Process -Name '*input*' | Stop-Process -Force`.
4. **Environment Configuration:** It uses `setx /M` to permanently register `C:\CustomCommands` into your machine's system environment variables.
