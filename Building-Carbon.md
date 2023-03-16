This following instructions were written for 🪟 Windows environments but Carbon can be built on 🐧 Linux hosts as well.
The project has been successfully built using:
  - Visual Studio 2019/2022 (🪟)
  - Visual Studio Code (🪟, 🐧)

## Preparing the buildroot

1. ⬇️ Clone [the project][1] on your machine.
2. 📂 Go to the `Tools\Build\win` folder.
3. 👟 Run `bootstrap.bat` for it to download all Rust-related DLLs.
4. 📒 Open the solution found in `Carbon.Core\Carbon.Core.sln`.
5. 🚀 Develop, build and have fun.

When building locally there a set of scripts that can help you during the development cycle, those scripts are located on the `Tools\Build\` folder, we have windows and linux scripts available.
To export your own artifacts locally, run the `Tools\Build\win\build_debug.bat` script.
This will create a `Releases` folder on project's root with the `.dll` and `.zip` files. 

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