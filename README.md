# BlockBreach AMP Host Template

AMP Generic Module template for BlockBreach dedicated servers on Windows and Linux x86-64. The template is fetched from this repository. Windows and Linux can install or update from GitHub Releases.

## Add the template to AMP

1. Open **Configuration → Instance Deployment → Configuration Repositories** in the AMP management instance.
2. Add `Swishhyy/BlockBreach-AMP-Host-Template:main` and click **Fetch Latest**. If the repository is already registered, fetch it again.
3. Refresh AMP and create a **BlockBreach Dedicated Server** instance on a target that matches your build. Create a fresh instance for the first test so AMP applies the updated port definition and startup settings.

## Install or update from GitHub Releases

Each release carries two assets. AMP chooses the ZIP for the OS running the instance and extracts it into `BlockBreach/server/`.

| AMP target | Unity build folder | Release asset | Executable at ZIP root |
| --- | --- | --- | --- |
| Windows x86-64 | `Builds/Server-Windows` | `BlockBreach-Server-Windows.zip` | `BlockBreachServer.exe` |
| Linux x86-64 | `Builds/Server-Linux` | `BlockBreach-Server-Linux.zip` | `BlockBreachServer.x86_64` |

In Unity, use **BlockBreach → Build → Linux dedicated server** to export the Linux build. ZIP the contents of each build folder so the executable, `BlockBreachServer_Data/`, and the Unity runtime files are directly inside the ZIP. Keep the asset filenames exact on every release. Attach both ZIPs to the same regular GitHub release so installations on both platforms can update from the latest release.

After publishing, fetch the latest template in ADS and use **Update** on the AMP instance. On Linux, the update also marks the server binary executable. The game source repository can stay private. Release assets in this template repository are public.

## Manual installation

For private builds, copy the contents of the corresponding Unity build folder into `BlockBreach/server/` under the AMP instance directory.

Use the matching client build when testing. On Linux, keep the executable bit set and make the files readable and the install and save directories writable by the AMP service account. For Steam discovery and SteamID verification on Linux, install SteamCMD and make its `linux64/steamclient.so` available to the AMP service account at `~/.steam/sdk64/steamclient.so`, as described in the server build's README. For containerized instances, the library must be accessible inside the container.

## Start, join, and verify saves

1. Set **World Name** in AMP. The default is `TestWorld`. For an existing world, stop the instance and copy the saved world into `BlockBreach/worlds/` before starting with that world's name.
2. Start from AMP. AMP starts the executable directly with standard input and output. Look for the server's `Open to friends at ...` message and the **Ready** state.
3. From **Multiplayer**, connect by address using the AMP host's reachable IP and the port shown by AMP. The default is **41729**. The same port number is used for TCP gameplay and UDP Steam queries. Forward both protocols for outside players.
4. Make a recognizable edit in the test world. Use AMP's **Stop** button, wait for it to finish, then start the server again and verify that the edit persisted. AMP sends the server's `stop` command so it can save before exiting. Use AMP's **Restart** button for a restart controlled by the panel.
5. For a port-mapping check, repeat with a different AMP-assigned game port and verify that the client connects to that port.

On first start the build creates `BlockBreach/server/config.txt` and `BlockBreach/server/permissions/`. Edit `config.txt` while stopped for settings such as server name, password, world mode, and player limit. The AMP launch arguments set the world name, port, and save directory. Back up `BlockBreach/worlds/`, `BlockBreach/server/config.txt`, and `BlockBreach/server/permissions/` before replacing a build.

The Windows release package was checked against the Windows build. A live AMP update, start, client join, and restart still need to be verified on both target platforms.

## References

- [CubeCoders Generic Module guide](https://github.com/CubeCoders/AMP/wiki/Configuring-the-%27Generic%27-AMP-module)
- [CubeCoders AMPTemplates](https://github.com/CubeCoders/AMPTemplates#readme)
- [AMP Config Generator](https://config.getamp.sh/)
