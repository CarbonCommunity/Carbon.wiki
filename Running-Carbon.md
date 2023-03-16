## Flavors
Carbon has three different main flavors.

- 🥇 [Production]: the most stable version,
- 🥈 [Staging]: the preview version, could be unstable,
- 🥉 [Development]: the bleeding edge, where new things are born 🍼.

In general most people is advised to get the latest stable version which is the only one considered to be production ready.

## How to install
1. Download the latest version of Carbon from Carbon's Github [release page][2].
2. Unzip the archive to the root of your Rust Dedicated Server.
3. Restart the server and enjoy 🎉.

⚠️ If you are installing on a 🐧 Linux host you will need to execute the `carbon/tools/environment.sh` script before starting your server.
This script will prepare the `LD_LIBRARY_PATH` and `LD_PRELOAD` env to execute Unity Doorstop automatically.
Update your scripts to always source `source carbon/tools/environment.sh` before starting the game server.

#### Pterodactyl
1. Download [this file][3] and save it locally as `egg-rust-carbon.json`.
2. Open your Pterodactyl admin panel and go to the `Nests` section.
3. Click `Import Egg` and browse for the file you've just downloaded.
4. Select `Rust` as your `Associated Nest` and import.

From here you can build a new Rust server with Carbon as your selected egg.

The source code for this egg is also [available on Github][4].
For help and support, join [Carbon's Discord server][discord] and `@RustRadio`.


[1]: https://github.com/Carbon-Modding/Carbon.Core
[2]: https://github.com/Carbon-Modding/Carbon.Core/releases/latest
[3]: https://raw.githubusercontent.com/jondpugh/Carbon-Ptero/main/egg-rust-carbon.json
[4]: https://github.com/jondpugh/Carbon-Ptero
[5]: https://carboncommunity.gitbook.io/docs/core/hooks/carbon-hooks
[6]: https://carboncommunity.gitbook.io/docs/core/hooks/incompatible-hooks

[production]: https://github.com/Carbon-Modding/Carbon.Core/releases/latest
[staging]: https://github.com/Carbon-Modding/Carbon.Core/releases/tag/staging_build
[development]: https://github.com/Carbon-Modding/Carbon.Core/releases/tag/develop_build

[discord]: https://discord.gg/eXPcNKK4yd
[documentation]: https://carboncommunity.gitbook.io/docs