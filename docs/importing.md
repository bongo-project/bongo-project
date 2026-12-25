---
layout: doc
title: "Importing Email into Bongo"
nav_title: "Importing mail"
permalink: /docs/importing/
source: https://github.com/bongo-project/bongo/blob/main/docs/importing.md
---
{% raw %}
# Importing Email into Bongo

The `bongo-import` tool migrates email from various sources into a running
bongo server via IMAP APPEND. The `directory` subcommand can also upload
contacts and calendar files through the web API.

## Install

Release zips are attached to each release. Pick the one for your system:

| System | Zip |
|---|---|
| Linux, Intel/AMD | `bongo-import_<version>_linux_amd64.zip` |
| Linux, ARM | `bongo-import_<version>_linux_arm64.zip` |
| macOS, Intel | `bongo-import_<version>_darwin_amd64.zip` |
| macOS, Apple silicon | `bongo-import_<version>_darwin_arm64.zip` |
| Windows, Intel/AMD | `bongo-import_<version>_windows_amd64.zip` |
| Windows, ARM | `bongo-import_<version>_windows_arm64.zip` |

The binaries are not code-signed or notarized. Check the download against the
`SHA256SUMS` file from the same release before you run it.

### Linux

With [Homebrew](https://brew.sh):

```bash
brew install bongo-project/tap/bongo-import
```

Or from the zip:

```bash
sha256sum -c --ignore-missing SHA256SUMS
unzip bongo-import_<version>_linux_amd64.zip
sudo install bongo-import_<version>_linux_amd64/bongo-import /usr/local/bin/
bongo-import --help
```

### macOS

With [Homebrew](https://brew.sh):

```bash
brew install bongo-project/tap/bongo-import
```

Homebrew downloads with `curl`, so macOS does not quarantine the binary and the
`xattr` step below is not needed. Or from the zip:

```bash
shasum -a 256 -c --ignore-missing SHA256SUMS
unzip bongo-import_<version>_darwin_arm64.zip
xattr -d com.apple.quarantine bongo-import_<version>_darwin_arm64/bongo-import
sudo install bongo-import_<version>_darwin_arm64/bongo-import /usr/local/bin/
bongo-import --help
```

macOS marks files downloaded with a browser as quarantined, and Gatekeeper then
refuses to run an unsigned binary. The `xattr` line clears that flag before the
binary is installed. If it prints "No such xattr", the file was not flagged (a
download made with `curl`, or a zip unpacked with `unzip`) and there is nothing
to clear.

### Windows

In PowerShell, compare the hash with the line for your zip in `SHA256SUMS`:

```powershell
Get-FileHash -Algorithm SHA256 .\bongo-import_<version>_windows_amd64.zip
Unblock-File .\bongo-import_<version>_windows_amd64.zip
Expand-Archive .\bongo-import_<version>_windows_amd64.zip -DestinationPath .
```

Move `bongo-import.exe` to any folder on your `PATH`. `Unblock-File` on the zip
keeps Windows SmartScreen from warning about the extracted file; without it,
SmartScreen may say the publisher is unknown: choose "More info", then "Run
anyway". Run the tool from PowerShell or
cmd, not by double-clicking it.

## Build from source

```bash
make build
```

This builds both binaries into `bin/`; the import tool is `./bin/bongo-import`.

## Common Flags

All subcommands share these flags:

| Flag | Default | Description |
|------|---------|-------------|
| `--dst-host` | `localhost` | Destination IMAP hostname |
| `--dst-port` | `1143` | Destination IMAP port |
| `--dst-tls` | `false` | Use TLS from the start of the connection (port 993) |
| `--dst-insecure` | `false` | Send the password without encryption to another computer |
| `--dst-user` | (required) | Destination username |
| `--dst-pass-file` | ask | File with the destination password, or `-` for standard input |
| `--state` | | Path to JSON state file for resume |
| `--dry-run` | `false` | List what would be imported without writing |

The `--dst-port` default of 1143 is the plain IMAP port that
`bongo serve --dev` listens on. Against a production server, use
`--dst-port 993 --dst-tls` for implicit TLS, or `--dst-port 143`, where the
connection is encrypted with STARTTLS.

Without `--dst-tls` the tool sends the password only after STARTTLS, unless the
destination is this computer. A server on another computer that does not offer
STARTTLS, or whose certificate cannot be verified, is refused.
`--dst-insecure` sends the password and the mail without encryption instead;
use it only on a network you trust.

### Passwords

In a terminal the tool asks for the passwords it needs (`admin` for the login of
`bongo serve --dev`). In a script, use one of these:

- `--dst-pass-file` and `--src-pass-file`: the first line of the file is the
  password. With `-` it is read from standard input, one line for each password.
- the environment variables `BONGO_IMPORT_DST_PASS` and `BONGO_IMPORT_SRC_PASS`.

`--dst-pass` and `--src-pass` still work but are deprecated and print a warning:
other accounts on the computer can read the arguments of a running program.

The `--state` flag enables resumable imports. If the import is interrupted,
re-running with the same state file skips already-imported messages.

## Reserved folder names

The server refuses to create a folder called `Shared` or `Other Users`, or any
folder below them (`Shared/Team`), in any letter case. These are the IMAP
NAMESPACE prefixes (`imap.shared_prefix`, `imap.other_users_prefix`). A source
folder with such a name fails with `NO` and has to be renamed in the source
before the import.

## Sources

### Thunderbird Local Folders

Auto-discovers Thunderbird's profile directory and imports all local folders,
preserving the folder hierarchy.

```bash
# Auto-discover (finds Thunderbird profile automatically)
./bin/bongo-import thunderbird --dst-user admin@localhost

# Specify a profile directory
./bin/bongo-import thunderbird --profile ~/Library/Thunderbird/Profiles/abc.default-release \
  --dst-user admin@localhost

# Specify the Local Folders directory directly
./bin/bongo-import thunderbird ~/Library/Thunderbird/Profiles/abc.default-release/Mail/Local\ Folders \
  --dst-user admin@localhost
```

Profile auto-discovery looks in:
- **macOS:** `~/Library/Thunderbird/Profiles/`
- **Linux:** `~/.thunderbird/`
- **Windows:** `%APPDATA%\Thunderbird\Profiles\`

Thunderbird folder mapping:
- `Inbox` becomes `INBOX`
- `Sent`, `Drafts`, `Trash`, `Junk` keep their names
- `Archives` becomes `Archive`
- Nested folders (`.sbd` directories) are preserved as `Parent/Child`
- `.msf` summary files, and `.dat` and `.html` files (such as
  `msgFilterRules.dat` and `filterlog.html`), are skipped

### IMAP (Server-to-Server)

Import from another IMAP server. All folders are migrated unless excluded.

```bash
./bin/bongo-import imap \
  --src-host mail.example.com \
  --src-user user@example.com \
  --dst-user admin@localhost
```

| Flag | Default | Description |
|------|---------|-------------|
| `--src-host` | (required) | Source IMAP hostname |
| `--src-port` | `993` | Source IMAP port |
| `--src-tls` | `true` | Use TLS from the start of the connection; with `--src-tls=false` STARTTLS is required |
| `--src-insecure` | `false` | With `--src-tls=false`: send the source password without encryption |
| `--src-user` | (required) | Source username |
| `--src-pass-file` | ask | File with the source password, or `-` for standard input |
| `--exclude` | | Source folder to skip; repeat for several (e.g. `--exclude "[Gmail]/All Mail"`) |
| `--folder-map` | | Rename a folder as `"Src=Dst"`; repeat for several (e.g. `--folder-map "Old Sent=Sent"`) |
| `--gmail` | `false` | Force Gmail mode |

Gmail mode is switched on automatically when `--src-host` contains
`gmail.com` or `googlemail.com`, or by `--gmail` for other hosts. In Gmail mode
folders are mapped from their IMAP special-use attributes rather than their
names, so localised folder names are handled:

- Sent, Drafts, Trash and Junk map to `Sent`, `Drafts`, `Trash` and `Junk`
- Starred (`\Flagged`) maps to `Starred`
- All Mail (`\All`) maps to `Archive`, is imported last, and messages already
  imported from another folder are skipped by Message-ID
- Important and any `\NoSelect` folder are skipped

Explicit `--folder-map` and `--exclude` values take precedence over the
automatic Gmail mapping.

### Mbox Files

Import one or more mbox files into a single folder.

```bash
# Import into INBOX (default)
./bin/bongo-import mbox ~/mail/inbox.mbox --dst-user admin@localhost

# Import into a specific folder
./bin/bongo-import mbox --folder "Archive/2024" ~/mail/archive.mbox \
  --dst-user admin@localhost

# Import multiple files
./bin/bongo-import mbox ~/mail/*.mbox --dst-user admin@localhost
```

Messages start at a line beginning `From `. A body line that was quoted by the
writer as `>From ` (mboxo) or `>>From ` (mboxrd) has one `>` removed, so the
message comes back as it was before it was written. This also reads the files
of the whole-account export ([account-export.md](/docs/account-export/)). Lines are
joined with CRLF, and a line over 10 MiB is refused.

### Maildir

Import from a Maildir directory. Maildir++ subfolder conventions are
supported (e.g., `.Sent`, `.Drafts`).

```bash
./bin/bongo-import maildir ~/Maildir --dst-user admin@localhost
```

### EML Files

Import individual `.eml` files.

```bash
./bin/bongo-import eml --folder INBOX ~/exports/*.eml \
  --dst-user admin@localhost
```

### Directory (Mail, Contacts and Calendar)

Recursively scan a directory and import everything recognised in it:

- `.mbox` and `.mbx` files are imported as mail
- `.eml` files are imported as mail, one folder per parent directory
- Maildir directories (any directory containing `cur/` or `new/`) are imported
  as mail
- `.vcf` files are uploaded as contacts through the web API
- `.ics` files are uploaded as calendar events through the web API

Mail goes through IMAP APPEND using the common `--dst-*` flags. Files directly
in the given directory go to `INBOX`; files in subdirectories go to a folder
named after the relative path (e.g. `Archive/2024`). Contacts and calendar
files are uploaded by logging in to the web UI with the same user name and
password. An account with two-factor authentication cannot be used for that:
import its files on the Contacts and Calendar pages, and the mail with
`--mail-only`. A file that the server does not take stops the import with an
error, and a file of which entries were left out is named in a warning. The tool prints a summary of what it found and asks for
confirmation before importing.

```bash
./bin/bongo-import directory ~/export \
  --dst-user admin@localhost
```

| Flag | Default | Description |
|------|---------|-------------|
| `--web-url` | `https://localhost:8080` | Web base URL for contact and calendar uploads |
| `--web-ca-file` | | PEM file with the certificate authority of the web server, for a self-signed certificate |
| `--mail-only` | `false` | Import only mail |
| `--contacts-only` | `false` | Import only `.vcf` files |
| `--calendar-only` | `false` | Import only `.ics` files |
| `--yes` | `false` | Skip the confirmation prompt |

A dev server (`bongo serve --dev`) always serves the web UI over plain
HTTP, so pass `--web-url http://localhost:8080`. The tool verifies the web
server's TLS certificate; for a self-signed one, pass it with `--web-ca-file`.
An `http` address on another computer is refused unless `--dst-insecure` is
given, because the destination password would cross the network in the clear.

Symbolic links and other special files in the directory are skipped, so a
directory from somebody else cannot import other files from your computer. The
other sources refuse a link too: name the file itself.

## Resumable Imports

For large migrations, use the `--state` flag to track progress:

```bash
./bin/bongo-import thunderbird --state ~/.bongo-import-state.json \
  --dst-user admin@localhost
```

If interrupted, re-run the same command. Already-imported messages are skipped.

## Dry Run

Preview what would be imported without writing anything:

```bash
./bin/bongo-import thunderbird --dry-run --dst-user admin@localhost
```
{% endraw %}
