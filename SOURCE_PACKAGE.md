# Original source package

This repository preserves the user-supplied SWG 2.0 64-bit Source package by **Malakai (Final)**, shared with permission to use and improve it. Original README, credits, client patch/Git bundle, server patches and supplied content are retained.

This is an independent repository. It does not update the Old Flurry launcher or public asset feed. The original package is preserved here; later Old Flurry integration fixes are not part of this upstream snapshot.

The client bundle requires upstream SWG-Source/client-tools commit `949451032647e45e42c3aaef3f41b132c8af36e3`. Follow README.md to obtain the base and apply the package. This repository is not a complete standalone checkout or a ready-to-play game client.

Original ZIP SHA-256: `F607C6B1F283586DBAE6A21462E7B405890DC3C539A4BD43CF0FACD3D6764DBB`.

Original package authorship and third-party rights remain as documented in the source. No additional license is asserted.

## Fixes on top of the package

The original files above stay unchanged. Fixes to the client come as numbered patches in `client/`, to apply in order after `0001`:

```bash
git am --keep-cr ../client/0001-SWG-2.0-64-bit-client.patch   # or fetch the bundle (branch swg2-x64)
git am --keep-cr ../client/0002-Keep-packed-windows-in-place-when-the-interface-scale-changes.patch
```

- `0002`: the experience bar no longer jumps to the middle of the screen when the interface scale changes (issue #1).
