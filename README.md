# DeroGold mainnet bootstrap

[bootstrap.derogold.online](https://bootstrap.derogold.online/) publishes ready database snapshots for DeroGold nodes. The compact floor database is the default deployment; the full-history archive remains available for operators that need old raw block bodies.

## Ready compact database

| | Value |
|---|---|
| History floor | 2,700,000 |
| Snapshot top | 2,999,561 |
| Snapshot top hash | `4e511b37af2e177c9a3f517e4a543c8f4be3323364f38de36a1c295319aafad1` |
| Download | 43,986,181,779 bytes in 41 chunks |
| Archive SHA-256 | `a98087f82d7e4a64f10db64d39fe300515312ed6a333ff9b0cbf4573b70a27c7` |

The normal restore downloads the ready database from GitHub Release assets first, with `bootstrap.derogold.online` as fallback. It verifies every chunk and the concatenated archive while streaming extraction. It does not write a second 44 GB archive file and does not reconstruct 1.299 billion database rows.

```bash
git clone https://github.com/derogold/derogold-floor-bootstrap.git
cd derogold-floor-bootstrap
./build-image.sh
./download-ready-db.py ./ready-db --jobs 4
./restore-ready-db.sh ./ready-db ./data
./run-node.sh ./data
```

Allow 100 GB during installation. After the node has opened, synchronized and passed your checks, the downloaded chunks can be removed to reclaim 43.99 GB. Keep any old node database until the replacement is proven.

The ready database was restored from its public-format chunks on Kobe, cold-opened by the pinned daemon, synchronized to the live network and matched two reference nodes at canonical height 2,999,573.

## Full-history archive

The full-history snapshot is for services that need raw blocks from before height 2,700,000.

| | Value |
|---|---|
| Last included block | 2,973,819 |
| Block hash | `18d8ca10626bd74b2edc89107b91f61d12d8601b22104101b8880a813c57ab4e` |
| Archive size | 323,478,430,376 bytes |
| Archive SHA-256 | `279a176779d12dcf927a63a8070036a373dba8869ed443230bfbbde3a98a31d6` |

```bash
file=derogold-mainnet-bootstrap-h2973819-18d8ca10626b-20261127.tar.zst
curl --fail --location --continue-at - --output "$file" \
  "https://bootstrap.derogold.online/$file"
printf '%s  %s\n' \
  '279a176779d12dcf927a63a8070036a373dba8869ed443230bfbbde3a98a31d6' \
  "$file" | sha256sum --check -
data_dir="$HOME/derogold-mainnet-h2973819"
mkdir "$data_dir" && tar --zstd -xf "$file" -C "$data_dir"
DeroGoldd --data-dir "$data_dir"
```

## Source package and reproducibility

The lower-level floor-state source package remains published for builders and independent reproduction: 679 output chunks and 621 key-image chunks, 61,296,590,852 compressed bytes. It is deliberately not the normal user restore path. See [`derogold/derogold-floor-bootstrap`](https://github.com/derogold/derogold-floor-bootstrap#source-package-and-reproducibility).

## Checkpoints

[checkpoints.csv](https://bootstrap.derogold.online/checkpoints.csv) lists block heights and hashes. It is separate from both database downloads.

## Maintaining the page

The static site lives in [site/](site/). Large archives and chunks are served separately. Before changing the recommended download, verify all remote asset sizes, hashes, HTTP byte ranges, a from-scratch restore, daemon cold-open, live catch-up and canonical block-hash equality. Do not retire the previous URL or database until rollback is proven.

[DeroGold website](https://derogold.com/) · [Block explorer](https://explorer.derogold.online/)
