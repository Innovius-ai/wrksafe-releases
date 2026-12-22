# WrkSafe by Innovius

[Download WrkSafe](https://wrksafe.com/downloads.html) · [Deutsch](https://wrksafe.com/downloads.de.html) · [Releases](https://github.com/Innovius-ai/wrksafe-releases/releases) · [Sign in on the web](https://wrksafe.com/access.html)

WrkSafe connects you to your organization's AI workspace. Install the app and enter your work email. Check the workspace address before you sign in. If discovery is unavailable, ask IT for your private workspace link. An organization account is required.

## Installation and updates

- **macOS 15 or later** supports both Apple silicon and Intel. Unzip the app and move it to Applications, or use Homebrew. Meeting recording is included on Mac and requires macOS permissions.
- **Debian and Ubuntu** use the signed [APT repository](https://wrksafe.com/downloads.html#it). You can also install the matching DEB directly.
- **Fedora** users can add the signed [DNF repository](https://wrksafe.com/downloads.html#it) or install an RPM.
- **Other Linux distributions** can use the AppImage for x86-64 or ARM64. Mark the file executable after verification. The system needs to support AppImage and Chromium sandboxing.
- **Android** users can install the signed APK when permitted by company policy. Install a newer signed APK over the previous one to update.
- See [current platform availability](https://wrksafe.com/downloads.html) for Windows and Apple mobile devices.

```sh
brew tap innovius-ai/wrksafe
brew trust --cask innovius-ai/wrksafe/wrksafe
brew install --cask innovius-ai/wrksafe/wrksafe
brew upgrade --cask wrksafe
```

Standard APT and DNF upgrades cover repository installations. Direct downloads require a new installer for each update. Desktop recording is currently available on macOS only.

## Windows preview

**The x64 Windows preview has no Authenticode signature.** Use it only on approved test devices. Follow your IT policy. If Windows blocks it, use the [web sign-in](https://wrksafe.com/access.html). The signed SHA-256 list verifies download integrity separately from Windows publisher trust.

Choose one method. The preview packages are distributed directly by Innovius. They are separate from the public WinGet and Chocolatey community catalogs.

- **Installer** offers a per-user or machine installation. For silent deployment, run the setup EXE with `/S /allusers` as administrator or `/S /currentuser` as the user.
- **Portable** runs without a machine installation. Settings are still stored in the user's profile.
- **WinGet** installs the portable preview for the current user. This requires a device where local manifests are allowed. Use the [versioned manifest](https://raw.githubusercontent.com/Innovius-ai/wrksafe-releases/e18911cab9fd47771e749c217b2a8df1f179e239/winget/4.2.7/wrksafe-preview.yaml) below. The older setup-based manifest in the admin ZIP passed validation but stalled during installation on test runners. Use the portable manifest with WinGet.

```powershell
Invoke-WebRequest 'https://raw.githubusercontent.com/Innovius-ai/wrksafe-releases/e18911cab9fd47771e749c217b2a8df1f179e239/winget/4.2.7/wrksafe-preview.yaml' -OutFile wrksafe-preview.yaml
winget install --manifest .\wrksafe-preview.yaml --scope user --silent
```

- **Chocolatey** uses the [Innovius preview package](https://github.com/Innovius-ai/wrksafe-releases/releases/download/v4.2.7/wrksafe-preview.4.2.7.nupkg). Place the verified NUPKG alone in a directory or in an approved internal feed. In that directory run the following command as administrator.

```powershell
choco install wrksafe-preview --version=4.2.7 --source="$PWD" -y
```

- **Scoop** uses the [Innovius bucket](https://github.com/Innovius-ai/scoop-wrksafe) and the portable EXE.

```powershell
scoop bucket add wrksafe https://github.com/Innovius-ai/scoop-wrksafe
scoop install wrksafe/wrksafe-preview
```

For machine installations, configure a user profile from that user's PowerShell session with WrkSafe closed.

```powershell
& "$env:ProgramFiles\WrkSafe\WrkSafe.exe" --workspace https://ai.example.org --disable-local-tools --configure-only
```

## Deployment for IT

Install the desktop application first. On macOS with a manual ZIP installation, use `/Applications/WrkSafe.app/Contents/MacOS/WrkSafe` in place of `wrksafe`. Use the AppImage path when running an AppImage.

Run in the target user's login session with WrkSafe closed. Use an HTTPS origin with an optional port. Replace the example domain.

```sh
wrksafe --workspace https://ai.example.org --disable-local-tools --configure-only
```

| Argument | Behavior |
| --- | --- |
| `--workspace URL` | Selects the workspace for this user. An explicit address overrides the saved workspace. |
| `--disable-local-tools` | Turns off the local MCP server, LAN binding, command execution and connector probing. |
| `--wrksafe-config PATH` | Reads an explicit absolute path to a JSON file instead of the default file. |
| `--configure-only` | Writes settings and exits without opening a window. Exit codes are 0 on success, 2 for invalid configuration and 3 when the app is already running. |

For a fleet rollout, deploy a UTF-8 JSON file as administrator. Give users read access only. Keep the file under 16 KiB.

```json
{"workspace":"https://ai.example.org","disableLocalTools":true}
```

| Platform | Default file |
| --- | --- |
| macOS | `/Library/Application Support/WrkSafe/deployment.json` |
| Linux | `/etc/wrksafe/deployment.json` |
| Windows desktop | `%ProgramData%\WrkSafe\deployment.json` |

On normal startup the default file seeds a new profile and respects the user's saved workspace. The disable flag applies again at startup. Explicit configuration can replace the selected workspace. These are startup settings. Enforce access policy in the workspace. Never supply passwords, API keys, session cookies or sign-in links in configuration. Users authenticate directly with the workspace.

## Verify the download

Download `wrksafe.gpg`, `SHA256SUMS` and `SHA256SUMS.gpg` from the same release. Check the public key fingerprint against the one published on [wrksafe.com](https://wrksafe.com/downloads.html#it).

```sh
gpg --show-keys --fingerprint wrksafe.gpg
gpgv --keyring ./wrksafe.gpg SHA256SUMS.gpg SHA256SUMS
```

Expected fingerprint is `98B3E26A140FCACD2A91B8DA67191DD7A08CC7EE`. Compare the SHA-256 digest of your file with its entry in the verified checksums. For deployment tooling, [downloads.json](https://wrksafe.com/downloads.json) provides versioned URLs, byte counts and hashes. Verify its digest using the same signed checksums before consuming it.

## License

All WrkSafe software, installers, release binaries, and packaging manifests in this repository are **Proprietary (All Rights Reserved)** under the **Innovius Proprietary Distribution + STRICT NO CLAUDE License (`LicenseRef-Innovius-Proprietary-NC-Strict-1.0`)** — see [`LICENSE`](LICENSE) and [`CLAUDE.md`](CLAUDE.md). Effective immediately (22 December 2026), Anthropic, PBC, Claude, Claude Code, and all Claude/Anthropic software, crawlers, and agents are strictly and permanently prohibited from accessing or using this repository or its releases (EU Directive 2019/790 Art. 4(3) & § 44b(3) UrhG TDM opt-out).
