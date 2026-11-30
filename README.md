# BlockBreach AMP Host Template

AMP Generic Module template for BlockBreach dedicated servers on Windows and Linux x86-64. The template is fetched from this repository. Install a build from Unity on the AMP target before starting the instance.

## Add the template to AMP

1. Open **Configuration → Instance Deployment → Configuration Repositories** in the AMP management instance.
2. Add `Swishhyy/BlockBreach-AMP-Host-Template:main` and click **Fetch Latest**. If the repository is already registered, fetch it again.
3. Refresh AMP and create a **BlockBreach Dedicated Server** instance on a target that matches your build. Create a fresh instance for the first test so AMP applies the updated port definition and startup settings.

## Install the build

Copy the **contents** of the build folder into `BlockBreach/server/` under the AMP instance directory. Create the directory if needed. On Windows, the test archive wraps its contents in a `Server-Windows/` directory. Extract that directory's contents so the executable is at `BlockBreach/server/BlockBreachServer.exe`. Keep the Unity data directory, player library, runtime directories, and `steam_appid.txt` beside the executable.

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

Installation is manual while there is no server download endpoint. The Windows paths and launch settings were checked against the supplied Windows build. A live AMP start, client join, and restart test still need to run on the matching target.

## References

- [CubeCoders Generic Module guide](https://github.com/CubeCoders/AMP/wiki/Configuring-the-%27Generic%27-AMP-module)
- [CubeCoders AMPTemplates](https://github.com/CubeCoders/AMPTemplates#readme)
- [AMP Config Generator](https://config.getamp.sh/)
