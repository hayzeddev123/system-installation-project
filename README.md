# System Installation Project

## Installation Report for Development Tools

This project documents the installation and verification of essential development tools on a Windows system for software development and DevOps preparation.

**This documentation is written as a step-by-step tutorial guide** so that someone else (or your future self) can easily follow and replicate the exact same setup.

---

### 1. Chocolatey Installation

**Installation Steps**

1. Open the Windows Search bar and search for PowerShell.
2. Right-click **Windows PowerShell** and select **Run as Administrator**.
3. Visit the official Chocolatey installation page and copy the installation command.

![Chocolatey official installation instructions page showing the PowerShell command](images/WhatsApp%20Image%202026-07-31%20at%202.19.05%20AM.jpeg)

4. Paste the official Chocolatey installation command into the elevated PowerShell window and press Enter.
5. Wait for the installation to complete. You will see output similar to the screenshot below.

![Chocolatey installation process running in an elevated PowerShell window](images/WhatsApp%20Image%202026-07-31%20at%202.18.23%20AM.jpeg)

6. Close and reopen PowerShell (important so that the environment variables take effect).
7. Type the following command and press Enter to verify the installation:

   ```powershell
   choco --version
   ```

---

### 2. Git Installation

**Installation Steps**

1. Open Google Chrome (or any browser).
2. Go to the official Git website: [https://git-scm.com/](https://git-scm.com/)
3. Download the latest version of Git for Windows.

![Git for Windows download page showing the latest version available](images/WhatsApp%20Image%202026-07-31%20at%202.18.28%20AM.jpeg)

4. Open the downloaded installer.
5. Click **Next** through the installation wizard, accepting the default settings.
6. Click **Install** and wait for the process to finish.
7. Click **Finish** when the installation completes.
8. Open **Command Prompt** (or PowerShell).
9. Type the following command and press Enter to verify that Git was installed successfully:

   ```cmd
   git --version
   ```

---

### 3. OpenSSH Verification

**Verification Steps**

1. Open **Command Prompt** or **PowerShell**.
2. Type the following command and press Enter:

   ```cmd
   ssh -V
   ```

3. The OpenSSH version information will be displayed, confirming that OpenSSH is already installed and ready for use.

![OpenSSH version verification output in Command Prompt (ssh -V)](images/WhatsApp%20Image%202026-07-31%20at%202.20.36%20AM.jpeg)

---

### 4. Visual Studio Code Verification

**Verification Steps**

1. Open the Windows Search bar.
2. Search for **Visual Studio Code**.
3. Open the application to confirm that it is installed and launches correctly.
4. Open **Command Prompt** and type:

   ```cmd
   code --version
   ```

5. The version number should be displayed, confirming that Visual Studio Code is installed correctly and available from the command line.

---

## Conclusion

I successfully installed Chocolatey and Git on my computer. I also verified that OpenSSH and Visual Studio Code were already installed and functioning correctly. These tools have prepared my system for software development and DevOps activities.

All screenshots referenced above are stored in the `images/` folder of this repository and are embedded using standard Markdown image syntax so they display correctly on GitHub.

---

## How the screenshots are referenced (for future reference)

In Markdown, images are referenced with the following syntax:

```markdown
![Descriptive alt text](relative/path/to/image.jpg)
```

- The `!` makes it an image instead of a normal link.
- The text inside `[]` is the **alt text** (important for accessibility and when the image cannot load).
- The path inside `()` is relative to the Markdown file. Spaces in filenames are encoded as `%20`.

Example used in this document:

```markdown
![Chocolatey installation process running in an elevated PowerShell window](images/WhatsApp%20Image%202026-07-31%20at%202.18.23%20AM.jpeg)
```
