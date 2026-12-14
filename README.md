<div align="center">
  <img src="./assets/icon.svg" alt="Cornera Logo" width="64" height="64" />
  <h1>Cornera</h1>
  <p>Hot Corners &amp; Hardware Shortcuts for Windows 10/11 (64-bit)</p>
  <p><a href="https://cornera.vercel.app/">https://cornera.vercel.app/</a></p>
</div>

---

## Download

- **[Download Cornera-Windows-x64.zip](./downloads/Cornera-Windows-x64.zip)** (`5.01 MB` — contains `Cornera.exe`, `11.45 MB` uncompressed)
- **[SHA256SUMS.txt](./downloads/SHA256SUMS.txt)**

---

## Installation Guide

1. **Download the ZIP Archive:** Save `Cornera-Windows-x64.zip` to your `Downloads` folder.
2. **Extract `Cornera.exe`:** Right-click `Cornera-Windows-x64.zip`, choose **Extract All...**, and click **Extract**.
3. **Run `Cornera.exe` (Windows SmartScreen):** Double-click `Cornera.exe`. Because Cornera is an independent unsigned executable, Windows Defender SmartScreen may show *"Windows protected your PC"*. Click **More info** → **Run anyway**.
4. **Automatic Installation & First Launch:** Cornera installs itself to `%LOCALAPPDATA%\Cornera\Cornera.exe`, registers Windows Startup (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`), runs quietly in the System Tray, and opens the local Control Panel at `http://127.0.0.1:444`.
5. **Open Settings Anytime:** Click the Cornera icon in the Windows System Tray and press **Open Dashboard**. All settings are saved automatically in SQLite (`%LOCALAPPDATA%\Cornera\cornera.db`).

---

## How to Verify the SHA-256 Checksum

**Official Published SHA-256 Hash (`Cornera-Windows-x64.zip`):**

```text
17A5F36B19BB0BBA406ADB2331D7234677993CD4BDAF9D79619F9686F25DA4B9
```

1. Open the folder containing `Cornera-Windows-x64.zip` (usually `Downloads`), click the address bar, type `powershell`, and press **Enter**.
2. Run:
   ```powershell
   Get-FileHash .\Cornera-Windows-x64.zip -Algorithm SHA256
   ```
   *(Command Prompt alternative: `certutil -hashfile Cornera-Windows-x64.zip SHA256`)*
3. Compare the **Hash** printed in PowerShell against the official SHA-256 hash above (case-insensitive).
4. **Exact match:** The file is 100% genuine and intact. **Mismatch:** Delete the file and download it again.

---

## Uninstall Cornera

1. Open **Task Manager** (`Ctrl+Shift+Esc`), select **Cornera**, and click **End task** (or run `Stop-Process -Name "Cornera" -Force` in PowerShell).
2. Open **Task Manager → Startup apps**, find **Cornera**, and set it to **Disabled**.
3. Press `Win+R`, enter `%LOCALAPPDATA%`, press **Enter**, and delete the **`Cornera`** folder.

---

Crafted by **[Mohammad Shuaib](https://mohammad-shuaib.vercel.app/)**
