# Native Apple Silicon build (M1 / macOS Sequoia)

Personal build of qBittorrent 5.3.2, tuned for an Apple Silicon Mac. Not
affiliated with the upstream project; keep it to yourself and review any change
before using it for anything important.

## What is different

| Area | Change |
| --- | --- |
| Build | `-O3 -flto -DNDEBUG -mcpu=apple-m1`, Ninja, arm64 only |
| Background | `NSAppSleepDisabled` + `NSDisableAutomaticTermination` in `dist/mac/Info.plist`, so App Nap stops throttling timers and network callbacks |
| Sleep / network change | `ReannounceWhenAddressChanged` default flipped to `true`; after sleep or a Wi-Fi/ethernet switch the external address changes and libtorrent otherwise keeps announcing the stale one |
| Disk I/O | `AsyncIOThreadsCount` 10 → 16, `CoalesceReadWrite` also on macOS, `PieceExtentAffinity` enabled |
| Sleep assertion | `PreventFromSuspendWhenDownloading/WhenSeeding` default to `true`, and the re-check interval dropped from 60 s to 5 s — the IOPMAssertion is now held seconds after a torrent starts |

## Building

```bash
brew install qt libtorrent-rasterbar boost ninja openssl@3 cmake

cmake -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH="$(brew --prefix qt);$(brew --prefix libtorrent-rasterbar);$(brew --prefix openssl@3)" \
  -DOpenSSL_DIR="$(brew --prefix openssl@3)/lib/cmake/OpenSSL" \
  -DCMAKE_CXX_FLAGS_RELEASE="-O3 -DNDEBUG -mcpu=apple-m1" \
  -DCMAKE_C_FLAGS_RELEASE="-O3 -DNDEBUG -mcpu=apple-m1" \
  -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=ON
cmake --build build --parallel "$(sysctl -n hw.ncpu)"
```

Two traps:

1. If `/usr/local` holds an Intel Homebrew, CMake picks the x86_64 `libcrypto` /
   `libssl` from there and the link fails. Point `OpenSSL_DIR` at the arm64
   `openssl@3` explicitly (as above).
2. Run `macdeployqt` **after every relink**, otherwise the binary keeps rpaths
   to Homebrew Qt while the bundle also contains a copy, and the app aborts with
   two Qt copies loaded:

   ```bash
   "$(brew --prefix qt)/bin/macdeployqt" build/qbittorrent.app -always-overwrite -libpath="$(brew --prefix)/lib"
   ```

Measurements below were taken on the 5.3.0 build with this same patch set; the
patches were reapplied unchanged on top of upstream 5.3.2 (65 commits, 200 files
changed between 5.3.0 and 5.3.2, none of the patch anchors moved).

## Clean A/B: same version, same toolchain

The 5.2.3 tag does **not** build against Homebrew's libtorrent 2.1.2 —
`storage_params::mapped_files` was removed in 2.1, so `customstorage.cpp` fails.
The honest comparison is therefore unmodified 5.3.0 vs this build, both compiled
here with the same Qt/libtorrent/compiler. The installed 5.2.3 binary is kept as
an external reference only.

| Build | Startup | RSS idle | Download | RSS during download | Sleep assertion |
| --- | --- | --- | --- | --- | --- |
| 5.3.0, unmodified, no flags | 0.45 s | 79 MB | 39.0 MB/s | 174–178 MB | none |
| 5.3.0, this build (LTO + patches) | 0.46 s | 71 MB | 35.9 MB/s | 171–177 MB | yes, ~9 s after start |
| Official 5.2.3 (external reference) | 0.36 s | 57 MB | 32.4 MB/s | 628–745 MB | none |

Reading these numbers honestly:

- Throughput is the same within noise (~36–39 MB/s on both). The link is the
  bottleneck; nothing in the tuning makes downloads faster, and nothing makes
  them slower either.
- Startup is the same. LTO and `-mcpu=apple-m1` buy ~8 MB of RSS here, not speed.
- The 4× lower RSS seen against 5.2.3 comes from the 5.3.0 codebase, not from
  the patches.
- The real wins are functional, not numeric: the app no longer gets App Napped
  into silence, it holds a sleep assertion while transferring, and it
  re-announces after the external address changes.

## Measurements (earlier, vs installed 5.2.3)

Same machine, fresh profile per run, Ubuntu 24.04.3 ISO torrent (legal, well
seeded), 3 samples of the startup and 2 interleaved rounds of the download test
per build.

| Build | Startup (median) | RSS idle | Download (median) | RSS during download |
| --- | --- | --- | --- | --- |
| Official 5.2.3 (universal) | 0.36 s | 57 MB | 32.4 MB/s | 628–745 MB |
| This build, no tuning (first compile) | 0.58 s | 115 MB | — | — |
| This build, M1 tune | 0.46 s | 71 MB | 33.7 MB/s | 159–165 MB |

Notes:

- Download throughput is within noise of the official build: on this line the
  link, not the client, is the limit.
- Memory during a download is ~4× lower (≈160 MB vs ≈700 MB). Part of that is
  likely 5.3.0 itself, not only the tuning.
- Startup is 0.1 s slower than the official 5.2.3 binary, which is built with a
  different Qt release; comparing against the same code compiled without the
  flags (0.58 s → 0.46 s, 115 MB → 71 MB) is the meaningful delta.

## UI with a large list

Synthetic torrents (valid bencode, no peers), profile pre-filled, then a clean
startup and 12–15 s of idle sampling:

| Build | Torrents | Startup | Idle CPU | RSS |
| --- | --- | --- | --- | --- |
| This build | 0 | 0.54 s | 0.6 % | 120 MB |
| This build | 300 | 0.43 s | 0.1 % | 132 MB |
| This build | 2000 | 0.43 s | 0.0 % | 118 MB |
| This build | 2000 + active download | 0.43 s | 35.9 % | 146 MB |
| Official 5.2.3 | 2000 + active download | 0.43 s | 39.8 % | 328 MB |

A 2000-row list costs essentially nothing when idle, and during an active
download the client is cheaper on both CPU and memory than 5.2.3. No list-update
throttling patch was needed: `TransferListModel::handleTorrentsUpdated` already
collapses updates when more than half the list changed, and the measurements do
not show a list-bound cost.

## Sleep assertion, verified

`pmset -g assertions` while downloading the test torrent, 15 s after launch:

```
pid <pid>(qbittorrent): NoIdleSleepAssertion named: "PMMacOS"
```

The official 5.2.3 build holds no assertion at all during the same download.

## Packaging

```bash
codesign --force --deep --sign - build/qbittorrent.app
mkdir -p dist/staging && cp -R build/qbittorrent.app dist/staging/
ln -s /Applications dist/staging/Applications
hdiutil create -volname "qBittorrent" -srcfolder dist/staging -ov -format UDZO dist/qBittorrent-m1.dmg
```

Ad-hoc signed, not notarized: first launch needs right-click → Open, or
`xattr -dr com.apple.quarantine /Applications/qbittorrent.app`.
