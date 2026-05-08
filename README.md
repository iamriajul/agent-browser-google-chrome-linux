# agent-browser-google-chrome-linux

A [Claude Code](https://claude.ai/code) skill for controlling a user's authenticated Google Chrome browser on Linux via [agent-browser](https://github.com/steel-dev/agent-browser) and the Chrome DevTools Protocol (CDP).

## What it does

When you need to automate a website that blocks automated or headless sign-in — anything with MFA, CAPTCHA, OAuth, or bot detection at the login page — you can't just launch a fresh Chrome and expect to be authenticated. This skill teaches Claude the exact sequence to:

1. Detect the right X display for the user's desktop session
2. Copy the user's Chrome profile (with their cookies) to a non-default location
3. Kill any existing Chrome instances
4. Launch Chrome with remote debugging enabled on the copy
5. Connect `agent-browser` via CDP
6. Drive the browser as the authenticated user

## The Core Problem

Chrome refuses `--remote-debugging-port` on the default user-data-dir (`~/.config/google-chrome`) for security. You'll hit this error:

```
DevTools remote debugging requires a non-default data directory.
```

The fix is to copy the profile and launch from the copy. This skill bakes in that recipe along with all the real-world gotchas: detecting the correct `DISPLAY` for VNC/Kasm/Xorg sessions, singleton lock files, `/tmp` resets between sessions, stale cookies, and `agent-browser` disappearing after npm cleanup.

## Installation

### Option 1: Via Claude Code plugin (recommended)

```bash
claude install https://github.com/riajul/agent-browser-google-chrome-linux
```

### Option 2: Manual

Copy `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/agent-browser-google-chrome-linux
cp SKILL.md ~/.claude/skills/agent-browser-google-chrome-linux/
```

Or place it in a project-local `.claude/skills/` folder.

## Usage

Once installed, Claude will automatically use this skill when you ask it to:

- "Use Chrome to open [any authenticated site]"
- "Connect to my browser with agent-browser"
- "Control Chrome with my logged-in session"
- "Automate a site I'm already signed into"

Or invoke it explicitly:

```
/agent-browser-google-chrome-linux
```

## Prerequisites

- **Linux** with an X display (VNC, Kasm, Xorg, etc.)
- **Google Chrome** installed (tested with `/opt/google/chrome/chrome`)
- **agent-browser** installed globally: `npm i -g agent-browser` — do **not** run `agent-browser install`; that downloads a testing Chromium with no user session, which defeats the purpose of this skill
- **An existing user session** in the default Chrome profile (`~/.config/google-chrome`). If the user hasn't authenticated yet, they need to do so in their normal Chrome first.

## Quick Reference

```bash
# 0. Find the right X display
echo $DISPLAY   # or: ls /tmp/.X11-unix/

# 1. Kill all Chrome
pkill -9 -f 'google-chrome\|/opt/google/chrome/chrome' && sleep 3

# 2. Copy the profile
rm -rf /tmp/chrome-debug-profile
cp -a ~/.config/google-chrome /tmp/chrome-debug-profile
rm -f /tmp/chrome-debug-profile/Singleton{Lock,Cookie,Socket}

# 3. Launch with debug port (replace :1 with your actual DISPLAY)
DISPLAY=:1 nohup google-chrome \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chrome-debug-profile \
  --no-sandbox --no-first-run --no-default-browser-check \
  'https://target-url' \
  >/tmp/chrome.log 2>&1 & disown

# 4. Wait, verify, connect
sleep 6 && curl -s -m 3 http://127.0.0.1:9222/json/version | head -2
agent-browser --session mysession connect 9222
agent-browser --session mysession get url
```

See `SKILL.md` for the full explanation of every flag, all the gotchas, and when not to use this approach.

## License

MIT
