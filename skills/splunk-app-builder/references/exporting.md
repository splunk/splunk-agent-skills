---
name: exporting
description: Packaging a Splunk app for distribution — dir hygiene, building the .spl/.tgz tarball, AppInspect validation, and install paths.
---

# Exporting and Distributing a Splunk App

## Directory hygiene before packaging

Work through this checklist before building the tarball:

- **Promote `local/` overrides to `default/`** — any conf changes you want to ship must be in `default/`. Delete `local/` afterwards (or exclude it from the package). Conf in `local/` is admin-specific and will not be distributed.
- **Scrub credentials** — `local/passwords.conf` is managed by Splunk's credential store and doesn't export automatically, but verify nothing sensitive is hardcoded in `default/` conf files or Python source.
- **Check `metadata/default.meta` sharing** — objects meant for public use (custom vizs, search commands) must have `export = system`. Objects that should be app-private should not. Case-sensitive — `export = SYSTEM` is silently rejected by splunkd at parse time and AppInspect does not catch it.
- **Verify `app.conf`** — `[package]` must have `id` (matching the app dir name exactly), and `[launcher]` must have `author` and `version`.
- **Vendor runtime deps** — confirm `bin/lib/` contains everything the app needs at runtime. Run the script by hand (see [dev-loop.md](dev-loop.md)) as a final check.
- **Remove dev-only files** — `.venv/`, `__pycache__/`, `*.pyc`, test scripts, and `local/` should not be in the package.

## Building the tarball

The archive must have the app directory at the root — Splunk expects `<appname>/...` inside the archive. From the **parent** of your app dir:

```bash
# Standard gzip tarball
tar -czf dist/<appname>.tgz <appname>/
```

To control the top-level dir name explicitly (useful when your source dir name differs from the app id) and exclude dev-only hidden files:

```bash
gtar --transform='s,^\.,<appname>,' \
  --exclude-vcs \
  --exclude-vcs-ignores \
  --exclude='./.claude' \
  --exclude='./dist' \
  --exclude='./.venv' \
  --exclude='./.env' \
  --exclude='./local' \
  --exclude='./tests' \
  --exclude='./__pycache__' \
  --exclude='./bin/__pycache__' \
  --exclude='*.lock' \
  --exclude='*.pyc' --exclude='*.pyo' \
  -czf dist/<appname>.tgz .
```

`--exclude-vcs` drops `.git`/`.svn`/etc. directories outright. `--exclude-vcs-ignores` reads any `.gitignore` (also `.hgignore`, `.cvsignore`) already in the app dir and applies its patterns — format-aware, so `!`-negation lines work correctly (unlike passing a `.gitignore` to `--exclude-from`, which treats `!` as a literal glob character and silently mis-excludes). If your `.gitignore` already lists dev-only paths like `.venv/`, `local/`, `tests/`, this picks them up for free; if the app dir has no `.gitignore`, both flags are no-ops and the explicit `--exclude` flags above remain the fallback for the artifacts this skill's own workflow is known to leave behind.

On macOS, `gtar` is GNU tar (install via `brew install gnu-tar`). The BSD `tar` that ships with macOS does not support `--transform` or `--exclude-vcs-ignores`.

> **macOS adds hidden metadata files that fail AppInspect even on a structurally correct package.** `COPYFILE_DISABLE=1` (set as an env var before `tar`/`gtar`) stops macOS from writing `._*` AppleDouble sidecar files and resource forks into the archive. If the archive was already built without it, strip existing sidecar files first: `find <appname> -name '._*' -delete` and `xattr -cr <appname>` (clears extended attributes recursively) before re-packaging. Add `--exclude='._*'` to the `gtar` command above as a second line of defense.

> **`uv` leaves a `.lock` file** in `bin/lib/` after `uv pip install --target`. Delete it before packaging — AppInspect flags hidden files as prohibited: `rm -f bin/lib/.lock`

The `.tgz` and `.spl` extensions are interchangeable — Splunk accepts both. Convention is `.tgz` for open-source/community apps and `.spl` for Splunkbase submissions.

## AppInspect validation

Run AppInspect before submitting to Splunkbase or handing the package to a customer. It catches problems that will block certification.

**Choose the method that fits your setup:**

**Option A — MCP server (best if `splunk-appinspect` MCP is configured):**

If the `splunk-appinspect` MCP server is available, use its tools directly — no installation needed, results come back structured:

```
mcp__splunk_appinspect__inspect  path=<appname>.tgz  mode=precert
```

**Option B — `uvx` (no install, uses uv's tool runner):**

```bash
uvx splunk-appinspect inspect <appname>.tgz --mode precert
```

`uvx` downloads and runs `splunk-appinspect` in an isolated env on the fly — nothing is permanently installed.

**Option C — `uv run` (explicit env):**

```bash
uv run --with splunk-appinspect splunk-appinspect inspect <appname>.tgz --mode precert
```

**Option D — `pip` (traditional install):**

```bash
pip install splunk-appinspect
splunk-appinspect inspect <appname>.tgz --mode precert
```

Ask the user which they prefer before running. For beginners, recommend Option B (no install required, single command).

---

Run AppInspect early in development, not just before release — it's faster to fix issues when the code is fresh.

Common AppInspect failures and how to fix them:

| Failure | Fix |
|---|---|
| Hardcoded password / credential in conf or source | Move to Splunk's credential store → [security.md](security.md) |
| Missing `app.conf` fields (`id`, `version`, `author`) | Fill in all required `[package]` and `[launcher]` fields |
| Wrong file permissions | `chmod 644` for conf/data files; `chmod 755` for Python scripts |
| Bundled binary or flagged file | Exclude the file from packaging (e.g. `openai/helpers/microphone.py` — add to tarball exclusion list) |
| `local/` conf included in package | Remove `local/` before packaging |
| Missing `default.meta` export | Add `export = system` for custom viz and search command stanzas |
| Hidden files (`.lock`, `.claude/`, etc.) in package | Tooling artifacts from `uv`, editors, or IDE config. Delete `bin/lib/.lock` after vendoring; exclude hidden dirs with `--exclude='./.claude'` etc. in the `gtar` command |
| `check_inputs_conf_spec_stanzas_has_python_version_property` fails even though `python.version` is deprecated | AppInspect requires `python.version` in `inputs.conf` but also warns it's deprecated (contradictory checks). Workaround: add a bare `[<input_name>]` stanza (no `://`) to `inputs.conf` with **both** `python.version = python3` and `python.required = 3.13`. AppInspect reads the bare stanza; Splunk runtime uses `python.required` from the `[<input_name>://default]` stanza. |
| `check_rest_handler_python_executable_exists` fails on a `restmap.conf` stanza using the current, correct `python.required` | Same class of contradiction as the row above, on the REST side: the check only recognizes the deprecated `python.version`, not `python.required` | Accept the false positive, or set both `python.version` and `python.required` on the `[script:...]` stanza |

## Install paths

| Method | Command / steps |
|---|---|
| CLI | `splunk install app <path-to-package.tgz>` |
| Splunk Web | Apps > Manage Apps > Install app from file |
| Manual drop (advanced) | Copy app dir to `$SPLUNK_HOME/etc/apps/<appname>/`, then restart — only if CLI/Web install is unavailable |
| Splunkbase | Upload `.tgz` via the Splunkbase developer portal after AppInspect passes |

## Excluding dev-only files from the package

See the `gtar` command under [Building the tarball](#building-the-tarball) above — it already excludes `.venv`, `local`, `tests`, `__pycache__`, and VCS metadata. Add more `--exclude` flags there for anything else specific to your app; don't maintain a second copy of this command.
