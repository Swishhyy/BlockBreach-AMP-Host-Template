# BlockBreach AMP Host Template

AMP Generic Module template for BlockBreach dedicated servers on Windows and Linux x86-64. The template is fetched from this repository. Windows can install or update from GitHub Releases. Linux uses a local Unity build.

## Add the template to AMP

1. Open **Configuration → Instance Deployment → Configuration Repositories** in the AMP management instance.
2. Add `Swishhyy/BlockBreach-AMP-Host-Template:main` and click **Fetch Latest**. If the repository is already registered, fetch it again.
3. Refresh AMP and create a **BlockBreach Dedicated Server** instance on a target that matches your build. Create a fresh instance for the first test so AMP applies the updated port definition and startup settings.

## Install or update Windows from GitHub Releases

Publish a GitHub release in this template repository and attach `BlockBreach-Server-Windows.zip`. Use that exact asset name on every release. The ZIP must contain `BlockBreachServer.exe`, `BlockBreachServer_Data/`, and the other build files at its root. When zipping `Builds/Server-Windows` for a new release, select the contents of the folder.

After publishing the release, click **Update** in the Windows AMP instance. AMP downloads the asset from the latest published release and extracts it into `BlockBreach/server/`. The game source repository can stay private. Assets published in this template repository's releases are public.

## Manual installation

For Linux or a private Windows build, copy the contents of the corresponding Unity build folder into `BlockBreach/server/` under the AMP instance directory.

| AMP target | Unity build | Executable relative to the instance directory |
| --- | --- | --- |
| Windows x86-64 | `Builds/Server-Windows` | `BlockBreach/server/BlockBreachServer.exe` |
| Linux x86-64 | `Builds/Server-Linux` | `BlockBreach/server/BlockBreachServer.x86_64` |

Use the matching client build when testing. On Linux, keep the executable bit set and make the files readable and the install and save directories writable by the AMP service account. For Steam discovery and SteamID verification on Linux, install SteamCMD and make its `linux64/steamclient.so` available to the AMP service account at `~/.steam/sdk64/steamclient.so`, as described in the server build's README. For containerized instances, the library must be accessible inside the container.

## Start, join, and verify saves

1. Set **World Name** in AMP. The default is `TestWorld`. For an existing world, stop the instance and copy the saved world into `BlockBreach/worlds/` before starting with that world's name.
2. Start from AMP. AMP starts the executable directly with standard input and output. Look for the server's `Open to friends at ...` message and the **Ready** state.
3. From **Multiplayer**, connect by address using the AMP host's reachable IP and the port shown by AMP. The default is **41729**. The same port number is used for TCP gameplay and UDP Steam queries. Forward both protocols for outside players.
4. Make a recognizable edit in the test world. Use AMP's **Stop** button, wait for it to finish, then start the server again and verify that the edit persisted. AMP sends the server's `stop` command so it can save before exiting. Use AMP's **Restart** button for a restart controlled by the panel.
5. For a port-mapping check, repeat with a different AMP-assigned game port and verify that the client connects to that port.

On first start the build creates `BlockBreach/server/config.txt` and `BlockBreach/server/permissions/`. Edit `config.txt` while stopped for settings such as server name, password, world mode, and player limit. The AMP launch arguments set the world name, port, and save directory. Back up `BlockBreach/worlds/`, `BlockBreach/server/config.txt`, and `BlockBreach/server/permissions/` before replacing a build.

The Windows release package was checked against the Windows build. A live AMP update, start, client join, and restart still need to be verified on a Windows AMP target.

## References

- [CubeCoders Generic Module guide](https://github.com/CubeCoders/AMP/wiki/Configuring-the-%27Generic%27-AMP-module)
- [CubeCoders AMPTemplates](https://github.com/CubeCoders/AMPTemplates#readme)
- [AMP Config Generator](https://config.getamp.sh/)
