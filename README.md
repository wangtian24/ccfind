# ccfind

Find and jump back into recent [Claude Code](https://claude.com/claude-code) sessions.

Claude Code stores each session as a JSONL file under `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl`. `ccfind` indexes those files, ranks them by recency and/or a text-search relevance score, lets you pick one interactively, and then `exec`s `claude --resume <id>` from the session's original working directory so it loads correctly.

## Install

Pure Python 3 (stdlib only). No `pip install`, no dependencies.

**One-liner** (drops into `~/.local/bin`):

```sh
mkdir -p ~/.local/bin && \
  curl -fsSL https://raw.githubusercontent.com/wangtian24/ccfind/main/ccfind -o ~/.local/bin/ccfind && \
  chmod +x ~/.local/bin/ccfind
```

Then make sure `~/.local/bin` is on your `PATH`:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc   # or ~/.bashrc
```

**Manual:**

```sh
git clone https://github.com/wangtian24/ccfind.git
ln -s "$PWD/ccfind/ccfind" ~/.local/bin/ccfind
```

**Requirements:**

- Python 3.8+
- The `claude` CLI on your `PATH` (so `ccfind` can resume sessions)

## Usage

```
ccfind                       # top 6 recent sessions, then prompt
ccfind flowdash              # last 7 days, sessions mentioning 'flowdash'
ccfind --days 3 manifest     # last 3 days
ccfind --all couch           # no time limit
ccfind --sort recency foo    # force recency-only sort
ccfind --print foo           # just print, don't prompt
```

At the interactive prompt:

```
/N  or  N (1-9)   open session N (from the current page)
/n  /p            next / previous page
<text>            re-search with this query
<Enter>           cancel
```

Resumed sessions are launched with `--dangerously-skip-permissions`.

Run `ccfind --help` for the full flag list.

## License

MIT
