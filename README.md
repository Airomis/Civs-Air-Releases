# Civs-Air for Paper

## [⬇ Download civs-1.11.6.jar](https://github.com/Airomis/Civs-Air-Releases/releases/latest/download/civs-1.11.6.jar)

**Click the link above to download the latest plugin directly.** GitHub’s green **Code → Download ZIP** button downloads the repository files instead.

Stop Paper, put **civs-1.11.6.jar** in the **plugins** folder, then start Paper. Back up existing data before upgrading.

[Release notes](https://github.com/Airomis/Civs-Air-Releases/releases/latest) · [Checksums](https://github.com/Airomis/Civs-Air-Releases/releases/latest/download/SHA256SUMS.txt) · [Source code](https://github.com/Airomis/Civs-Air-Releases/releases/latest/download/Civs-Air-source.zip) · [Download RailSteam](https://github.com/Airomis/RailSteam-Releases/releases/latest/download/RailSteam.jar)

Civs-Air is derived from [Multitallented/Civs](https://github.com/Multitallented/Civs), originally licensed under the [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html). Original authorship and license notices are retained in the source archive.

## Installation

Use Paper 26.4/26.4.1 and Java 25 with Vault, a Vault-compatible economy provider (such as EssentialsX) and a permissions provider (such as LuckPerms). The JAR creates the Civs folder and installs 254 default files on first startup. The first run fills missing files while preserving existing settings. The JAR automatically installs the default configuration and all 173 building paste templates. Existing custom files are preserved. Freight depots are disabled by default.

## Updating

The server checks the latest public stable release at startup and logs the result. Operators or the console can run /cv update to download and verify the newer JAR into Paper's update folder. Restart normally to apply the staged update. Startup never installs an update automatically.
### Startup validation
Civs installs missing stock files automatically and checks the YAML, building templates and required Vault services. If a file cannot be restored or a required service is unavailable, Civs logs the problem and disables itself.
