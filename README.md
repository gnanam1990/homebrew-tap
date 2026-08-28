# homebrew-tap

Homebrew tap for [@gnanam1990](https://github.com/gnanam1990)'s tools.

```bash
brew tap gnanam1990/tap
```

## Available

### sieve

Zero-infra, provider-agnostic pull-request reviewer. Bring your own model; no
server, no webhook plumbing.

```bash
brew install --cask gnanam1990/tap/sieve
```

Ships as a signed release binary for macOS (Intel + Apple Silicon) and Linux
(amd64 + arm64). The cask strips the macOS quarantine attribute on install, so
the binary runs without a Gatekeeper prompt.

Source: [gnanam1990/sieve](https://github.com/gnanam1990/sieve)

### gnanambot

Local macOS agent — Ollama chat plus tools for shell, files, and computer
control, written in Go.

```bash
brew install gnanam1990/tap/gnanambot
```

Builds from source and installs two binaries (`gnanambot`, `gnanambot-desktop`)
plus helper executables. Registers a background service:

```bash
brew services start gnanambot
```

Logs land in `$(brew --prefix)/var/log/gnanambot.log`.

> **Private repository.** `gnanambot` is not public, so Homebrew cannot fetch
> the tarball with its default download strategy. Export a GitHub token with
> `repo` scope before installing:
>
> ```bash
> export HOMEBREW_GITHUB_API_TOKEN=ghp_your_token_here
> ```
>
> The formula appends it as a `Bearer` header via a custom download strategy.
> Without it the install fails at the download step with a 404.

## Requirements

- Homebrew on macOS or Linux
- `gnanambot` additionally needs Go (pulled in automatically as a build
  dependency) and the Swift toolchain from Xcode Command Line Tools, since it
  compiles `ocr.swift` and `voice.swift` at install time.

## Updating

```bash
brew update && brew upgrade
```

The `sieve` cask is regenerated automatically by GoReleaser on each release —
edits to `Casks/sieve.rb` are overwritten. `Formula/gnanambot.rb` is maintained
by hand; bump both the `url` tag and `sha256` together when cutting a release.

## License

MIT
