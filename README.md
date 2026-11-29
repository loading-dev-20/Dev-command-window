# Windows Dev Commands

A practical cheat sheet of Windows commands for software developers. It covers CMD, PowerShell, Git, Node.js, Python, Docker, WSL and more, in one searchable plain-text file.

Every command is tagged with where it works: `[CMD]` Command Prompt, `[PS]` PowerShell, `[ANY]` both. Commands that need an administrator terminal are marked `(admin)`, and destructive ones are marked `(!)`.

## Quick start

Download the file directly:

```powershell
curl -O https://raw.githubusercontent.com/<your-username>/windows-dev-commands/main/commands/windows-dev-commands.txt
```

Or clone the repo:

```bash
git clone https://github.com/<your-username>/windows-dev-commands.git
```

Then open `commands/windows-dev-commands.txt` and use your editor's search (`Ctrl + F`) to find what you need.

## What's inside

| # | Section | Examples |
|---|---------|----------|
| 1 | Navigation and directories | `cd`, `dir`, `tree`, `pushd` |
| 2 | File and folder operations | `robocopy`, `mklink`, `tar`, `Get-FileHash` |
| 3 | Searching | `findstr`, `Select-String`, `where`, `rg` |
| 4 | System information | `systeminfo`, `whoami`, `Get-CimInstance` |
| 5 | Processes and tasks | `tasklist`, `taskkill`, `Get-Service` |
| 6 | Networking and ports | `netstat`, `curl`, `ssh`, free a busy port |
| 7 | Environment variables and PATH | `setx`, `$env:`, PATH editing |
| 8 | Package managers | `winget`, Chocolatey, Scoop |
| 9 | Git | setup, branches, undo, stash, reflog |
| 10 | Node.js, npm, Yarn, pnpm | `npm ci`, `npx`, `nvm` |
| 11 | Python | `venv`, `pip`, `py` launcher, `uv` |
| 12 | Docker | `docker run`, `compose`, cleanup |
| 13 | WSL | install, export/import, shutdown |
| 14 | PowerShell essentials | pipelines, JSON, CSV, profile |
| 15 | CMD batch scripting | `if`, `for`, `%~dp0`, exit codes |
| 16 | Disk, permissions and repair | `sfc`, `DISM`, `icacls`, `chkdsk` |
| 17 | Win + R shortcuts | `services.msc`, `devmgmt.msc`, `%appdata%` |
| 18 | Keyboard shortcuts | Windows, terminal, VS Code |
| 19 | Other dev tools | .NET, Java, Go, Rust, databases, cloud CLIs |
| 20 | Troubleshooting recipes | port in use, long paths, CRLF, stuck network |

## Handy recipes

**Free a port that is already in use (example: 3000)**

```bat
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

**Set up a new PC from your app list**

```powershell
winget export -o apps.json
winget import -i apps.json
```

**Fix "running scripts is disabled" in PowerShell**

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

## Contributing

Contributions are welcome: new commands, fixes, and corrections for Windows 10/11 differences. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. The short version:

1. Keep the existing column layout and tag every command `[CMD]`, `[PS]` or `[ANY]`.
2. Test the command on Windows 10 or 11 before submitting.
3. Mark admin-only commands `(admin)` and destructive ones `(!)`.

## Repo layout

```
windows-dev-commands/
├── commands/
│   └── windows-dev-commands.txt   # the cheat sheet
├── .github/
│   ├── ISSUE_TEMPLATE/            # request and report templates
│   └── PULL_REQUEST_TEMPLATE.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## License

Released under the [MIT License](LICENSE).
