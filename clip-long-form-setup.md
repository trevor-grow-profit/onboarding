# /clip-long-form Setup (Editors)

Everything you need to run the `/clip-long-form` command in VS Code: getting the command to show up, plus the three tools it needs (ffmpeg, Python Pillow, rclone).

Work through this top to bottom. Every step has a check so you know it worked before moving on.

---

## Part 1: Get the command showing

### 1. Update the Claude Code extension
Skills showing up as slash commands is a newer feature. An old extension version will say "No matching commands" no matter what else you do.

- [ ] Open VS Code
- [ ] Go to Extensions (`Cmd+Shift+X`)
- [ ] Find **Claude Code**. If there's an **Update** button, click it.
- [ ] Reload: `Cmd+Shift+P` > `Developer: Reload Window`

### 2. Get the our-marketing repo
The command lives inside the our-marketing repo at `.claude/skills/clip-long-form`. No repo, no command.

- [ ] If you don't have it yet:
  ```bash
  cd ~/Documents/Github
  gh repo clone Grow-Profit-Ads/our-marketing
  ```
- [ ] If you already have it, pull the latest:
  ```bash
  cd ~/Documents/Github/our-marketing
  git pull
  ```
- [ ] Verify you have the skill:
  ```bash
  ls ~/Documents/Github/our-marketing/.claude/skills/clip-long-form/SKILL.md
  ```
  You should see the file path printed back, not "No such file". If `git pull` printed an error, stop and send the error to Trevor.

### 3. Open the RIGHT folder in VS Code
Slash commands are per-repo. If VS Code has a different folder open (or the parent `Github` folder), the command will never appear.

- [ ] In VS Code: **File > Open Folder** > pick `Documents/Github/our-marketing` itself (not `Github`, not another repo)
- [ ] Check the folder name at the top of VS Code says **our-marketing**

### 4. Test it
- [ ] `Cmd+Shift+P` > `Developer: Reload Window`
- [ ] Open Claude Code and type `/clip`
- [ ] It should autocomplete to `/clip-long-form`

If it still says "No matching commands" after all of the above, paste this into Claude Code and let it diagnose:

> I can't see the /clip-long-form slash command. Tell me: 1) what folder this window has open, 2) whether ~/Documents/Github/our-marketing/.claude/skills/clip-long-form/SKILL.md exists, 3) my Claude Code version. Then tell me the fix in one line.

---

## Part 2: Install the tools

The skill cuts video with ffmpeg, draws the text hooks with Python Pillow, and uploads finished shorts to Drive with rclone. The command will show up without these, but a real run will fail partway if any are missing.

### 5. Homebrew (installer for the rest)
- [ ] Check if you have it:
  ```bash
  brew --version
  ```
- [ ] If that says "command not found", install it:
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```
  Follow the prompts. At the end it prints one or two "Next steps" commands starting with `echo` and `eval`. Run those too, then close and reopen your terminal.

### 6. ffmpeg (cuts the clips)
- [ ] Install:
  ```bash
  brew install ffmpeg
  ```
- [ ] Verify (both should print a version):
  ```bash
  ffmpeg -version | head -1
  ffprobe -version | head -1
  ```

### 7. Python Pillow (draws the hook text)
- [ ] Install:
  ```bash
  python3 -m pip install --user Pillow
  ```
  If that errors with "externally-managed-environment", use:
  ```bash
  python3 -m pip install --break-system-packages Pillow
  ```
- [ ] Verify:
  ```bash
  python3 -c "import PIL; print('Pillow OK')"
  ```

### 8. rclone (uploads shorts to Drive)
The skill uploads finished shorts to the shared Drive folder through an rclone remote that must be named exactly `yaseen-trevor`.

- [ ] Install:
  ```bash
  brew install rclone
  ```
- [ ] Create the remote (one command, then a browser window opens):
  ```bash
  rclone config create yaseen-trevor drive scope=drive team_drive=0AIxdBH33h1bbUk9PVA root_folder_id=1kg585GC3nrMu0BFM3kweE7M_ojvMLtoK skip_gdocs=true
  ```
- [ ] When the browser opens, sign in with your **Grow Profit Google account** and allow access
- [ ] Verify:
  ```bash
  rclone lsd yaseen-trevor:
  ```
  You should see a list of folders. If you get a permission error, your Google account doesn't have access to the shared drive yet. Ask Trevor to add you, then run the verify command again.

---

## Part 3: Final check

Paste this whole block into your terminal. Every line should print an OK or a version, no errors:

```bash
ls ~/Documents/Github/our-marketing/.claude/skills/clip-long-form/SKILL.md
ffmpeg -version | head -1
ffprobe -version | head -1
python3 -c "import PIL; print('Pillow OK')"
rclone lsd yaseen-trevor: > /dev/null && echo "rclone OK"
```

Then in VS Code (our-marketing folder open, window reloaded), type `/clip` in Claude Code and confirm `/clip-long-form` shows.

---

## Using it

Download the finished long-form video (**.mp4**) and its transcript (**.srt** from Descript) to the same folder (Desktop is fine), then run:

```
/clip-long-form
```

and tell it where the two files are. It cuts the clips, burns the hooks, and uploads the shorts folder to Drive on its own. If the upload step fails, the clips are still safe on your machine and it prints the exact command to retry.

## Troubleshooting

- **"No matching commands"**: almost always one of three things. Extension out of date (step 1), wrong folder open (step 3), or the pull didn't land (step 2). Recheck in that order.
- **Command shows but the run fails**: read the error. "ffmpeg not found" or "No module named PIL" or an rclone error means that step in Part 2 didn't finish. Rerun its verify command.
- **Stuck**: paste the exact error into Claude Code in VS Code and ask it to fix it. If it can't, send Trevor a screenshot of the error plus which step you were on.
