# Civs-Air for Paper

## [⬇ Download civs-1.11.6.jar](https://github.com/Airomis/Civs-Air-Releases/releases/latest/download/civs-1.11.6.jar)

**Click the link above to download the latest plugin directly.** GitHub’s green **Code → Download ZIP** button downloads the repository files instead.

Stop Paper, put **civs-1.11.6.jar** in the **plugins** folder, then start Paper. Back up existing data before upgrading.

[Release notes](https://github.com/Airomis/Civs-Air-Releases/releases/latest) · [Checksums](https://github.com/Airomis/Civs-Air-Releases/releases/latest/download/SHA256SUMS.txt) · [Source code](https://github.com/Airomis/Civs-Air-Releases/releases/latest/download/Civs-Air-source.zip) · [Download RailSteam](https://github.com/Airomis/RailSteam-Releases/releases/latest/download/RailSteam.jar)

Civs-Air is derived from [Multitallented/Civs](https://github.com/Multitallented/Civs), originally licensed under the [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html). Original authorship and license notices are retained in the source archive.

## Installation

Use Paper 26.4/26.4.1 and Java 25. Civs includes its own economy, so EssentialsX and Vault are optional. LuckPerms remains supported for permission management. The JAR creates the Civs folder and automatically installs defaults and the bundled building paste templates while preserving existing custom files. Fresh installs enable player town warfare and NPC raids. NPC raid block damage and Freight Depots are disabled by default.

## Rail cargo

The Receiving Dock exchanges cargo with a town Warehouse through chests and hoppers. With RailSteam enabled, park a train on a Hold Rail inside the dock to unload directly into sorted Warehouse storage. Visitors can deliver quest cargo. Dock and town owners can also unload regular stock.

Sale Bays start in sales-only mode. Use /cv sale quests on to offer delivery quests and process them first, /cv sale quests sales-first to prioritize sales, or /cv sale quests off for sales-only mode. The former Coaling Tower and Ender Pearl Depot are retired.

## Civs books

With starter books enabled, players get one Civs book on their first server join. Use /cv book for a replacement.

## Economy and existing balances

Starting with v2026.12.25.2, new Civs economy accounts start at 500 coins by default. On upgrade, existing Civs accounts below 500 receive a one-time 500-coin payment.

Civs uses its built-in economy by default. Use /balance and /pay <player> <amount>. Operators can give, take or set funds with /eco <give|take|set> <player> <amount>.

The economy settings in plugins/Civs/config.yml are:

```yaml
economy:
  internal-enabled: true
  starting-balance: 500.0
  migrate-existing-balances: true
```

For an existing EssentialsX server, retain plugins/Essentials/userdata until the first Civs economy startup has successfully imported the balances. Civs preserves existing UUID accounts and full decimal precision and marks the migration complete so it cannot credit the same legacy funds again.

To use another economy, set internal-enabled to false and install Vault with a compatible economy provider. If Vault is installed with the internal economy enabled, Civs makes its economy available to Vault-compatible plugins. LuckPerms also works with Civs without Vault.

## Updating

The server checks the latest public stable release at startup and logs the result. Operators or the console can run /cv update to download and verify the newer JAR into Paper's update folder. Restart normally to apply the staged update. Startup never installs an update automatically.
### Startup validation
Civs installs missing stock files automatically and checks the YAML, building templates and required services for the selected economy mode. If a required file cannot be restored or the selected external economy is unavailable, Civs logs the problem and disables itself.
