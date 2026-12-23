# Civs-Air — public releases

[Fresh install ZIP](https://github.com/Airomis/Civs-Air-Releases/releases/download/v2026.12.23.1/Civs-Air-2026.12.23.1-install.zip) · [Upgrade JAR](https://github.com/Airomis/Civs-Air-Releases/releases/latest/download/civs-1.11.6.jar) · [Release notes and checksums](https://github.com/Airomis/Civs-Air-Releases/releases/latest) · [Corresponding source](https://github.com/Airomis/Civs-Air-Releases/releases/latest/download/Civs-Air-source.zip)

Civs-Air is derived from [Multitallented/Civs](https://github.com/Multitallented/Civs), originally licensed under the [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html). Original authorship and license notices are retained in the source archive.

## Installation

Use Paper 26.4/26.4.1 and Java 25 with Vault and an economy plugin. For a fresh installation, stop Paper and extract the installation ZIP into the plugins directory. Check that plugins/civs-1.11.6.jar and plugins/Civs/config.yml are present alongside the supplied menus and item definitions, then start Paper. A JAR-only fresh installation can cause G:DOOR and G:FENCE errors. Back up existing servers and merge missing files without overwriting custom settings or player data. Freight depots are disabled by default.

## Updating

The server checks the latest public stable release at startup and logs the result. Operators or the console can run /cv update to download and verify the newer JAR into Paper's update folder. Restart normally to apply the staged update. Startup never installs an update automatically.