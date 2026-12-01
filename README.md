# BlockBreach AMP Host Template

Add `Swishhyy/BlockBreach-AMP-Host-Template:main` under AMP's **Configuration Repositories**, then select **Fetch Latest**. The template is **BlockBreach Dedicated Server**.

The application update installs the latest published GitHub release. The v0.4.0 release provides `BlockBreach-Server-Linux.zip` and `BlockBreach-Server-Windows.zip`. Each archive contains the server executable and Unity data folder at its root. AMP extracts them into `BlockBreach/server/`, applies the executable bit on Linux, and seeds `config.txt` only if it is missing.

## Linux runtime dependencies

Template config version 12 adds GTK 3 to the AMP Debian container for Unity App UI. After fetching the template, update the AMP instance so it can reprovision the container, then run the game application's Update stage to download the Steamworks runtime via SteamCMD. The updater installs the 64-bit Steam client library to the AMP service user's `~/.steam/sdk64/`. Check the update log for both Steamworks stages. If SteamCMD is unavailable, the game can still start in direct-IP mode without Steam listing or identity verification.

## Recover an existing instance from the `--main` manifest error

1. Back up the world saves, `config.txt`, and the permissions directory. Fetch the configuration repository and check the deployment log for a successful fetch.
2. On the ADS host, verify that `Plugins/ADSModule/DeploymentTemplates/Swishhyy-BlockBreach-AMP-Host-Template-main/blockbreachconfig.json` exists relative to the ADS instance directory.
3. If the failed task still points at `DeploymentTemplates/--main/`, check the affected instance's `Meta.OriginalSource` in `GenericModule.kvp`. If the value is missing or wrong, stop that game instance and ADS. As the AMP service user, run the following commands with the actual AMP instance IDs, then retry the instance upgrade from ADS.

   ```sh
   ampinstmgr reconfigure <game-instance-id> +GenericModule.Meta.OriginalSource Swishhyy-BlockBreach-AMP-Host-Template-main
   ampinstmgr start <ads-instance-id>
   ```

4. If the existing instance still resolves to `--main` with the correct source, keep it and its backup intact. Try the refreshed template in a separate test instance and check the ADS deployment log before moving saved data.

[CubeCoders source repair example](https://discourse.cubecoders.com/t/startup-issue-with-minecraft-bedrock-cant-update-the-bedrock-version/29355?page=2) · [Matching custom template lookup error](https://discourse.cubecoders.com/t/unable-to-upgrade-own-custom-instance-state-3/43504)
