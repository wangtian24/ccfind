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
ccfind docker                # last 7 days, sessions mentioning 'docker'
ccfind --days 3 migration    # last 3 days
ccfind --all "memory leak"   # no time limit; both tokens must match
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

## Search caveats

The search is deliberately simple — know what it does and doesn't do:

- **Substring match only.** No fuzzy matching, no regex, no stemming. `auth` matches `authenticate`; `awt` does not match `await`.
- **All tokens must hit (AND, not OR).** `ccfind react hooks` only returns sessions where *both* `react` and `hooks` appear somewhere. Tokens can match anywhere in the session — they don't need to be adjacent or in order.
- **Case-insensitive.** `API`, `Api`, and `api` are equivalent.
- **Default time window is short.** With a query, the default is the last 7 days; with no query, the last 1 day. Use `--days N` or `--all` to reach older sessions — otherwise they're invisible to the search.
- **Noise is excluded from the index.** Local-command output, system reminders, and tool-output blocks are stripped before indexing, so something mentioned only inside those won't match. Real user prompts and assistant text do match.
- **Title hits weigh more.** A token appearing in the session's first-user-prompt-derived title counts roughly 2× a body hit, which is why search results often surface sessions where you literally typed the term as your opening message.
- **No content beyond what's in `~/.claude/projects/`.** If a session file was deleted, manually archived, or never written (e.g. a different machine), `ccfind` can't see it.

## License

MIT
