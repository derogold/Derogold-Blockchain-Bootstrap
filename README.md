# DeroGold mainnet bootstrap

[Download the bootstrap](https://bootstrap.derogold.online/) to start a DeroGold node with an existing copy of the mainnet blockchain database. After startup, the daemon fetches blocks newer than the snapshot from its peers. The archive contains the node's `DB/` directory. It contains no wallet, private keys, or daemon executable.

## Current snapshot

| | Value |
|---|---|
| Last included block (index) | 2,973,819 |
| Block hash | `18d8ca10626bd74b2edc89107b91f61d12d8601b22104101b8880a813c57ab4e` |
| Archive size | 323,478,430,376 bytes (323.48 GB) |
| SHA-256 of the compressed archive | `279a176779d12dcf927a63a8070036a373dba8869ed443230bfbbde3a98a31d6` |

**Release check:** a node restored from the published archive caught up with a reference node. Both reported the same block hash at height 2,999,033.

## Download and restore

The Linux example uses Bash, curl, GNU tar, zstd and sha256sum. Allow space for both the compressed download and the extracted database, plus room for the chain to grow.

1. Download the versioned archive. Rerun this command from the same directory to resume an interrupted transfer.

   ```bash
   file=derogold-mainnet-bootstrap-h2973819-18d8ca10626b-20261127.tar.zst
   curl --fail --location --continue-at - --output "$file" "https://bootstrap.derogold.online/$file"
   ```

2. Verify the **compressed** file before extracting it. Continue only if the result is `OK`. On Windows, use `Get-FileHash -Algorithm SHA256` and compare the result with the digest above.

   ```bash
   printf '%s  %s\n' '279a176779d12dcf927a63a8070036a373dba8869ed443230bfbbde3a98a31d6' "$file" | sha256sum --check -
   ```

3. Extract to a **new** data directory. Run this as the user that runs the daemon. The command deliberately stops if the destination already exists.

   ```bash
   data_dir="$HOME/derogold-mainnet-h2973819"
   mkdir "$data_dir" && tar --zstd -xf "$file" -C "$data_dir"
   ```

4. Once extraction finishes successfully, stop any existing daemon cleanly. Start your mainnet daemon with the **parent** of `DB/` as its data directory:

   ```bash
   DeroGoldd --data-dir "$data_dir"
   ```

   Check that the daemon connects to peers and advances beyond block 2,973,819. Compare its progress with the [block explorer](https://explorer.derogold.online/). Keep your previous data directory until the replacement is working. To roll back, stop the new daemon and restart with your original settings.

## Checkpoints

[checkpoints.csv](https://bootstrap.derogold.online/checkpoints.csv) lists block heights and hashes. It is a separate download; it does not contain the blockchain database.

## Maintaining the download page

The static site lives in [site/](site/). The database archive and checkpoints are served separately and do not belong in Git. For a new snapshot, update the filename, block index, block hash, byte count and SHA-256 here and the corresponding fields in [site/index.html](site/index.html). Verify a restore and catch-up before switching the download. From outside the hosting network, check that the public page links to the new file and a byte-range request returns HTTP 206 with the expected total size. Retire the old public URL only after those checks pass.

[DeroGold website](https://derogold.com/) · [Block explorer](https://explorer.derogold.online/)
