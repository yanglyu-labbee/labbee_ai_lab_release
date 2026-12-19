# Labbee AI Lab: downloads

This repository is where Labbee AI Lab's installers are published. The source code is not here.

Download the newest version from **[Releases → Latest](../../releases/latest)**, or from
[labbee.org](https://labbee.org).

| Computer | File |
|---|---|
| Mac with Apple Silicon (M1 or later), macOS 14 or later | `Labbee-AI-Lab-<version>-mac-arm64.dmg` |
| Windows 10 or 11, 64-bit | `Labbee-AI-Lab-<version>-win-x64-setup.exe` |

**The installers are not signed.** Your computer warns about an unknown publisher the first time:

- **Mac:** open the app once; when macOS blocks it, open System Settings > Privacy & Security and
  choose **Open Anyway**.
- **Windows:** when SmartScreen says it protected your PC, choose **More info**, then **Run anyway**.

**What a Release carries besides the installers:** the module zips (`labbee-ai-lab-module-*.zip`)
and the tool zips (`labbee-tools-*.zip`). You do not download these yourself. AI Lab downloads a
module when you click Install on it, and checks the file's SHA-256 before it uses it.

**Updates:** each Release also carries `latest-mac.yml` and `latest.yml` (with the installers'
`.blockmap` files). An installed AI Lab reads them to find a newer version. It downloads one in
the background only when that version's release notes say `support_auto_update: yes`, and
installs it when you quit AI Lab. The same step then brings the apps you installed in AI Lab to
the versions the new AI Lab names, each one only while it is closed. When the line says `no`,
nothing changes, and a newer version is installed from this page. The installers stay unsigned,
so an update carries the same first-start warning rules as a new install.

**Not included:** no AI tool is bundled. AI Lab's first-time setup helps you install the one you
want.
