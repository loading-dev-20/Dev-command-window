# Contributing

Thanks for helping make this cheat sheet better. Small, focused changes are the easiest to review.

## What to contribute

- New commands that developers use often on Windows
- Fixes for commands that are wrong, outdated or behave differently on Windows 10 vs 11
- Better descriptions, or commands filed under the wrong section
- Removing commands that no longer work

## Format rules

The cheat sheet is a plain-text file: `commands/windows-dev-commands.txt`.

1. **One command per line**, with the command on the left and a short description to its right.
2. **Tag where it works** at the end of the line: `[CMD]`, `[PS]` or `[ANY]`.
3. **Mark admin-only commands** with `(admin)` in the description.
4. **Mark destructive commands** (they delete data or reset things) with `(!)`.
5. **Keep lines under about 100 characters** so the file reads well in any editor.
6. **Use the existing sections.** Open an issue first if you think a new section is needed.
7. **Plain ASCII only**, so the file displays correctly in every Windows console and editor.

Example:

```
netstat -ano | findstr :3000    Who is using port 3000?                   [CMD]
```

## Before you submit

- Run the command yourself on Windows 10 or 11.
- Check it is not already in the file (search for the command name).
- Do not include real passwords, tokens, IP addresses or personal paths.

## Pull request steps

1. Fork the repo and create a branch: `git switch -c add-docker-commands`
2. Make your change and commit with a clear message: `Add docker compose commands`
3. Push the branch and open a pull request using the template.

## Reporting a wrong command

Open an issue using the "Fix or report a wrong command" template and include your Windows version and the shell you used.
