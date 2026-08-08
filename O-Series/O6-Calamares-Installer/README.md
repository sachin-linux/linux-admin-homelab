## O6 - Calamares Installer

### Why it Matters

CIPHER's ISO has been live-only since O3 - it boots into a working desktop but never writes anything to disk. Real distros (Kali, Ubuntu, Mint) ship one ISO that does both: try it live, or install to disk. This module adds that second half using Calamares, the installer framework already useb by Kali, Manjaro, and KDE Neon, so CIPHER configures an existing framework instead of building an installer from scratch.

### Key Concepts

| Components | Purpose |
|---|---|
| `calamares` | Base installer framework - sequence of pluggable modules | 
| `calamares-settings-debian` | Debian/Kali-flavoured default configs, forked and rebranded later in O7 | 
| `/etc/calamares/settings.conf` | Master file listing which modules run and in what order | 
| `/etc/calamares/modules/*.conf` | Per-step config (`partition.conf` , `branding.conf`, etc.) |
| Live session as install source | Calamares runs as a normal app inside the booted live desktop and copies the running live filesystem onto the target disk - O3's live-build output becomes the install source |

### Core Commands

```bash 
# Add Calamares to the live-build packages list
echo -e "calamares\ncalamares-settings-debian" | sudo tee -a config/package-lists/cipher.list.chroot

# Full rebuild
sudo lb clean
sudo lb build

# Confirm Calamares is present in the live session
which calamares
```

### Scenarios Practised

## Scenario 1 - Wrong project directory

- **Problem:** `nano config/package-lists/cipher.list.chroot` failed with `No such file or directory`.
- **Investigate:** `ls config/package-lists/` also failed - confirmed via `pwd`/`ls` that the actual live-build root was nested one level deeper than assumed (`cipher-linux/cipher-linux-build`, not `cipher-linux/`).
- **Fix:** `cd`'d into the correct nested project directory before editing.
- **Key Lesson:** Confirm the actual working directory with `pwd` / `ls` before assuming a project's folder layout, especially on multi-project drives. 

## Scenario 2 - Missing config stage stamp

- **Problem:** `lb build` failed with `E: the following stage is required to be done first: config`, even though `config/` on disk was fully intact with correct O3 settings.
- **Investigate:** Checked `.build/` and found on `config` stamp file - live built staqe tracker was desynced from the actual filesystem state, the same class of issue as O5 Sceanrio 3.
- **Fix:** `sudo touch .build/config` to recreate just the stamp, rather than re-running `lb config` blind and risking a reset of tuned settings.
- **Key Lesson:** When config files are verified intact but live-build still complains a stage isn't done, the tracker (`.build/`) is lying, not the config - fix the marker, not the source.

## Sceanrio 3 - Repo had no index metadata

- **Problem:** `lb build` failed with `E: Unable to locate package cipher-welcome`, despite the `.deb` being present in `cipher-repo` and the source correctly listed in `config/archives/cipher.list.chroot`.
- **Investigate:** Confirmed the sources entry and GPG key were both correctly written into the chroot (`chroot/etc/sources.list.d/cipher.list`). Checked `curl http://localhost:8000/dists/stable/Release` - empty response. The repo directory had no `Release` or `Packages` index at all, so apt couldn't discover any packages in it, even ones physically present in `pool/`. 
- **Fix:** Generated proper index metadata with `apt-ftparchive` (`Packages`, `Packages.gz`), then generated and GPG-signed a `Release` file (`Release.gpg` + `InRelease`) using the existing CIPHER signing key. Restarted the python3 -m http:server` process serving the repo, since it wasn't picking up newly-created files/folders live.
- **Key Lesson:** A `.deb` sitting a folder is not a repo - apt only trusts what's listed in signed index files. **Flaggin for follow-up** O5's notes describe the repo as already built and verified via `reprepro` end-to-end (including `unsquashfs` checks). Worth confirming whether today's `cipher-repo` path is the same one `reprepro` was managing, or a second/duplicate path - since a `reprepro` -managed repo shouldn't be missing its index.

## Scenario 4 - Stale stage caching after the repo fix

- **Problem:** Even after fixing the repo, a rebuild risked reusing the earlier failed resolution instead of re-checking the now-working repo.
- **Investigate:** Same stage-tracker pattern as Scenario 2 - `.build/chroot_archives`, `chroot_package-lists.install`, and `chroot_install-packages.install` stamps were marking those stages "already done" from the failed run.
- **Fix:** Removed those three stamps files to force live-build to re-resolve packages against the fixed repo.
- **Key Lesson:** Any fix made mid-pipeline (repo, mirror, package list) needs its downstream stage stamps cleared, or live-build will silently reuse pre-fix results.

## Scenario 5 - `nodev` mount blocking package installs (recurring)

- **Problem:** Same class of failure as O5 Scenario 4 - build drive auto-mounted with `nodev`.
- **Investigate:** `mount | grep Games` confirmed `nodev` present again (this flag isn't persistent-safe - it resets on remount/reboot).
- **Fix:** `sudo mount -o remount,dev /run/media/neo/Games`.
- **Key Lesson:** `nodev` on this drive is not a one-time fix - check it at the start of every build session, not just the first time it breaks something.

### Verification Chain

1. `curl http://localhost:8000/dists/stable/Release -> empty, confirmed repo had no index metadata
2. Generated `Packages` / `Release` / `InRelease` with `apt-ftparchive` + GPG signing
3. Restarted the HTTP server, re-ran `curl` -> full signed `Release` file with checksums returned
4. Cleared stale `.build/` stamps, reran `sudo lb build` -> `Build completed successfully`
5. Booted the new `.iso` in VirtualBox, confirmed boot menu timestamp matched the exact rebuild time
6. In the live session: `which calamares` -> `/usr/bin/calamares`
7. Launched Calamares from the desktop, confirmed full flow renders (Welcome -> Location -> Keyboard -> Partitions -> Users -> Summary -> Install -> Finish)

### Key Commands Table 

| Command | Purpose |
|---|---|
| `curl -s <repo-url>/dists/<codename>/Release` | Verify a repo actually has index metadata, not just files | 
| `apt-ftparchive packages pool/ > .../Packages` | Generate a repo's package index | 
| `apt-ftparchive -c <conf> release <dists-dir>` | Generate a repo's Release file | 
| `gpg --clearsign --output InRelease Release` | Sign a repo's Release file for apt trust | 
| `sudo touch .build/<stage>` | Manually mark a live-build stage complete when its stamp is desynced from real state | 
| `rm .build/chroot_archives .build/chroot_package-lists.install .build/chroot_install-packages.install` | Force live-build to re-resolve packages against a fixed repo | 
| `which calamares` | Confirm the installer package actually landed in the live filesystem | 

### Golden Rules 

- A file existing in a repo folder means nothing to apt without signed index metadata - always verify with a raw `curl` to the repo's `dists/` path, not just checking the `.deb` is there.
- `.build` stage stamps can desync from real filesystem state in either direction - missing when work is done, or present when it isn't. trust `curl` / `ls` /timestamps over stage messages.
- Any fix to a repo, mirror, or package list needs matching downstream stage stamps cleared, or the next build silently reuses stale results.
- `nodev` on the external build drive is a recurring, not one-time, check.
- Functional plumbing (O6) and branding (O7) stay deliberatley seperate - don't let "it still looks like Debian" block confirming "does it actually work."

### Skills Gained 

- Diagnosing an apt repo that "has the files" but isn't actually functioning as a repo
- Generating and GPG-signing apt repo index metedata directly with `apt-ftparchive`
- Debugging `live-build` stage-stamp desync beyond the bootstrap/binary cases seen in O5 (config stage, archives stage)
- Wiring Calamares into an existing live-build pipeline as a chroot package
- Verifying a rebuilt ISO is actually the one being booted (timestamp cross-check against `lb build` output)

### Environment Used

| Component | Detail |
|---|---|
| Host Machine | Kali Linux | 
| Build Tool | `live-build 20250814+kali3` | 
| Key Tools | `apt-ftparchive`, `gnupg`, `python3 -m http.server`, `calamares`, `calamares-settings-debian` |
| Build Storage | External ext4 drive (`/run/media/neo/Games`), same `nodev` caveat as O5 | 
| Test VM | VirtualBox | 
| Remote Repo | github.com/sachin-linux/linux-admin-homelab | 
