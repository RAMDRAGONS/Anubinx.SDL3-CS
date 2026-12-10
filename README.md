# SDL3-CS

C# bindings for the [SDL3](https://github.com/libsdl-org/SDL) family of libraries, built against [Anubinx's SDL fork](https://anubinx.dev/anubis/SDL).

| Product | Usage | Package |
|---|---|---|
| [`SDL`](https://anubinx.dev/anubis/SDL/src/branch/anubinx) | `dotnet add package Anubinx.SDL3-CS` | [![NuGet](https://img.shields.io/nuget/v/Anubinx.SDL3-CS?label=nuget)](https://www.nuget.org/packages/Anubinx.SDL3-CS) |

Contributions to keep the bindings up-to-date with upstream changes are welcome. If you have improvements or updates, feel free to submit a pull request.

## Platform support

| Product         | `win-x64` | `win-arm64` | `osx-arm64` | `osx-x64` | `linux-x64` | `linux-arm64` | `ios`   | `android` |
|-----------------|-----------|-------------|-------------|-----------|-------------|---------------|---------|-----------|
| `SDL3-CS`       | &check;   | &check;     | &check;     | &check;   | &check;     | &check;       | &check; | &check;   |

## How to update SDL

SDL comes from the `anubinx` branch of [anubis/SDL](https://anubinx.dev/anubis/SDL), which carries Anubinx's changes on top of upstream SDL.

1. Merge upstream into the fork and push it. Merge rather than rebase, so the commits older SDL3-CS revisions point to stay reachable:
   ```sh
   git fetch upstream
   git switch anubinx
   git merge upstream/main
   git push origin anubinx
   ```
2. Ensure all submodules are correctly initialised:
   ```sh
   git submodule update --init --recursive
   ```
3. Check out `External/SDL` at the new `anubinx` commit and commit the submodule.
4. Regenerate C# bindings via:
   ```sh
   docker build -t 'sdl-gen' .
   docker run --rm -v .:/app -w /app -it sdl-gen
   ```
5. Push, then run the "Build Native" (`.github/workflows/build.yml`) workflow on the GitHub mirror. It opens an "Update native binaries" pull request here on the forge.

## How to release

Push a tag named after the version, such as `2026.1210.0`. The forge mirrors it to GitHub, where the "Deploy" (`.github/workflows/deploy.yml`) workflow packs `Anubinx.SDL3-CS` at that version and publishes it to nuget.org through Trusted Publishing.

## License

This code is released under [MIT](LICENCE).
