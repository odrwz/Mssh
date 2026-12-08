# mssh

SSH Host & Key Manager for macOS & Linux — a single Bash script, zero dependencies.

## Features

- View, add, edit, delete SSH hosts in `~/.ssh/config`
- List SSH keys with algorithm/fingerprint inspection and legacy key warnings
- Generate **secure-only** SSH keys (legacy RSA / ECDSA / DSA removed):
  - **`mldsa44-ed25519`** — Post-quantum hybrid (NIST FIPS 204 ML-DSA-44 + Ed25519, requires OpenSSH 10.6+)
  - **`ed25519`** — Modern classical standard (universal compatibility)
  - **`ed25519-sk`** — FIDO2 hardware security key (YubiKey, etc.)
- Hardened private key encryption (`-a 100` bcrypt KDF rounds + interactive passphrase prompt)
- Associate keys with hosts during creation

## Requirements

- macOS or Linux (`bash`, `ssh-keygen`, `awk`, `grep`, `sed` — built-in)
- No Go, no Node, no pip — nothing to install
- For post-quantum `mldsa44-ed25519` keys: **OpenSSH 10.6+** (on macOS, install via `brew install openssh`)

## Install

**One-line install:**
```bash
curl -fsSL https://raw.githubusercontent.com/odrwz/mssh/main/install.sh | bash
```

**Manual:**
```bash
curl -fsSL https://raw.githubusercontent.com/odrwz/mssh/main/mssh \
  -o /usr/local/bin/mssh && chmod +x /usr/local/bin/mssh
```

**Homebrew:**
```bash
brew install odrwz/mssh/mssh
```

## Usage

```bash
mssh              # Launch interactive menu
mssh ls           # List configured SSH hosts
mssh keys         # List SSH keys with algorithm & security status
mssh keygen       # Generate a new secure SSH key
mssh doctor       # Check OpenSSH post-quantum readiness & permissions
mssh --version    # Show version (also: mssh version / -v)
mssh --help       # Show help (also: mssh help / -h)
```

### Color Themes

`mssh` supports 7 built-in color themes plus a no-color mode:

```bash
mssh --theme ocean       # Use a specific theme for this session
mssh -t forest           # Short flag
mssh --set-theme ocean   # Set ocean as the permanent default
mssh --no-color          # Disable colors for this session
```

Available themes: `default`, `dark`, `solarized`, `minimal`, `ocean`, `forest`, `sunset`.

**Set a permanent default theme:**

```bash
mssh --set-theme ocean
```

This writes the preference to `~/.config/mssh/theme`. You can override it temporarily with `--theme` or the `MSSH_THEME` environment variable.

**Environment variables:**

```bash
export MSSH_THEME="ocean"   # Default theme
export NO_COLOR=1           # Disable colors globally
mssh
```

## Uninstall

```bash
rm /usr/local/bin/mssh
```
