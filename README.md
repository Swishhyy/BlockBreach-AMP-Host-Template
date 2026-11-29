# BlockBreach AMP Host Template

Draft AMP Generic Module template for testing a BlockBreach dedicated server on Linux x86-64.

## Template and server build

AMP loads the template from this repository. The template describes how to install, launch, and stop the server. The game source can stay private. For the first test, copy an exported Linux server build directly into the AMP instance. The update manifest is empty until there is a stable source for the compiled server package.

## Add the template to AMP

1. In the AMP management instance, open **Configuration → Instance Deployment → Configuration Repositories**.
2. Add `Swishhyy/BlockBreach-AMP-Host-Template:main` and click **Fetch Latest**.
3. Refresh AMP and look for **BlockBreach Dedicated Server (Draft)** when creating an instance.
4. Under the new instance's application directory, place the full Linux build in `BlockBreach/server/`, including the Unity data folder and runtime files next to the executable. Preserve executable permissions. Keep persistent data in `BlockBreach/worlds/`, beside the server build directory.

For local template iteration, CubeCoders documents an alternative in the [Generic Module guide](https://github.com/CubeCoders/AMP/wiki/Configuring-the-%27Generic%27-AMP-module#adding-custom-templates-to-amp). Place the template files in `LOCAL-BlockBreach-main` under the ADS instance's `Plugins/ADSModule/DeploymentTemplates` directory and register `LOCAL/BlockBreach:main`.

## Build interface to confirm

These values define the proposed interface for the first dedicated build. Confirm them against that build before starting the AMP instance.

| Setting | Draft value |
| --- | --- |
| Linux executable | `BlockBreachServer.x86_64` |
| Working directory | `BlockBreach/server/` |
| Launch arguments | `--world "TestWorld" --port 41729 --save-dir ../worlds` |
| Network | One TCP game port, default `41729`. AMP passes the assigned port to the server. |
| Readiness | Emit `BlockBreach server ready` on standard output after the world loads and the server is listening. |
| Stop | Handle `SIGTERM` by saving the world and exiting. AMP waits up to 60 seconds. |

Prove the build outside AMP first. Start it without a local player, join from a matching client using direct IP, make a world edit, stop cleanly, and restart to verify that the edit persisted. Repeat through AMP with a non-default game port. Keep the world directory outside the install/update target when an update source is added.

The first pass targets direct IP. Steam server discovery, Workshop distribution, and automatic updates are future integration work.

## References

- [CubeCoders AMPTemplates](https://github.com/CubeCoders/AMPTemplates#readme)
- [AMP Config Generator](https://config.getamp.sh/)
