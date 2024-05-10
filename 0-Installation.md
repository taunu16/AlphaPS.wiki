# Getting server
***


## From Source (recommended)

### Requirements

**Nightly Rust is required!**

- [Rust](https://www.rust-lang.org/tools/install)

### Building

#### Manually

```sh
git clone https://github.com/taunu16/AlphaPS.git
cd AlphaPS
cargo build
```
Built binaries can be found in `target/debug/`

#### Using xtasks

```sh
cargo xtask run
```

#### To run it with automatic recompilation when any Rust files are changed

```sh
cargo xtask watch
```

## From Pre-built Binaries

Navigate to the [Releases](https://github.com/taunu16/AlphaPS/releases)
page and download the latest release for your platform.

# Usage

To begin using the server, you need to run both the SDK server and the game server.

If you installed from source, Rust's installer should have added .cargo/bin to your
path, so simply run the following:

```sh
gameserver
sdkserver
```

If you installed from pre-built binaries, navigate to the directory where you downloaded
the binaries and either a) double-click on the following executable names or b)
run the following in a terminal:

```sh
./gameserver
./sdkserver
```
When prompted, allow firewall access

# Connecting

## Version 2.2.51

[Get 2.3 beta client](https://autopatchos.starrails.com/client/Beta/20240501125700_dUBAjS7YiX9nF7mJ/StarRail_2.2.51.zip),
replace [mhypbase.dll](https://github.com/taunu16/AlphaPS/raw/main/mhypbase.dll)
file in your game folder, it will redirect game traffic (and disable in-game censorship)

## ~~Newer versions~~
~~[Download 2.1.54 client](https://bhrpg-prod.oss-accelerate.aliyuncs.com/client/beta/20240412115254_dlNGzfMHUtyJ8y9B/StarRail_2.1.54.zip)
 and [proxy](https://github.com/savaivan/SucroseProxy/releases/download/one/SucroseProxy-win-x64.exe), remove mhypbase.dll from game's folder and run proxy before starting game (allow firewall and accept titanum web proxy)~~