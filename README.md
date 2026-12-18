# XMM Package

A rootless Sileo meta-package for jailbroken iPhones, with a **XMM Package** page in Settings that credits every included tweak and shows its status.

Created by **Mohammad Yasin Bayat** ([@app-xmmai](https://github.com/app-xmmai)).

> **Status:** tested by the author, Mohammad Yasin Bayat.

## What it is

XMM Package is a Debian meta-package. By default it ships **no tweak binaries**. It depends on the original tweak packages, which Sileo installs from their own sources, and adds a credits and status page in Settings (via PreferenceLoader).

Removing it leaves the tweaks and their preferences in place.

| | |
|---|---|
| Package ID | `com.xmm.xmmpackage` |
| Architecture | `iphoneos-arm64` (rootless, files under `/var/jb`) |
| Target | iPhone 8 (A11), iOS 16.7.11, Dopamine / palera1n with ElleKit |
| Depends | `firmware (>= 16.0)`, `firmware (<< 17.0)`, `ellekit \| mobilesubstrate`, `preferenceloader`, `com.spark.snowboard` |
| Suggests | `dylv.liquidass` |

## Components

| Tweak | Author | Status |
|---|---|---|
| SnowBoard | SparkDev | Installed as a dependency from <https://sparkdev.me/> |
| Liquid (Gl)ass | dylv (winaviation-tweaks) | Optional. Source: <https://winaviation.github.io/repo/>. Needs AltList. Conflicts with `dylv.blurless`. Rootless build not confirmed |
| Liquid Siri | Thijs Mussig | Not included. Source-only project with no license published |
| GesturesXV | ETHN | Not included. Havoc lists iOS 15.0 - 15.7.5 only |
| VisibleIsland | ethxnn88 | Not included. Made for notched iPhones on iOS 16.0 - 16.6.1 |
| Little 16, iOS 27 Icon Pack | unknown | Not included. Original repos not identified |

See [COMPATIBILITY.md](COMPATIBILITY.md) for the evidence behind each line.

## Install

1. In Sileo, add the source `https://sparkdev.me/` (needed for SnowBoard).
2. Copy `xmm.package_1.2.1_arm64.deb` to the phone and open it in Sileo (or run `dpkg -i`).
3. Open **Settings > XMM Package** for credits and status.

Details: [INSTALL.md](INSTALL.md).

## Build

On Linux (for example Linux Mint) or macOS:

```bash
sudo apt install dpkg-dev        # Linux only
./build.sh 1.2.1
```

The output is `out/xmm.package_1.2.1_arm64.deb`. The build aborts if any file would land outside `/var/jb`.

## Verify tweaks against live repos

```bash
python3 scripts/resolve.py
./build.sh 1.2.2
```

`resolve.py` checks each package's ID, version, architecture, iOS range, paid status and conflicts, and adds only passing packages to `resolved.conf` (and so to Depends).

## Bundling tweak code (optional)

You can build a tweak from source and bundle it, with its license and credit, using `scripts/bundle-tweak.sh`. Only do this for code whose license allows redistribution. See [PACKAGING-CODE.md](PACKAGING-CODE.md).

## Repository layout

```
build.sh                 builds the .deb
core-depends.txt         dependencies written to the control file
resolved.conf            extra verified dependencies (from resolve.py)
extra-control.txt        Provides/Replaces/Conflicts for bundled tweaks
scripts/resolve.py       repo verification
scripts/bundle-tweak.sh  bundle a self-built tweak with license + credit
template/                files that go inside the package
  DEBIAN/                control template and scripts
  var/jb/                rootless payload (Settings page, icon, notices)
```

## Credits and licenses

- XMM Package: Mohammad Yasin Bayat ([@app-xmmai](https://github.com/app-xmmai)).
- Third-party tweaks belong to their authors and keep their own licenses. Keep every license file and the NOTICE when redistributing.
- Liquid (Gl)ass is CC BY-NC 4.0: credit is required and use must be non-commercial. Keep XMM Package free if you bundle it.
- SnowBoard is a closed binary from SparkDev and is not redistributed here.

## Disclaimer

Jailbreaking and installing tweaks is at your own risk. This project is not affiliated with Apple, Dopamine, ElleKit, Sileo or any tweak author.
