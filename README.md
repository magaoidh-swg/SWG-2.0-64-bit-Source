# SWG 2.0 64-bit Source

A 64-bit Star Wars Galaxies client and a set of server modules, built on top of the
SWG Source project, released for the community to use, learn from and build on.

Created by **Malakai (Final)**. Built with Claude.

---

## What's in it

### Client (64-bit Windows)
- The SWG Source client ported to 64-bit (x64) Windows.
- Native DirectX 12 renderer (gl12), with automatic fallback to D3D9On12 or Vulkan (DXVK).
- HD texture support (4x packs) with a **Texture detail** setting.
- Volumetric clouds and storms, distant haze, sand and snow detail.
- Optional new ground detail, longer view distance.
- Shadows that never darken lights.
- Atmospheric flight support on the client side.
- UI texture fix for HD texture packs.
- Crash and freeze safety nets (texture mip fix, cloud shaders compiled off the main thread and cached).
- Build, packaging and smoke-test scripts.

Every graphics feature has an in-game setting.

### Server modules
- **Atmospheric flight**: fly your ship over planets, climb past the atmosphere to enter space,
  call your ship down to land near you ("Call Ship" / "Board" / "Send Ship Away"),
  stand up and walk around inside walkable ships while over a planet.
- **Hoth**: a full Hoth planet with Echo Base (SOE's original layout) on new terrain,
  arrival waypoints, travel and region tables.
- **Starship terminals**: launch into space from more starports, including a terminal on the
  Mensix Mining Facility landing pad on Mustafar.
- **Buff keeper**: buffs survive zoning, logging out and server restarts.
- Engine fixes for atmospheric flight (ship commands over planets, observing ships over planets,
  ship update tracking) and an optional public-address setting for servers behind NAT.

Test content, personal kits, accounts, keys, passwords and IP addresses are **not** included.

---

## Folder layout

```
client/
  0001-SWG-2.0-64-bit-client.patch   all client changes as one git patch
  swg-2.0-64bit-client.bundle        the same commit as a git bundle (branch swg2-x64)
server/
  patches/0001-dsrc-SWG-2.0-base-modules.patch   scripts, datatables and templates (swg-main/dsrc)
  patches/0002-src-SWG-2.0-engine.patch          C++ server engine changes (swg-main/src)
  serverdata/terrain/                            Hoth terrain (hoth.trn + height maps)
  serverdata/string/en/atmo_flight.stf           atmospheric flight menu strings
content/
  client/hoth_planet.tre             client-side Hoth (terrain, planet, map, strings, UI)
SERVER_CONFIG.md                     the config settings these features use
```

---

## Building the client

Base: [SWG-Source/client-tools](https://github.com/SWG-Source/client-tools), commit `949451032`
(Merge pull request #18).

```bash
git clone https://github.com/SWG-Source/client-tools.git
cd client-tools
git checkout 949451032
# either apply the patch ...
git am --keep-cr ../client/0001-SWG-2.0-64-bit-client.patch   # --keep-cr matters: many files use CRLF
# ... or fetch the bundle
git fetch ../client/swg-2.0-64bit-client.bundle swg2-x64:swg2-x64
git checkout swg2-x64
```

Then build with Visual Studio 2022 (v143 toolset, x64) from a Developer Command Prompt:

```
msbuild src\build\win32\swg_x64.proj /t:Build     # fetches D3DX / DXC on first run, builds the client
msbuild src\build\win32\swg_x64.proj /t:Package   # packages the game folder
msbuild src\build\win32\swg_x64.proj /t:SmokeTestX64
```

See `src/engine/client/application/Direct3d12/DESIGN.md` for how the DirectX 12 renderer works.

**Content key:** `ContentKey.h` ships with an all-zero key. If you protect your own download,
put your own 32 random bytes in `cs_partA` (the key is `cs_partA[i] ^ cs_partB[31 - i]`)
and encrypt your files with the same key.

You need your own legal copy of the Star Wars Galaxies game files. Add
`content/client/hoth_planet.tre` to your client's search tree list, for example:

```
[SharedFile]
	searchTree_00_20=hoth_planet.tre
```

---

## Building the server

Base: [SWG-Source/swg-main](https://github.com/SWG-Source/swg-main) with these submodule commits:

| repo | commit |
|---|---|
| swg-main | `91f0357` |
| dsrc | `e3aac29b5` |
| src | `7d2159a3` |
| serverdata | `3ee03ed34` |
| exe | `4c5a762` |

```bash
PKG="/path/to/SWG 2.0 64-bit Source"   # where you unpacked this package
cd swg-main
git -C dsrc apply -p2 "$PKG/server/patches/0001-dsrc-SWG-2.0-base-modules.patch"
git -C src  apply     "$PKG/server/patches/0002-src-SWG-2.0-engine.patch"
cp "$PKG"/server/serverdata/terrain/hoth*     serverdata/terrain/
cp "$PKG"/server/serverdata/string/en/*.stf   serverdata/string/en/
```

(The dsrc patch paths start with `dsrc/`, hence `-p2` inside the dsrc repo.)

Then run the normal SWG Source build: compile the C++ (`src`), compile the Java scripts,
datatables and object templates, and rebuild the CRC string tables so `hoth` and the new
templates are registered. Add the config settings from `SERVER_CONFIG.md` and restart.

---

## Credits

- **Malakai (Final)**: creator of SWG 2.0 64-bit.
- The **SWG Source** project and its contributors, for the client-tools and swg-main code
  this is built on.
- Built with Claude (Anthropic).

Star Wars Galaxies is the property of its owners. This project contains no game client files
of its own beyond what is needed for the new Hoth content; you need a legal copy of the game.

*"SWG has to come to an end, but the legacy lives on."*
