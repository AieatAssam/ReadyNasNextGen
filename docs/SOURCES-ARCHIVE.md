# Source archive (2026-11-28)

## What this archive is for

This archive holds the sources needed to rebuild or study firmware for the NETGEAR ReadyNAS Duo v1 and NV+ v1 (SPARC). It is a mirror. The original locations for these files are disappearing: NETGEAR deleted its GPL downloads for these models, and a RAIDiator 4.1.16 source bundle is not available anywhere we found.

Release asset names are the base names of the files listed below. For example, `buildroot-dl/MANIFEST.txt` is uploaded as `buildroot-dl-MANIFEST.txt`. The local folder layout is given by the relative paths in `SHA256SUMS`.

## Published files

| Asset name | What it is | Original URL | Where this copy was fetched from, and when | Size (bytes) | SHA-256 | Licence note |
|---|---|---|---|---|---|---|
| `RNR4_RND4_RND2_4.1.15_WW_src.zip` | NETGEAR RAIDiator 4.1.15 GPL source bundle (SPARC ReadyNAS) | https://www.downloads.netgear.com/files/GPL/RNR4_RND4_RND2_4.1.15_WW_src.zip | Wayback Machine capture 20190605123701 (https://web.archive.org/web/20190605123701id_/https://www.downloads.netgear.com/files/GPL/RNR4_RND4_RND2_4.1.15_WW_src.zip), fetched 2026-11-28. `unzip -tq` passes. The CDX length field for this capture is 461842131; the local file is 479683521 bytes, and the local size is the one listed here. | 479683521 | 770f6e6d19d5f3e78103fc709b40e0516c7007b4707d674afdbf8a08540b2c04 | GPL source bundle published by NETGEAR. |
| `RNR4_RND4_RND2_4.1.6_WW_src.zip` | NETGEAR RAIDiator 4.1.6 GPL source bundle (SPARC ReadyNAS). The relay module is built from this bundle. | http://www.downloads.netgear.com/files/GPL/RNR4_RND4_RND2_4.1.6_WW_src.zip (Wayback capture 20130510211411 exists for the same URL) | SourceForge, https://sourceforge.net/projects/officialnetgearfirmware/files/ReadyNAS/RNR4_RND4_RND2_4.1.6_WW_src.zip/download, fetched 2026-11-28 by `board/readynas-duo-v1/relay/build-module.sh`. SHA-256 matches the value pinned in that script. | 406994510 | 50527f397c77396d884283801f87bb6f3cf0d30eeab0222e323bd60d4e107314 | GPL source bundle published by NETGEAR. |
| `WAYBACK-INDEX.txt` | List of other RAIDiator 4.1.x GPL bundles that have HTTP 200 captures on the Wayback Machine, with timestamps, original URLs, sizes and capture URLs. Index only; none of those bundles are included. | https://web.archive.org/cdx/search/cdx?url=downloads.netgear.com/files/GPL/*&output=txt&filter=statuscode:200&collapse=urlkey (query used to build the index) | Generated from that CDX query, 2026-11-28. | 3170 | 7c57554a2dd195a4d3b0a280191311ad446c89a79808d4a3cf27d221cfb6bfd2 | Plain text index written for this archive. |
| `readynas_compile_environment.qcow.gz` | NETGEAR QEMU SPARC compile environment image (disk image, gzip-compressed) | https://www.readynas.com/download/development/readynas_compile_environment.qcow.gz | Fetched 2026-11-28 from the URL above by `board/readynas-duo-v1/relay/build-module.sh`. SHA-256 matches the value pinned in that script. | 399260012 | c2b27587e0e7767ccd8c99144bfeaba153a5bfeec2c096b923766a3b49c72b75 | NETGEAR build-environment image as distributed by NETGEAR for add-on developers. |
| `buildroot-dl-2026.08.1-readynasng.tar` | Buildroot download cache (`dl/`) from the completed ReadyNasNextGen build: 165 upstream source tarballs and their `.lock` files | Upstream URLs per package; see `buildroot-dl-MANIFEST.txt` | Packed 2026-11-28 from the build volume `rnng-work` (`/work/dl`); manifest generated 2026-11-28T22:54:55Z. | 511784960 | 592502ddfd1d366adc1fe34535b9bf1a3440d56f939de2c0e7bc78dad40df3c2 | Each upstream tarball is under its own licence. |
| `buildroot-dl-MANIFEST.txt` | Manifest for the download cache above (`sha256  size  path`, one line per file) | Not applicable (generated) | Source file `buildroot-dl/MANIFEST.txt`, generated 2026-11-28. | 16247 | dbbb58ccd01aec53048825c61eccdbbab131405fed59698b66258d3e4d0eb29f | Plain text, written for this archive. |
| `buildroot-7fdeadb-patched.tar.gz` | Buildroot source tree as used by the completed build (upstream commit 7fdeadb3b9f12f78e5fccca914d7fef47090ab9a, with the project patch `0001-arch-sparc-add-v7-variant.patch` applied in place; `buildroot/` top-level directory) | https://gitlab.com/buildroot.org/buildroot (upstream Buildroot repository) | Packed 2026-11-28 from the build volume `rnng-work` (`/work/buildroot`). See the README in the source folder for details. | 7490597 | ca9dea7b8ccbfe868ed11f1dca2eeb91ba69d853ad08c8b35021b44880eb47b8 | Buildroot is GPL-2.0-or-later; the project patch is part of the ReadyNasNextGen repository. |

Checksums for every file are also in `SHA256SUMS` (relative paths; verify with `shasum -a 256 -c SHA256SUMS` from a checkout of the archive folder).

## Not included

- RAIDiator 4.1.16 firmware binary. This is proprietary and is still available from NETGEAR at https://kb.netgear.com/000038792.
- The other Wayback Machine captures listed in `WAYBACK-INDEX.txt`. They are listed only, not downloaded.
- `cdx-raw.txt` and `dl-4.1.15.log`, which are working files from the download.
- `buildroot-src/README.txt`, which is a note about the Buildroot tree.

Note: the CDX "length" recorded for the 4.1.15 Wayback capture (461842131) is the size of the compressed stored record, not of the file; the zip itself is 479683521 bytes and passes `unzip -t`.

The files are assets of the release https://github.com/AieatAssam/ReadyNasNextGen/releases/tag/sources-archive-2026-11-28
