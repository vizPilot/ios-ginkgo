# Working on ios-sweet

- Read `NOTES.md` before starting; it contains the project goal, hardware facts,
  current blocker, local artifact locations and the next concrete action.
- The user switches agents frequently. Update the active handoff in `NOTES.md`
  after each milestone and before stopping. Record commits, CI run IDs, exact
  build/boot results and unfinished work. Distinguish observations from guesses.
- Commit completed changes. Use `gh` for GitHub Actions kernel builds and logs.
  Local single-file cross-compiles are useful before spending a CI run.
- Device bring-up uses temporary `fastboot boot` images. Preserve the Android
  installation and partition backups. The user approved (2026-10-15) using
  internal UFS for iOS and said Android may be deleted: the iOS root goes
  into the existing `userdata` partition (no GPT changes). Keep bootloaders,
  recovery, modem, persist and the backups intact, and confirm each
  destructive step with the user before running it.
- Permanent `boot` partition currently holds `audio47` (kernel 1022, image
  `shim/out/ginkgo-v0gz-modem4-audio47.img`, sha256 `3743a576eb3943f573554e62172dd8155effe033c2c9cb9eb47c1741a28a6536`),
  flashed with explicit user approval on 2026-12-29. Previous permanent image
  `audio27` (`3c73638f...`) is backed up in `shim/out/ginkgo-v0gz-modem4-audio27.img`
  and `tmp/boot-current-backup.bin` (64 MiB pre-flash dump). Keep temporary
  `fastboot boot` and any new flash subject to explicit user confirmation.
- Keep device dumps, serial numbers and downloaded Apple artifacts out of git.
