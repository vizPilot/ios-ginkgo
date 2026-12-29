# iOS 16 on sweet (Redmi Note 10 Pro, SM7150) - working notes

## Agent handoff / active work (2026-12-04, ginkgo)

**Observations:** local checkout `D:\ginkgo-ios` = `ablancob07/ios-ginkgo` branch `ginkgo` at `d41b3916ea8de9f0afd3f6fe7fd71ac4f2322837`. WSL2 has Ubuntu 24.04; `gh` 2.45.0 is authenticated as `vizPilot` with `repo` + `workflow` scopes. The user's fork is `vizPilot/ios-ginkgo` (parent `ablancob07/ios-ginkgo`); I changed its default branch from `topaz` to `ginkgo`. Its branches (`ginkgo`, `main`, `topaz`) match the original. `.github/workflows/xnu.yml` is readable on `ginkgo`, Actions permissions are `enabled: true`, but `GET /actions/workflows` returns `total_count: 0` and `POST .../xnu.yml/dispatches` returns 404. An earlier fork with that name was created via API, deleted by the user, and a background `git push` to it was launched; its result was not confirmed (no need to push now: the current fork already has the commit).

**Guess (unverified):** GitHub has not indexed the workflow file since the default-branch change; a new commit on `ginkgo` should register it.

**CI observations:** `xnu` run **`47424406747`** on `ginkgo` (`workflow_dispatch`, 2026-12-04T21:01:10Z, inputs `macos_version=13.5`, `kernel_config=DEVELOPMENT`, `machine_config=SWEET`, `keep_going=true`) finished **failure in 15m5s**: job `145361028766` has `conclusion=cancelled`, `runner_name=""`, `steps=[]`, and the downloaded logs zip is an empty 22-byte PK archive. Run **`47427210295`** (21:17:54Z, head `8760f43`) failed the same way in **15m1s**. There was no concurrency cancellation (only one run at a time), and githubstatus.com showed all systems operational (an Actions incident earlier that day, 01:00-02:30 UTC, was unrelated). **Correction:** the watcher hypothesis was WRONG. Run **`47429774687`** (21:33:29Z, no watcher) also stayed `queued` ~15 min then `cancelled` with `runner_id=0`, `steps=[]`, empty logs, same as the first two. Run **`47432355858`** (21:49:40Z, after commit `38ffaff` changed `runs-on: macos-15` -> `macos-14`, which the workflow comment says is required for the Xcode 15 `iig` ABI) was cancelled in 4 seconds, still with no runner. **Diagnostic:** a temporary `probe.yml` with `runs-on: ubuntu-latest` (commit `0d6fd81`) dispatched as run `47432611097` got a runner immediately ("GitHub Actions 1000000574") and all steps succeeded; the probe file was removed in commit `2a5e971`. **Conclusion (observed):** Actions works for this account, but GitHub never assigns a macOS runner; the blocker is macOS runner availability/billing, not the code, the workflow syntax, or `gh run watch`. `GET /user/billing/actions` returns 404 (token scopes are `gist, read:org, repo, workflow`), so billing could not be checked via API.

**CI result (2026-12-04):** user asked to try `macos-15`. Commit `9376cef` set `runs-on: macos-15` (workflow still selects oldest installed Xcode). Run **`47434172500`** (https://github.com/vizPilot/ios-ginkgo/actions/runs/47434172500, `workflow_dispatch`, head `9376cef`, macos-15) completed **success** (runner "GitHub Actions 1000000584", polled via API). Artifact `xnu-kernel` downloaded to `D:\ginkgo-ios\xnu\out` (`kernel.development.sweet`, 18034528 bytes, sha256 `c96cdf6e024b892f66791e7fa7f7cff79383d8b3de4afcc333d9084c8a3cdc26`, plus `SHA256SUMS`/`kdk-libs`/link dir). `llvm-objdump-18 -d --mattr=+v8.5a ... | grep -P '\t(cas|casa|casl|casal|casb|cash|ldadd|ldset|ldclr|swp|ldapr)\b'` returned no matches (only the K256 SHA table is expected; none observed).

Previous failed runs (all cancelled, `runner_id=0`, no steps): `47424406747`, `47427210295`, `47429774687`, `47432355858` (macos-14), `47432922852`, `47433670540` (macos-14-arm64-us-default). The successful `macos-15` run confirms the earlier blocker was macOS runner availability/label/plan, not the workflow code.

**Still to do (not done):** build ADT (`tools/mkadt.py`), payload (`tools/mkpayload.py`), shim (`shim/build.sh`, needs `aarch64-linux-gnu-gcc` + `mkbootimg`), and root image from a user-supplied iPhone X 16.7.16 (20H392) IPSW (`tools/mkiosroot.sh` + `sweet-root-tweaks.py`). No boot image, IPSW extraction, flashing or device boot has been done in this session. The `ginkgo` branch README/content still describes the **topaz** (Redmi Note 12 4G, SM6225) port; this does NOT confirm Redmi Note 8 (`ginkgo`, SM6125) hardware bring-up.

## Agent handoff / active work (2026-10-15, latest)

### >>> UPDATE 2026-10-18 (read first, then the 10-17 handoff below) <<<

**LIVE LOG over USB (0077, boot 0077s): no more recovery round-trips.** Boot an image with `sweetusb=2`, run `tools/sweet-usbnet.sh logs/live-NAME.txt` on the PC: it waits for the phone's CDC-ECM interface, sets 192.168.7.1/24 (sudo) and prints/saves the kernel console the phone streams every 100 ms as UDP to 192.168.7.1:5140 (starts with the last 64 KiB). `ping 192.168.7.2` checks the link. Current image: `shim/out/shim-boot-0077s.img` (kernel 0077, ADT sweet-0069hi, cpus=6, sweetfb_noconsole=1, sweetfb_hz=30, sweetusb=2). The recovery pull (`tools/sweet-log-pull.sh`) is still the way after a panic/hang before USB comes up.

**🎉 USB networking works (boot 0076s, 18:24 local): `ping 192.168.7.2` from the PC answers in ~1 ms, 0 % loss (200-packet burst, 1500-byte frames, 512/1024-byte frames).** 0075: CDC-ECM function (bulk 0x81/0x01, interrupt 0x82 NETWORK_CONNECTION; host MAC 02:00:5e:77:ee:01) + kernel ethernet ifnet `ue0` (legacy output, header strip like if_fake) with 192.168.7.2/24 set from the kernel (proto_plumb + SIOCAIFADDR on an in-kernel socket). 0076: received frames into one cluster mbuf (mbuf_allocpacket gave a first mbuf of length 0 -> panic "Failed mbuf validity check: len -14"). Host side (Linux cdc_ether, interface `enp0s20f0u3u1`): `nmcli dev set IF managed no; sudo ip addr add 192.168.7.1/24 dev IF; sudo ip link set IF up`. Boot image `shim/out/shim-boot-0076s.img` (`sweetusb=2`). iOS itself does not see ue0 yet (configd needs an IONetworkInterface in IOKit).

**USB device mode works (boot 0074s, 17:45 local): the host enumerates the phone at high speed as `1209:0001 ios-sweet "Sweet iOS (USB bring-up)"`.** 0072 read-only probe: ABL leaves the USB30_PRIM GDSC and all 7 USB clocks on, DWC3 v3.20a (GSNPSID 0x5533320a) in device mode (GCTL 0x00112000), halted (DCTL RUN_STOP 0, DSTS 0x00d3de04), event buffer still at ABL's 0xfdfc8000, QUSB2 PHY alive. 0073 (`sweetusb=2`): DCTL soft reset, own event buffer (polled, interrupt masked), ep0 DEPSTARTCFG/SETEPCONFIG/SETTRANSFRESOURCE, setup TRB, RUN_STOP; control-transfer state machine as Linux ep0.c; descriptors: vendor class, no data endpoints. It ran but no event came: **0074** forces the VBUS session in the Qualcomm wrapper (QSCRATCH 0xa6f8800: HS_PHY_CTRL |= UTMI_OTG_VBUS_VALID(20)|SW_SESSVLD_SEL(28), SS_PHY_CTRL |= LANE0_PWR_PRESENT(24), as Linux dwc3_qcom_vbus_override_enable) -> connect + enumeration. Image `shim/out/shim-boot-0074s.img`. Black Phone app: main thread waits in -[VMVoicemailManager fetchAccounts] (sync XPC; voicemail needs the modem).

**Navigation works (boot 0071s on v14, log `logs/boot-0071s.txt`):** swipe up from the bottom edge returns to the home screen; app switcher works. Two fixes: **0070** pid_hibernate (syscall 435 was nosys on the macOS config -> SIGSYS killed SpringBoard in -[SBToAppsWorkspaceTransaction _didComplete] when an app left the foreground; the only CONFIG_EMBEDDED-only entry in syscalls.master); **0071** touches starting within 48 px of an edge carry kIOHIDDigitizerEventFromEdgeTip (UIKit `_UIEventHIDTouchEdgeTypeForHIDEvent` reads the digitizer EventMask 0xb0007 bits 0x800/0x1000/0x2000/0x40000). Diagnosed, not fixed: Settings (Preferences) SIGTRAP in PodcastsUI func_1cdc47c58: force-unwrap of `URL.volumeTotalCapacity` (nil on our HFS+ root). Phone/Photos/Messages show black (MobilePhone launches, no crash) - next: stack samples via boot-arg `sweetsample=MobilePhone,MobileSlideShow,MobileSMS,SpringBoard` (image `shim/out/shim-boot-0071s.img`).

**🎉🎉 MILESTONE 2026-10-18 ~15:30 local: iOS 16.7 SPRINGBOARD HOME SCREEN ON THE PHONE** (boot `shim/out/shim-boot-0069s.img` = kernel 0069 + ADT `shim/out/sweet-0069hi.adt`, image **v14**; log `logs/boot-0069s-v14-HOMESCREEN.txt`). Home screen with a few apps, Settings opens, Control Center / lock screen / notification center work, touch + buttons work, 6 A55 cores (`cpus=6`), `sweetfb_noconsole=1 sweetfb_hz=30`. Known issue: cannot leave Settings (home gesture / AssistiveTouch home do nothing) - to investigate.
What it took today (in order): 0058 HID services (Apple IOHIDFamily-1915 user client), 0059 iPhone X identity (hw.product etc.), 0060 SPMI keys + GENI touch, 0061 1125x2436 presented display, 0062 RPMh L11C touch power + IOPMPowerSource battery, 0063 GENI FIFO packing (Goodix GT9896), 0064 PRIV_WORK_INTERVAL grant (SpringBoard "Failed to create work interval"), 0065 SMP via PSCI (6 A55), 0066 crash map regions, 0067 console mute without cons_ops write, 0068 IOSurface lookup of an already-mapped surface returns base -1 (backboardd snapshot crash), 0069 UFS log flush 10 s. Image v13: CommCenter removed from launchd.plist, BKNoWatchdogs. **Image v14** = v13 + Setup skipped (`/var/mobile/Library/Preferences/com.apple.purplebuddy.plist` SetupDone/SetupFinishedAllSteps true, SetupVersion 11, daemonizeNeedsToRun false; purplebuddy.notbackedup mini-buddy flags false; managedconfiguration.notbackedup LockdownActivationIndicatesCloudConfigurationAvailable false; springboard MCForceShowCloudConfigurationUI false) + mobileactivationd data ark seeded (`/private/var/containers/Data/System/D90C94C4-F94E-4FCF-8A28-A93BE3846D8E/Library/internal/data_ark.plist`, -ActivationState Activated etc.) + MediaToolbox D22/D221/Default SubServerConfiguration StartRecorderServer=false (mediaserverd crash loop: portrait-filter prewarm called NULL GL). **Activation:** ADT /chosen certificate-production-status 0, effective-production-status-ap 0, certificate-security-mode 1, effective-security-mode-sep 1 -> mobileactivationd's native Hactivation branch (Codex `codex/activation/report.md`; alternative 4-byte daemon patch documented there). Fallback image v13; v12 deleted.

**🎉 TOUCH WORKS (boot 0063u on image v13, 2026-10-18 ~13:15 local):** tapping (i) on Setup's Hello opens the device-info sheet; swipe-up is recognised (spinner, then back to Hello - under investigation). Chain: RPMh L11C vote (0062, `bsd/dev/sweet_rpmh.c`) -> GT9896 @0x5d on GENI SE7 (0063 fixed FIFO packing: register address went out byte-swapped) -> sweet_hid_touch -> SweetHIDTouch -> backboardd. Battery icon OK (0062 SweetBattery IOPMPowerSource, static 100 %). **Image v13** (= v12 + CommCenter jobs removed from launchd.plist + `BKNoWatchdogs`=true and `FBLaunchWatchdogExceptions{com.apple.purplebuddy:100}` in /var/mobile/Library/Preferences/com.apple.springboard.plist): Setup no longer killed by the scene-create watchdog (it blocked in CoreTelephony getSubscriptionInfo -> CommCenter, Codex `codex/setup/report.md`; that report also lists how to skip Setup: SetupDone/SetupFinishedAllSteps/SetupVersion=11 in com.apple.purplebuddy.plist + activation check). v9 deleted, fallback = v12. Input latency ~1 min with 1 CPU -> Codex task 11 = SMP via PSCI (`codex/smp/`).

**INPUT WORKS (boot 0060u on a freshly flashed v12, log `logs/boot-0060u.txt`):** power, volume up, volume down reach iOS (PMIC -> sweet_keys.c -> SweetHIDButtons -> backboardd). Power locks/unlocks (screen "off" shows the kernel console because the panel never really turns off). **Device identity fixed: iPhone X** (home indicator, Face-ID-style Setup). Earlier test (0059u, `sweethidtest=15` fake Home presses) advanced Setup from Hello to the language list.
- **0058** HID: `iokit/Kernel/arm/hid/`: IOHIDEventServiceUserClient + IOHIDEventServiceQueue + IOHIDEvent compiled UNCHANGED from Apple IOHIDFamily-1915.140.3 (= exact version of the iOS 16.7 IOHIDLib, clone in `research/iohid-1915`) over our minimal IOHIDEventService (SweetHID.cpp: SweetHIDButtons consumer page 0x0C power 0x30 / vol 0xE9/0xEA / menu 0x40; SweetHIDTouch digitizer collections). C hooks `sweet_hid_key(key, down)` (0 power, 1 vol+, 2 vol-, 3 home) and `sweet_hid_touch(finger, down, x, y)`. HID logs go to IOLog. Boot-arg `sweethidtest=N` = fake Home press every N s.
- **0059** identity: hw.machine/hw.model/hw.target/hw.product from the ADT (macOS-config kernel used to answer "iPad8,6"/"Redmi Note 10 Pro"). mkadt: root compatible `D22AP|iPhone10,3|xiaomi,sweet|...`, model iPhone10,3, target-type D22, `/product` copied from the real D22AP device tree (`research/ipsw-x/d22ap.adt`, extracted from the IPSW, NOT in git), `/buttons home-button-type 2`. Codex report `codex/mg/report.md`: MG ProductType = sysctl **hw.product** (unrecognized -> iPod), HWModelStr = hw.target, HomeButtonType = `/buttons/home-button-type`; disk cache `/private/var/containers/Shared/SystemGroup/systemgroup.com.apple.mobilegestaltcache/Library/Caches/com.apple.MobileGestalt.plist` (keyed by build + UUID only -> stale iPod answers survived; reflashed clean v12 to clear it).
- **0060** drivers by Codex (`codex/input/hw-report.md`): `bsd/dev/sweet_keys.c` (SPMI arbiter v5 observer reads, PON 0x810 bits KPDPWR/RESIN SID0, PM6150L GPIO2 SID4 0xc110; works), `bsd/dev/sweet_touch.c` (GENI SE7 I2C @0xa84000, starts 45 s after boot). Touch result: SE7 fw ok (proto 3) but **0x5d and 0x38 both time out -> touch IC unpowered** (L11C LDO needs an RPMh vote). Codex task 8 = RPMh client (`codex/rpmh/`), task 7 = battery (`codex/battery/`).
- **0061** (CI 39117078444): red status bar "rdar:45025538" = UIKit "No status bar visual provider for screen" (360x800 pt is no real iPhone). AppleCLCD now presents **1125x2436** (iPhone X) and shows the centered 1080x2400; touch mapped the same; ADT canvas 1125x2436. `sweetfb_native=1` reverts.
- Images: `shim/out/shim-boot-0060b.img` (0060 + /buttons ADT `sweet-0060hi.adt`). Next: 0061 image with ADT from current mkadt.

### >>> HANDOFF 2026-10-17 late (read this first) <<<

**STATE: iOS 16.7 Setup.app "Hello" screen is ON THE PHONE** (boot `shim/out/shim-boot-0057u.img` on image v12). Photo `/run/media/dipa/android/ios-sweet-work/MILESTONE-setup-hello-2026-10-17.jpg`. SpringBoard + backboardd + Setup run; nothing crashes in the GUI path. Remaining crash/relaunch loops: installcoordinationd (should be fixed by 0057, unverified), mediaserverd (VirtualAudio removed in v12, unverified), mobileactivationd (~100/boot, not analysed), bluetoothd + fairplayd.H2 relaunch constantly (no hardware).

**What is on the phone now:** userdata = image **v12** (`/run/media/dipa/android/ios-sweet-ipsw/ios16-root-20H392-v12.img` + `.simg` + `.sha256`; v9 kept as fallback, v8/v10/v11 deleted or superseded). Kernel **0057** (`xnu/out-0057`, CI `39067532732`). ADT **`shim/out/sweet-0057hi.adt`** (QEMU twin `research/q0057-hi.adt`). Boot image **`shim/out/shim-boot-0057u.img`**. Boot args: `debug=0xc serial=3 cpus=1 keepsyms=1 -enable_kprintf_spam -noprogress rd=ufsroot0 unentitled_ios_sim_launch=1 ignition_level=1 wdt_test=no_user_checkin ufsrw=1 rootrw=1 launchd_unsecure_cache=1 wdt=-1`.

**Build a phone image** (kernel K, ADT A): `python3 tools/mkpayload.py $K $A shim/out/payload-X.bin --cmdline "$B" && (cd shim && ./build.sh ../shim/out/payload-X.bin && cp out/shim-boot.img out/shim-boot-X.img)` then check `python3 tools/unpack_bootv2.py shim/out/shim-boot-X.img shim/out/check-X && cmp shim/out/check-X/ramdisk shim/out/payload-X.bin`. QEMU smoke test: `python3 tools/mkpayload.py $K research/q0057-hi.adt $S/csq/payloadX.bin --ramdisk $S/csq/root-fork.img --cmdline "debug=0xc serial=3 cpus=1 keepsyms=1 -enable_kprintf_spam -noprogress rd=md0"` + `PATH=~/swift/usr/bin:$PATH python3 tools/qemu-sweet.py ... --secs 40 --kernel $K --fail-on-panic` (S = scratchpad; root-fork.img lives in the session scratchpad csq/ dir and may be gone in a new session).

**Kernel workflow:** edit `research/bt28/xnu/...` (keep the pre-edit copy in `research/preNNNN/`), syntax check `python3 tools/xnu-cc.py research/run28.log research/bt28 <file>`, make `xnu/patches/NNNN-*.patch` with `diff -u pre bt28 | sed` path rewrite, add new/changed files to `research/check-patch-order.py` list, run it (must say applied + MATCH), commit + push -> GitHub Actions `xnu` builds (~8 min) -> `gh run download <id> -R dipa-studio/ios-sweet -n xnu-kernel -D xnu/out-NNNN`. **Repo is PUBLIC since 2026-10-17** (private macOS runner minutes ran out: "recent account payments have failed"); public = free runners. Commit trailer: only `Co-Authored-By: dipa-studio <183933817+dipa-studio@users.noreply.github.com>`.

**Phone workflow (user does buttons, Claude runs commands):**
- Boot test kernel: phone in fastboot -> `fastboot boot shim/out/shim-boot-X.img`. NEVER `fastboot getvar`.
- **Read logs WITHOUT filming:** after a test the user holds Power+VolDown -> fastboot -> `fastboot boot recovery/recovery.img` (OrangeFox, temp) -> wait for `adb shell true` -> `tools/sweet-log-pull.sh /run/media/dipa/android/ios-sweet-work/logs/<name>.txt` (reads the 4 MiB console ring the kernel keeps in the last 1025 blocks of userdata; patch 0047). Then `adb reboot bootloader` brings the phone back to fastboot without the user.
- **Flash a root image:** `fastboot flash -S 512M userdata <img>.simg` (7 min, 25 chunks). After a big flash the Xiaomi ABL fastboot hangs: next `fastboot boot` stalls at "Sending" -> the USER must re-enter fastboot by hand (Power+VolDown). Do not retry commands against the hung ABL. A flash right after `adb reboot bootloader` once failed on chunk 1 (USB protocol error): just retry. User must NOT unplug during flash (once interrupted at 25/25 -> reflash).
- **Edit the phone root without reflashing (same-length only):** find the file's raw offset in the local image (it is one extent; search the image for its first 4 KiB), compare with `adb exec-out dd if=/dev/block/sda34 ...`, then `adb push` changed 4 KiB blocks and `dd of=/dev/block/sda34 seek=... conv=notrunc,fsync`, read back. Recovery kernel has no hfsplus.
- **Pull the whole phone root** (12 min): `adb exec-out "dd if=/dev/block/sda34 bs=1048576 count=16384" > img`; mount ro with udisksctl or `sudo mount -t hfsplus -o loop,ro`. To write into a pulled image: `sudo fsck.hfsplus -fy` first (volume is never cleanly unmounted -> Linux mounts ro even with -o force), then `sudo mount -t hfsplus -o loop,force`.
- Making images: copy latest img with `cp --sparse=always`, mount rw with force, change, `sync; umount`, `sha256sum`, `img2simg`. Keep only the latest image + one fallback on the SSD (/home is ~98% full; big work files live in `/run/media/dipa/android/ios-sweet-work/`, old kernels/images archived in `.../ios-sweet-work/archive/`).

**Diagnostics built into the kernel (all SWEET-only):** persistent console log (0047, boot-arg sweetlog=0 off; flush every ~1 s); `|name| text` copies of /dev/null writes for processes in `sweetnull` (default backboardd,SpringBoard; 0048); `IOK name:` IOKit lookup/open trace for `sweetiolog` (default backboardd,SpringBoard; 0049/0054, 400 lines max); `SWEET Sandbox: proc op N` (0050); `STR ...` heap text dump on SIGABRT/SIGTRAP for `sweetscan` (default backboardd,SpringBoard; 0051/0053) - this is how NSException/BSAssert reasons were found; `SMP name tN pc .. bt ..` user stack sampler for `sweetsample` (default SpringBoard,backboardd; first at 90 s then every 120 s, 40 samples, 16 frames; 0054/0055); `SWEET FB: N swaps` every 1000 swaps; `CRASH name ...` crash reports (0043/0044). Symbolicate cache addresses with `ipsw dyld a2s research/dsc/dyld_shared_cache_arm64 <addr - slide>`; main-binary addresses: addr - mh + 0x100000000.

**Patches added today (0046-0057, all CI-built):** 0046 IOSurface (IOCoreSurfaceRoot) + IOMobileFramebuffer (AppleCLCD on /arm-io/disp0) + arm-io nubs; 0047 persistent log; 0048 /dev/null tee; 0049 IOKit trace; 0050 permissive "Sandbox" MAC policy; 0051/0053 heap text on crash; 0052 RENAME_SWAP via exchangedata on HFS; 0054/0055 sampler, swap counter, AKS selectors 35 (extended device state = 17) and 101; 0056 panel copy from the vsync timer at 10 Hz (sweetfb_hz) instead of every swap; 0057 no config_ext_resolver (ACL group entries resolve without memberd). ADT (tools/mkadt.py): /arm-io/disp0, /chosen/display-scale 3, /chosen/unique-chip-id (synthetic 0x5357454554000001) + chip-id 0x8015 -> IOPlatformUUID A9683613-3704-53F2-95D0-98A8FB574E78. Image v9-v12: /private/var/containers/{Bundle,Data/System,Shared/SystemGroup,Temp}; launchd.plist StandardOut/ErrorPath renamed to ...PatX (pointing jobs at /dev/console stops them launching: EACCES); v12: LastSystemVersion=20H392 in plain /var/mobile/Library/Preferences/com.apple.migration.plist (stops the 1-hour data migration that ran every boot), VirtualAudio.plugin moved to /Library/Audio/Plug-Ins/HAL.disabled/.

**Codex helper** (`codex exec --skip-git-repo-check -m gpt-6.1-sol -c model_reasoning_effort=high -s workspace-write -C /run/media/dipa/android/ios-sweet-work/codex -o OUT "$(cat task.md)" < /dev/null`, run detached with setsid nohup; config already defaults to gpt-6.1-sol high). Reports in `/run/media/dipa/android/ios-sweet-work/codex/`: mediaserverd-report.md, installcoordinationd-report.md (-> 0057), ufs-performance.md (ranked UFS speed plan), **ufs/0058-sweet-ufs-faster.patch** (READY, not yet applied: ufslogsecs default 10 s log flush batching, optional ufscache=1 directional cache ops, optional ufswait=1 spin-then-sleep; syntax-checked, host-stub verified; see ufs/README.md). Apply it as patch 0058 after review.

**Claude safety-classifier note:** several messages about QuartzCore renderer selection / writing an HFS reader tool were cut off by an automatic classifier (false positives, user agrees). Keep those topics short or let them be; they are not blockers now (rendering already works).

**NEXT STEPS (in order):**
1. **Input** (Setup stuck on Hello): touch + power + volume as IOHIDEventService/IOHIDDevice services backboardd matches (log shows backboardd matching IOHIDDevice with DeviceUsagePairs and IOService with HIDServiceSupport=true). Phone hardware: Goodix/Focaltech touch over I2C/SPI (check live DT `dtb/`), buttons via PMIC (pon) and GPIO keys. Start with a fake HID service (e.g. power button via a timer or boot-arg) to learn the ABI, then real drivers.
2. **Device identity**: MobileGestalt reports iPod + Home button. Add /product node / product-type (iPhone10,3, D22AP), device class iPhone, home-button-less (Face ID) properties in mkadt; find exact MG keys (MGIOMFBSupport.c, `IODeviceTree:/product` lookups seen in backboardd trace).
3. **Battery**: AppleSmartBattery/IOPMPowerSource style service (status bar shows empty red battery).
4. Apply Codex 0058 (UFS speed), consider cpus>1, check whether installcoordinationd/mediaserverd loops are gone, analyse mobileactivationd.
5. Hide kernel console over the GUI when not debugging: boot-arg sweetfb_noconsole=1 (but then panics are not on screen).

- **🎉 MILESTONE: iOS GUI ON THE PHONE - Setup.app "Hello" screen (2026-10-17 ~21:30 UTC, boot 0057u on image v12).** Photo: `/run/media/dipa/android/ios-sweet-work/MILESTONE-setup-hello-2026-10-17.jpg` (animated "dobar d(an)" hello lettering, status bar "iPod" + battery icon, bottom "Pritisnite Home za otvaranje" = "Press Home to open" (locale hr), (i) button). Rendered by iOS 16.7 SpringBoard/Setup through CoreAnimation -> backboardd -> kernel IOSurface (IOCoreSurfaceRoot) -> kernel AppleCLCD swaps -> ABL panel memory. What made it: data migration finally skipped (v12: `LastSystemVersion` 20H392 in the plain `/var/mobile/Library/Preferences/com.apple.migration.plist`; ADT `/chosen/unique-chip-id` + `chip-id` for IOPlatformUUID), 0057 (no ext resolver -> ACL containers work), plus everything before (0046 display/IOSurface, 0050 Sandbox policy, display-scale 3, containers dirs, RENAME_SWAP, AKS 35/101, 10 Hz present).
  **Missing (next work, in rough order):**
  - **Input: no touch, no power button, no volume buttons** (no HID drivers; backboardd looks for IOHIDDevice / HIDServiceSupport services). Setup is stuck on "Hello".
  - **Device identity: it thinks it is an iPod with a Home button** (status bar "iPod", "Press Home to open"): MobileGestalt has no product/model identity (no /product node, product-type, etc.) - give it iPhone10,3 / home-button-less (Face ID class) identity.
  - **No battery detection** (no battery/charger/PMIC service; status bar battery shows empty/red).
  - Locale came up Croatian (hr) - harmless.
  - Performance: cpus=1, polled UFS (Codex UFS patch in progress: `codex/ufs/`), backboardd presents at 60 Hz.
- **README refreshed (2026-10-17):** read the full notes and updated the public overview through patch 0045, v7 hardware observations and prepared v8 diagnostics. Documents real Apple userspace, the missing display/IOSurface GUI work, limited security services, highmem, persistent userdata root, current tooling and build examples. Documentation only; no kernel build, tests, flashing or phone boot performed.

- **v11 still migrated (boot 0056u, 20:32 UTC, `logs/boot-0056u-v11.txt`).** On iOS kCFPreferencesCurrentHost lands in the plain plist: all DMEnvironment setters (setLastBuildVersionPref, setUserDataDispositionPref, ...) use CurrentHost and the phone's `/var/mobile/Library/Preferences/com.apple.migration.plist` holds DMUserDataDisposition; datamigrator's XPC service runs with `_RoleAccount: mobile`. **Image v12** = v11 + `LastSystemVersion` = 20H392 added to that plain `com.apple.migration.plist` (keeps DMUserDataDisposition, 501:501 0600) + `/Library/Audio/Plug-Ins/HAL/VirtualAudio.plugin` moved to `/Library/Audio/Plug-Ins/HAL.disabled/` (Codex: stops the mediaserverd SIGSEGV loop; untested). **installcoordinationd loop explained (Codex `codex/installcoordinationd-report.md`):** os_crash "Failed to create data directory" EACCES for `/private/var/containers/Shared/SystemGroup/systemgroup.com.apple.installcoordinationd/Library/InstallCoordination`: `Library`/`Library/Caches` in the container are ACL-only (uid/gid 0xfffffffe, mode 0000, ACE for group GUID ...012B = gid 299 systemusers); with `config_ext_resolver` the kernel asks an identity resolver (memberd/opendirectoryd) that iOS does not run -> EWOULDBLOCK -> ACE skipped -> EACCES. **Patch 0057**: drop config_ext_resolver from FILESYS_BASE (compatibility UID/GID<->GUID mapping is used instead), likely fixes other ACL-protected containers too. Codex task 3: UFS driver performance design (`codex/ufs-performance.md`).
- **mediaserverd SIGSEGV loop explained (Codex report `/run/media/dipa/android/ios-sweet-work/codex/mediaserverd-report.md`):** the fault (FAR 0x390) is in the HAL plug-in `/Library/Audio/Plug-Ins/HAL/VirtualAudio.plugin/VirtualAudio` (ApplyBeamFormerPreference <- VirtualAudio_PlugIn::SetPropertyData <- HALS_AHPPlugIn::ObjectSetPropertyData <- AudioObjectSetPropertyData <- MediaExperience vaemVADSerializationListener): the default virtual audio device ('vdef', VirtualAudioDevice_Default) does not exist (no audio hardware/driver, no /product/audio). Proposed workaround for GUI bring-up: move VirtualAudio.plugin out of /Library/Audio/Plug-Ins/HAL/ in the next root image (untested). v11 reflashed OK after an interrupted flash (USB unplugged at chunk 25/25). Codex task 2: installcoordinationd crash loop.
- **ROOT CAUSE of the endless migration: no IOPlatformUUID (2026-10-17).** datamigrator's `-[DMMigrator isMigrationNeededWithBuildVersion:lastBuildVersion:clientPID:]` gets lastBuildVersion from `-[DMEnvironment lastBuildVersionPref]` = `CFPreferencesCopyValue("LastSystemVersion", "com.apple.migration", kCFPreferencesCurrentUser, kCFPreferencesCurrentHost)` -> a ByHost file. The phone had `/var/mobile/Library/Preferences/com.apple.migration.plist` (only DMUserDataDisposition) and NO `Preferences/ByHost` directory at all. On arm XNU publishes IOPlatformUUID (gethostuuid) only from `/chosen/unique-chip-id` (8 bytes) + `/chosen/chip-id` (4 bytes) (IOPlatformExpertDevice::generatePlatformUUID, called from IOPlatformExpert::start); the SWEET ADT had neither, so every CurrentHost preference write failed. Fix: mkadt adds `unique-chip-id` = 0x5357454554000001 (synthetic) and `chip-id` = 0x8015 -> UUID `A9683613-3704-53F2-95D0-98A8FB574E78` (same SHA1 namespace computation as the kernel). ADT `shim/out/sweet-0057hi.adt`, boot image `shim/out/shim-boot-0056u.img` (0056 kernel + 0057hi ADT, QEMU OK). **Image v11** = v10 + `Preferences/ByHost/com.apple.migration.<UUID upper and lower>.plist` {LastSystemVersion: 20H392} (501:501, dir 0755 files 0600). Flashing v11 2026-10-17 ~20:10 UTC. Codex (gpt-6.1-sol high) analysing the mediaserverd SIGSEGV loop in `/run/media/dipa/android/ios-sweet-work/codex/` (report `mediaserverd-report.md`).
- **v10 did NOT stop the migration (boot 0056n on v10, 19:18 UTC, `logs/boot-0056n-v10.txt`):** datamigrator + migrationpluginwrapper ran again, backboardd drew the progress UI (13000+ swaps in ~5 min). So `com.apple.DataMigration.plist`/LastSystemVersion is not the deciding input. What is known about the decision (datamigrator XPC service `DataMigration.framework/XPCServices/com.apple.datamigrator.xpc/com.apple.datamigrator`, strings): `Migration sentinel present. Migration necessary.` (sentinel `/private/var/datamigrator/migrate`, created and removed by datamigrator itself; absent in v10), `System build version changed from %@ to %@. Migration necessary.` / `...unchanged... not necessary`, `Disposition dictionary with build version %@ is out of date relative to current build version %@`, `SyntheticDidUpgrade`, DMUserDataDispositionManager; previous build source not found yet (not in the binary's plain strings; likely in DataMigration.framework's DMUserDataDispositionManager / preferences domain `com.apple.migration`). backboardd calls `DMPerformMigrationIfNeeded` and holds SpringBoard in `checkInAndWaitForDataMigration` until it returns. NEXT: find where the previous build version / disposition dictionary is stored (disassemble DataMigration.framework DMUserDataDispositionManager + datamigrator's isMigrationNeeded path), write it into the image; or get datamigrator's os_log out (OS_ACTIVITY_DT_MODE needs a launchd env change).
- **Data migration never records completion -> skip it (image v10, 2026-10-17).** Boot 0056n (18:16 UTC, `logs/boot-0056n.txt`, 30 min): 10 Hz panel copies, backboardd still presents at ~60 Hz (107k swaps), SpringBoard still in `BKSSystemShellService _checkIn` at sample 14. Every migration run takes 1+ hour on cpus=1 and repeats each boot. DataMigration decides from `/var/mobile/Library/Preferences/com.apple.DataMigration.plist` key `LastSystemVersion` (vs ProductBuildVersion 20H392); the pulled phone root (21:01 local) had NO such file. **v10** = that pulled phone state + fsck.hfsplus -fy (volume was marked not cleanly unmounted -> Linux mounts it read-only even with -o force; fsck found only hard-link counts + minor volume header, repaired) + `com.apple.DataMigration.plist` {LastSystemVersion: 20H392} (501:501 0600). `/run/media/dipa/android/ios-sweet-ipsw/ios16-root-20H392-v10.img` (+ .sha256, .simg); v8 files deleted, v9 kept as fallback.
- **Repo made PUBLIC (2026-10-17, user request) so GitHub-hosted macOS runners are free:** the 0056 CI run was refused ("recent account payments have failed or your spending limit needs to be increased"). Checked before: no device dumps, serials, IMEI or Apple binaries in the history (.gitignore keeps backup/, dtb/, recovery/, research/ out); commit author emails are public now. 0056 rerun `39056660104` passed -> `xnu/out-0056`, QEMU OK, image `shim/out/shim-boot-0056n.img` booted 18:16 UTC.
- **Boot 0055n (17:16 UTC, ~65 min, `logs/boot-0055n.txt`): migration bar reached 99% in ~30 min (was ~60), then crawled.** Root cause of the slowness: backboardd presents the progress UI at ~58 Hz (**167,000 swaps in ~48 min**) and AppleCLCD copied the full 10 MB frame into the panel on every swap -> ~600 MB/s memcpy on the single CPU (cpus=1), starving everything (polled UFS I/O too). Sampler (16 frames): **SpringBoard waits in `-[BKSSystemShellService _checkIn]`** (synchronous BSXPC call to backboardd, from FBSystemShellInitialize <- SBSystemAppMain) - backboardd holds the system shell check-in until the data migration ends, so the migration is the gate to SpringBoard UI. **Patch 0056**: swap only records the latest swap record; the vsync timer copies it to the panel every 60/sweetfb_hz ticks (default 10 Hz); `SWEET FB: N swaps` every 1000.
- **Boot 0054n (16:53 UTC, ~12 min, `logs/boot-0054n.txt`, patch 0054 sampler):** the data migration runs AGAIN on every boot (it completed once in the 0053s run) - completion is not being recorded. backboardd keeps swapping the progress UI (3700+ swaps in ~10 min, `SWEET FB: N swaps`). Sample during migration: SpringBoard main thread blocked in a synchronous XPC call (`mach_msg2_trap <- dispatch_mach_send_and_wait_for_reply <- xpc_connection_send_message_with_reply_sync <- -[BSXPCServiceConnectionMessage _sendSynchronously:] <- BSXPCServiceConnectionProxy ...`). Unsupported AKS selectors seen: 101 `aks_assert_consume`, 93 `aks_get_internal_info`, 34 `_aks_stash_load` (datamigrator), **35 `aks_get_extended_device_state`** (SpringBoard, chronod, remindd, searchd, symptomsd...). **Patch 0055**: AKS 35 answered like 17 (same DER device state), 101 succeeds; sampler backtraces 16 frames, 40 samples (~80 min).
- **MILESTONE: FIRST iOS PIXELS ON THE PANEL (boot 0053s long run, 15:33 UTC, ~60 min; photos IMG_20261017_183029/183222/183419; log `/run/media/dipa/android/ios-sweet-work/logs/boot-0053s-long.txt`, 407 KB, 1428 flushes).** The iOS data-migration boot screen (Apple logo + progress bar) was shown and the bar advanced to full in ~60 minutes. It is drawn by **backboardd through our kernel display path**: `SWEET SURF: backboardd create id 2/3 1080x2400 fmt 0x42475241 (BGRA) bpe 4 bpr 4352 size 10452992 keys 11`, IOSurface sels 9, 27, 5, 34 and traps 2/3 (lock/unlock), IOMFB SwapBegin (4) / SwapEnd (5, 1132-byte struct) / GetLayerDefaultSurface (3) / 68 / 55, then `SWEET FB: swap N layer 0 surface 2|3 1080x2400 ... a 0,0 1080x2400 b 0,0 1080x2400` alternating (double buffering; only the first 16 swaps are logged). Triggered by `com.apple.datamigrator` (AKS sels 101/93/34 return unsupported) and `com.apple.migrationpluginwrapper`. Probably ProgressUI-style CoreGraphics drawing into IOSurfaces (no GPU used). After the migration: SpringBoard and backboardd stay up (exec once each, no crash), nothing new drawn; crash loops only for mediaserverd, installcoordinationd, mobileactivationd (~108 each in the hour); bluetoothd and fairplayd.H2 relaunch constantly (no hardware). Kernel console text overlays the image (sweetfb_noconsole=1 would hide it).
- **MILESTONE: SpringBoard and backboardd both stay up (boot 0053s on v9, 15:29 UTC, `logs/boot-0053s.txt`).** With /chosen/display-scale = 3: `exec SpringBoard` once, `exec backboardd` once, no CRASH for either; MobileGestaltHelper reads IOMFB size/dot pitch; backboardd opens AppleCLCD (sels 57,15,22,29,33,79,74 as before). No IOSurface creates and no swaps: backboardd keeps polling `IOProviderClass IOAcceleratorES` (-> 0 found) and AGXAccelerator/IOAcceleratorESLegacy - no GPU, so no CoreAnimation renderer yet. Log goes quiet after ~47 s (only 47 flushes): the system idles. NEXT WALL: CoreAnimation rendering without a GPU (CPU path) so the window server produces frames.
- **SpringBoard's invalid mode = scale 0 (boot 0053n, 15:19 UTC, `logs/boot-0053n.txt`, heap scan):** `FBSDisplayMode cannot be configured as requested : <FBSDisplayMode: ...; infxinf@0x (1080x2400/0) 60Hz sRGB SDR>` - pixel size and 60 Hz are fine, scale is 0. libMobileGestalt (MGIOMFBSupport.c, sub_19c560a54) reads `display-scale` (u32, default 0) and `display-rotation` from **IODeviceTree:/chosen**, pixel size via IOMobileFramebufferGetDisplaySize (MobileGestaltHelper sel 8/28 in the log). mkadt now adds `/chosen/display-scale` = 3 (1080x2400 @3x = 360x800 pt). ADT `shim/out/sweet-0054hi.adt` (QEMU `research/q0054-hi.adt`), image `shim/out/shim-boot-0053s.img` = 0053 kernel + 0054hi ADT. Possible catch: MobileGestalt may have cached scale 0 in `/private/var/containers/Shared/SystemGroup/systemgroup.com.apple.mobilegestaltcache/...`.
- **MILESTONE: backboardd survives and opens the display (boot 0052n on v9, 15:07 UTC, `logs/boot-0052n.txt`).** No `CRASH backboardd`. It walks `IODeviceTree:/arm-io` children, matches IOMobileFramebuffer, `open AppleCLCD type 0 -> 0x0`, calls IOMFB selectors 57, 15, 22, 29, 33, 79 (GetBlock, out 1580/40), 74 (SupportedFrameInfo), 12, 6, 27, 17, 84, 50; opens IOCoreSurfaceRoot (sel 13); looks for AGXAccelerator / IOAcceleratorES / IOAcceleratorESLegacy (none, repeatedly), `IODeviceTree:/product` (none, repeatedly), `/buttons`, aop-smart-cover, IOPMrootDomain. No swaps yet. **SpringBoard now gets past display discovery** and dies (sig 5) in `-[FBSDisplayMode _initWithWidth:height:preferredScale:scaleOverride:refreshRate:gamut:hdr:rotation:virtual:validityCheck:]+580` <- `_initWithCADisplayMode:scale:rotation:` <- `FBSDisplayConfiguration _initWithImmutableDisplay:` <- `FBSDisplaySource initWithDisplay:` <- `FBSDisplayMonitor` (slide 0x14504000): "FBSDisplayMode cannot be configured as requested". Checks: width/height >= 2, preferredScale > 0, scaleOverride >= 0, refreshRate non-zero, valid gamut/HDR/rotation. Suspects: refresh rate 0 (IOMFB timing blocks answered with zeros) and/or scale 0 (MobileGestalt main-screen-scale; no /product node in the ADT). **Patch 0053**: heap text scan also on SIGTRAP and for SpringBoard (default sweetscan list backboardd,SpringBoard) to read the exact mode description.
- **Image v9 (2026-10-17) = v8 + `/private/var/containers/{Bundle,Data/System,Shared/SystemGroup,Temp}` (root:wheel 0755; on iOS these live on the data volume, absent from the rootfs) + launchd.plist with StandardOutPath/StandardErrorPath renamed to ...PatX (the in-place phone fix; daemons' stdout reaches the log via the 0048 /dev/null tee).** `/run/media/dipa/android/ios-sweet-ipsw/ios16-root-20H392-v9.img` SHA256 aa9f9139...6e67, `.simg` 12,145,303,864 bytes; written through `sudo mount -t hfsplus -o loop,force`. **Patch 0052** (`xnu/patches/0052-sweet-hfs-rename-swap.patch`, CI `39042761826` -> `xnu/out-0052`, QEMU OK, image `shim/out/shim-boot-0052n.img`): vn_rename falls back to VNOP_EXCHANGE when VNOP_RENAMEX(RENAME_SWAP) returns ENOTSUP for two regular files on one volume (HFS exchange swaps data and cnode descriptors = swap semantics). Flashing v9 started 2026-10-17 ~15:00 UTC.
- **backboardd EXCEPTION FOUND (boot 0051n, 14:41 UTC, `logs/boot-0051n.txt`, patch 0051 heap scan):** `*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '*** -[NSURL initFileURLWithPath:]: nil string parameter'`. First-throw stack (slide 0x337f0000): `+[NSURL fileURLWithPath:]` <- `-[BSSystemContainerForCurrentProcessPathProvider libraryPath]` <- `cachesPath` <- backboardd main+0x1d858 (StartWindowServer, shader cache path). BaseBoard: libraryPath = `BSSystemSharedResourcesDirectoryForIdentifier` = `BSSystemSharedDirectoryForIdentifier(id)` + "/Library"; that calls `container_system_path_for_identifier` (libsystem_containermanager -> `_container_legacy_lookup` -> containermanagerd XPC), which returned NULL (BaseBoard logs "Error getting shared system container ..."). With 0050 the sandbox denials are gone. containermanagerd.log.0 in the pulled (pre-0050) image: "Did not receive any persona attributes", "Expected to find at least one persona", notify_register_dispatch failed 9; `/private/var/containers` does NOT exist in the root image (on iOS it lives on the data volume). usermanagerd does create kernel personas 99/199/1000, but fails to save `/private/var/keybags/usersession.kb` and `persona.kb`: "Failed to atomically swap writing file: Operation not supported (45)" (HFS has no RENAME_SWAP). NEXT: create `/private/var/containers` (and check what containermanagerd needs for system group containers), fix or emulate RENAME_SWAP on HFS, then re-check backboardd.
- **Disk housekeeping (2026-10-17):** /home was at 4 GiB free. Moved (not deleted) `xnu/out-0010..0044` and old `shim/out/*.img`/`payload-*.bin` (everything before 0046) to `/run/media/dipa/android/ios-sweet-work/archive/{xnu,shim-out}` (6.3 GiB); /home now 8.7 GiB free. Large work files (phone-root.img 16 GiB, logs, tracev3 dumps) live in `/run/media/dipa/android/ios-sweet-work/`. **Patch 0051** (`xnu/patches/0051-sweet-crash-heap-strings.patch`, CI `39041440935`): on SIGABRT of a process in boot-arg `sweetscan` (default backboardd) the crash log prints heap text runs as `STR ...` (to find the NSException reason). Boot 0051n 14:41 UTC.
- **Boot 0049n (14:11 UTC, `logs/boot-0049n.txt`, patch 0049 trace): backboardd's IOKit lookups before it dies** (each run): `IODeviceTree:/arm-io/pearl-sep` -> none, matching ApplePearlSEPDriver -> none, `IOService:/IOResources/AppleKeyStore` open OK, matching IOHIDDevice (DeviceUsagePairs) / `HIDServiceSupport` notifications, `usb-drd,t8027` notification; **never any IOMobileFramebuffer / display lookup** - the exception happens before display detection. launchd (tracev3) shows backboardd's mach lookups denied with `error = 159: Sandbox restriction`: com.apple.mobilegestalt.xpc, com.apple.iohideventsystem, com.apple.system.notification_center, com.apple.logd, containermanagerd, ACCHWComponentAuthService, oscard. libsystem_sandbox uses `__mac_syscall("Sandbox", op, arg)` (ops: 1 init, 2 check, 3 note, 4 container path, 5/6/7/8 extensions, 0x15 check_bulk, ...); with no policy named "Sandbox" every call gets ENOPOLICY. **Patch 0050** (`xnu/patches/0050-sweet-sandbox-policy.patch`): built-in permissive MAC policy "Sandbox" in sweet_amfi.c (mpo_policy_syscall returns 0, container/extension ops ENOENT; logs first use of each op as `SWEET Sandbox: proc op N`).
- **Phone root pulled (16 GiB, 12 min, `adb exec-out dd if=/dev/block/sda34`) to `/run/media/dipa/android/ios-sweet-work/phone-root.img` (loop-mounted ro at /run/media/dipa/iOSRoot).** No .ips crash reports. logd tracev3 (Persist, LZ4 `bv41` blocks, decompressed strings in `ios-sweet-work/tracev3/all.txt`): /private/var/db/uuidtext is EMPTY so only launchd's own messages are readable. Findings: v8 launch failure = `Service could not initialize: posix_spawn(/usr/libexec/backboardd), error 0xd - Permission denied` (xpcproxy exit 78) - /dev/console not openable for the mobile user; backboardd[98] spawned `com.apple.MTLCompilerService` before SIGABRT; **launchd denies many mach lookups with `error = 159: Sandbox restriction`** (mediaserverd -> com.apple.backboard.display.services, remoted, mobiletimerd -> sleepd, identityservicesd -> apsd) and **tccd exits OS_REASON_SANDBOX "profile not found"** - no Sandbox kext/profiles on SWEET; likely cause of many daemon crash loops (next wall after the display). CF's uncaught-exception text never reaches stderr for daemons (no CF handler; libc++abi prints only the type). **Patch 0049** (`xnu/patches/0049-sweet-iokit-trace.patch`): `IOK name: ...` console lines for registry path lookups, child iterators, matching (with result count/class), matching notifications and IOServiceOpen of the processes in boot-arg `sweetiolog` (default backboardd), max 400 lines.
- **CONFIRMED: launchd StandardOut/ErrorPath=/dev/console stops backboardd from launching.** After the in-place rename (boot 0047n-b, log `logs/boot-0047n-b.txt`) backboardd launches again and dies as on v7: sig 6, `___pthread_kill <- abort <- demangling_terminate_handler <- _objc_terminate <- std::terminate <- _dispatch_client_callout <- _dispatch_once_callout <- main+0x9334` (window-server dispatch_once). It never opened AppleCLCD or IOCoreSurfaceRoot (no `SWEET FB/SURF: backboardd` lines) -> throws before/at display detection. **Patch 0048** (`xnu/patches/0048-sweet-devnull-tee.patch`, CI `39037749668` -> `xnu/out-0048`, image `shim/out/shim-boot-0048n.img`): writes to /dev/null by processes named in boot-arg `sweetnull` (default `backboardd,SpringBoard`) are printed as `|name| text`. Boot 0048n (13:48 UTC, log `logs/boot-0048n.txt`): only `|backboardd| libc++abi: terminating due to uncaught exception of type NSException` (CF's reason line goes to os_log, not stderr, despite CFLOG_FORCE_STDERR/OS_ACTIVITY_DT_MODE). Next: pull the whole 16 GiB root from recovery (`adb exec-out dd if=/dev/block/sda34`) to `/run/media/dipa/android/ios-sweet-work/phone-root.img` and read ReportCrash .ips files / logd tracev3 for the exception reason.
- **Persistent log WORKS (boot 0047n on v8, 13:31 UTC; pulled from OrangeFox: 70 KB, 111 flushes, `/run/media/dipa/android/ios-sweet-work/logs/boot-0047n.txt`).** In 3 min **backboardd was never exec'd** (v7 ran it), ~70 bare `exec xpcproxy`, SpringBoard loops on FBSDisplayMonitor (no display), mediaserverd sig 11 loop, locationd, lockdownd sig 5. Suspect the v8 plist (StandardOut/ErrorPath=/dev/console on backboardd). **In-place plist edit from recovery (no reflash):** launchd.plist is one extent at image/partition byte offset 0x1e025f000 (195 blocks; verified bytes identical on phone vs local v8 mount); renamed StandardOutPath->StandardOutPatX and StandardErrorPath->StandardErrorPatX (same length, both jobs) in blocks 68 and 105 via `adb push` + `dd of=/dev/block/sda34 seek=... conv=notrunc,fsync`, read back VERIFIED. Phone now differs from local v8 image in those 2 blocks (files in `/run/media/dipa/android/ios-sweet-work/`). Test boot 0047n 13:38:42 UTC. Recovery kernel has no hfsplus (raw block edits only).
- **Patch 0047: persistent console log (CI `39036478663` -> `xnu/out-0047`, QEMU no panic; phone image `shim/out/shim-boot-0047n.img` = 0047 + sweet-0046hi.adt + 0045n cmdline).** `_cnputs` (all console output: kernel printf + daemons' /dev/console) also appends to a 4 MiB ring in sweet_ufs.c; after the UFS partition is ready and writable (ufsrw=1) a thread writes new ring blocks + header to the LAST 1025 blocks (4 KiB) of userdata every ~1 s and SYNCHRONIZE CACHE (prints `SWEET LOG: console log to the last 4100 KiB ...`). Read: phone to fastboot -> `fastboot boot recovery/recovery.img` (OrangeFox) -> `tools/sweet-log-pull.sh OUT.txt` (adb dd of that area + `tools/sweet-log.py`). Not yet verified on the phone. Panics after the last flush are not in it (screen still shows them). 2x font attempt reverted: XNU's v_scale only scales the progress icon.
- **Boot 0046n on v8 (13:05 UTC, VID_20261017_150522_HSR_120):** phone prints `SWEET SURF: IOCoreSurfaceRoot registered` and `SWEET FB: AppleCLCD 1080x2400 stride 4320 at 0x9c000000, default surface 1` (nubs + match work on hardware). Visible userspace: early boot tasks, launchd_cache_loader, `exec SpringBoard`; no `exec backboardd` / `SWEET FB: backboardd` line seen in the readable frames (video blurry). Frame 00:47: lower half of the screen shows OLDER console text (16:01:12) below newer lines -> unconfirmed hint that a swap copied an old snapshot of the panel (CA reads the default/displayed surface = panel memory). SpringBoard still dies in `-[FBSDisplayMonitor _initWithBookendObserver:transformer:]+1160` (sig 5, slide 0x30960000). **Shim: 2x console font** (`shim/loader.c` Video.v_depth scale field = 1) so phone videos are readable; image `shim/out/shim-boot-0046b.img` = 0046n + 2x font.
- **Patch 0046: built-in IOSurface + IOMobileFramebuffer (2026-10-17, offline, NOT phone-tested).** `xnu/patches/0046-sweet-iosurface-iomfb.patch`: new `iokit/Kernel/arm/SweetSurface.{h,cpp}` (IOCoreSurfaceRoot + IOSurfaceRootUserClient: sel 13/0/4/34/35, traps 0-5, wired buffers mapped into the caller, per-client refs) and `SweetFramebuffer.cpp` (AppleCLCD : IOMobileFramebuffer on /arm-io/disp0: sizes, swap = CPU copy of enabled layers into the ABL panel memory, 60 Hz vsync via sendAsyncResult64WithOptions(CanDrop), panel memory published as the default IOSurface, kernel text console paused on the first swap only with `sweetfb_noconsole=1` (default keeps the console: pausing switches it to serial and would hide panics)); SweetPlatformExpert creates nubs for /arm-io children (not gic) attached to the platform expert (IOPlatformDevice::compareName casts its provider to IOPlatformExpert, so nubs under the arm-io nub never matched - first CI build showed that in QEMU). mkadt: /arm-io/disp0 {device_type display-subsystem, compatible sweet,display, canvas-width 1080, canvas-height 2400}. CI `39021572169` -> `xnu/out-0046`. **QEMU** (`research/q0046-hi.adt`, RAM disk init, msgbuf): `SWEET SURF: IOCoreSurfaceRoot registered`, `SWEET FB: AppleCLCD 1080x2400 stride 4320 at 0x9c000000, default surface 1`, init alive, no panic. Phone image **`shim/out/shim-boot-0046n.img`** (SHA256 9c4d2fe9..., CI `39024108588` with the review fixes: swap bounds check, zeroed 64-bit async ref, port release, 1.5 GiB wired budget, ref leak/race fixes; QEMU re-checked) = 0046 kernel + `shim/out/sweet-0046hi.adt` + the 0045n cmdline; boot it on image v8 (backboardd/SpringBoard log to console) and film. Expected new console lines: `SWEET SURF: <proc> create id ...`, `SWEET FB: backboardd sel N ...`, `SWEET FB: swap ...`. Open question for the next wall: QuartzCore's IOMFB server builds its renderer from Metal first (`CAMetalContextCreate`), GLES only when enabled; how the CPU renderer gets selected on a device without a GPU is not yet established.
- **IOSurface values ABI (offline RE, `/run/media/dipa/android/ios-sweet-work/iosurface-values.md`) - TODO in SweetSurface (0046 only accepts and drops values, so IOSurfaceCopyValue always returns NULL):** sel 9 SetValue in = {u32 id, u32 pad, IOCFSerialize([value, key]) or ([dict] = merge)}, sel 0xb RemoveValue in = {u32 id, u32 pad, key\0} (empty key = remove all); both out 4 bytes = new generation, client accepts only (gen+2)|1. Kernel after each change: gen = (gen+2)|1 (odd, never 0) -> state+0x20, serialized size (>=1) -> state+0x28. sel 0xa in {u32 id, u32 0, u8 0}, out {u32 ?, u32 gen, serialized non-bulk dict}; too small -> 0xe00002db + needed size (client retries x16). sel 0x1b in 0x88: bulk struct 0x70 @0, u64 valid size @0x70, u64 changed mask @0x78, u32 id @0x80 -> copy masked fields into state+0x30 (bit0 32B @0, bit1 16B @0x20, bit2 8B @0x30, bits3-10 1B @0x38..0x3f, bits11-14 24B @0x40/4B @0x58/8B @0x5c/1B @0x64).
- **IOMFB display matching confirmed (offline RE, `/run/media/dipa/android/ios-sweet-work/iomfb-match.md`):** the framework never matches on "AppleCLCD"; any registered IOMobileFramebuffer subclass works. `iomfb_match_callback` reads only `dfr`/`AppleTV`/`external` (CFBoolean, service itself, no parents); internal main display = all absent/false (type 0, name "primary"). Display count = /arm-io children whose device_type starts with "display-subsystem" (count 0 -> CreateDisplayList returns NULL; more nodes than services -> 30 s wait). IOMobileFramebufferOpen fails only on IOServiceOpen failure; canvas-width/height read as 4-byte CFData from the IOService-plane parent (optional). CopyProperty = IORegistryEntrySearchCFProperty on the service only. Patch 0046 (disp0 node, `external`=false, AppleCLCD : IOMobileFramebuffer) fits all of this.
- **IOMobileFramebuffer swap + notification ABI (2026-10-17, offline).** Swap record = fb+0x18, **0x46c bytes**, zeroed by SwapBegin and sent whole by `kern_SwapEnd` = IOConnectCallStructMethod(sel 5, rec, 0x46c, no output). **SwapBegin** = sel 4, no input, 1 scalar out = swap id (stored at rec+0x50). `kern_SwapSetLayer(fb, layer<4, IOSurfaceRef, CGRect a, CGRect b, flags)`: rec+0x54+4*layer = **IOSurface id**; rec+0x104 bit layer = layer enabled (rec+0x108 bit cleared); rect a (int x,y,w,h, scaled) at rec+0x64+16*layer, rect b at rec+0xc4+16*layer; rec+0x114+4*layer = transform from flags&0xf; flag bits 5/31/6/7/8/9 set bytes rec+0x2ca/0x2cc/0x2e3/0x2e5/0x2e6/0x467+layer. A NULL surface only sets the enable bit with zero id. SwapWait = sel 6 scalars [swap id, timeout, 0].
  - **Notifications**: `IOMobileFramebufferScheduleWithDispatchQueue`/`GetRunLoopSource` create an IONotificationPort and `IOConnectSetNotificationPort(conn, type, port, 0)` (kernel `registerNotificationPort`). `kern_EnableNotifications(fb, type, cb, ctx)` = **sel 72 scalars [NotifyCallbackFuncs[type], fb, type, 0]** -> the kernel keeps an async reference {port, func, refcon=fb} per type and fires it with `sendAsyncResult64`. Types: 0 HotPlug, 1 Power, 3 FrameInfo (args[0] = mask of 31-bit keys, args[1] u32, then values), 4 CRC, **5 Vsync**: 6 args, each a 32-bit half in a u64 slot: (ts lo, ts hi), (t2 lo, hi) passed through the time-ingest helper, (t3 lo, hi); the framework then calls the client's vsync callback(fb, ts, t2', t3, ctx). Vsync callbacks are dropped while the notification port has queued messages.

- **IOSurface.framework user-client ABI reversed (2026-10-17, offline, step 2 of the GUI plan).** `ipsw dyld disass research/dsc/dyld_shared_cache_arm64 --image IOSurface` (selector scan script: scratchpad `selscan.py`).
  - Connect (`_iosConnectInitalize`, pthread_once): `IOServiceGetMatchingService(IOServiceNameMatching("IOCoreSurfaceRoot"))`, retried with sleep(1) up to 241 times (a missing service stalls every client ~4 min, no crash); `IOServiceOpen(type 0)`; then **sel 13** (no inputs, struct out 0x18 bytes = `_ioSurfaceLimits`) and requires u16 at out+0x16 == 1 (ABI version); out+0 = offset/plane-base alignment mask, out+4 = bytes-per-row alignment mask (used as (x+m)&~m), +0..+0x14 also copied into IOSurface remote-method init, otherwise logs and closes the connection.
  - **Create = sel 0**: scalar in [parent id or 0], struct in = `IOCFSerialize(props, kIOCFSerializeToBinary)` (OSUnserializeBinary format; keys IOSurfaceWidth/Height/BytesPerRow/BytesPerElement/PixelFormat/AllocSize/PlaneInfo/CacheMode/IsGlobal/...), struct out **0xa68 bytes** ("lock result"). **Lookup = sel 4**: scalar in [id], same struct out. LookupFromMachPort = sel 0x22 (scalar in [port name]); CreateMachPort = sel 0x23 (scalar in [id, options], scalar out [port name]).
  - Lock result (copied to client+0x68, size 0x68 + planes*0x80, min 0xe8): 0x00 u64 base address **mapped in the caller's task**; 0x08 u64 task VA of a per-surface shared state page (+0 u64 registry id, +8/+0xa u16 bound accel ids, +0xc u32 seed, +0x14 u8 tiled, +0x20 u32 value generation, +0x24 YCbCr matrix, +0x28 u32 non-bulk values size, +0x2d u8 displayable, +0x2e u8 sysmem-only, +0x30 0x70 bytes bulk attachments); 0x10 u64 task VA of timestamp page (4 u64 indexed timestamps, +0x20 detach code); 0x18 u32 surface id; 0x1c u32 alloc size; 0x20 width; 0x24 height; 0x28 bytes per row; 0x2c buffer offset; 0x30 pixel format; 0x34 u32 (dcache flush length); 0x38 plane count; 0x40 u16 bytes/element; 0x42 u8 element width; 0x43 u8 element height; 0x44 cache mode; 0x4c u8 subsampling; 0x4d u8 prohibit-use count; 0x50 parent id; 0x54 slice count; 0x58 u64 trace id; 0x60 u64 protection options; planes[n] at 0x68+n*0x80 (+0 width, +4 height, +8 bytes/row, +0xc offset, +0x14 size, +0x18 u16 bpe, +0x1a/+0x1b u8 element w/h, +0x1c u8 component count, +0x1d address format, +0x54 u8 compression type (non-zero -> no CPU base address)).
  - **Traps** (IOConnectTrapN -> `IOUserClient::getTargetAndTrapForIndex`): 0 IncrementUseCount(id, category), 1 DecrementUseCount(id, category), 2 **Lock**(id, options, &seed_out), 3 **Unlock**(id, options, &seed_out), 4 Release(id), 5 Release after a failed create/lookup setup (id).
  - Other selectors: 5 SetYCbCrMatrix, 6 WrapClientImage, 7 WrapClientMemory, 9 SetValue (serialized), 0xa UpdateNonBulkValueCache (struct in 9), 0xb RemoveValue, 0xc BindAccel, 0x11 SetSurfaceNotify (async), 0x12 RemoveSurfaceNotify, 0x13 Log, 0x14 SetPurgeable, 0x15 SetOwnership, 0x16 SetTiled, 0x18 SetTimestamp, 0x19 GetTileFormat, 0x1a CopyDataValueBytes, 0x1b SetBulkAttachments (struct 0x88), 0x1e/0x2e-0x31 (via outlined helpers), 0x1f SetCompressedTileDataRegionMemoryUsed, 0x20 GetGraphicsCommPageAddress, 0x21 SetIndexedTimestamp, 0x24-0x26/0x2d IOSurfaceAccelerator, 0x27-0x29 shared events, 0x2a SignalEvent, 0x2b Set/InitDetachModeCode, 0x2c SetOwnershipIdentity, 0x32-0x34 data properties.
  - => SWEET kernel service: class/name **IOCoreSurfaceRoot** + IOSurfaceRootUserClient; minimum = sel 13, 0, 4, 9/0xa/0xb (values), traps 0-5, 0x22/0x23 later for cross-process surfaces (CA sends surfaces to backboardd by mach port). Memory: IOBufferMemoryDescriptor per surface, mapped into each task with createMappingInTask; ids from a global table.

- **Image v8: daemon logs on the console.** `tools/patch-launchd-plist.py IN OUT LABEL...` rewrites launchd.plist (binary, plistlib): renames every `_PanicOnCrash` to `_PanicOnCrasX` and gives the listed jobs `StandardOutPath`/`StandardErrorPath` `/dev/console` (devfs console is 0622, writable by mobile) plus `OS_ACTIVITY_DT_MODE=YES` (os_log mirrored to stderr) and `CFLOG_FORCE_STDERR=1`. v8 = v7 + that plist for com.apple.backboardd and com.apple.SpringBoard, written through the mount (796310 bytes, root:80 0644), SHA256 in `ios16-root-20H392-v8.img.sha256`, `.simg` ready; boot with `shim/out/shim-boot-0045n.img`. Goal: see backboardd's uncaught exception text and the window server's display probing. ODDITY (unresolved): the v5 raw-image rename at offset 0x1e025f000 is present in the v5-v7 image bytes, but the plist read through a Linux mount of v7 still had the original `_PanicOnCrash` keys; filefrag shows the file as one extent. Never patch file contents through raw offsets again; write through the mount.
- **IOMobileFramebuffer.framework reversed (step 1 of the GUI plan).** `ipsw dyld disass research/dsc/dyld_shared_cache_arm64 --image IOMobileFramebuffer`.
  - Display discovery (`IOMobileFramebufferCreateDisplayList` -> `getDisplayListNumber`): iterates children of `IODeviceTree:/arm-io`, counts nodes whose `device_type` is "display-subsystem" or "ext-display-subsystem" (or `compatible` "paravirtualizedgraphics,gpu"); then `iomfb_populate_display_infos` adds an IOServiceAddMatchingNotification(IOServiceFirstMatch, **IOServiceMatching("IOMobileFramebuffer")**) and runs the run loop up to 30 s until that many services matched. `iomfb_match_callback` reads service properties `dfr`, `AppleTV`, `external` (CFBoolean) and names displays (external ones "%s-%d").
  - `IOMobileFramebufferOpen(service, task, type, &fb)`: `__ioMobileFramebufferAlloc` (CFPreferences com.apple.iokit.IOMobileGraphicsFamily: canvas_width/height, override_display_width/height, override_panel_width/height, benchmark, enable_ktrace), `IOServiceOpen(service, task, type)` (GetMainDisplay passes type 0), `getEDTProperty` reads `canvas-width`/`canvas-height` from the service's IODeviceTree parent, then fills a table of `kern_*` function pointers.
  - User client selectors (`kern_*` -> IOConnectCall*): 3 _kern_GetLayerDefaultSurface[ScalarMethod_stub]; 4 _kern_SwapBegin[ScalarMethod_stub]; 5 _kern_SwapEnd[StructMethod_stub]; 6 _kern_SwapWaitWithTimeout[ScalarMethod_stub] _kern_SwapWait[ScalarMethod_stub]; 7 _kern_GetID[ScalarMethod_stub]; 8 _kern_GetDisplaySize[ScalarMethod_stub]; 10 _kern_SetTVOutMode[ScalarMethod_stub]; 11 _kern_SetWSSInfo[ScalarMethod_stub]; 12 _kern_RequestPowerChange[ScalarMethod_stub]; 13 _kern_EnableStatistics[ScalarMethod_stub]; 14 _kern_SetFlags[ScalarMethod_stub]; 15 _kern_SetDebugFlags[ScalarMethod_stub]; 16 _kern_SetTVOutSignalType[ScalarMethod_stub]; 17 _kern_SetGammaTable[StructMethod_stub]; 18 _IOMobileFramebufferIsMainDisplay[ScalarMethod_stub]; 19 _kern_SetWhiteOnBlackMode[ScalarMethod_stub]; 20 _kern_SwapSignal[ScalarMethod_stub]; 22 _kern_SetDisplayDevice[ScalarMethod_stub]; 23 _kern_SetDigitalOutMode[ScalarMethod_stub]; 24 _kern_GetHDCPDownstreamState[StructMethod_stub]; 25 _kern_GetDigitalOutState[ScalarMethod_stub]; 26 _kern_printDisplayRegs[ScalarMethod_stub]; 27 _kern_GetGammaTable[StructMethod_stub]; 28 _kern_GetDotPitch[ScalarMethod_stub]; 29 _kern_GetDisplayArea[StructMethod_stub]; 30 _kern_EnableDisableDithering[ScalarMethod_stub]; 31 _kern_SetUnderrunColor[ScalarMethod_stub]; 33 _kern_EnableDisableVideoPowerSavings[ScalarMethod_stub]; 34 _kern_SetVideoDACGain[ScalarMethod_stub]; 35 _kern_SetLine21Data[ScalarMethod_stub]; 41 _IOMobileFramebufferEnableMirroring[ScalarMethod_stub]; 42 _IOMobileFrameBufferGetMirroringCapability[StructMethod_stub]; 43 _IOMobileFramebufferSetRenderingAngle[StructMethod_stub]; 44 _IOMobileFramebufferSetMirrorContentRegion[StructMethod_stub]; 47 _kern_HDCPSendRequest[ScalarMethod_stub]; 48 _kern_HDCPGetReply[ScalarMethod_stub]; 49 _kern_SurfaceIsReplaceable[ScalarMethod_stub]; 50 _kern_SetBrightnessCorrection[ScalarMethod_stub]; 51 _kern_SetColorRemapMode[ScalarMethod_stub]; 52 _kern_SwapCancel[ScalarMethod_stub]; 53 _IOMobileFramebufferSetCanvasSize[ScalarMethod_stub]; 54 _IOMobileFramebufferGetMatrix[Method_stub]; 55 _IOMobileFramebufferSetMatrix[Method_stub]; 56 _IOMobileFramebufferKernelTests[StructMethod_stub]; 57 _kern_GetColorRemapMode[ScalarMethod_stub]; 66 _kern_SPLCSetBrightness[ScalarMethod_stub]; 67 _kern_SPLCGetBrightness[ScalarMethod_stub]; 68 _kern_SetParameter[Method_stub]; 69 _kern_SwapSetColorMatrix[StructMethod_stub]; 72 _kern_DisableNotifications[ScalarMethod_stub] _kern_EnableNotifications[ScalarMethod_stub]; 73 _kern_ChangeFrameInfo[ScalarMethod_stub]; 74 _kern_SupportedFrameInfo[Method_stub]; 75 _kern_FactoryPortal[StructMethod_stub]; 77 _kern_GetCurrentAbsoluteTime[ScalarMethod_stub]; 78 _kern_SetBlock[Method_stub]; 79 _kern_GetBlock[Method_stub]; 80 _kern_GetLinkQuality[ScalarMethod_stub]; 81 _kern_SwapCancelAll[ScalarMethod_stub]; 82 _kern_GetProtectionOptions[ScalarMethod_stub]; 83 _kern_CopyLayerDisplayedSurface[ScalarMethod_stub]; 84 _kern_SetContrast[StructMethod_stub]; 85 _kern_GetBufBlock[Method_stub]; 86 _IOMFBGainEncoderFinishEncoding[Method_stub]; UNKNOWN {}
  - => Kernel needs: an `/arm-io` child node with device_type "display-subsystem" (+ canvas-width/height) and an IOService of class **IOMobileFramebuffer** (subclass name match) attached under it, opened with type 0, implementing at least GetDisplaySize(8), IsMainDisplay(18), GetID(7), GetLayerDefaultSurface(3), SwapBegin(4)/SwapEnd(5 struct)/SwapWait(6), Enable/DisableNotifications(72), frame info(73/74), CopyLayerDisplayedSurface(83), plus IOSurface for the swapped buffers. NEXT: CoreAnimation's AppleDisplay/IOMFBDisplay usage of these (constructor, first swap, vsync), then IOSurface.framework's IOSurfaceRoot selectors.
- **GUI PLAN (decided 2026-10-16): CPU rendering + kernel IOMobileFramebuffer.** User: CPU rendering is fine for now (goal = prove the GUI runs), may later research an Apple-style GPU driver for the Adreno 618 -> keep display output and renderer separable. QuartzCore findings (symbols from the cache's .symbols subcache: `ipsw dyld symaddr research/dsc/dyld_shared_cache_arm64 --image QuartzCore`; strings: `ipsw dyld macho ... QuartzCore --strings`):
  - Renderers: `sw_new_context` (CA::OGL::SWContext, full CPU renderer incl. blur, images, IOSurface-backed surfaces, make_buffer_current(WindowServer::Surface)), `gles_new_context`, `metal_new_context`, `new_null_context`. Env knobs include CA_ENABLE_OGL, CA_DISPLAY_TYPE, CA_FORCE_LOCAL_SERVER, CA_FORCE_TIMER, CA_CANVAS_WIDTH/HEIGHT, CA_MAIN_DISPLAY_SCALE/ORIENTATION, CA_DISABLE_RENDER, CA_ALWAYS_RENDER (selection logic not traced yet).
  - `-[CAWindowServer _detectDisplays]` (0x1884e3150) iterates static tables `open_funcs`/`count_funcs` = AppleCLCDDisplay, AppleRGBOutDisplay, AppleWirelessDisplay only; each `count()` = `display_count_of_type(IOMFBDisplayType)` over **`IOMobileFramebufferCreateDisplayList()`**, `open(i)` = `create_display_of_type` -> `CA::WindowServer::AppleDisplay(CFString name, ..., IOMFBDisplayType)` (an IOMFBDisplay driven by IOMFBServer: vsync_callback, frame_info_callback, swaps). `CA::WindowServer::VirtualDisplay` exists but is never auto-detected (explicit API only). => the main display MUST come from an IOMobileFramebuffer kernel service.
  - NEXT: reverse IOMobileFramebuffer.framework: IOMobileFramebufferCreateDisplayList / IOMobileFramebufferOpen (service matching, display type property), the user-client selectors used by IOMFBServer (display size/modes, swap begin/set-layer/end with IOSurface ids, vsync notifications), then the IOSurface kernel side (IOSurfaceRoot user client: create/lookup/lock, memory mapping) that both IOMFB swaps and CA surfaces need. Kernel: SWEET IOMobileFramebuffer service that copies the swapped IOSurface to the 1080x2400 framebuffer at 0x9c000000.
- **logd fixed; backboardd = DISPLAY WALL (boot 0045n on v7, 21:08:57 UTC, frames VID_20261016_230850 00:55-01:28, slide 0x4c3ec000, `research/crash-0045n-v7.txt`).** No `CRASH logd` any more; new daemons run (runningboardd, WirelessRadioManagerd, networkserviceproxy, dasd, cloudpaird, magicswitchd, atc, askpermissiond, ManagedSettingsAgent, containermanagerd uses AKS 0/17). New: locationd sig 11 at CFRunLoopAddSource+132 (NULL source) from its main+0x2af138 in a dispatch_once. **backboardd** sig 6: abort <- std::terminate <- _objc_terminate <- dispatch_once <- main+0x9334 = the "start %{public}@..." wrapper (0x100009264) for **"window server"** (block 0x10000a770 -> dispatch_once body 0x10001d7f0 = StartWindowServer): MTLSetShaderCachePath, `[CAWindowServer serverWithOptions:@{kCAWindowServerDisableUpdatesOnMainDisplay: @YES}]`, `setRendererFlags:`, **`mainDisplay`** -> `displayId` -> `[CADisplay displayWithDisplayId:]`, setWindowServerDisplay:, bounds, pointScale, currentMode, preferredScale, nativeOrientation, touchScales... With no display, mainDisplay is nil and it throws. (HID system and GS start fine before it.) SpringBoard dies on the same missing display (FBSDisplayMonitor). QuartzCore display backends (from the cache's .symbols subcache, `ipsw dyld str`): `CA::WindowServer::AppleCLCDDisplay` (IOMobileFramebuffer hardware) and **`CA::WindowServer::VirtualDisplay`** (open(), new_server, clone_update). `CA_DISPLAY_TYPE` and `CA_FORCE_LOCAL_SERVER` strings exist in QuartzCore but have no direct xref (likely read via a table of CA_* env names). NEXT: find how CA::WindowServer::Server enumerates displays (IOMobileFramebuffer services vs VirtualDisplay / CA_DISPLAY_TYPE) and choose: (a) kernel IOMobileFramebuffer service + IOSurface, or (b) a VirtualDisplay rendered by CA's CPU path (CA::OGL::SW) and copied to the framebuffer.
- **watchdogd + CommCenter + identityservicesd fixed (boot 0045n on v6, 20:41:30 UTC, frames VID_20261016_224133 00:39-01:13, slide 0x20fec000).** `SWEET WDT: watchdogd sel 0 in 0/0 out 1/0 -> ok`, no watchdogd/CommCenter/identityservicesd crashes (CommCenter/identityservicesd now call AKS 0/17/7). usermanagerd boot task runs (UMD_INIT creates primary session uid 501 "mobile", personas 99 System and 199 Default registered with the kernel); `Failed to atomically swap writing file /private/var//keybags/usersession.kb: Operation not supported (45)` (HFS lacks the atomic swap rename; non-fatal so far). Remaining: SpringBoard (FBSDisplayMonitor, no display), backboardd (uncaught exception), mediaserverd, lockdownd (crash inside obfuscated code, main+0x4c1b4?), logd. **logd**: main+0x18160 = `BUG IN LIBTRACE: Failed to migrate directory` from 0x10001801c(dir 0): 0x100016538 requires the dir to exist with uid/gid/mode from the table at 0x10002df14 (0: /private/var/db/diagnostics 272:272 0751, 1: /private/var/db/uuidtext 272:272 0755, 2: /private/var/db/diagnostics/timesync 272:272 0755) plus a `.migrated` file, else XPC "operation 6" to a helper and crash. **Image v7** = v6 + those dirs/markers (also in mkiosroot.sh), SHA256 in `ios16-root-20H392-v7.img.sha256`, `.simg` ready. Boot with `shim/out/shim-boot-0045n.img`.
- **Exit-reason text works (boot 0044n, frames VID_20261016_221726 00:32-00:53, slide 0x22d5c000).** CommCenter/identityservicesd: `couldn't dlopen libobjc-trampolines.dylib: dlopen(/usr/lib/libobjc-trampolines.dylib, 0x0106): tried: '/usr/lib/libobjc-trampolines.dylib' (no such file, not in dyld cache)`: the file only exists in the OS cryptex and dyld does not search cryptexes at ignition_level=1. 19 cryptex files have no root counterpart (OS: DriverKit dyld cache + .symbols, VisualTestKit, libffi-trampolines, libobjc-trampolines, libstdc++ 6.0.9 + 2 symlinks; App: SafariSupport.bundle, AuthenticationServicesAgent, com.apple.Safari.History, passwordbreachd, safarifetcherd, webbookmarksd, webinspectord, webpushd) -> hard-linked (symlinks copied: Linux hfsplus cannot hard-link symlinks); `tools/mkiosroot.sh` does it generically. watchdogd still crashed: the `-wdt_no_pmu` / `/arm-io/wdt no-pmu` check (0x10000a01c) only runs when os_variant_has_internal_diagnostics; otherwise 0x100009b18 looks up IOServiceMatching("IOService") + IOPropertyMatch {IOPMUPrimary: 1} (NSConstantDictionary) and crashes if absent, then IORegistryEntrySetCFProperty(boot stage 0xff) (failure only logged). Patch **0045**: IOWatchdog sets IOPMUPrimary = 1 and accepts setProperties; CI `38961814194` -> `xnu/out-0045`. **Image v6** = v5 + the 19 cryptex links, SHA256 7c610c6a...297a, `ios16-root-20H392-v6.simg` (full flash needed). Boot image `shim/out/shim-boot-0045n.img` (0045 + sweet-0044hi.adt). Still open: SpringBoard (no display), backboardd (uncaught exception, reason none), mediaserverd (Fig NULL dict), logd (main+0x18160), lockdownd (main+0x4c1b4).
- **System survives daemon crashes (boot 0043p, video frames VID_20261016_215006 00:25/00:42/00:54).** With the v5 plist patch no panic: launchd keeps launching (runningboardd, powerd, tccd, healthd, peopled, cryptexd, routined, aksd, mediaremoted, familynotificationd, nanoprefsyncd, navd, cloudpaird, passd, amsaccountsd, accessoryupdaterd, wcd ...). Shared cache slide that boot 0x406b4000 (`research/crash-0043p.txt`). watchdogd still crashed at main+0xb82c from the PMU step: `-wdt_no_pmu` is only honored when os_variant_has_internal_diagnostics; customer builds read `no-pmu` from IODeviceTree:/arm-io/wdt (IORegistryEntrySearchCFProperty) -> mkadt adds /arm-io/wdt {no-pmu}. **cryptexd** sig 6: abort_with_payload <- os_crash_fmt <- `__darwin_arm_secure_boot_chip.cold.7` ("panic: failed to get crypto algorithm") <- `_img4_chip_select_personalized_ap`: reads /chosen use-ddi-secure-boot, allow-ecid-mismatch, crypto-hash-method ("sha1" | "sha2-384"), /chosen/asmb lp-smb0/1 -> mkadt adds crypto-hash-method "sha2-384". **identityservicesd** sig 6 = same `_objc_fatal` in imp_implementationWithBlock as CommCenter (block trampolines; message needed). lockdownd sig 5 at main+0x4c1b4. Patch **0044**: crash report adds `CRASH name reason ns N code X: text` (exit reason description = abort_with_payload text). CI `38959096811` -> `xnu/out-0044`, QEMU OK. Image `shim/out/shim-boot-0044n.img` = 0044 + `shim/out/sweet-0044hi.adt` (wdt no-pmu, crypto-hash-method) + cmdline (wdt=-1, no -wdt_no_pmu).
- **First symbolicated daemon crashes (boot 0043u on journaled v4, 19:38:53 UTC; video frame chat image 36; transcribed in `research/crash-0043u.txt`; shared cache slide 0x40d60000 for every process).** (Gemini's video transcription invented values, use frames only.) `tools/sweet-crash.py research/dsc/dyld_shared_cache_arm64 x research/crash-0043u.txt`:
  - **watchdogd** pc main+0xb82c (`_os_crash` trap helper) from 0x100009bb0 = set PMU boot stage via IORegistry (no PMU) -> fix: boot-args `wdt=-1 -wdt_no_pmu` (Apple's own test mode writes "%s wdt=-1 -wdt_no_pmu"; watchdogd logs "skipping setting PMU boot stage because -wdt_no_pmu found in boot-args or no-pmu found in EDT"). Kernel effect of wdt=-1: sched hygiene debug off, zone_exhausted_timeout -1 (harmless).
  - **SpringBoard** sig 5 in `-[FBSDisplayMonitor _initWithBookendObserver:transformer:]+1160` <- `+[FBDisplayManager sharedInstance]` <- `FBSystemShellInitialize` <- `SBSystemAppMain`: no main display. GUI WALL: display service (IOMobileFramebuffer / CoreAnimation display).
  - **backboardd** sig 6: abort <- std::terminate <- _objc_terminate (uncaught exception; message not shown).
  - **CommCenter** sig 6: `_objc_fatal` in `imp_implementationWithBlock` (from `+[_PFRoutines initialize]`, CoreData): objc block trampolines cannot be allocated -> likely kernel gap (trampoline page remap); will hit many processes.
  - **mediaserverd** sig 11: CFDictionaryGetValue(NULL) in FigNotificationListenerStartNotifications (routing session manager).
  - **logd** sig 5 at its main+0x18160 (bt main+0x9dfc); lockdownd sig 5 (not yet symbolicated).
  - Image v5 = v4 + launchd.plist (`/System/Library/xpc/launchd.plist`, contiguous at image offset 0x1e025f000, 1456980 bytes) with the 7 `_PanicOnCrash` keys renamed `_PanicOnCrasX` in place (raw image patch, no metadata change) -> `diff-v4-v5.simg` = 7 blocks; v5 SHA256 78f96974...185a. Boot image `shim/out/shim-boot-0043p.img` = 0043 + `wdt=-1 -wdt_no_pmu`.
- **0043 console crash reports (QEMU verified); image `shim/out/shim-boot-0043u.img`; NEXT: flash v4 + boot 0043u.** Boot 0042u (video photo IMG_20261016_211646): short exec lines work; watchdogd crashes with NO `SWEET WDT:` line (fails before its first IOWatchdog call: lookup or IOServiceOpen, or elsewhere); lockdownd, SpringBoard, mediaserverd, CommCenter, identityservicesd, backboardd, watchdogd all crash repeatedly ("Too many corpses being created" = corpse limit, no crash reports). AKS callers: lockdownd (0, 7), imagent/sleepd (0, 17, 7), backboardd (0, 17), UserEventAgent (0, 7, 102, 103 -> unsupported). Patch **0043**: `sweet_crash_log` (osfmk/kern/exception.c, called from proc_prepareexit for crash exits on the current proc) prints `CRASH name[pid] sig S code (exc<<32|code) sub X slide SR mh MH`, `CRASH name pc lr sp fp far`, `CRASH name bt` (10 fp frames); AKS sel 103 notify_state_is_set -> 0. CI `38954520419` -> `xnu/out-0043`. QEMU test: init forks, child `brk #1`: `CRASH launchd[2] sig 5 code 0x600000001 sub 0x1000004f0 slide 0x0`, pc correct, parent keeps running (pid 1 crashes panic before proc_prepareexit, so test with a child). `tools/sweet-crash.py CACHE ROOT [report]` symbolicates typed-in CRASH lines (`ipsw dyld a2s` with addr - slide; main binary offsets = addr - mh + 0x100000000).
- **v3 reflashed 18:50-18:55 UTC (`research/flash-userdata-v3b.log`, 24/24 OKAY); 0042u booted 19:01:17 UTC on the clean disk (`research/boot0042u-2.log`), SLOW MO VID pending (watchdogd failure reason).** ABL hangs on the first `fastboot boot` after every big flash; user re-enters fastboot. User gave standing approval to reflash/boot without asking (memory standing-flash-approval). Commits now end with `Co-Authored-By: dipa-studio <183933817+dipa-studio@users.noreply.github.com>` (user request; never a Claude trailer).
  - watchdogd flow: connect_to_kext (0x100005408): IOServiceGetMatchingService("IOWatchdog") fails -> "failed to discover" + _os_crash; IOServiceOpen(type 1) fails -> "IOServiceOpen failed with error : 0x%x" + _os_crash. Then sel 0 (out 1 scalar): 0 -> "userspace monitoring disabled", 0x100009bb0, sleep 2, exit(0); nonzero -> "userspace monitoring enabled", normal operation.
  - **Image v4 (JOURNALED):** `tools/mkiosroot.sh` now does `mkfs.hfsplus -J`, mounts with `-o loop,force`, adds the /System/Library/Caches/com.apple.dyld hard links (44) and /private/var/keybags/systembag.kb (0700/0600 root). Built from the IPSW dmgs (OS 087-86698-044, SystemOS 087-86593-047, AppOS 087-86715-047) -> `/run/media/dipa/android/ios-sweet-ipsw/ios16-root-20H392-v4.img` SHA256 fba4aeae...ec0f9 + `.simg`. Header: attr 0x80002100 (unmounted, journaled), journal info block 129, journal 8 MiB at 532480 flagged need-init. Linux `fsck.hfsplus -n` reports "Volume header needs minor repair" on any fresh journaled volume even after -y (quirk). QEMU: 64 MB journaled test root (`rd=md0 rootrw=1`, 0042 kernel): `hfs: Initializing the journal (joffset 0x3000 sz 0x80000)` -> mounted -> init runs, no panic. NEXT: flash v4 (full), boot 0042u.
- **SPRINGBOARD STARTS (boot 0041u 18:39:53 UTC, photo IMG_20261016_204142).** backboardd, bluetoothd, fairplayd.H2, SpringBoard (pid 111, crashed: "Too many corpses"), xpcproxy run; `SWEET AKS: backboardd sel 0 -> 0`, `sel 17 in 1/0 out 0/4096 -> 0`. Panic: watchdogd[113] exited, namespace 2 subcode 5 (SIGTRAP = its _os_crash): watchdogd crashes on purpose when IOServiceGetMatchingService("IOWatchdog") fails ("connect_to_kext() unexpectedly failed") or IOServiceOpen(type 1) fails ("IOServiceOpen failed with error"); IOWatchdog DOES register (QEMU msgbuf: `SWEET WDT: IOWatchdog registered`), cause not on screen yet -> need video. Note `wdt_test=no_user_checkin` makes watchdogd log "detected testing boot-args to not run, exiting" (path not reached here?). **HFS CORRUPTION:** `hfs_swap_BTNode: offset #0 invalid (0xBC1D) (blockSize 0x2000 numRecords 81)`, `node=19677 fileID=4` (catalog), `hfs_mark_inconsistent` repeated. Likely cause: non-journaled HFS + unclean panics while writing (0038e wrote a 2.7 GB core then panicked; every boot since ends in panic). Plan: reflash v3 (clean), longer term HFS journaling. Patch **0042**: one short `exec NAME` console line instead of the 3-line "Allowing spawn of iOS binary" notice; CI `38949451276` -> `xnu/out-0042`; image `shim/out/shim-boot-0042u.img` (same cmdline as 0041u).
- **LAUNCHD DAEMONS RUN (boot 0039u, 18:29:13 UTC, photo IMG_20261016_203052).** With `launchd_unsecure_cache=1` all boot tasks pass and launchd starts LaunchDaemons (pids > 100: identityservicesd 114 and lockdownd 106 crash, "Too many corpses being created"). Fatal: `watchdogd: ERROR: failed to discover watchdog KEXT service` -> exit (namespace 2 = signal, subcode 5) -> `_PanicOnCrash` panic. watchdogd: IOServiceMatching("IOWatchdog"), IOServiceOpen type 1, IOConnectCallScalarMethod sel 0/1 (check in)/3/4 (disable/enable userspace monitoring)/5, IOConnectCallStructMethod sel 2 (1 KiB in) and 9 (small out); VM path ("detected virtual machine environment and no watchdog KEXT found, exiting...") only when it detects a VM. Console also flooded with `hfs: set hardlink bit on vol=iOSRoot cnid=321318` (Linux-made hard links lack kHFSHasLinkChainBit; repaired only in memory on each lookup). Patches **0040** (`iokit/Kernel/arm/SweetWatchdog.cpp`: IOWatchdog + IOWatchdogUserClient, all selectors succeed with zeroed outputs, each logged once as `SWEET WDT: ...`) and **0041** (sweet_hfs hfs_catalog.c: the three link-repair printfs limited to 8 per boot); CI `38948245372` PASSED -> `xnu/out-0041` (QEMU regression OK). Image `shim/out/shim-boot-0041u.img` (0041 + sweet-0038hi.adt + ufsrw rootrw + launchd_unsecure_cache=1) booted 18:39:53 UTC (`research/boot0041u.log`), photo pending.
- **v3 FLASHED + keybag passes; next wall AMFI (launchd_cache_loader).** User said "flash, nothing to lose": `fastboot -S 512M flash userdata ios16-root-20H392-v3.simg` 17:51:52-17:57:01 UTC, 24/24 chunks OKAY (`research/flash-userdata-v3.log`). userdata = v3 (SHA256 fa84274c...22df) until the next rw boot. ABL fastboot then hung ("Sending" forever, `reboot bootloader` timed out) until the user re-entered fastboot by hand (common Xiaomi ABL crash). Boot 0038e 18:06:15 UTC (`research/boot0038e-3.log`), photos IMG_20261016_200812/200838: keybag OK, then boot tasks tzinit (`Bad zoneinfo link`, resets to system partition, OK), finish-restore, finish-demo-restore, sysstatuscheck, prng_seedctl (`failed to load kernel prng seed`, `failed to load virtual random (-147)`, AllowCrash), auearlyboot, then **launchd_cache_loader: `abort: Unable to find AMFI`** -> 2.7 GB core written to /cores in 91 s -> launchd panic `launchd_cache_loader[22] exited -- exit reason namespace 7 subcode 0x1`. launchd_cache_loader: SecStaticCodeCheckValidity of /System/Library/xpc/launchd.plist with detached .sig, then IOServiceMatching("AppleMobileFileIntegrity") + IOServiceOpen type 0 + IOConnectCallMethod sel 6 (1 scalar = 1, struct in = cdhash) = trust the cdhash, then sends the cache to launchd. Boot-arg `launchd_unsecure_cache=1` skips signature + AMFI ("Using unsecure cache"); the value is parsed with strtoul base 10 (helper 0x100002da8), so a path = 0 = off: boot 0039w (18:17:13 UTC, `=/System/Library/xpc/launchd.plist`, photo IMG_20261016_202008) still aborted `Unable to find AMFI` (core dump now skipped: `Failed to generate core file ... error 14`, so 0039 works). Image `shim/out/shim-boot-0039u.img` uses `launchd_unsecure_cache=1`. Patch **0039**: do_coredump = 0 on SWEET (kern.coredump sysctl still works); CI `38945267341` -> `xnu/out-0039` (_do_coredump now in __common). Image `shim/out/shim-boot-0039w.img` = 0039 + sweet-0038hi.adt + ufsrw rootrw + `launchd_unsecure_cache=/System/Library/xpc/launchd.plist`. TODO later: real AppleMobileFileIntegrity IOService (sel 6 trust cdhash etc.).
- **Image v3 ready, awaiting user "flash".** Boot 0038w 17:38:10 UTC, photo (chat image 30): `SWEET AKS: keybagd sel 0 -> 0x0`, `sel 14 out 1/0 -> 0x0` (x2), `MKB_INIT: mount is with NO CPROTECT ... does not support Data Protection`, `System Keybag loaded`; then keybagd still opens /private/var/keybags/systembag.kb (0x100012d3c, for BackupKeyBagKeys) -> ENOENT, `no-effaceable-storage` not set -> `Can't load the keybag. tears in rain... Time to die` -> `FATAL KEYBAG ERROR: kb_load` -> reboot -> Halt/Restart Timed Out panic. Fix: ADT `/defaults/no-effaceable-storage` (mkadt.py; `shim/out/sweet-0038hi.adt`, `research/q0038-hi.adt`, QEMU OK) + file `/private/var/keybags/systembag.kb` (0600 root, dir 0700; XML plist {KeyBagKeys: data}). **v3 image** `/run/media/dipa/android/ios-sweet-ipsw/ios16-root-20H392-v3.img` = v2 + that file, fsck OK, SHA256 fa84274c...22df; `ios16-root-20H392-v3.simg` (img2simg: zero blocks become FILL chunks, so a full flash overwrites every block the rw boots changed). Flash: `fastboot -S 512M flash userdata ios16-root-20H392-v3.simg`, then boot `shim/out/shim-boot-0038e.img` (0038 + sweet-0038hi.adt + ufsrw=1 rootrw=1).
- **0038 AppleKeyStore (CI 38938744130 PASSED -> `xnu/out-0038`; QEMU msgbuf: `SWEET AKS: AppleKeyStore registered (no passcode, unlocked)`; phone image `shim/out/shim-boot-0038w.img` booted 17:38:10 UTC, `research/boot0038w.log`, photo pending).** QEMU full kernel log trick (fb.txt is only the last screen): `llvm-nm KERNEL | grep _msgbufp` -> `--hmp "x /1gx ADDR"` gives struct msgbuf address (static, 0xfffffe0007b56678 on 0038) -> `--hmp "x /3gx STRUCT"` gives bufc (3rd quad) -> `--hmp "memsave BUFC 0x20000 \"FILE\""` (quote the file name), `tr -d "\0" < FILE`. Same inputs give the same addresses. Boot 0037w 17:08:35 UTC, photo IMG_20261016_191052: bindfs fixed mount; mount-phase-1/2 pass; `cc_fips_test` boot task: all corecrypto FIPS POST tests PASSED in userspace; then keybag boot task `keybagd --init`: `MKB_INIT: FATAL KEYBAG ERROR: failed to load system bag`, `Could not get options entry from the device tree` (x2, IODeviceTree:/options = NVRAM, non-fatal), `REBOOTING INTO RECOVERY MODE` -> reboot -> panic `Halt/Restart Timed Out @IOPlatformExpert.cpp:884` (no restart path on SWEET).
  - keybagd (static libaks): load_devicebag (0x100012c30) calls aks_get_system (sel 14, 0-1 scalar in, 1 out) and loads /private/var/keybags/systembag.kb only if the result is 0xe00002f0 (NotFound); any other error -> fatal; SUCCESS -> skip the file (userspace-reboot path). systembag.kb is a plist {KeyBagKeys}; decrypted with effaceable storage unless IODeviceTree:/defaults has `no-effaceable-storage`. Image has no /private/var/keybags. has_data_protection: statfs of /private/var; no cprotect on our HFS -> device-bag volume mapping skipped.
  - libaks connection: IORegistryEntryFromPath / IOServiceMatching("AppleKeyStore"), IOServiceOpen type 0, then selector 0 (no args) must succeed.
  - **AppleKeyStore selector map (iOS 16.7 AppleKeyStore.framework, via `ipsw dyld disass`):** 0 open, 2 create_bag, 3 save_bag, 4 unload_bag, 5 set_system_with_passcode, 6 load_bag, 7 get_lock_state (1 in, 1 out; bit 2 = unlocked since boot), 9 unlock_device, 10 wrap_key, 11 unwrap_key, 12 unlock_bag/test_stashed_kek, 13 lock_bag, 14 get_system, 15 change_secret_se, 16 internal_state, 17 get_device_state (1 in, struct out <=4K: DER SET of SEQUENCE{UTF8 key, INTEGER}: ss state, sls lock_state (MKBGetDeviceLockState returns it), sb backoff, sbo, sfa failed attempts, sfao, sgs generation, sas assertions, sgpe grace, srcd countdown, sr reserved), 18 recover_with_escrow_bag, 19 obliterate_class_d, 20 drain_backup_keys, 21/22 set/clear_backup_bag, 23 get_bag_uuid, 24 rewrap_key_for_backup, 26/27 assert_hold/drop, 30/31 set/get_configuration, 33-37 stash, 38 auth_token_create, 40 generation, 41 fdr_hmac_data, 42 verify_password, 43 _aks_operation, 44 remote_session, 49/50 signing keys, 51/53/54 stash enable/persist/escrow, 55 unload_session_bags, 57/58 remote peer, 59-62 smartcard, 63 migrate_s_key, 65 set_keybag_for_volume_with_cookie_persona, 66/67 sync bags, 68 copy_volume_cookie_persona, 69-73 se_*, 74-79/84/85/99 fv_* (FileVault/VEK), 80/81 absinthe, 82 make_public_backup_bag, 83 drop_auxiliary_auth, 86 kext get/set options, 87 invalidate_bag, 88-91/94/95/106/107 se_*, 92 lower_iteration_count, 93 get_internal_info, 96-98/117 keybag_persona create/list/delete, 100/101 assert promote/consume, 102/103 notify_state set/is_set, 104 fairplay, 105 change_secret_epilogue, 108 delete_xart_leak, 110-113 backup volume, 114 sealed_hashes_set, 115 prewarm_sps, 118-128 AKSIdentity*/AKSGetLastUser.
  - Patch **0038**: `iokit/Kernel/arm/SweetKeyStore.cpp` (class AppleKeyStore on IOResources, IOUserClientClass AppleKeyStoreUserClient; personality in KernelConfigTables.cpp): 0/4/5/9/12/13/26/27/55/102 success, 14 -> handle 0, 7 -> 0x4, 17 -> DER state (ss 4, sls 0), others kIOReturnUnsupported; logs `SWEET AKS: <proc> sel N arg0 in a/b out c/d -> ret` for every call.
  - Tools: shared cache copied to `research/dsc/` (git-ignored; ipsw needs a writable dir for its .a2s symbol cache); `ipsw dyld disass research/dsc/dyld_shared_cache_arm64 --image AppleKeyStore|MobileKeyBag`; scratchpad `annot2.py BIN DIS FIXUPS` annotates llvm-objdump output with strings and import names (`ipsw macho info --fixups`).
- **0037 bindfs (phone boot 0037w pending photo).** Boot 0036mw 16:57:47 UTC, photo IMG_20261016_190102: WRITABLE ROOT WORKS: `/dev/ufsroot0 on / (hfs, local, noatime)` after mount_hfs update (GetMasterBlock EBUSY harmless), coredump of mount written to /cores (rw). Then `mount: failed to mount /private/preboot/5CBE3601.../usr/standalone/firmware -> ...: Operation not supported by device (19)` -> exit 74 -> launchd panic `mount[2] exited`. Cause: the macOS-derived config had nullfs but no bindfs (ENODEV = unknown fs type). Caller passes env 0 -> bind not required, ENOENT (missing source dir) tolerated. Patch **0037** adds `bindfs` to FILESYS_BASE in MASTER.arm64.sweet; CI `38936550483` -> `xnu/out-0037` (bindfs_vfsops present; QEMU probe regression OK). Image `shim/out/shim-boot-0037w.img` (0037 + sweet-0036hi.adt + ufsrw=1 rootrw=1) booted 17:08:35 UTC (`research/boot0037w.log`). NOTE: userdata has now been modified by rw boots; it no longer equals the v2 image, so sparsediff with v2 as OLD is not safe any more (full reflash or a new baseline needed).
- **0036 phone: launchd boot tasks run; mount -P 1 needs /chosen/boot-manifest-hash.** Boot 0036hr 16:15:32 UTC, photo IMG_20261016_185236: platform check passes; fsck boot task runs (`fsck: not booting main or diagnostic OS. Skipping fsck on OS container`); mount-phase-1: `failed to get filesystem info` x2 (no IODeviceTree:/filesystems/fstab, non-fatal), `mount: data volume missing, but not required in env: 0`, mount_hfs update of /: `GetMasterBlock: Error 16 opening /dev/ufsroot0` (EBUSY, mounted block dev, non-fatal) then mount() EROFS (read-only boot) -> `mount: / failed with 1`; then `failed to get boot-manifest-hash` -> errx exit 66 -> launchd panic `mount[3] exited`. /sbin/mount: fn 0x100005f90 reads IODeviceTree:/chosen boot-manifest-hash (hex), bindfs-mounts /private/preboot/<HEX>/usr/standalone/firmware (ENOENT tolerated unless required). `tools/mkadt.py` now adds `boot-manifest-hash` = SHA-384("sweet boot manifest") (5CBE3601...5205). ADTs `shim/out/sweet-0036hi.adt`, `research/q0036-hi.adt` (QEMU probe OK, csops 0x26000001). Image `shim/out/shim-boot-0036mw.img` (0036 + new ADT + ufsrw=1 rootrw=1), booted 16:57:47 UTC (`research/boot0036mw.log`): FIRST WRITABLE BOOT of userdata (restore source: v2 image on SSD).
- **0036 CS_SIGNED (phone boot 0036hr pending photo).** Phone boot 0035hr 2026-10-16 15:57:02 UTC (`research/boot0035hr.log`, photo IMG_20261016_180249): highmem works on hardware; shared cache maps (trust-cache warnings only), Apple launchd runs (`Darwin Bootstrapper Version 7.0.0`, `entering ondemand mode`), starts boot task fsck, then userspace panic `boot task is not a platform binary (fsck, /sbin/fsck)`. launchd+0x3fea0: `csops(pid, CS_OPS_STATUS)` must have bit 0x04000000. Cause: nothing set CS_SIGNED (AMFI does it in vnode_check_signature), so csproc_get_blob() returns NULL for every process and csops never reports CS_PLATFORM_BINARY (also breaks per-process cdhash/entitlement queries). QEMU probe init (`csops` status printer, scratchpad csq/) on 0035: `0x02000001`; patch **0036** (`*cs_flags |= CS_SIGNED` in the SWEET AMFI hook), CI `38929635791` -> `xnu/out-0036`: `0x26000001`. Images `shim/out/shim-boot-0036hr.img` / `-0036hw.img` (same cmdlines as 0035). 0036hr booted 16:15:32 UTC (`research/boot0036hr.log`). Next launchd boot tasks (embedded __config plist): fsck -qL and mount -P 1/2 (RequireSuccess); no /etc/fstab on the image.
- **0035 ENTITLEMENTS + PLATFORM BINARIES (QEMU verified).** `xnu/patches/0035-sweet-amfi-entitlements-platform-binaries.patch`: new `iokit/Kernel/arm/SweetEntitlements.cpp` (OSObject subclass: OSDictionary from OSUnserializeXML of the signature's XML entitlements + original XML for CS_OPS_ENTITLEMENTS_BLOB); `bsd/kern/sweet_amfi.c` answers queryEntitlementBoolean/String(+WithProc, string also matches array members), copyEntitlementAsOSObject(+WithProc, retained), asdict (retained), get_xml (kalloc_data copy); built-in MAC policy "SWEET AMFI" (registered from bsd_init before vfs/exec) with mpo_vnode_check_signature: every signed binary on the MNT_ROOTFS mount gets CS_PLATFORM_BINARY (stand-in for AMFI's static trust cache: iOS system binaries are ad-hoc, cd_flags 0x2, platform byte 0), and attaches entitlements ONLY for the writable copy (cs_blob != csb_ro_addr; revalidation passes the RO blob). LESSON: first version attached in adjustContextWithoutMonitor -> QEMU `unable to adjust OSEntitlements context without monitor: 53` because ubc_cs_convert_to_multilevel_hash (4K-page signatures on 16K kernel) sets csb_entitlements_blob = NULL; ALL iOS 16 binaries (launchd, backboardd, SpringBoard) use 4K code pages, so this would have broken launchd on the phone. Boot-arg `sweet_amfi_debug=1` logs `SWEET AMFI: <ident>: N entitlements (test: ...)`. `tools/mkinit.py OBJ OUT [ENTS.plist]` adds an XML entitlements blob (special slot -5; default output byte-identical). QEMU `research/q0035-ent` (RAM disk `research/root-hfs-ent.img`, init with 3 test entitlements, highmem): `org.sweet.init: 3 entitlements (test: bool 1 string 1 array 1)` then init PID 1. MAC policies loaded: 0034 = 1, 0035 = 2 (QMP `mac_policy_list`). CI `38909807230` -> `xnu/out-0035`. Phone images: `shim/out/shim-boot-0035hr.img` (highmem, ro), `-0035hw.img` (highmem, +ufsrw=1 rootrw=1), `-0035r.img` (low mem fallback).
- **PHONE TEST ORDER (updated):** 0035hr -> if instant reset, 0035r -> then 0035hw.

- **HIGHMEM: XNU in the upper DDR bank, ~3.95 GiB (was 1.2 GiB).** Live FDT memory = <0x80000000 2G> + <0x1_00000000 0xfcc00000>; all fixed reserved-memory carve-outs are in the low bank (highest: ramdump_fb 0xaf000000, rmtfs ~0xfde01000), dynamic pools have alloc-ranges <= 0xffffffff, UFS node has no `iommus` (Linux DMAs anywhere). `tools/mkadt.py --highmem` sets /chosen dram-base 0x100000000 dram-size 0xfcc00000; `tools/mkpayload.py` now takes phys_base/mem_size from the ADT (default payloads byte-identical, verified); `tools/qemu-sweet.py` sizes -m from the payload (8G for highmem). Patch **0034** (`0034-sweet-ufs-dma-above-4g.patch`): UFS refuses DMA memory above 4G without UFSHCI CAP.64AS (bit 24), logs `DMA at 0x...`. CI `38905889883` success -> `xnu/out-0034`. **QEMU verified** (`research/q0034-hi`, ADT `research/q0034-hi.adt` --qemu --highmem, HFS RAM disk): phys_base 0x100000000, init PID 1 heartbeat, no panic; `max_mem` = `mem_size` = 0xfcc00000 read via QMP (`research/q0034-hi-mem`). Phone images: `shim/out/shim-boot-0034hr.img` (read-only) / `-0034hw.img` (+ufsrw=1 rootrw=1), ADT `shim/out/sweet-0034hi.adt` (asmb SIP + sweet-ufs + highmem). PHONE RISK: unknown runtime TZ/XPU protection in the upper bank would show as an instant reset; fall back to 0033r/w. Watchdog ruled out for the overnight reset: msm-watchdog bark is 20 s (qcom,bark-time 0x4e20) yet panic screens stay up for many minutes.

- **Offline research 2026-10-16 (user away, phone unavailable). Images rebuilt** `shim/out/shim-boot-0033r.img` / `-0033w.img` now also carry `wdt_test=no_user_checkin`. NEXT ON PHONE: boot 0033r (expect past in6_nigroup), then 0033w (first writes: rw root fixes HFS link-chain bits itself and gives /var for launchd sockets /var/run/syslog, /var/run/lockdown.sock).
- **launchd.plist** (`/System/Library/xpc/launchd.plist`, compiled; 532 daemons, 66 RunAtLoad/KeepAlive, list in scratchpad `early-daemons.txt`). `_PanicOnCrash` daemons: containermanagerd/usermanagerd (InternalOnly), lockdownd/remoted/trustd/remotepairingdeviced (AutomationOnly), **watchdogd unconditional** (KeepAlive SuccessfulExit=false). watchdogd needs IOKit `IOWatchdog` kext service; if absent it exits only when `kern.hv_vmm_present` (ADT `/defaults/vmm-present`, hvg_sysctl.c) or with boot-arg `wdt_test=no_user_checkin` ("detected testing boot-args to not run, exiting"; reads kern.bootargs). Using the boot-arg (vmm-present would change many daemons; keep as an option).
- **GUI path research (QuartzCore in the shared cache, `ipsw dyld str CACHE STR`, ~10 s/search):** CA::WindowServer has IOMFBServer/IOMFBDisplay (Apple DCP/IOMobileFramebuffer), AppleCLCDDisplay, AppleRGBOutDisplay, **VirtualServer/VirtualDisplay** and **MemorySurface**, EAGLServer. Renderers: CA::OGL::MetalContext, GLContext and a **CPU software rasterizer CA::OGL::SW** (samplers/blend modes; "image is too large for software renderer"). Env knobs: `CA_ENABLE_OGL`, `CA_DISPLAY_TYPE`, `CA_FORCE_LOCAL_SERVER` (249 CA_* vars). Hypothesis (unverified): backboardd's render server could run a VirtualServer/MemorySurface with the SW renderer and we copy the surface to the ABL framebuffer -> needs disassembly of CA::WindowServer server creation. Expected other GUI walls: IOSurface (closed-source kext; needs a reimplementation), IOMobileFramebuffer user client, IOHID touch events, AppleKeyStore/keybag (SEP) for lock state, MobileGestalt answers (AppleCLCD etc.).

- **0032r RESULT (boot 05:07:50 UTC, `research/boot0032r.log`, photo IMG_20261016_071200): SHARED CACHE MAPPED, LAUNCHD RUNS.** With SIP relaxed (ADT asmb) the `not in trust cache` lines are only warnings for every subcache (.31 ... .42.dyldlinkedit); no SIP rejection; libSystem loads; launchd configures networking (`skip attaching fsw to lo0 using legacy TX model`) -> kernel data abort far 0x28 in `SHA1Init` (symbolized as sha1_init) from `in6_nigroup` (IPv6 on lo0): g_crypto_funcs NULL. Kernel addresses are unslid: `~/swift/usr/bin/llvm-symbolizer --obj=KERNEL ADDR` works directly.
- **0032** BearSSL SHA-1 (`0032-sweet-bearssl-sha1.patch`), **0033** BearSSL SHA-384/512 (`0033-sweet-bearssl-sha384-sha512.patch`, BearSSL ctx stored in SHA512_CTX, static-asserted to fit; ubc_subr.c uses SHA-384 for code directories). `0020-stage-bearssl.sh` now also stages hash/sha1.c, hash/sha2big.c, codec/{dec,enc}{32,64}be.c. CI `38854909053` success (0032-only run `38854802073` superseded). Kernel `xnu/out-0033` (SHA1Init -> _br_sha1_init verified by disassembly; nm symbols have a leading underscore). Images (ADT sweet-0032): `shim/out/shim-boot-0033r.img` (read-only), `shim-boot-0033w.img` (+ufsrw=1 rootrw=1). Still NULL g_crypto_funcs users: des, chacha20poly1305, rsa, aesxts, rand, flow_divert.
- `research/check-patch-order.py` now skips patches touching CI-staged sweet_hfs sources (0031) instead of stopping.

- **0031r RESULT (boot 05:03:52 UTC 2026-10-16, `research/boot0031r.log`, photo IMG_20261016_070508): SHARED CACHE FOUND.** dyld now opens `dyld_shared_cache_arm64` (v2 image hard links), kernel refuses to map it: `shared_region: ... map(...'dyld_shared_cache_arm64'): not in trust cache` -> `vnode is not SIP-protected` (vm_unix.c: macOS arm64 path needs trust cache, else root-owned + SF_RESTRICTED unless CSR_ALLOW_UNRESTRICTED_FS) -> `dyld cache '(null)' not loaded: syscall to map cache into shared region failed` -> libSystem not loaded -> coredump to /cores fails error 30 (EROFS) -> panic initproc failed -> "MACH Reboot" (spins; screen kept). Lots of `hfs: set hardlink bit on vol=iOSRoot cnid=... linkid=...` spam (Linux-made hard links lack the link-chain bit; read-only mount cannot persist the fix). FIX: ADT `/chosen/asmb` with `lp-sip0`=0x6f (u64; incl. CSR_ALLOW_UNRESTRICTED_FS) and `lp-sip1`=1 (unauthenticated root), `tools/mkadt.py` -> `shim/out/sweet-0032.adt`. Images with kernel 0031: `shim/out/shim-boot-0032r.img` (read-only) and `shim-boot-0032w.img` (+ufsrw=1 rootrw=1).

- **2026-10-16 morning:** userdata now = **v2** image (`diff-v1-v2.simg` flashed 21:06:50 UTC 2026-10-15, OKAY, `research/flash-userdata-diff-v2.log`); future diffs use `ios16-root-20H392-v2.img` as OLD. Booted `shim-boot-0029k.img` (ignition_level=1) right after (`research/boot0029k-v2.log`); **no photo** (user asleep). Next morning the phone was in PixelOS recovery = some hardware reset (ABL then booted Android, which cannot use userdata). OBSERVATION: our kernel cannot reset the SoC itself (`PE_halt_restart` is never set; reboot/halt print "MACH Reboot"/"CPU halted" and spin), so the reset came from outside XNU: Qualcomm watchdog or a TZ/XPU violation. Unknown which; re-boot 0029k and watch/video until the reset. Do NOT tap factory reset/format data in recovery (would wipe the iOS image).
- **0030** (`xnu/patches/0030-sweet-ufs-writes.patch`, CI `38852655542`): UFS WRITE(10) + read-modify-write for partial 4 KiB blocks + SYNCHRONIZE CACHE (DKIOCSYNCHRONIZE), only with boot-arg `ufsrw=1`; `ufs_write_blocks` re-checks partition bounds before every write (only place data goes out).
- **0031** (`xnu/patches/0031-sweet-read-write-root.patch`, CI `38852837176`): boot-arg `rootrw=1` clears MNT_RDONLY before the root mount (no data volume on sweet: /private/var is on the root; image has no /etc/fstab); Apple HFS accepts a dirty non-journaled ROOT read-write on SWEET (logs "mounting dirty non-journaled root read-write"). Later: journaled HFS for crash safety. Kernel `xnu/out-0031` (CI `38852837176` success, 5m31s; 0030 run cancelled by the newer push). Boot images (phone ADT `sweet-0028.adt`, ramdisk byte-matched): `shim/out/shim-boot-0031r.img` = 0029k args (read-only, ignition_level=1) and `shim/out/shim-boot-0031w.img` = same + `ufsrw=1 rootrw=1`. PLAN: boot 0031r first and film until the reset (diagnose overnight reset), then 0031w (first ever writes to userdata; v2 image on the SSD is the restore source). `research/check-patch-order.py` cannot check 0031 (staged sweet_hfs files are not in its index); CI stage scripts run first, so CI is the check.

- **ignition_level=1 result** (boot 21:01:39 UTC, `research/boot0029k.log`, photo IMG_20261015_230308): preboot/cryptex stages skipped (need >= 2/3), `dylib_cache: finding shared cache on system volume: ignition level = 1, search root fd = 4, subpath = System/Library/Caches/com.apple.dyld/` -> not found -> `ignition boot failed: 19` -> no shared cache -> libSystem not loaded. FIX IN PROGRESS: image v2 = copy of the flashed image + `/System/Library/Caches/com.apple.dyld/` with HARD LINKS to the 44 cryptex cache files (no extra space; avoids symlink-following doubts), then `tools/sparsediff.py ios16-root-20H392.img ios16-root-20H392-v2.img diff.simg` and flash only the diff. Boot with `ignition_level=1` (shim-boot-0029k.img).
- **ignition_level=0 result** (boot 20:58:07 UTC, `research/boot0029j.log`, photo IMG_20261015_230037): all stages skipped as "ignition level insufficient" (hello/preboot/cryptex1 sniff >= 2, select os cryptex path/graft >= 3, **dyld_cache >= 1**), `ignition boot failed: 89`, "ignition partially disabled", then same `Library not loaded: /usr/lib/libSystem.B.dylib (no such file, no dyld cache)`. => dyld gets the shared cache directory from ignition's dyld_cache stage. Next: `ignition_level=1` (`shim/out/shim-boot-0029k.img`) to skip preboot/cryptex stages but run dyld_cache; its log "finding shared cache on %s ... subpath = %s" will show where it searches. If it searches rootfs /System/Library/Caches/com.apple.dyld, add a symlink there (image rebuild; consider a diff-only sparse flash tool to avoid rewriting 12 GB).
- **APPLE dyld/launchd RUNNING (libignition) with `unentitled_ios_sim_launch=1`** (boot 20:53:24 UTC, `research/boot0029i.log`, photo IMG_20261015_225617): kernel prints "Allowing spawn of iOS binary ... boot-arg set to true"; `shared_region: ... check_np ... vm_shared_region_start_address() failed` (no region yet, normal); dyld's built-in **libignition** (Darwin Ignition Sequence 1.0.0, libignition-51~1974; prints rd=ufsroot0, hardware target sweet, ignition level 0x5, platform 0x2, boot spec local, 7 stages): `hello from launchd.1` -> `preboot: mounting preboot` -> `failed to lookup preboot: 25` (ENOTTY: looks for a separate Preboot volume by role) -> ignition fails -> dyld `Library not loaded: /usr/lib/libSystem.B.dylib ... (no such file, no dyld cache)` -> launchd exit -> panic initproc failed. dyld boot-args found via strings: `ignition_level`, `ignition_force_dylib_root` (forced rootfs/livefs/cryptex fallback), `ignition_halt_after`, `ignition_live_app_graft`; dyld cache search paths include /System/Cryptexes/OS, /System/Volumes/Preboot/Cryptexes/OS/, /private/preboot/Cryptexes/OS/ (present in our image). Next try `ignition_level=0` (`shim/out/shim-boot-0029j.img`).
- **APPLE launchd EXECUTED FROM UFS (2026-10-15).** Flashed iOS image: `img2simg` -> `ios16-root-20H392.simg` (12.1 GB) then `fastboot -S 512M flash userdata ...simg` (24 chunks, 307 s, `research/flash-userdata-ios16.log`; a raw-image flash was killed by earlyoom at 2.6 GB RSS - always flash the sparse image). ABL fastboot hung on getvar after the flash; power+vol-down fixed it. Boot 0029u 20:49:04 UTC (`research/boot0029u-ios16.log`), photo IMG_20261015_225134: `hfs: mounted iOSRoot` -> load_init_program /sbin/launchd -> panic `unexpected SIGKILL of launchd (CS_KILLED) with reason -- namespace 9 code 0xe` = OS_REASON_EXEC / EXEC_EXIT_REASON_WRONG_PLATFORM: our kernel is XNU_TARGET_OS_OSX, iOS-platform binaries are "alien" and refused unless spawn attr platform set or DEVELOPMENT TUNABLE `unentitled_ios_sim_launch`. Next try: same kernel, cmdline + `unentitled_ios_sim_launch=1` (`shim/out/shim-boot-0029i.img`). LONGER TERM: macOS-config kernel marks iOS maps alien (vm_map_mark_alien) and differs from iOS in many policies; an iPhoneOS-config kernel build may eventually be needed.
- **iOS 16 ROOT IMAGE BUILT:** `/run/media/dipa/android/ios-sweet-ipsw/ios16-root-20H392.img` (16 GiB case-sensitive HFS+, label iOSRoot, 12 GB used, fsck OK after `fsck.hfsplus -y` rewrote 32 non-ASCII localized WorkflowKit Shortcut names Linux decomposes differently). Built by `tools/mkiosroot.sh OS.dmg SYSTEMOS.dmg APPOS.dmg OUT.img [SIZE]` (needs sudo; apfs-fuse as root; OS dmg is UDIF -> link must end .dmg). Contents: iPhone X 20H392 OS root + SystemOS cryptex at /private/preboot/Cryptexes/OS (so /System/Cryptexes/OS -> cache, 44 files, dyld_v1 arm64) + AppOS at .../App. /sbin/launchd and /usr/lib/dyld root:wheel 0755. NEXT: (confirm) `fastboot flash userdata ios16-root-20H392.img` (auto-sparse), boot 0029u (rd=ufsroot0) -> Apple launchd attempt.
- **MILESTONE ON HARDWARE: BOOT FROM INTERNAL FLASH.** 0029 CI `38797924912` PASSED, `xnu/out-0029` SHA256 `a68bc847...2a37`. Image `shim/out/shim-boot-0029u.img` (payload-0029u = 0029 kernel + `shim/out/sweet-0028.adt` + `rd=ufsroot0`, NO RAM disk). Boots 20:01:34 and 20:12:37 UTC (`research/boot0029u*.log`), photo IMG_20261015_221403: `SWEET UFS: "userdata" on LUN 0: first block 0x2b8c00, 109643 MiB, read-only` -> `BSD root: ufsroot0, major 1, minor 0` -> `hfs: mounted SweetRoot on device b(1, 0)` -> `SWEET: root volume is not authenticated (error 25); continuing unsealed` -> `load_init_program ... /sbin/launchd` -> `*** SWEET userspace: init running as PID 1 ***` -> heartbeat (ran for minutes unattended). userdata currently holds the 8 MB `research/root-hfs.img`. NEXT: build a multi-GB HFS+ image with the iOS 16 (iPhone X 20H392) userland (OS rootfs + SystemOS cryptex contents incl. dyld shared cache at /System/Library/Caches/com.apple.dyld; preserve modes/owners/symlinks; decompress LZBITMAP via apfs-fuse), flash it to userdata (sparse, needs user OK), then try Apple's dyld/launchd. Driver is read-only (root mounts RDONLY), fine for first launchd attempts.
- **userdata FLASHED with the 8 MB HFS test volume** (user said "flash it", 2026-10-15 19:53:17 UTC, `research/flash-userdata-hfs-test.log`: `fastboot flash userdata research/root-hfs.img` OKAY; pre-checks: one sweet device, partition-size:userdata 0x1AC4BFB000, partition-type f2fs, image fsck OK, SHA256 3626ea69...). Android userdata is now destroyed (expected/approved). Boot 0028u at 19:53:20 (`research/boot0028u-hfs.log`), photo IMG_20261015_215541: `BSD root: ufsroot0` -> **`hfs: mounted SweetRoot on device b(1, 0)` from internal UFS** -> panic `rootvp not authenticated after mounting @bsd_init.c:931` (arm64 macOS-config requires FSIOC_KERNEL_ROOTAUTH sealed root for non-ramdisk roots). Patch **0029** (`dd1c284`): SWEET logs `SWEET: root volume is not authenticated (error N); continuing unsealed` instead of panicking (Apple configs keep the panic; pivot_root still requires auth). CI **`38797924912`** running. Next: download out-0029, phone image with sweet-0028.adt + rd=ufsroot0 (no RAM disk), boot -> expect init from UFS.
- **UFS ROOT DRIVER VERIFIED ON HARDWARE (read-only).** 0028 CI `38796139570` PASSED, `xnu/out-0028` SHA256 `8b981640...9da6`; QEMU HFS RAM-disk regression `research/q0028-hfs` still runs init. Phone boot 2026-10-15 19:50:24 UTC (`research/boot0028u.log`, image `shim/out/shim-boot-0028u.img`, phone ADT `shim/out/sweet-0028.adt` with /sweet-ufs, NO RAM disk, `rd=ufsroot0`), photos IMG_20261015_215151/215220: `SWEET UFS: "userdata" on LUN 0: first block 0x2b8c00, 109643 MiB, read-only` -> `BSD root: ufsroot0, major 1, minor 0` -> `hfs_ValidateHFSPlusVolumeHeader: unknown Volume Signature : f188` (Android-encrypted data, as expected) -> `cannot mount root, errno = 19`, kernel retries mountroot (no panic). Nothing written to flash. NEXT (destructive, needs user confirmation right before): `fastboot flash userdata research/root-hfs.img` (8 MB HFS with test init) then boot rd=ufsroot0 -> expect init from internal flash.
- **PATCH 0028 (`33aceac`): XNU read-only UFS root device**, CI **`38796139570`** running (next artifacts xnu/out-0028, research/bt29, run29.log). `bsd/dev/sweet_ufs.c`: reuses ABL's UFSHCI state (like the shim probe), takes over UTRL at a kmem_alloc_contig region (DMA layout: UTRL 0x0, UCD 0x1000, 1 MiB bounce 0x4000), verifies UTRLBA readback before any doorbell, IE=0 polled, one SCSI cmd at a time on LUN0 (TUR x3, READ(10) via bounce, PRDT 256 KiB chunks), flush_dcache64 by PA around each command (host not dma-coherent per DT), finds GPT partition by name (`ufsroot=` boot-arg, default `userdata`), exposes `/dev/ufsroot0`/`rufsroot0` (512-byte logical sectors, physical 4 KiB, DKIOC* ioctls), refuses writes (EROFS). IOKitBSDInit: `rd=ufsroot0` -> sweet_ufs_rootdev() (lazy init) else panic. ADT: `tools/mkadt.py` adds `/sweet-ufs` reg <0x1d84000 0x3000> for the PHONE only (not --qemu). Local compile OK, imports resolve. Sandbox research/bt28 (pre0028 originals). FIRST PHONE TEST PLAN (non-destructive): boot 0028 with phone ADT + `rd=ufsroot0` and NO RAM disk: expect `SWEET UFS: "userdata" on LUN 0: first block 0x2b8c00, 109643 MiB` + `BSD root: ufsroot0`, then root mount failure (userdata is still Android-encrypted) -> panic. That validates the driver before flashing an HFS image into userdata (needs explicit user confirmation at that time).
- **SUPERSEDES the 64 GiB iosroot GPT plan: user said "u can delete android" (2026-10-15).** Use the existing `userdata` partition (LUN0 sda34, 4K LBA 0x2B8C00, 0x1AC4B MiB ~107 GiB) directly as the iOS root: NO GPT changes. Keep bootloaders, recovery (OrangeFox), modem/persist/fsg/modemst untouched. Write the HFS image later with `fastboot flash userdata` (sparse, auto-split under the 768 MiB limit). Android will no longer boot normally (expected; reinstallable). Order: XNU UFS driver first, read-only against the current GPT; flash only once it can locate userdata. Nothing erased yet.
- **DECIDED (user, 2026-10-15): 64 GiB `iosroot` on LUN0 (sda), taken from userdata (wipes Android user data; Android/super kept).** Planned GPT (4K LBAs): userdata 0x2B8C00..0xD7D6FF (~43 GiB, keep type/unique GUIDs and attributes); iosroot 0xD7D700..0x1D7D6FF (0x1000000 blocks = 64 GiB, 1 MiB aligned); backup GPT area unchanged. Procedure: user backs up phone data -> boot OrangeFox recovery (adb) -> back up GPT (sgdisk --backup + raw dd of LBA 0-5 and last 6 blocks) to research/ -> sgdisk edit -> Format Data -> verify Android boots to setup. NOT EXECUTED YET.
- **INTERNAL UFS WORKS FROM THE SHIM (read-only), user authorized internal-UFS approach incl. flashing (2026-10-15, "i allow everything").** Shim probe `shim/ufs.c` (commit `12ed3ed` + filter): ufshc@1d84000 is UFSHCI 2.1 (ver 0x210, cap 0x1587031F, 32 slots), ABL leaves HCE=1, HCS=0x10F (device present, lists ready, UIC ready); probe takes over UTRL at its own buffer (verifies UTRLBA readback before any doorbell), TEST UNIT READY/READ CAPACITY/READ(10) all succeed. LUN0 = 0x1D7D800 x 4 KiB (~126.6 GB), valid GPT (64 entries at LBA 2). Photos IMG_20261015_212916/213325/213429. Big LUN0 partitions (start in 4K LBAs / MiB): super 0xCA00/0x2200 (8.5 GiB), logdump 0x22CA00/64, minidump 0x230A00/128, rawdump 0x238A00/128, recovery 0x240C00/128, cache 0x248C00/384 ext4, exaid 0x260C00/384, cust 0x278C00/1024 ext4, **userdata 0x2B8C00/0x1AC4B MiB (~107 GiB), fs unreadable = encrypted (metadata encryption)**. cache..cust contiguous = only 1.75 GiB (too small for iOS ~10+ GiB). Plan needing user consent: shrink userdata in GPT (wipes Android data) and add an `iosroot` partition at the end of LUN0. LUNs 1-5 not listed yet (sdb..sdf backed up in backup/lun).
- **fastboot limit measured (2026-10-15, read-only getvar):** `max-download-size: 805306368` (768 MiB); `max-fetch-size` unsupported; `is-userspace: no` (ABL fastboot). A `fastboot boot` image (shim+kernel+RAM disk) must be < 768 MiB, so the 2.5 GiB iOS shared cache cannot ride in the boot RAM disk even if XNU gets all RAM. Real userland needs storage access (UFS driver, or USB host) or a much smaller cache. Unlocking full RAM is still needed later (GUI).
- **iOS 16 USERLAND SOURCE (Claude, 2026-10-15).** Chose **iPhone X (iPhone10,3/10,6, D22/D221AP)** iOS **16.7.16 (20H392)** over iPhone 8: same A11 (no PAC -> plain arm64, runs on Kryo 470/ARMv8.2), last iOS for A11; X userland is home-button-less and tall-screen (1125x2436 vs sweet 1080x2400), better fit for later GUI. Note the X has its OWN SystemOS cryptex (different digest from iPhone 8's). IPSW URL in `research/ipsw-x/URL.txt` (+ BuildManifest). Images on the user's external SSD (NOT in git, do not format that disk: it holds the user's photos): `/run/media/dipa/android/ios-sweet-ipsw/iPhone10,3_16.7.16_20H392/` — `087-86593-047.dmg` = Cryptex1,SystemOS (2,743,074,816 B), `087-86698-044.dmg` = OS rootfs (4,730,814,044 B), both zip CRC-32 verified, plus Firmware/*.root_hash/.trustcache/.mtree. AppOS cryptex is 087-86715-047.dmg (10 MB, same as iPhone 8).
  - Images are raw APFS; files use LZBITMAP (decmpfs type 14). 7z cannot decode. Tools: `ipsw` 3.1.738 (AUR ipsw-bin, user-approved) needs apfs-fuse on Linux; **apfs-fuse** built in user space (system cmake broken: cmake 4.4.4 wants libjsoncpp.so.27, jsoncpp 1.9.6 installed = partial upgrade, NOT fixed) with pip cmake + `-DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DCMAKE_CXX_FLAGS="-include cstdint"`, installed to `~/.local/bin/apfs-fuse` (+apfs-dump-quick). Mount via a comma-free symlink (apfs-fuse splits options on ',' in `iPhone10,3`; exFAT has no symlinks -> put link elsewhere): `apfs-fuse LINK/087-86698-044.dmg MNT` -> `MNT/root/...`; unmount `fusermount3 -u MNT`.
  - Verified from headers: `dyld_shared_cache_arm64` magic `dyld_v1   arm64`; `/sbin/launchd`, `/usr/lib/dyld` = cputype 0x100000c subtype 0 (plain arm64). libSystem exists only inside the cache.
  - **BLOCKER for real userland via RAM disk:** shared cache = 3.10 GiB in 44 files (~2.5 GiB without the 592 MB `.symbols`), but the kernel manages only 1.20 GiB (0xb0000000..0xfd000000). Options: (A) give XNU the phone's full ~6 GB (banks 0x80000000+2G and 0x100000000+0xfcc00000, carve-out holes need pmap support) AND check fastboot max-download-size for a multi-GB boot image; (B) storage driver (Qualcomm UFS) to read a root from flash (no flashing allowed: would need a file/partition strategy); (C) run against individual dylibs extracted from the cache (uncertain).
- **MILESTONE ON HARDWARE: HFS+ ROOT FILESYSTEM -> PID 1.** Boot 2026-10-15 18:22:12 UTC (`research/boot0027b.log`, image `shim/out/shim-boot-0027b.img`), photo `IMG_20261015_202334.jpg`: `BSD root: md0` -> `hfs: mounted SweetRoot on device b(1, 0)` -> `load_init_program: attempting to load /sbin/launchd` -> `*** SWEET userspace: init running as PID 1 ***` -> repeated `SWEET init: still alive`, no panic. Kernel 0027 (built-in Apple OSS HFS + BearSSL MD5), init with SP alignment fix. NEXT: real iOS 16 userland on the HFS image (dyld, libSystem/dyld shared cache, launchd). Known gaps: entitlements (none granted), SHA-1/SHA-384/512 providers, no storage driver (RAM disk only), root mounted read-only.
- **PHONE HFS ROOT (0027) + SIGBUS ROOT-CAUSED.** Phone boot 2026-10-15 17:49:06 UTC (`research/boot0027.log`, photo `IMG_20261015_200031.jpg`): `hfs: mounted SweetRoot on device b(1, 0)` (HFS works on hardware), init printed its first line, then `pid 1 exited -- exit reason namespace 2 subcode 0xa` = SIGNAL/SIGBUS -> `initproc failed to start` panic. Diagnostic boot 18:08:13 UTC (`research/boot0027d.log`, image `shim/out/shim-boot-0027d.img`, diag init `research/diag-init` from scratch diag-init.S with [a][b][c] markers, `cs_debug=1`; photo `IMG_20261015_201547.jpg`): output `PID [a][b]` then SIGBUS -> fault at first `strb w21,[sp]`; no code-signing messages. Cause: kernel enters a static binary with sp at argc, not necessarily 16-aligned (depends on arg/apple string lengths, differs mockfs vs HFS); EL0 SP alignment check -> EXC_ARM_SP_ALIGN -> SIGBUS (sleh handle_sp_align). QEMU does not enforce SP alignment. NOT a kernel bug: real binaries start in dyld which aligns. Fix `1a8fc15`: sweet-init aligns sp at entry. Rebuilt `research/root-hfs.img`, QEMU `research/q0027-hfs2` OK. Phone image `shim/out/shim-boot-0027b.img` SHA256 `098ba46c...c5c` (payload-0027b, ramdisk match check-0027b) ready, awaiting FASTBOOT. Lesson: Assembly `;` is a comment in Apple arm64 asm (use .macro, not ;-joined #define).
- **HFS ROOT WORKS (QEMU).** 0027 CI `38779441895` PASSED, `xnu/out-0027` SHA256 `a8643886...5f6a`. QEMU `research/q0027-hfs` (RAM disk = `research/root-hfs.img`, rd=md0): `BSD root: md0` -> `hfs: mounted SweetRoot on device b(1, 0)` -> `load_init_program: attempting to load /sbin/launchd` -> `*** SWEET userspace: init running as PID 1 ***` + heartbeat, no panic. Phone image `shim/out/shim-boot-0027.img` (payload-0027 = 0027 kernel + sweet-0021.adt + root-hfs.img + rd=md0, ramdisk byte-match check-0027) ready; awaiting FASTBOOT for phone test.
- **HFS ROOT WORK (Claude), patches 0026-0027.**
  - 0026 (`f0e990c` + link fix `64c96f4`): Apple OSS **hfs-627.100.6** (commit `31d5ec238dfab485e78a9a30b8b92d13e8914f03`, paired with xnu-8796.141.3 in macos-135 release.json) staged by `xnu/patches/0026-stage-hfs.sh` into `bsd/sweet_hfs` (core + hfs_encodings; AppleKeyStore include/key prototypes guarded by CONFIG_PROTECT; SDK TargetConditionals copied). New config option `sweet_hfs` (MASTER + MASTER.arm64.sweet); 40 `optional sweet_hfs` files; Makefile.template foreach adds `_CFLAGS_ADD = -include sweet_hfs_compat.h -I...` (MUST come after kernel -D flags; compat undefs BSD/XNU_KERNEL_PRIVATE and the CONFIG_* HFS tests so kext-config.h decides: macOS profile, no content protection). `sweet_hfs_iokit.c` replaces hfs_iokit.cpp/hfs_encodings_kext.cpp: `sweet_hfs_register()` called in bsd_init after vfsinit (encodings init, vfs_fsadd VFS_TBLCANMOUNTROOT, zones, sysctls); is_ejectable 0, iterate_media none, serial KERN_NOT_SUPPORTED, OSKextGetCurrentLoadTag -> kOSKextInvalidLoadTag (renamed via compat macro). hfs_encodings' own `hfs_allocated` renamed per object (separate kexts on Apple; first CI `38777325964` failed on that duplicate at link). mockfs now validates Mach-O magic (its TODO) so non-Mach-O roots fall through to HFS (new fs entries come AFTER mockfs in vfsconf). CI `38778133720` PASSED, `xnu/out-0026` SHA256 `0b49170c...701a`, prints `SWEET HFS: hfs-627.100.6 registered`.
  - HFS+ image: `research/root-hfs.img` (8 MB, mkfs.hfsplus from AUR hfsprogs installed with user approval; loop-mounted with sudo; /sbin/launchd = research/sweet-init, /dev; fsck.hfsplus OK). QEMU `research/q0026-hfs`: `BSD root: md0` then data abort in MD5Init from hfs_getvoluuid (mount computes volume UUID).
  - 0027 (`14bf2b7`): 0020 stager also copies BearSSL hash/md5.c + codec/dec32le.c/enc32le.c; `corecrypto_md5.c` SWEET branch converts MD5_CTX <-> br_md5_context around br_md5_* calls; wrappers sweet_md5.c/sweet_dec32le.c/sweet_enc32le.c. Host test 40/40 match md5sum. CI **`38779441895`** running.
  - Local tooling: `tools/xnu-cc.py` has `XNU_CC_POST` (flags after logged ones). Sandbox `research/bt28/xnu` = 0025 CI tree + 0026/0027 edits; originals `research/pre0026`, `research/pre0027`. HFS local objects `research/hfs-objs`. Checker entries updated to bt28.
  - SHA-1 / SHA-384/512 still have no provider.
- **MILESTONE ON HARDWARE: USERSPACE PID 1 RUNS ON THE PHONE.** Boot 2026-10-15 17:16:00 UTC (`research/boot0025.log`: send OKAY0.410s, boot OKAY0.135s), image `shim/out/shim-boot-0025.img` SHA256 `9dbfa0b1...89db0`. Photo `IMG_20261015_191733.jpg`: `BSD root: md0` -> `load_init_program: attempting to load /sbin/launchd` -> `*** SWEET userspace: init running as PID 1 ***` -> repeated `SWEET init: still alive` (5 s heartbeat), no panic. Kernel 0025 + mockfs RAM disk + built-in no-entitlements AMFI. No flashing performed.
- **NEXT (toward real iOS userland):** real root filesystem with real binaries. Options: (a) build Apple OSS `hfs` (macOS 13.5 tag `hfs-627.100.6`) into SWEET like libpthread, then an HFS RAM disk image; (b) iOS 16 dyld + libSystem/dyld shared cache from the IPSW (needs APFS or repacking onto HFS). Expected hurdles: entitlements (sweet_amfi grants none), SHA-1/MD5/SHA-384/512 providers (BearSSL), missing kexts/daemons. Current init is a static test program, not launchd.
- **MILESTONE: USERSPACE RUNS (QEMU).** 0025 CI `38774788048` PASSED, `xnu/out-0025` SHA256 `5496069b...4877`. QEMU `research/q0025-rd` (150 s, no panic): `BSD root: md0` -> `load_init_program: attempting to load /sbin/launchd` -> `*** SWEET userspace: init running as PID 1 ***` -> `SWEET init: still alive` every 5 s. Exec, ad-hoc SHA-256 code signature, syscalls, devfs /dev/console, select timeouts all work. Phone image prepared: `shim/out/shim-boot-0025.img` 16,515,072 bytes SHA256 `9dbfa0b15140c0bd733a16c4f727f6a7df44a8741f98d8e266d5f2fa4f689db0` (payload-0025 = 0025 kernel + sweet-0021.adt + research/sweet-init + rd=md0; ramdisk byte-match check-0025). Waiting for user to put phone in FASTBOOT.
- **0024 CI `38773277811` PASSED**, `xnu/out-0024` SHA256 `a0ba964b...4348`. QEMU `research/q0024-rd` and **PHONE (boot 2026-10-15 17:05:55 UTC, `research/boot0024.log`, image `shim/out/shim-boot-0024.img` SHA256 `cf3dac86...6964`, 16,510,976 bytes, payload `shim/out/payload-0024.bin` = 0024 kernel + `shim/out/sweet-0021.adt` + RAM disk `research/sweet-init` + rd=md0; ramdisk byte-match `check-0024`)** agree: `Added memory device md0`, `BSD root: md0`, `load_init_program: attempting to load /sbin/launchd`, then data abort in accelerate_entitlement_queries (PC 0x...77d2458, FAR 0x1a0) = NULL AMFI interface. Photo `IMG_20261015_190715.jpg`. RAM disk root is physically verified.
- **0025 (`2518c79`)**: new `bsd/kern/sweet_amfi.c` registers a built-in AMFI interface at EARLY_BOOT/MIDDLE: no entitlements (adjustContextWithoutMonitor succeeds without creating a context, queries KERN_DENIED, copies NULL/KERN_NOT_FOUND, get_xml/transmuted false); WithMonitor KERN_NOT_SUPPORTED; OSEntitlements_query and query_context_to_object panic explicitly (CoreEntitlements closed; no kernel caller); TrustCache version 0 (0015 keys on trust_cache_rt==NULL, img4 absent -> still unavailable); CoreEntitlements table zero (PMAP_CS only). Compiles locally; checker updated (bt27 entries). CI **`38774788048`** running. Next artifacts `xnu/out-0025`, `research/bt29`, `research/run29.log`. Real iOS binaries will need real entitlements later (no OSS CoreEntitlements exists).
- **0021-0024 RAM-disk-root iteration (Claude), QEMU only so far, no new phone boot since 0020.** Each kernel tested with `tools/mkpayload.py KERNEL research/q0021.adt OUT --ramdisk research/sweet-init --cmdline "debug=0xc serial=3 cpus=1 keepsyms=1 -enable_kprintf_spam -noprogress rd=md0"` then `tools/qemu-sweet.py OUT DIR --secs 150 --kernel KERNEL --fail-on-panic` (PATH needs ~/swift/usr/bin for llvm-nm). Fresh ADTs: `research/q0021.adt` (QEMU), `shim/out/sweet-0021.adt` (phone).
  - 0021 CI `38769532000` PASSED, `xnu/out-0021` SHA256 `2b7500a1...962e`, `research/bt25`/`run25.log`. QEMU `research/q0021-rd`: md0 root, then assert `iomediaClass` in IOService::publishHiddenMedia.
  - 0022 (`20ece9c`, publishHiddenMedia without IOMedia class) CI `38770666158` PASSED, `xnu/out-0022` SHA256 `a4d0e787...30c5`, `research/bt26`/`run26.log`. QEMU `research/q0022-rd`: data abort in SHA256_Init (NULL g_crypto_funcs) from vm_kernel_addrhash_internal.
  - 0023 (`c8089d1`, libkern SHA256_Init/Update/Final use built-in ccsha256_ltc_di + ccdigest_init/update on SWEET; also serves code-signing SHA-256; SHA-1/MD5/SHA-384/512 still have NO provider - BearSSL from 0020 could supply them later) CI `38771876423` PASSED, `xnu/out-0023` SHA256 `d763fed7...1003`, `research/bt27`/`run27.log`. QEMU `research/q0023-rd`: **mockfs mounted md0, `load_init_program: attempting to load /sbin/launchd`**, then panic `mockfs_fsnode_vnode failed to create fictitious pages ... rvalue = 5` (mockfs.c:351).
  - 0024 (`3293c80`): mockfs used memdev mi_base (4K page number of a VIRTUAL kernel address for IOKit RAMDisk, truncated to 32 bits) << PAGE_SHIFT as a physical address. Now zero-copy pager mapping only when mi_phys (with 4K units); virtual md uses pagein/blockmap/strategy -> memdev bcopy. memdev's own mdPhys path assumes 4K ppnums (unsafe on 16K arm64), so do NOT switch the RAMDisk to physical. CI **`38773277811`** running. Next artifacts `xnu/out-0024`, `research/bt28`, `research/run28.log`.
  - Sandboxes: bt25/bt26/bt27 contain the next patch's edited files; pristine copies in `research/pre0022`..`pre0024`.
- **PATCH 0021 (Claude): RAM disk root via mockfs -> first userspace program.** Commits `9c37771` (initial; CI `38768500280` FAILED: mockfs_fsnode.c kfree_type(mockfs_fsnode_t) typed-alloc static assert; local xnu-cc stubs `__builtin_xnu_types_compatible` so it can't catch this) and `193772f` (fix), CI **`38769532000`** running: https://github.com/dipa-studio/ios-sweet/actions/runs/38769532000. Next artifacts: `xnu/out-0021`, `research/bt25`, `research/run25.log`.
  - Kernel: `config/MASTER.arm64.sweet` FILESYS_BASE += `mockfs` (XNU's built-in FS: root device is itself a Mach-O, served as /sbin/launchd, plus /dev for devfs). Upstream mockfs bit-rot fixed: kalloc_type/kfree_type used the POINTER typedef mockfs_fsnode_t (nodes were 8 bytes) -> `struct mockfs_fsnode`. `IOService::setRootMedia` asserted IOBlockStorageDriver class exists (IOStorageFamily absent): SWEET-only, a missing class means root=NULL (same as IOSetImageBoot); Apple path keeps assert. All 21 patches apply (`research/check-patch-order.py`); 5 TUs compile locally with -DMOCKFS (`research/mockfs-objs`), imports resolve vs 0020 kernel. Sandbox `research/bt24/xnu` now holds 0021 versions of those 3 files; pristine 0020 copies in `research/pre0021`.
  - Tools: `tools/mkpayload.py --ramdisk IMAGE` appends IMAGE as an extra payload segment right after the kernel, moves kernel_end past it (shim unchanged: ADT+boot_args follow it, image stays below topOfKernelData), and adds ADT `/chosen/memory-map` `RAMDisk`=<phys,size>. Boot with `rd=md0`. Without --ramdisk output is byte-identical to existing 0020 QEMU and phone payloads (verified). `tools/sweet-init.S` + `tools/mkinit.py`: PIC static init (open /dev/console, print PID, heartbeat every 5 s via select, never exits) wrapped into a static arm64 Mach-O (__PAGEZERO, __TEXT@0x100000000, LC_UNIXTHREAD, ad-hoc SHA-256 CodeDirectory v0x20400, 4K pages). Build: `~/swift/usr/bin/clang -target arm64-apple-ios16.0 -c tools/sweet-init.S -o X.o && tools/mkinit.py X.o research/sweet-init` (ld64.lld cannot link static iOS). Signature not verified by a real codesign; the kernel will tell.
  - QEMU with 0020 kernel + RAM disk (`research/q0020-rd.bin`, rd=md0, 150 s `research/q0020-rd150`): `Added memory device md0`, **`BSD root: md0, major 1, minor 0`** (plumbing works), then the setRootMedia assert (now fixed in 0021). NOTE: QEMU needs >60 s to reach IOFindBSDRoot (60 s run showed nothing after stf0; likely RTC/inittodr wait), so use --secs 150.
  - NEXT: download 0021, QEMU 150 s with ramdisk; expect mockfs mount then init exec -> `*** SWEET userspace: init running as PID 1 ***`. Then phone boot with same payload (phone ADT shim/out/sweet-0020.adt pattern + --ramdisk + rd=md0).
- **0020 PHONE RESULT (user transcription of screen, 2026-10-15): KERNEL INIT COMPLETE, WAITING FOR ROOT.** After Skywalk self-tests PASSED, kminit, ifnet_attach lo0/gif0/stf0, screen prints `BSD`, then `Waiting on <dict><key>IOProviderClass</key><string>IOMedia</string><key>Content</key><string>Apple_HFS</string></dict>` and `Failed to write boot-picker-bringup-reason to NVRAM.` No panic. This is IOFindBSDRoot waiting for a root device (none exists); NVRAM warning is expected (no NVRAM driver). QEMU `cpu_idle` snapshot is presumably the same wait (not GDB-confirmed; milestone GDB run was cancelled by user since phone answered it). Draft `research/check-milestones20.gdb` (hbreaks inittodr/vfs_mountroot/IOFindBSDRoot/bsd_utaskbootstrap) left uncommitted/ignored.
- **NEXT MILESTONE: root filesystem -> launchd.** Plan: (1) RAM disk: shim places an image in RAM, ADT /chosen/memory-map `RAMDisk` entry, boot-arg `rd=md0` (XNU md driver). (2) HFS is a separate kext on Apple; build Apple OSS `hfs` (tag paired with macOS 13.5 in distribution-macOS macos-135 release.json) into SWEET like libpthread 0019. APFS is closed. (3) Minimal HFS image with iOS 16 launchd (later: dyld/shared cache; AMFI/code-signing absent will be a later hurdle). User's end goal is full iOS GUI.
- **0020 (AES) VERIFIED + PHONE BOOTED (Claude took over after Codex usage limit).** Actions `38765422261` (`ab9e23f`) PASSED; kernel `xnu/out-0020/kernel.development.sweet` checksum OK; buildtree `research/bt24`, log `research/run24.log`. Actual-kernel AES checks PASS (`research/check-aes20.gdb` / `.log`, 12 extra CBC cases match OpenSSL). 45s QEMU `research/q0020`: no panic, zero unknown glyphs, past old TCP/AES panic -> Skywalk self-tests PASSED -> bsd_autoconf kminit -> ifnet_attach lo0/gif0/stf0; final snapshot PC in `cpu_idle` (idle or waiting; NOT yet diagnosed, could be root-device wait). Image `shim/out/shim-boot-0020.img` 16,461,824 bytes SHA256 `775200cb02d95fc750981516b79d91dcdc96184bbe67a38f9d57c59b4a391828`, ramdisk byte-matches `payload-0020.bin` (`check-0020`). **Phone temporarily booted 2026-10-15 16:10:00 UTC**: one FASTBOOT product sweet, send OKAY0.407s, boot OKAY0.134s, total0.549s, exit0 (`research/boot0020.log`). Awaiting user photo; do not reboot the phone before it. NEXT: read photo; diagnose what QEMU waits on after stf0 (GDB backtrace of threads / longer run). Codex's STOP request below is complete.
- User requests STOP after completing the current0020 AES iteration (Actions/QEMU/phone), then leave a precise committed handoff for another AI. User says FASTBOOT ready again after0019 photo. Do not start a new blocker fix after this iteration.
- Goal: iOS16-generation XNU on Redmi Note10Pro sweet/SM7150. Always commit, use gh/Actions for kernel builds, keep this handoff current. Temporary fastboot boot only; preserve Android/backups. No userland/root filesystem boot yet.
- **Patch0020 update:** initial `e71098d` / Actions `38765012466` superseded by scalar-only compile flags. Added -mgeneral-regs-only to all six provider/BearSSL TUs and corecrypto_aes.c; object disassembly now confirms no SIMD. Updated implementation `ab9e23f`, Actions `38765422261` queued/running: https://github.com/dipa-studio/ios-sweet/actions/runs/38765422261. Do not launch another run. portable BearSSL AES CBC and legacy one-block ECB wired directly into SWEET corecrypto_aes.c. Genuine bitslice implementation, no CPU AES/SIMD requirement, heap or fake global crypto table. Source fetched by `0020-stage-bearssl.sh` from official BearSSL git at immutable `7bea48e5e850ab4cafbe68d3765cdaba13a86d6f`; MIT license retained, downloaded source stays out of git. Kernel limits include adapter only. All128/192/256-bit keys, CBC encrypt/decrypt, copied contexts, in-place/out-of-place; zero block count and size overflow handled, invalid keys clear context. Seven TUs compile to arm64 objects (`research/aes-objs`), imports resolve, all20 patches apply and sources match (`research/patch0020-check.log`). Sandbox `research/bt23/xnu`, originals `research/pre0020`. NEXT: Actions then actual-kernel NIST/random CBC/ECB checks and >=45s QEMU before another phone boot. Next artifacts out-0020 / bt24 / run24.log. 0020 updated CI pending. Local sources/checks match the scalar-only patch.
- **Latest built kernel0019**, implementation `256d3f0`, patches0001-0019. Actions `38763072907` PASSED (4m5s): https://github.com/dipa-studio/ios-sweet/actions/runs/38763072907. Kernel `xnu/out-0019/kernel.development.sweet`, SHA256 `a27df7568f03fb541cf0e8024c0a594fa178a85054fcf9eba29158cbd4c5ecc0`; checksum verified. Log/source `research/run23.log` / `research/bt23` (no nested .git). Seven pthread source/build/header files and staged adaptations byte-match local compile inputs.
- **0019 hardware photo received** `IMG_20261015_175306.jpg`: pthread registration visible, passes mbinit and DLIL checksum/scheduling, same AES fault as QEMU: PC`0xfffffe00079174e0` (`aes_encrypt_key128`), LR`0xfffffe000767c3a4` (`tcp_init`), FAR0x78, x8=0. Disassembly proves NULL g_crypto_funcs->ccaes_cbc_encrypt. Photo processed; no more0019 observation pending. General crypto table remains absent, other hash/mode operations may still fault after0020. DO NOT bypass TCP or install fake crypto. XNU already contains SHA256/HMAC implementations; AES source there is a dispatch wrapper. Full future provider interface libkern/libkern/crypto/register_crypto.h. Apple/corecrypto default README describes evaluation-only licensing, so no external corecrypto was fetched or staged; BearSSL selected for this portable AES integration.
- **0019 pthread FIXED in QEMU and observed beyond its init on phone**: 45s QEMU `research/q0019`, zero unknown glyphs, then AES panic. Actual-kernel API checks PASS `research/check-pthread19.gdb` / `.log`, guest `research/q0019-api`: function/callback table identity, actual provider pthread_init returns, locks/global hash/threadcall/typed zones initialized, thread_selfid via syscall shim + buffer bounds, process hash init/delete via shims restores NULL. Monitor quit prints expected remote-disconnect after PASS. All fixture guests stopped.
- **0019 provider**: genuine Apple libpthread-514.100.2 commit `a6c70ca0e544347a0377babf748f831577ec24f9`, exact paired release with xnu8796.141.3 in distribution-macOS/macos-135/release.json (`research/macos-135-release.json`). 0019 shell stage runs before patches (workflow copies *.sh); three SWEET wrapper TUs use kext BSD header view, vm_fault_external, renamed provider-side pthread_kern/current_uthread; register real function table at EARLY_BOOT SECOND, real pthread_init later. Stager applies bounded address casts, zero user addresses, proper panic format. SWEET opaque ksyn storage enlarged48->56 for trailing kwe_uth, checked with provider static assertion. Local pre-CI TargetConditionals fixture was syntax-only; artifact bt23 carries actual SDK header and CI is authoritative.
- **Phone0019 temporarily booted** 2026-10-15 15:51:36 UTC: exactly one FASTBOOT/product sweet verified; send OKAY0.406s, boot OKAY0.134s, total0.546s, exit0 (`research/boot0019.log`). Image `shim/out/shim-boot-0019.img`, 16,457,728 bytes, SHA256 `19429a57e486b856880df9e27327ed488e0139345311fdb0350974e72103a9a1`. Phone ADT/payload `shim/out/sweet-0019.adt` / `payload-0019.bin` timer19, unpacked ramdisk byte-match (`check-0019`). EntryPA0xb146b488, kernelendPA0xb2000000, boot_argsPA0xb2004000/top0xb2008000. Last user FASTBOOT+USB reply preceded this boot; do not assume phone is still in FASTBOOT.
- **CPU0018 physically verified** by `IMG_20261015_173951 (2).jpg`: boot CPU0 registered, real SGI1 verified, initialization complete -> BSD/MAC/mbinit -> old pthread-table panic. SweetCPU uses legacy IOCPU, ml_processor_register/processor_start/initCPU, real SGI1 clears SIGPdisabled before max CPUs completion; no forced flags/skipped waits. CPU APIs and two-CPU rejection passed (`research/check-cpu18.gdb`, `q0018-api`, `q0018-smp`). Single core; SMP/suspend unsupported. CURRENT SWEET has NO USE_APPLEARMSMP.
- QEMU next run: generate fresh `tools/mkadt.py research/q0020.adt --qemu` (timer27), mkpayload with `debug=0xc serial=3 cpus=1 keepsyms=1 -enable_kprintf_spam -noprogress`, then `tools/qemu-sweet.py PAYLOAD OUT --secs 45 --kernel KERNEL --fail-on-panic`. 12s can miss later panics because IORTC waits30s. Runner snapshot only: panic exit2, blank/incomplete exit3; absence of panic does not mean complete boot. Qualcomm XPU/ABL/panel and phone SMC PSCI require hardware checks.
- Local checker `tools/xnu-cc.py research/run23.log research/bt23 FILTER --per-file`, XNU_CC_OBJDIR for objects. For new BearSSL TUs add XNU_CC_EXTRA with -I bt23/xnu/libkern/crypto/sweet_bearssl/{inc,src}. Patch checker `research/check-patch-order.py` uses temporary upstream index; source fixtures/artifacts ignored under research. GDB mask registers to unsigned64, use function-entry manual-call return traps, discard manipulated guests. No QEMU guest intentionally left running.

## Session log and earlier handoffs (superseded by the active summary above)

### Prior 0019 transition notes (superseded)

- Goal: iOS 16 generation XNU on sweet. Always commit completed work, use gh/Actions for kernel builds, keep this handoff current. Temporary fastboot boot only; preserve Android/backups.
- **0019 build PASSED** Actions `38763072907` (4m5s), implementation `256d3f0`. Kernel `xnu/out-0019/kernel.development.sweet`, SHA256 `a27df7568f03fb541cf0e8024c0a594fa178a85054fcf9eba29158cbd4c5ecc0`; checksum verified. Log/source `research/run23.log` / `research/bt23`; all seven patched files and staged provider adaptations match local compile inputs. Prefer bt23 as the next baseline.
- **0019 pthread FIXED in QEMU**: 45s run `research/q0019` registers provider, passes mbinit, DLIL SUM16 checks and DLIL thread scheduling. Actual-kernel GDB checks `research/check-pthread19.gdb` / `.log` PASS: function/callback table identity, real _pthread_init returns, locks/global hash/cleanup threadcall/typed zones non-NULL, thread_selfid via actual syscall shim with output bounds, process hash init/delete through actual shims restores NULL. Guest stopped after tests; no fixture left running. GDB monitor quit prints expected remote disconnect after PASS.
- **Current next blocker:** QEMU0019 panic data abort FAR0x78 at `aes_encrypt_key128` PC`0xfffffe00079174e0`, called by `tcp_init` LR`0xfffffe000767c3a4`. Disassembly confirms `g_crypto_funcs == NULL`, loading ccaes_cbc_encrypt at+0x78. General crypto registration is still absent; DO NOT bypass TCP or supply fake crypto. Next integrate a genuine compatible crypto implementation/provider (AES first needed here, other digest/mode APIs also used). XNU contains SHA256/HMAC but no AES implementation; its corecrypto_aes.c is a dispatch wrapper. Full crypto table is in libkern/libkern/crypto/register_crypto.h.
- **0019 phone image prepared and verified**, user reports FASTBOOT+USB again; exactly one device/product sweet verified. `shim/out/shim-boot-0019.img`, 16,457,728 bytes, SHA256 `19429a57e486b856880df9e27327ed488e0139345311fdb0350974e72103a9a1`; unpacked ramdisk matches phone payload (`shim/out/check-0019`, `payload-0019.bin`, `sweet-0019.adt`, timer19). EntryPA0xb146b488; kernelendPA0xb2000000; boot_argsPA0xb2004000/top0xb2008000. Usual debug cmdline cpus=1/-noprogress. **Temporarily booted 2026-10-15 15:51:36 UTC**: send OKAY0.406s, boot OKAY0.134s, total0.546s, exit0 (`research/boot0019.log`). User asked for photo after45s. Await the photo; DO NOT reboot again before observation. Bootloader acceptance only; no0019 physical progress observed yet.
- **Hardware photo confirms 0018 progress** (`IMG_20261015_173951 (2).jpg`): real phone prints `SWEET CPU: boot CPU 0 registered, SGI1 verified, initialization complete`, enters BSD/MAC, reaches `mbinit: done`, then the same missing-pthread-function-table panic as QEMU at pthread_shims.c:318. CPU completion/interrupt delivery is now physically observed. The photo was received; no further phone boot performed yet.
- **Patch0019 committed/pushed `256d3f0`; Actions `38763072907` queued/running:** https://github.com/dipa-studio/ios-sweet/actions/runs/38763072907. Do not launch a duplicate. genuine Apple OSS libpthread-514.100.2 provider (immutable commit `a6c70ca0e544347a0377babf748f831577ec24f9`), paired with xnu-8796.141.3 by Apple's `distribution-macOS/macos-135/release.json` (`research/macos-135-release.json`). `0019-stage-libpthread.sh` fetches/stages it before patches; workflow now copies shell scripts too. SWEET-only wrappers compile all three real kernel sources, rename provider-side symbols, use kext header view and vm_fault_external, register the real function table at EARLY_BOOT SECOND. Existing pthread_init then runs the actual provider initialization. No pthread wait/syscall is bypassed. Source staging includes bounded explicit address casts/zero user addresses and panic-format fixes. SWEET kernel opaque ksyn storage enlarged from48 to56 bytes to contain this provider's trailing kwe_uth, with a provider size assertion. Local compile of three provider TUs plus pthread_shims/kern_fork passed; imports resolve and provider exports do not collide with existing kernel symbols. All19 patches apply and changed sources match (`research/patch0019-check.log`). Source sandbox `research/bt22/xnu`, originals `research/pre0019`, objects `research/pthread-objs`. Local TargetConditionals fixture only has target macros for syntax; CI stages the real macOS SDK header and is authoritative. Next Actions artifacts: out-0019 / bt23 / run23.log; run QEMU >=45 seconds. 0019 CI is pending; no 0019 QEMU run yet.
- **Latest kernel implementation `e7d9550`, patches0001-0018; CI `38760004398` PASSED (3m56s)**: https://github.com/dipa-studio/ios-sweet/actions/runs/38760004398. No build is pending. Kernel `xnu/out-0018/kernel.development.sweet`, SHA256 `b3c8d59acc88f93a2c836eb2527a05ed4fbaac7c580a2ea8c3b795137f4aadf1`; checksum verified. Source/log `research/bt22` / `research/run22.log` (baseline for patch0019; no nested .git). New driver/config sources match CI exactly.
- **CPU wait FIXED in QEMU**: SweetCPU uses legacy IOCPU, validates single boot CPU, ml_processor_register -> processor_start -> initCPU real SGI1 -> scheduler/IOKit completion -> ml_set_max_cpus. It does NOT force a flag or skip a wait. CPU APIs passed: Running CPU0, processor_array[0] association, SGI signalling enabled, name, unsupported secondary-start error (`research/check-cpu18.gdb` / `.log`, `research/q0018-api`). Single-core only; SMP and suspend unsupported. Two-CPU topology fails explicitly (`research/q0018-smp`).
- **Next blocker reproduced in 45s QEMU** (`research/q0018-long`, zero unknown glyphs): BSD initialization reaches MAC framework, network mcache and `mbinit: done`, then **`pthread kernel extension not loaded (function table is NULL). @pthread_shims.c:318`**. Do not bypass pthread_init: find/integrate the matching open-source libpthread kernel implementation and register its real function table. A 12s run `research/q0018` looked panic-free before the 30s IORTC wait elapsed; use >=45s or GDB checkpoints for the next iteration. No userland/root filesystem boot yet.
- **Phone 0018 TEMPORARILY BOOTED** 2026-10-15 **15:31:15 UTC**: exactly one FASTBOOT device verified product sweet; send OKAY0.400s, boot OKAY0.134s, total0.539s, exit0. Local log `research/boot0018.log`. This confirms bootloader acceptance only. User was asked for a photo; await it, DO NOT reboot the phone again before their observation. No flashing performed.
- Current hardware image `shim/out/shim-boot-0018.img`, **16,437,248 bytes**, SHA256 **`b7a23595d143a76c72c9fe2cfcc5d77a8f16987b5af1a2703bbffdfa6922908c`**. Phone ADT/payload `shim/out/sweet-0018.adt` / `shim/out/payload-0018.bin` (timer19), unpacked ramdisk exactly matches payload (`shim/out/check-0018`). EntryPA0xb146b488; kernelendPA0xb1ffc000; boot_argsPA0xb2000000/top0xb2004000. Command line `debug=0xc serial=3 cpus=1 keepsyms=1 -enable_kprintf_spam -noprogress`.
- QEMU payload/ADT `research/q0018.bin` / `research/q0018.adt` (timer27). Run `python3 tools/qemu-sweet.py research/q0018.bin research/NEW-OUT --secs 45 --kernel xnu/out-0018/kernel.development.sweet --fail-on-panic`; fresh ADT seed for a new payload. Output fb.png/fb.txt/regs.txt/qemu.log/result.json. Visible panic exit2; blank/incomplete decode exit3; no_panic_observed is snapshot-only, not successful boot. -noprogress prevents the graphical indicator corrupting console text. Qualcomm XPU/bootloader/panel and SMC PSCI still need physical validation.
- Patches0014-0017 fixed PRNG registration/direct SHA256, explicit unavailable trust-cache service with rejected loads/no matches, built-in SweetPlatformExpert, and timer PPI from ADT (phone19/default19, QEMU27). All their checks/artifacts are preserved in the history below. CURRENT SWEET has NO USE_APPLEARMSMP; do not assume gCPUIC/gAIC/gPMGR AppleARMSMP globals exist.
- Local single-file checker: tools/xnu-cc.py research/run22.log research/bt22 FILTER --per-file, output via XNU_CC_OBJDIR. Patch checker `research/check-patch-order.py` applies all18 via temporary index, matches sandbox sources. Sandbox for0018 `research/bt21/xnu`, originals `research/pre0018`, objects `research/cpu-objs`. First compiler issues were missing machine/atomic.h and nonexistent getNameSymbol; fixed and both TUs compiled successfully before CI. Fixtures/artifacts under research are local-only/ignored.
- GDB: mask int(register)&((1<<64)-1) for unsigned kernel pointers; use function-entry manual-call return traps, discard manipulated guests. No QEMU fixture is intentionally left running.

### Earlier active handoff snapshot (superseded)


- **0018 milestone:** Actions `38760004398` PASSED (3m56s), checksums passed, new CPU/build files byte-match CI tree. Kernel `xnu/out-0018/kernel.development.sweet`, SHA256 `b3c8d59acc88f93a2c836eb2527a05ed4fbaac7c580a2ea8c3b795137f4aadf1`; log/tree `research/run22.log` / `research/bt22`. QEMU `research/q0018` 12s: boot CPU registered, SGI1 verified, CPU initialization complete, **BSD initialization entered** (copyright, MAC framework, buffer headers), no panic/zero unknown glyphs. Direct CPU API checks PASS (`research/check-cpu18.gdb`, `.log`, `research/q0018-api`): CPU0 Running, processor matches processor_array[0], real SGI enabled, CPU name correct, secondary-start returns KERN_NOT_SUPPORTED. Two-CPU ADT correctly panics before registration (`research/q0018-smp`). Longer 45s run `research/q0018-long` still running; next BSD wait/fault not yet identified.
- **Prepared 0018 phone image:** `shim/out/shim-boot-0018.img`, 16,437,248 bytes, SHA256 `b7a23595d143a76c72c9fe2cfcc5d77a8f16987b5af1a2703bbffdfa6922908c`. Phone ADT/payload `shim/out/sweet-0018.adt` / `shim/out/payload-0018.bin`, usual debug args with cpus=1 and -noprogress. Unpacked ramdisk byte-compared (`shim/out/check-0018`). Entry PA remains 0xb146b488; kernel end PA 0xb1ffc000, boot_args 0xb2000000/top0xb2004000. User reports FASTBOOT+USB ready; read-only check found exactly one product sweet. NEXT: temporary fastboot boot of this verified image, record send/boot results, then await hardware photo without rebooting again.
- Patch 0018 committed/pushed **`e7d9550`**; Actions **`38760004398`** queued/running: https://github.com/dipa-studio/ios-sweet/actions/runs/38760004398. Do not launch a duplicate run.
- Active continuation: patch **0018** implemented in `iokit/Kernel/arm/SweetCPU.cpp` + arm64 source list + exact qcom,kryo470 personality. Keeps legacy IOCPU, accepts ONLY the single boot CPU, fills ml_processor_info from parsed topology with CPU object as cpu_id, calls ml_processor_register and processor_start. initCPU sends SGI1 via ICC_SGI1R_EL1 and waits (1-second deadline) for real cpu_signal_handler to clear SIGPdisabled. Only after successful startup calls ml_cpu_init_completed/cpusRunning and publishes completion/max CPUs. Secondary startup/suspend are explicitly unsupported. Local C++ compile passed for both TUs (`research/cpu-objs`), all imports resolve, object contains dsb ishst / ICC_SGI1R / isb; all18 patches apply in order and match sources. Sandbox `research/bt21/xnu`, originals `research/pre0018`; next CI artifacts should use `xnu/out-0018`, `research/bt22`, `research/run22.log`. User has the phone available; first run QEMU, then prepare/temporarily boot useful hardware progress.
- Goal: iOS 16 generation XNU on Redmi Note 10 Pro / sweet. User wants persistent progress, commits, kernel builds via `gh` Actions, and this handoff kept current across agent switches. Temporary `fastboot boot` only; preserve Android and backups.
- Latest kernel implementation: **`aa3f991`**, patches **0001-0017**. All four new Actions builds PASSED: 0014 `38748543058` (4m0s), 0015 `38749549779` (4m3s), 0016 `38750733996` (4m3s), 0017 **`38751507437` (4m7s)**. Latest: https://github.com/dipa-studio/ios-sweet/actions/runs/38751507437. No build is pending.
- **Current blocker: CPU initialization has no SWEET CPU driver.** QEMU registers SweetPlatformExpert, then kernel_bootstrap_thread waits in **kperf_init_early -> ml_wait_max_cpus**. Confirmed via actual-kernel GDB call stack (`research/locate-cpu-wait2.log` / `.symbols`) and normal-run `max_cpus_initialized == 2` (MAX_CPUS_WAIT). Do not force the flag or remove the wait. Next implement real CPU registration and completion using XNU's CPU/processor interfaces. CURRENT SWEET uses legacy IOCPU (`USE_APPLEARMSMP` is absent); enabling AppleARMSMP is a separate architectural change requiring GIC/PMGR services. No userland/root filesystem boot yet.
- Fixed this session: PC=0 unregistered PRNG callback (0014, built-in HMAC-SHA256 provider + direct entropy/write_random hashing); absent Image4/AMFI trust-cache service (0015, unavailable runtime, loads rejected and queries no-match); missing platform driver (0016, SweetPlatformExpert exact personality); incorrect QEMU timer IRQ (0017, validated ADT PPI property, phone default19/QEMU27).
- **Latest kernel** `xnu/out-0017/kernel.development.sweet`, SHA256 `055a80190ab998b4df9203f1102072dcc78faad1779a537a514e522b682b582f`. Buildtree/log **`research/bt21` / `research/run21.log`**; all nine changed C/C++/header/config files byte-match local checked sources. Checksums passed. Entry PA `0xb146b488`, kernel end PA `0xb1ff4000`. Preferred baseline for patch 0018: `research/bt21/xnu` (no nested .git).
- **QEMU verified**: `research/q0017-noprogress` ran **30 seconds**, no visible panic, **zero unknown glyphs**, IRQ exceptions returned normally (4 IRQs, tickless idle). It still waits for CPU completion, so this is NOT a completed boot. Earlier 15s run `research/q0017` captured 122 IRQs, timer value27, GICR_ISENABLER0 `0x08000002`, and CPU WAIT; graphical progress overlay corrupted 13 glyphs. Add **`-noprogress`** to keep the console readable. New runner classifies incomplete/blank decoding explicitly (exit3 with --fail-on-panic), visible panic exits2. Snapshot-only; use regs/GDB to diagnose stalls.
- Current QEMU payload/ADT: **`research/q0017-noprogress.bin` / `research/q0017.adt`**. Run: `python3 tools/qemu-sweet.py research/q0017-noprogress.bin research/NEW-OUT --secs 30 --kernel xnu/out-0017/kernel.development.sweet --fail-on-panic`. Generate fresh seed with mkadt for a new payload. QEMU virt models generic ARM execution, not Qualcomm XPU/bootloader/panel or the phone's SMC PSCI conduit.
- **Prepared phone image**: **`shim/out/shim-boot-0017.img`**, 16,416,768 bytes, SHA256 `51ff7fe30b4a6668c3452ffe1da922c5ac30cb8de60625c2a652587ecbd0ec92`. Phone ADT/payload `shim/out/sweet-0017.adt` / `shim/out/payload-0017.bin` (timer19). Unpacked ramdisk exactly matches payload (`shim/out/check-0017`). Command line **`debug=0xc serial=3 cpus=1 keepsyms=1 -enable_kprintf_spam -noprogress`**. NOT sent to phone this session: known CPU-driver wait should be addressed in QEMU first. Last actual phone boot remains 0013; user's latest photo `IMG_20261015_160033.jpg` confirmed the old PRNG PC=0 panic.
- Direct QEMU/GDB API checks: PRNG 600-byte chunking, buffer bounds, changing output, zero-length reads/writes, user reseed, contended refresh, generator1 init/output PASS again on latest0017 (`research/check-prng17.gdb` / `.log`, guest `research/q0017-api`). Trust-cache unavailable-service/argument/output cases PASS on0015 (`research/check-trustcache.gdb` / `.log`). Platform registration + target/product normal/truncated/zero/null/bounds PASS on0016 (`research/check-platform.gdb`, `research/check-platform3.log`). Different platform ID correctly retains IOPanicPlatform fallback (`research/q0016-negative`). Timer PPI32 and size2 correctly panic (`research/q0017-badppi`, `research/q0017-badsize`); omitted property selects19 (`research/q0017-default`). These are API/bring-up checks, not crypto certification or SMP scheduling validation.
- Local checker **`research/check-patch-order.py`** verifies all17 patches and changed source equality using a temporary upstream git index. Fixtures/logs/artifacts under research are local-only and ignored. For GDB unsigned kernel pointers, mask `int(register_value) & ((1<<64)-1)`; x30/x29 may be rendered signed. Stop at a function entry for manual-call return traps, and discard each manipulated guest after API tests. All fixture QEMU guests have been stopped.


- User wants persistent progress toward iOS 16, commits for completed changes, builds through `gh` / GitHub Actions.
- Keep this file current at every milestone so another agent can resume immediately, including when usage limits interrupt a session.
- Patch 0017 committed/pushed `aa3f991`, Actions `38751507437` running: https://github.com/dipa-studio/ios-sweet/actions/runs/38751507437. Next artifacts: xnu/out-0017, research/bt21, research/run21.log. Do not duplicate.
- Patch 0016 kernel downloaded/checksum verified: SHA256 `d06336c54baa06e0df6561a8bd7df98a9b9f7502c9381c62d1a44c045cd1ce46`, `xnu/out-0016/kernel.development.sweet`; buildtree/log `research/bt20` / `research/run20.log`. QEMU `research/q0016` (10s) prints platform expert registered, zero unknown glyphs, no panic observed BUT stalls (timer mapping still wrong until 0017). Direct actual-kernel GDB tests passed for registered instance and target/product names, including maxLength=1/0 and NULL, sentinels intact (`research/check-platform.gdb`, `research/check-platform3.log`, `research/q0016-api3`). First two fixture attempts used premature/wrong return breakpoints; discarded, corrected fixture uses start-return observation then a function-entry return trap. No phone boot yet.
- Patch 0016 CI `38750733996` PASSED (4m3s); artifacts not yet downloaded/booted. Patch 0017 prepared to fix QEMU timer fidelity BEFORE interpreting future no-panic/stall runs: actual `qemu-system-aarch64 -M virt,gic-version=3,dumpdtb=research/qemu-virt.dtb ...` timer property has virtual PPI 11 => INTID 27, while phone uses INTID 19. Kernel formerly hardcoded 19. New optional /arm-io/gic virtual-timer-intid property selects the PPI (validate exact u32 and 16..31); missing property retains phone default 19. One RO-late global drives GIC enable and sleh_irq dispatch. tools/mkadt.py emits phone19/QEMU27. Both C TUs compile (`research/timer-objs`), ADT serialize/parse checks confirm values/addresses, all 17 patches apply and match. Sandbox `research/bt19/xnu`, originals `research/pre0017`; initial local sleh compile failed due read-only exported header not updated, fixed export and BOTH recompiled successfully. CI exports normally.
- Architecture correction for next agent: CURRENT SWEET board_config does NOT define USE_APPLEARMSMP; it compiles the legacy IOCPU path, not cpu_boot_thread/IOPMGR AppleARMSMP. Existing roadmap mentions AppleARMSMP as a future approach. Do not look for gCPUIC/gAIC/gPMGR globals in the current kernel: they are absent. Determine the actual CPU-init wait after platform registration before choosing the next driver architecture.
- Patch 0016 committed/pushed as `0dcdf5c`; Actions `38750733996` running: https://github.com/dipa-studio/ios-sweet/actions/runs/38750733996. Next artifacts: `xnu/out-0016`, `research/bt20`, `research/run20.log`.
- Patch 0016 implemented: new `iokit/Kernel/arm/SweetPlatformExpert.cpp`, arm64 source list, built-in personality in KernelConfigTables.cpp guarded by ARM64_BOARD_CONFIG_SWEET. Matches only xiaomi,sweet at score 10000, keeps IOPanicPlatform fallback for other hardware. Uses IODTPlatformExpert base initialization/power domain and createNubs CPU logical-ID annotation; overrides top-level publishing because base requires nonexistent Apple NVRAM /options. Publishes real CPU/top-level nodes, provides bounded target/product names, and registers the platform service. GIC/PMGR and arm-io child-bus drivers remain separate work. Both C++ TUs compile (`research/platform-objs`), all imports resolve against 0015/own objects, all 16 patches apply and sources match. Sandbox `research/bt19/xnu`; originals `research/pre0016`. NEXT: full Actions/QEMU; inspect CPU boot waits after the platform registers, do not equate absence of panic with successful boot.
- Patch 0015 CI `38749549779` PASSED (4m3s), checksum verified. Kernel `xnu/out-0015/kernel.development.sweet`, SHA256 `ca1b424a596c7058550ad1659080a333e7643270f019656401d80bf2b876645f`; buildtree/log `research/bt19` / `research/run19.log`. QEMU `research/q0015` (10s, zero unknown glyphs) passes trust-cache handling and machine lockdown, then panics `Unable to find driver for this platform: "xiaomi,sweet" @IOPlatformExpert.cpp:2319` (IOPanicPlatform fallback). Next concrete work: add a built-in SWEET IODTPlatformExpert personality/class; keep the fallback for mismatched platforms. No phone boot yet.
- Direct trust-cache API checks PASSED in the actual 0015 kernel under QEMU/GDB (`research/check-trustcache.gdb`, `research/check-trustcache.log`, `research/q0015-api`): runtime pointers NULL, hash/UUID queries return NOT_FOUND, typed/untyped/legacy loads return NOT_SUPPORTED, capabilities outputs zero and bounds preserved, invalid-argument cases still reject. Second PRNG check also verifies contended refresh returns immediately (`research/check-prng2.log`, `research/q0014-api2`).
- Patch 0015 committed/pushed `8f851d4`, Actions run `38749549779` running: https://github.com/dipa-studio/ios-sweet/actions/runs/38749549779. Do not duplicate.
- Direct PRNG API checks passed in the REAL 0014 kernel under QEMU/GDB, stopped before trust-cache init (`research/check-prng.gdb`, log `research/check-prng.log`, guest `research/q0014-api`). Invoked read_random for 600 bytes (chunking and buffer sentinel intact), repeated output differed, zero-length read/write succeeded, write_random(64-byte input) succeeded, secondary generator 1 initialized and generated distinct output. QEMU log has no exceptions during these checks; guest was discarded after the tests. This tests API behavior, not a cryptographic certification or SMP scheduling.
- Patch 0015 implemented in `bsd/kern/kern_trustcache.c`: SWEET with missing Image4/AMFI marks both runtime pointers NULL and logs service unavailability. Existing static loader handles NULL. Public load APIs return KERN_NOT_SUPPORTED; hash/UUID queries return KERN_NOT_FOUND; capabilities outputs are zero with KERN_NOT_SUPPORTED. Invalid-input checks remain, and Apple paths/available-provider initialization retain existing behavior. No trust is granted. Local arm64 compile passed (`research/trustcache-objs`), all 15 patches apply and sources match. Sandbox `research/bt18/xnu`, baseline `research/pre0015`. Next: Actions/QEMU and direct unavailable-service API checks using GDB.
- Patch 0014 CI `38748543058` PASSED (4m0s), artifact checksum passed. Kernel `xnu/out-0014/kernel.development.sweet`, SHA256 `741de20c851755d333759d7e668346f3edb4f325efac4cc7c142d80d1f5ff75c`; buildtree/log `research/bt18` / `research/run18.log`. QEMU run `research/q0014` (10s, zero unknown glyphs) prints `SWEET PRNG: HMAC-SHA256 registered`, passes commpage initialization, loads vnguard policy, THEN panics `image4 interface not available @kern_trustcache.c:253`. PC=0 fault FIXED IN QEMU. No new phone boot performed.
- Next work: SWEET currently has neither AppleImage4 nor AMFI. `trust_cache_runtime_init` unconditionally requires both; unlike BCM2837, SWEET enters this startup path. Investigate an explicitly unavailable trust-cache runtime with rejected loads/no query matches while providers are absent; preserve all Apple-platform checks. Merely skipping the startup call would leave later AMFI/IMG4 dereferences unsafe. Existing load_static_trust_cache already handles trust_cache_rt == NULL.
- QEMU runner now supports `--kernel MATCHING_KERNEL --fail-on-panic`: runtime font extraction from the payload produces exact `fb.txt`, plus `result.json`; a visible panic returns 2. Baseline 0013 re-run `research/q0013-text` detects the same NULL callback panic with zero unknown glyphs. Synthetic glyph roundtrip (including literal `?`) and invalid-VA rejection passed. Screen rows remain circular, not a full log; `no_panic_observed` does not prove successful boot. README has the invocation.
- Patch 0014 committed/pushed as `be61f99`; Actions run `38748543058` is running: https://github.com/dipa-studio/ios-sweet/actions/runs/38748543058. Do not start a duplicate build.
- 2026-10-15 active: hardware photo `IMG_20261015_160033.jpg` confirms the same PC=0 instruction-fetch abort as QEMU (LR `0xfffffe0007443fe4` = read_random). Independently reproduced with kernel 0013 in `research/q0013` (8-second run); prior allocator fix works. Latest tooling commit reviewed: `8d66d2d`.
- Patch 0014 implemented: registers a built-in HMAC-SHA256 DRBG provider at EARLY_BOOT/FIRST, before commpage creation. A shared mutex serializes output/reseed across CPUs (correctness first; no per-CPU scaling yet), initgen validates CPU identities, refresh uses try-lock and the existing entropy filter/health tests. SWEET entropy accumulation and write_random now use the built-in SHA256 directly; no incomplete g_crypto_funcs table is registered. The existing bootloader-seed requirement remains enforced.
- Local validation: both PRNG translation units compile to arm64 objects in `research/prng-objs`; no SHA256 wrapper imports remain. All 14 patches apply in CI order and resulting PRNG sources match local inputs. Sandbox `research/bt17/xnu`, originals `research/pre0014`, checker `research/check-patch-order.py`. NEXT: Actions kernel build, download to `xnu/out-0014`, run the QEMU payload before requesting another phone boot. Baseline QEMU ADT/payload are `research/q0013.adt` / `research/q0013.bin`.
- 2026-10-15 08:15 QEMU EMULATION WORKS (`tools/qemu-sweet.py`, see "QEMU emulation" below). Patch 0013 VERIFIED in QEMU: boot passes kmem_crypto_init and ulock_initialize. NEXT BLOCKER (reproduced in QEMU, expected on hardware too): `pmap_create_commpages -> random() -> RandomULong -> read_random -> prng_funcs.refresh == NULL` (instruction fetch abort at pc 0, lr read_random+0x34). Nobody calls `register_and_init_prng` (closed corecrypto kext does it on Apple). Fix = patch 0014: SWEET-registered cckprng_funcs provider (osfmk/prng/prng_random.c); note random_cpu_init also panics while !prng_ready. The 07:26 hardware boot of 0013 will most likely show this same panic.
- Previous hardware boot: patch 0013 (`a3a46e2`) CI `38686345689` PASSED (3m44s), image `shim/out/shim-boot-0013.img` was temporarily booted on 2026-10-15 at 05:26 UTC: send OKAY (0.407s), boot OKAY (0.134s), total 0.546s. Superseded by the hardware/QEMU PC=0 observation and patch 0014 work above.
- Latest kernel implementation commit: `8f851d4`. Latest successful kernel CI: `38749549779` (patch 0015), https://github.com/dipa-studio/ios-sweet/actions/runs/38749549779.
- CURRENT image: `shim/out/shim-boot-0013.img`, 16,412,672 bytes, SHA256 `110d1c46aee4b60253db24b6535e9781c4cf0fd25ca2a70e9016cf81378cea25`. Kernel `xnu/out-0013/kernel.development.sweet`, SHA256 `f0b1d375995316c550ce7014ff234d8271e9b9ac2857795ceff41b76ba2cd740`, plain arm64. CI log confirms 0013 applied; checksums passed. Entry PA `0xb146b488`, kernel end PA `0xb1ff4000`.
- Current log/buildtree: `research/run17.log`, `research/bt17` (extracted, no nested .git; preferred baseline for patch 0014). Payload/ADT: `shim/out/payload-0013.bin`, `shim/out/sweet-0013.adt` (includes /defaults). Unpacked ramdisk byte-compared with payload in `shim/out/check-0013`.
- Patch-0012 original image: `shim/out/shim-boot-0012.img`, 16,412,672 bytes, SHA256 `cf4b8ec4a65a51888d71c17d09cd0831d6b761b90e2531fdb8e575c32f4fd24a`. Kernel `xnu/out-0012/kernel.development.sweet`, SHA256 `69b78f49f6459cc63a0af44e7cf73c1779ef72130ef72b12ae86c88183ffc742`; checksums passed and sweet_early_relocate symbol present. Entry PA remains `0xb146b488`, kernel end PA `0xb1ff4000`.
- Patch-0012 log/tree: `research/run16.log`, `research/bt16` (extracted, no nested .git; preferred baseline for next patch). CI log confirms 0012 applied. Payload `shim/out/payload-0012.bin`, ADT `shim/out/sweet-0012.adt`; packed ramdisk byte-compared with payload in `shim/out/check-0012`.
- Active payload command line: `debug=0xc serial=3 cpus=1 keepsyms=1 -enable_kprintf_spam`.
- Latest observed photo: `/home/dipa/Downloads/IMG_20261015_071346.jpg` (local only). Stages 9 (kernel framebuffer VA), 10 (TTBR0 off/TLB flush), 11 (physmap table pointers) and 12 (calling pmap_bootstrap) all visible. Persistent diagnostics are VERIFIED ON HARDWARE.
- pmap.c:1987 is the assert after SecureDTLookupEntry(NULL, "/defaults", &entry). The pmap-max-asids property itself is optional; an empty /defaults uses XNU's MAX_ASIDS. Do not bypass the assertion or guess an ASID limit.
- Previous payload-only fix image: `shim/out/shim-boot-0012-defaults.img`, SHA256 `3ff61a268853c6ea7cbf284833f1346a1d791980ca366b6e1a215a86e040512b` (16,412,672 bytes). Same kernel/CI as 0012; ADT 2516 bytes (`shim/out/sweet-0012-defaults.adt`), root /defaults present with no ASID override. Payload `shim/out/payload-0012-defaults.bin`; unpacked ramdisk exactly matches payload (`shim/out/check-0012-defaults`). This boot reached the allocator crypto NULL-pointer fault below.
- Latest hardware photo: `/home/dipa/Downloads/IMG_20261015_071608.jpg` (local only). Normal serial framebuffer console works. VM bootstrap/zone initialization, logging, scheduler, IPC, KDP and ulock_initialize print before the kmem_crypto_init data abort. gPanicBase warnings are expected because PLATFORM_PANIC_LOG_DISABLED is configured, and are not the faulting call.
- Faulting instruction: `ldr x0, [x8, #0x150]` in crypto_random_kmem_ctx_size; x8 = NULL g_crypto_funcs. Source: libkern/crypto/corecrypto_rand.c and osfmk/vm/vm_kern.c:2448. rand.h explicitly permits NON-cryptographic kmem RNGs, but requires no locking in generation and context size <=256. Do not substitute read_random here: the global PRNG provider is also unregistered and kmem generation must remain lock-free. early_random may seed contexts during single-CPU bootstrap; it uses the built-in HMAC-SHA256 DRBG with the host-generated ADT seed.
- Patch 0013 keeps the replacement entirely private to vm_kern.c: SplitMix64 state is 8 bytes per CPU/sizeclass, initialized using early_random. Uniform selection uses rejection sampling to avoid modulo bias. Other platforms retain the original corecrypto calls; SWEET's generic crypto APIs/registration remain untouched. Reference: https://prng.di.unimi.it/splitmix64.c (Sebastiano Vigna, public domain).
- Validation: vm_kern.c compiles to arm64 (`research/kmem-rng-objs`, using `research/run16.log` + `research/bt16`). Undefined symbols include early_random and NO crypto_random_* references. All 13 patches apply in CI order and match the checked source. Original saved as `research/vm_kern.pre0013.c`.
- RNG host checks: extracted actual new helper in `research/kmem-rng-check.c`; 16,384 outputs match the author's downloaded reference (`research/splitmix64-reference.c`), 147,456 bounded outputs satisfy their limits (including 1 and UINT64_MAX), and a forced rejection advances correctly. Full kernel crypto services and the registered kernel PRNG provider remain future work; this patch only supplies the allocator RNG contract.
- Patch-0011 artifacts: kernel `xnu/out-0011/kernel.development.sweet`, log `research/run15.log`, extracted buildtree `research/bt15` (no nested .git). CI log confirms patch 0011 applied; artifact checksums passed. Kernel is plain arm64, entry VA `0xfffffe000746b488` -> PA `0xb146b488`, kernel end PA still `0xb1ff4000`.
- Patch-0011 image: 16,412,672 bytes, SHA256 `29ad5cbfc752473de4af2c471a24a8b34f92da4bff5afec65c614b90cd3ad53a`. Kernel SHA256 `8ac3a956894b09f7bd0d890de8c5de38c65513287feb1e1bcd12db8ca772ee5c`. Payload/ADT in `shim/out/payload-0011.bin`, `shim/out/sweet-0011.adt`. Header unpacked/checked in `shim/out/check-0011`.
- First patch-0011 attempt timed out waiting for FASTBOOT; superseded by the successful send/boot recorded above. Do not repeat the boot before the user reports the current screen.
- Patch-0011 photo: `/home/dipa/Downloads/IMG_20261015_070218.jpg` (local only). Visible stages 1-8 and old red shim text; entry PA B146B488, boot args PA B1FF8000 / top B1FFC000. No evidence yet locating execution after stage 8.
- Patch-0012 sandbox: `research/bt15/xnu` (NO nested .git). Proposed permanent debug VA: VM_MIN_KERNEL_ADDRESS + ARM_TT_L2_SIZE, in the reserved gap below gVirtBase and above low globals; map the same PA framebuffer as Normal-NC in the final TTBR1 before arm_vm_physmap_init changes phystokv(). Keep the early panic sink until normal kprintf startup.
- Patch 0012 validation: all 4 changed C translation units compiled to arm64 objects in `research/post-ttbr0-objs`; internal header export added to osfmk/arm64/Makefile and recreated locally in EXPORT_HDRS for pe_serial.c. All 12 patches apply in CI order and match all 6 edited files. Baselines are saved under `research/pre0012/`.
- Actual mapping-helper host model (`research/early-map-check.c`, barrier stubbed only for host compilation) confirms: VA `0xfffffe0002000000`, L1 index 2016, L2 index 1; descriptor `0x006000009c000605` = framebuffer PA, Normal-NC, outer-shareable, EL1 RW, PXN+UXN. All other L2 entries preserved. The gap is excluded by ARM_LARGE_MEMORY's pmap_virtual_region(0).
- Next boot command line MUST add `-enable_kprintf_spam`: DEVELOPMENT disables kprintf_output by default even when DB_KPRT is set (`pexpert/arm/pe_kprintf.c`). Planned command line: `debug=0xc serial=3 cpus=1 keepsyms=1 -enable_kprintf_spam`.

### Patch 0012 screen legend (after original stages 1-8)
- 9: kernel framebuffer VA live; 10: TTBR0 off / TLB flushed; 11: physmap pointers rebound.
- 12: calling pmap_bootstrap; 13: pmap_bootstrap returned; 14: early I/O page tables ready; 15: arm_vm_init returned.
- 16: calling serial_init; 17: fbcon config read / mapping; 18: fbcon mapping returned; 19: serial_init returned; 20: kprintf startup complete.
- Normal serial initialization clears the screen, so earlier stages may disappear before 19. If serial exists, early console disables after 20; otherwise early panic output stays enabled.
- Local source sandbox: `research/bt13/xnu` (git baseline `623b060`, patches 0001-0008 already in baseline; uncommitted export edits correspond to patch 0009). Preserve those edits when producing patch 0010.
- Previous compile log/tree: `research/run13.log`, `research/bt13`; previous kernel: `xnu/out/kernel.development.sweet`. New successful log/tree: `research/run14.log`, `research/bt14`; new kernel: `xnu/out-0010/kernel.development.sweet`.
- Current device access: patch-0012 image was temporarily started from FASTBOOT; no adb connection is expected. Never flash partitions for bring-up; use `fastboot boot` with the shim image.
- Patch `0010` lives in `xnu/patches/0010-sweet-early-framebuffer-debug.patch`. Its exact compiled sources are under `research/bt13/xnu`; generated objects are in `research/early-objs`.
- Local checks passed: all 5 changed/new translation units compiled to arm64 Mach-O objects; new console only imports `_doprnt` and `iso_font` (both exist in the previous kernel). All 10 patches applied to a temporary upstream git index in CI order, and all 7 resulting changed source files matched the local compile inputs.
- Reproduce changed-file compilation: `XNU_CC_OBJDIR="$PWD/research/early-objs" python3 tools/xnu-cc.py research/run13.log research/bt13 arm_init.c arm_vm_init.c kern/debug.c arm64/start.s osfmk/arm64/sweet_early.c --per-file` (create the output directory first). The helper now accepts explicit new source paths absent from the old artifact's Makefiles and rejects empty selections.
- Device command result: `adb reboot bootloader`, then `timeout 30s fastboot boot shim/out/shim-boot-0010.img`: send OKAY (16028 KB), boot OKAY, total 0.541s. This confirms bootloader acceptance only, not XNU progress.
- The successful boot above was on 2026-10-14. On 2026-10-15, `timeout 45s fastboot boot ...` timed out waiting for a device; no image was sent. Boot image SHA256 rechecked and unchanged. No new build is needed to repeat the trial.
- Earlier retry: `timeout 90s fastboot boot shim/out/shim-boot-0010.img` timed out (exit 124). This is superseded by the successful 2026-10-15 repeat boot recorded above; do not repeat it until the user reports the screen.
- User observation confirms MMU-on C entry, platform expert, CPU topology/bootstrap, startup bootstrap and cpu_init all complete. Failure is within arm_vm_physmap_init (non-XNU_MONITOR branch), before stage 8 / TTBR0 teardown. Old red shim text remains behind the early console; this is expected because only written rows are cleared.
- New edit/compile sandbox is `research/bt14/xnu` (extracted artifact, NO nested .git; `git diff` there would act on the parent project). Use a saved baseline file / generated unified diff, or explicitly initialize a local baseline before editing. `research/bt13/xnu` does have its own baseline git repo.
- Exact user-reported panic: `arm_vm_init.c:1606 Assertion failed: (temp_ptov_table[ptov_index - 1].va + temp_ptov_table[ptov_index - 1].len) <= physmap_end`.
- Root cause: MacOSX build sets `ARM_LARGE_MEMORY=1`; `XNU_MONITOR` is off. Block alignment in arm_vm_physmap_slide can add gaps, but the non-PPL large-memory physmap_end omitted the padding already present in the small-memory branch. Patch 0011 reserves PTOV_TABLE_SIZE*ARM_TT_TWIG_SIZE (8*32MB) in both the aperture bound and its L1 allocation; monitor/PPL builds retain zero padding. The assertion is preserved.
- Validation: `arm_vm_init.c` compiled to an arm64 object using `research/run14.log` + `research/bt14` (object in `research/physmap-objs`). All 11 patches apply in CI order and produce exactly that source. Host harness `research/physmap-check.c` extracts the real XNU slide function with page-table-write stubs: all 65,536 page-aligned slides within 1GB checked against the current kernel memory layout; old bound fails 65,504 cases, padded bound fails zero; worst overrun 0x1ffc000 bytes. Baseline source saved as `research/arm_vm_init.pre0011.c`.
- CI: https://github.com/dipa-studio/ios-sweet/actions/runs/38638702083 (success; artifacts and full log downloaded).
- New image: `shim/out/shim-boot-0010.img` (16,412,672 bytes, SHA256 `ed2c270e0081bad5ff517be415f9bfe8805463aea7866732203fa97ac737e64e`). Previous image preserved as `shim/out/shim-boot-pre0010.img`.
- New kernel SHA256: `3ee05270cc291c49589a101678f904b1b69cb2f2575e05398bce8a4e052f409a`. Artifact checksums passed; arm64 (not arm64e), early-console symbols present. Payload entry VA `0xfffffe000746a488` -> PA `0xb146a488`; kernel end PA `0xb1ff4000`. Command line remains `debug=0xc serial=3 cpus=1 keepsyms=1`.

### Patch 0010 screen legend
- Bottom-left white 64x32 tile: assembly entered `start_first_cpu`, before page tables/MMU.
- Text `SWEET EARLY 1`: entered `arm_init` with MMU on; 2: platform expert done; 3: CPU topology done; 4: CPU bootstrap done; 5: startup bootstrap done; 6: CPU init done; 7: entering `arm_vm_init`; 8: leaving bootstrap TTBR0.
- `SWEET EARLY PANIC:` prints a copy of panic arguments before normal panic handling needs per-CPU/thread state.
- In patches 0010/0011 the console disabled before TTBR0 invalidation; patch 0012 replaces that with a persistent kernel VA alias and diagnostics through normal serial/kprintf startup (see its legend above).
- Screen contents require a physical observation from the user: adb cannot capture a framebuffer after Android has been replaced by a bare-metal kernel.

## QEMU emulation (2026-10-15)
- `tools/mkadt.py OUT.adt --qemu` = same ADT with QEMU virt GICD 0x08000000 / GICR 0x080a0000 / CNTFRQ 62.5 MHz.
- `tools/qemu-sweet.py PAYLOAD OUTDIR [--secs N] [--hmp "x /8gx ADDR"] [--gdb]`: host-side copy of shim/loader.c
  (segments + ADT + boot_args at their PAs, 6-instruction stub sets x0 and jumps), `-M virt,gic-version=3 -cpu cortex-a76`
  (same ID_AA64MMFR0 as Kryo 470), 4G RAM so 0x9c000000 fb and 0xb0000000 kernel are plain RAM.
  Outputs `fb.png` (the screen), `regs.txt`, `qemu.log` (exceptions with ESR/FAR/ELR). `--gdb` halts with a stub on :1234
  (system `gdb` + `set architecture aarch64`, `hbreak *VA` works with the MMU on).
- Not emulated: Qualcomm XPUs, ABL, real panel, PSCI conduit (QEMU virt uses hvc). Hardware still decides those.
- Example: `python3 tools/mkadt.py /tmp/q.adt --qemu && python3 tools/mkpayload.py xnu/out-0013/kernel.development.sweet /tmp/q.adt /tmp/pq.bin --cmdline 'debug=0xc serial=3 cpus=1 keepsyms=1 -enable_kprintf_spam' && python3 tools/qemu-sweet.py /tmp/pq.bin /tmp/q`

## Layout
- `backup/`  partition dumps + full sdb..sdf LUNs, `SHA256SUMS` (all verified on-device == local)
- `dtb/`     live FDT (from OrangeFox), PixelOS boot.img dtb, dtbo, dts versions
- `shim/`    bare-metal boot shim (`./build.sh` -> `out/shim-boot.img`)
- `research/` mainline sm7150 dts, XNU pe_fiq.c etc, PocketDarwin patches
- `tools/unpack_bootv2.py`

## Device access
- No root in PixelOS 17 (user build, adb root disabled). Root = `fastboot boot recovery/recovery.img` (OrangeFox R12.0_2, temp boot, not flashed).
- `fastboot boot` works for stock boot.img, OrangeFox, and our shim.
- Shim resets itself via PSCI SYSTEM_RESET; IMEM restart_reason 0x77665500 is seen
  (bootreason=bootloader) but ABL still boots Android, so it does not stop in fastboot.

## Hardware facts (live DT + shim measurements)
- Framebuffer (ABL cont splash): 0x9c000000, 1080x2400, stride 4320, a8r8g8b8, panel is DSC *video* mode (no kick needed).
- RAM: 0x80000000+2G, 0x100000000+0xfcc00000. Live reserved-memory = PixelOS base dtb + sweet dtbo fixups.
- GICv3: GICD 0x17a00000, GICR 0x17a60000 (stride 0x20000, 8 PEs). GICD_TYPER 0x007B041D: SecurityExtn=1 (DS=0).
  ABL leaves GICD_CTLR = 0x10 (ARE_NS on, groups off). Writing 0x13 reads back 0x12: EnableGrp1A (bit1) is the one that matters.
- GIC Group 1 VERIFIED (shim 2c): vtimer INTID 19 = 30 IRQs/300ms, ptimer INTID 18 = 30, SGI 1 to self = 10/10.
  ICC_SRE=1 already, ICC_CTLR 0x8440, priority/enable writes stick. GICR_IGROUPR0 and GICD_IGROUPRn read 0 from NS
  even though Group 1 delivery works (RAZ in NS view) - do not use them as a health check.
  INTID 28 shows pending constantly (unknown PPI 12).
- Timer 19.2 MHz. Qualcomm PPI numbering: secure-phys/phys/virt/hyp = PPI 1/2/3/0 -> vtimer INTID 19, ptimer 18 (NOT 27/30).
- PSCI 1.1 via SMC, SMCCC 1.1. CPU_ON ok; SYSTEM_SUSPEND and SYSTEM_RESET2 unsupported.
- SMP: CPU_ON works for all 7 secondaries (MPIDR 0x81000n00).
- Entry EL1, MMU off, x0 = DTB (magic ok). ID_AA64MMFR0 = ...101122: 16K granule YES, 4K YES.
- No serial console: debug UART SE is in SPI mode on sweet. Screen is the only debug channel.

## XNU implications
- XNU GICv3 path (pexpert/arm/pe_fiq.c, VMAPPLE) puts the timer (PPI 27) in Group 0 = FIQ. With SecurityExtn=1,
  Group 0 is secure -> impossible from NS EL1. Need: Group 1 IRQ, ICC_IGRPEN1, INTID 19, and the timer handled in the IRQ path.
- XNU VMAPPLE PSCI uses `hvc`; sweet needs `smc`.
- PocketDarwin NonAppleGenericCpu.patch only swaps -mcpu=apple-h7 for -march=armv8-a.

## Milestone 3 (2026-10-14): 16K MMU verified
- ABL loads the Image at 0x80080000 (base 0x80000000 + 0x80000) regardless of text_offset=0.
- 16K granule, T0SZ=28 (L2 start, 32MB blocks), MAIR 0x44ff00, TCR 0x1409CB51C, PARange=2 (40-bit PA).
- Only own image pages WB (Qualcomm XPUs: never map carve-outs cacheable); fb Normal-NC; rest Device.
- AT S1E1R checks all as expected; unmapped -> translation fault L2.
- Fill fb: 110 ms (MMU off) -> 3.5 ms (NC). Memory loop 70 ms -> 0.7 ms. vtimer + SGI IRQs still fine with MMU on.

## XNU loader design notes (xnu-8796)
- Entry: `_start` -> `start_first_cpu`, x0 = boot_args (PA), MMU off, EL1. boot_args: Revision/Version 2,
  virtBase/physBase/memSize/topOfKernelData, Boot_Video (fb 0x9c000000, rowBytes 4320, 1080x2400, depth 32),
  deviceTreeP/Length (ADT), CommandLine[608], bootFlags, memSizeActual.
- start.s maps [kernel mach header .. physBase+memSize) with cacheable BLOCKS. On Qualcomm every XPU carve-out
  must therefore lie below the kernel: use physBase = 0xb0000000 (above ramdump_fb 0xaf000000+16M,
  cdsp_sec, qseecom), end before rmtfs 0xfde01000 -> memSize ~0x4d000000 for bring-up.
- Base ADT: iPhone 8 d20ap DeviceTree from iOS 16.7.16 IPSW (tools/remotezip.py + tools/adt.py; LZFSE payload).
  Template values are empty: the loader must fill chosen/*, memory-map, cpu*/reg etc. like iBoot.
- XNU build: GitHub Actions (dipa-studio/ios-sweet, xnu.yml) via blacktop/darwin-xnu-build, MACOS_VERSION=13.5.
  New-clang fixes in xnu/patches; Xcode 16 iig is incompatible (IORPC.kernelContent) -> macos-14 runner, oldest Xcode.

## Kernel architecture plan (SWEET machine config)
- First stock build (VMAPPLE) is arm64e (PAC). Kryo 470 = ARMv8.2, no PAC -> SWEET must build plain arm64
  (HAS_APPLE_PAC is only defined for __arm64e__, so arm64 drops PAC automatically).
- Template: VMAPPLE (16K pages, GICv3 code in pe_fiq.c) minus APPLEVIRTUALPLATFORM hypercalls/paravirt PAC,
  plus BCM2837 (generic ARM: no APPLE_ARM64_ARCH_FAMILY Apple sysregs). Do not link the KDK lib<cfg>.os.*.a.
- Timer: XNU expects it on FIQ (sleh_fiq -> rtclock_intr). SWEET: GIC Group 1, so sleh_irq must ack ICC_IAR1,
  route INTID 19 to the same timer path, SGIs to cpu_signal_handler, EOI via ICC_EOIR1.
- SMP/interrupts: open-source AppleARMSMP (USE_APPLEARMSMP) needs an IOInterruptController (AIC role) and an
  IOPMGR (CPU power -> PSCI CPU_ON via SMC). Plan: built-in IOKit classes (SweetGIC, SweetPMGR, platform
  expert) compiled into the kernel and matched via iokit/KernelConfigTables.cpp -> no closed kexts needed.
- Debug: xnu patch 0003 sweet-fbcon = kprintf drawn on the framebuffer (ADT node "sweet-fbcon").
- ADT /arm-io ranges must not map to parent 0 (pe_arm_get_soc_base_phys()==0 disables serial): use parent 0x1000000.

## Status 2026-10-14 late: first XNU boot attempt
- SWEET kernel builds (CI run 38635343732, patches 0001-0009). Verified offline: arm64, no PAC, no >v8.2 code,
  70300 classic relocs all in range (slide 0 = no loader work), entry = __start.
- Boot: shim loader worked (initrd 0x846F0000-0x855FE3E0, BOOTARG 0xB1FF8000, JUMP 0xB146A488) but screen stayed
  red -> xnu died/hung before serial_init (fbcon). kprintf is a no-op before STARTUP_SUB_KPRINTF.
- Historical next-step plan (patch 0010, now implemented and built; see active handoff above): early fb debug channel
  1. start.s start_first_cpu (after mov x20,x0 / mov x21,#0): PA marker band (MMU off, direct store to 0x9c000000).
  2. start.s after both create_bootstrap_mapping calls: add ONE block entry to the existing V=P L2 table
     (x25 + 2*PGBYTES; do NOT call create_bootstrap_mapping again: fb and RAM share L1 entry 0, it would replace
     the L2 table). Entry = TYPE_BLOCK|VALID|SH(OUTER)|ATTRINDX(CACHE_ATTRINDX_WRITECOMB=1)|AF|PNX|NX|0x9c000000,
     index = (va & ARM_TT_L2_INDEX_MASK) >> ARM_TT_L2_SHIFT.
  3. new osfmk/arm64/sweet_early.c (+files.arm64 entry): sweet_early_mark(n) colored bands at screen bottom and
     sweet_early_putc using iso_font via VA=PA while the bootstrap TTBR0 is live; disable before
     arm_vm_init's set_mmu_ttb(invalid_ttep) (arm_vm_init.c:2148).
  4. markers in arm_init after PE_init_platform, ml_parse_cpu_topology, cpu_bootstrap, kernel_startup_bootstrap,
     cpu_init, before arm_vm_init.
  5. panic hook at top of panic_trap_to_debugger: va_copy + _doprnt(fmt, &copy, sweet_early_putc, 16).
  Verify with tools/xnu-cc.py (compile+symbols) and patch-order simulation before the single CI run.

## Agent handoff (2026-12-04, ginkgo retarget/packaging)

**Observations (local):**
- Confirmed ginkgo-specific kernel patches exist in xnu/patches/ ( 960-ginkgo-emmc-block-layer.patch through  967-ginkgo-wifi-regdomain.patch etc.). CI kernel run 47434172500 (head 9376cef, macos-15, success) artifact was already downloaded at xnu/out/kernel.development.sweet (18034528 bytes, sha256 c96cdf6e... per prior note).
- 	ools/mkadt.py already targeted ginkgo in key places (1080x2340, eMMC/sdhci@0x4744000 node, xiaomi,ginkgo compatible) but still had topaz leftovers (firmware-version strings, SMP/WLAN comments/compatible). Updated these to ginkgo (ginkgo-shim, ginkgo SMP comment, WLAN compatible ginkgo,wcn3990).
- Generated ginkgo ADT: shim/out/ginkgo.adt (9700 bytes) via python3 tools/mkadt.py shim/out/ginkgo.adt.
- Generated payload: shim/out/payload-ginkgo.bin (17422656 bytes) via mkpayload.py using xnu/out/kernel.development.sweet + shim/out/ginkgo.adt with cmdline debug=0xc serial=3 cpus=4 keepsyms=1 -noprogress rd=ufsroot0 unentitled_ios_sim_launch=1 ignition_level=1 wdt_test=no_user_checkin ufsrw=1 rootrw=1 launchd_unsecure_cache=1 wdt=-1 sweetfb_noconsole=1 sweetfb_hz=30.
- Extracted stock ginkgo DTB from local D:\ginkgo\boot.img (Android header v0, kernel_size 14250337, page 4096; appended DTB at offset 13964245, size 286092) to shim/out/stock-ginkgo.dtb for boot-image packaging.
- Built shim/payload boot images in WSL2 (clang/aarch64-linux-gnu-gcc/mkbootimg). shim/build-ginkgo.sh expected cpio (missing in WSL) so ramdisk was created manually (minimal newc cpio.gz) and final mkbootimg steps were run manually with DTBDIR=shim/out/dtb MKBOOTIMG=mkbootimg. Outputs: shim/out/ginkgo-v0.img (18M, v0 Image+DTB appended) and shim/out/ginkgo-v2.img (18M, v2 dtb header). No phone boot/flash performed.
- Observed existing local images D:\ginkgo\ios\ios16-root.img (17179869184 bytes) and D:\ginkgo\ios\ios16-root.simg (12144499592 bytes); provenance/tweaks not verified in this session.

**Not done / needs confirmation:**
- No device boot/flash. Flashing userdata/root would erase Android data and needs explicit user confirmation before any fastboot command.
- Root image was not rebuilt/verified here; 	ools/mkiosroot.sh requires sudo (WSL2 password not available) and would also need user-provided mount/tweak steps.
- shim.c still has a topaz comment but MPIDR mapping code already matches ginkgo DTB (CPUs 0-3 @0x0-0x3, 4-7 @0x100-0x103); only gold cores are used by ADT/cmdline (cpus=4).
- Ginkgo ABL boot format (v0 vs v2) is unverified on device; both images were packaged.

## Boot session (2026-12-12, ginkgo device 1803370c)

**Observations:**
- User confirmed flashing userdata + boot on 2026-12-12 (accepts data loss).
- Root image: D:\ginkgo\ios\ios16-root.simg (12,144,499,592 B sparse, magic 0xED26FF3A, 4096 B blocks, 4,194,304 blocks = 16 GiB raw, HFSX signature 'HX', block size 4096). Raw .img no longer present on disk; only the sparse.
- astboot flash userdata via D:\fastboot\windows\fastboot.exe: 16/16 sparse chunks OKAY, Finished in 836.9 s. Android userdata destroyed (expected).
- First astboot boot ginkgo-v0.img (uncompressed shim Image + DTB append, header v0) hung before sending (known ABL hang after big flash). After manual re-entry, Sending OKAY / Booting OKAY but the device stayed in fastboot (ABL did not jump).
- ginkgo-v2.img (header v2 + dtb): Booting FAILED (Status read failed (Too many links)), device came back to fastboot.
- Stock boot.img header addresses confirmed: kernel_addr 0x8000, ramdisk_addr 0x1000000, tags_addr 0x100, page 4096, header v0; stock kernel is Image.gz-dtb.
- Built shim/out/ginkgo-v0gz.img (6.2 MB): gzip -9 of the packaged shim Image + appended stock ginkgo DTB (out/Image.gz-dtb), header v0 with stock addresses. astboot boot sent OKAY and the device left fastboot: **ABL jumped to the image and XNU started on the phone** (user: "apareci� el XNU", "va arrancando"). Console state/next log lines pending user report.
- Conclusion (observed): ginkgo ABL requires the gzip/Image.gz-dtb v0 layout, not an uncompressed arm64 Image, for astboot boot.

**Milestone (2026-12-12): Apple logo on ginkgo.** After astboot boot shim/out/ginkgo-v0gz.img (v0, gzip Image + stock DTB append), XNU started and the iOS boot logo appeared on the phone (user report; no photo yet). User asked to flash the shim into the oot partition so it survives restarts. Backups verified on disk: D:\ginkgo\boot.img (ANDROID v0, sha256 22b575cb36...) and D:\ginkgo\boot.img-bak (ANDROID v2); shim/out/ginkgo-v0gz.img sha256 3ac3477807.... Plan: with phone in fastboot, astboot flash boot shim/out/ginkgo-v0gz.img (reversible with D:\ginkgo\boot.img). Boot partition flash does not touch userdata.

**Boot partition flashed (2026-12-12):** with the user's explicit confirmation, astboot flash boot shim/out/ginkgo-v0gz.img succeeded (Sending OKAY 0.168 s, Writing OKAY 0.028 s) and astboot reboot was issued to test the boot-from-partition path. Stock boot backup remains at D:\ginkgo\boot.img; revert is one astboot flash boot command.

## Touch firmware embedded (2026-12-13, ginkgo)

**Observation:** the Dec-4 ADT (`shim/out/ginkgo.adt`, 9700 B) had NO
`touch-firmware` property (`grep -c` = 0) - that was the missing firmware.
The NT36672A touch IC needs `novatek_ts_tianma_fw.bin` (118784 B, sha256
`1e89f6a9f720f627876fcb04e5035f812e799905dff6d85c7633e7b2e5fa5d48`) downloaded
by the kernel (patch 0962) from `/chosen` (`GINKGO_TSFW` in tools/mkadt.py).
User supplied `D:\ginkgo\novatek_ts_tianma_fw.bin`; verified byte-identical
(`cmp`) to `research/ginkgo/novatek_ts_tianma_fw.bin` extracted 2026-12-13
from the stock vendor image (`tmp/vendor.raw`, 1.5 GB leftover in tmp/).
Panel is Tianma (user report; DTBO `fragment@4/__overlay__/
qcom,mdss_dsi_nt36672a_tianma_video`).

**Built (2026-12-13, not flashed yet):**
- ADT `shim/out/ginkgo-ts.adt` (128520 B) via
  `GINKGO_TSFW=/mnt/d/ginkgo/novatek_ts_tianma_fw.bin python3 tools/mkadt.py`;
  verified by parsing: `/chosen touch-firmware` len 118784, sha256 == source.
- Payload `shim/out/payload-ginkgo-ts.bin` (17541472 B, sha256
  `9c3e2898586698308b2ef04530ce6a05fe2006bc41cf8693e927f6a3e937530d`): same
  kernel `xnu/out/kernel.development.sweet`, Dec-12 cmdline + `sweettouch=2`
  (enables `bsd/dev/ginkgo_touch.c`; thread waits ~20 s default
  `sweettouchdelay` before probing SE2 SPI @0x4a88000, reset GPIO87).
- Boot image `shim/out/ginkgo-v0gz-ts.img` (6524928 B, sha256
  `c71bdd3143d543177a835f7ec959331dd1af2337f7ddde26bd911e62249e58c2`):
  reuses the exact Dec-4 pure shim (167936 B; decompressed comparison vs the
  Dec-12 `ginkgo-v0gz.img` shows only size-field bytes 16-18 differ), new
  payload appended, gzip -9 + stock DTB append, header v0 with Dec-12
  addresses (kernel 0x8000, ramdisk 0x1000000, tags 0x100, page 4096), same
  64 B ramdisk.bin. Helper scripts in `tmp/build_ts.py`, `tmp/check_boot.py`.

**Brightness (observation, not yet changed):** the kernel already contains
the DCS 0x51 path (`IOMFBBrightnessLevel`, `SWEET FB: DSI0 ctrl` strings
present), but the `AppleARMBacklight` service is opt-in `sweetbl=1`
(patch 0110, off by default: CoreBrightness digital dimming cost the UI on
topaz). Without it the panel stays near the ABL init level (~15%), which
matches the "low brightness" report. Candidate next iteration if the slider
still does nothing once touch works: rebuild payload with `sweetbl=1` added.

**Next step (awaiting user):** phone into fastboot (Power+VolDown), then
either temp-boot `shim/out/ginkgo-v0gz-ts.img` or flash it to `boot`
(revert: `D:\ginkgo\boot.img`). `userdata` (iOS root) is not touched by
this change. Confirm touch on the home screen; touch logs print as
`SWEET NVT:` but `sweetfb_noconsole=1` hides them on screen (persistent log
ring on userdata per patch 0047 if needed).

**Temp-boot sent (2026-12-13):** user chose `fastboot boot` (no flash).
`fastboot devices` showed the phone in fastboot; `fastboot boot
shim/out/ginkgo-v0gz-ts.img` -> Sending OKAY 0.186 s, Booting OKAY 0.186 s
(ABL jumped). Awaiting user report: home screen + touch test (tap/swipe).
Brightness expected still low this boot (`sweetbl` not enabled yet).

**🎉 TOUCH WORKS (2026-12-13, user report):** temp-booted
`ginkgo-v0gz-ts.img` reached the home screen and touch responds. Chain:
`/chosen touch-firmware` (Novatek Tianma fw) -> patch 0962 `ginkgo_touch.c`
(SE2 SPI) enabled by `sweettouch=2` -> `sweet_hid_touch` -> backboardd.
Temp boot only: `boot` partition still holds the Dec-12 touchless image, so
a reboot loses touch until the ts image is flashed.

**Brightness prep (2026-12-13, built, not booted):** patch 0105 comment says
without the `AppleARMBacklight` service "the brightness slider is dead";
patch 0110 gates that service behind `sweetbl=1` (default off). Built
`shim/out/ginkgo-v0gz-tsbl.img` (6524928 B, sha256
`9443ecb68b8b06e44b2efd072b57223410f266b2cd020568f889641bcae29768`) = ts
payload + `sweetbl=1` (payload sha256
`0c3f65c6d179c861571d89e45d3b48da6ce215ec6391ef056bebf0f8b78d393f`),
same construction/verification as ts. Kernel maps DCS 0x51 at DSI
0x5e94000 (matches ginkgo `mdss_dsi_ctrl0`), nits 0..500 -> DBV 1..0x7ff.
Risk noted from patch 0110: with the service, CoreBrightness digital
dimming can cost UI fps (topaz saw <1 fps) - hence temp-boot test first.
Pending user slider test on the current ts boot, then either temp-boot
tsbl or flash ts to `boot` permanently (confirmation each flash).

**Brightness slider dead on ts boot (2026-12-13, user report):** dragging
the Control Center brightness slider to max does not change panel
brightness - matches patch 0105 (no `AppleARMBacklight` service without
`sweetbl=1`). User approved temp-booting `ginkgo-v0gz-tsbl.img` next.
`fastboot devices` empty at last check: awaiting user holding
Power+VolDown to re-enter fastboot before sending tsbl.

**Temp-boot tsbl sent (2026-12-13):** phone confirmed in fastboot;
`fastboot boot shim/out/ginkgo-v0gz-tsbl.img` -> Sending OKAY 0.181 s,
Booting OKAY 0.192 s. Awaiting user test at home screen: touch sanity,
brightness slider range (expect initial ~200 nits default from the
backlight service vs the dim ABL level before), and UI responsiveness
(patch 0110 warns CoreBrightness digital dimming can drop fps).

**tsbl rejected on hardware (2026-12-13, user report):** brightness
unstable, graphics/UI slow, and touch laggy ("el touch se demora") under
`sweetbl=1` - same failure patch 0110 predicted (CoreBrightness runs
digital dimming over every frame; CPU renderer cannot keep up, input
latency follows). The `sweetbl=1` path is abandoned for ginkgo.

**Plan:** flash the proven `ts` image (`ginkgo-v0gz-ts.img`: touch works,
UI fast, brightness fixed low) to `boot` permanently so touch survives
reboots, then fix brightness in the kernel without the backlight service:
new patch parses boot-arg `sweetbllevel=DBV`, writes DCS 0x51 once at
`AppleCLCD::start` and keeps it as `fBlLevel` (restored on display-on);
absent arg = behaviour unchanged. Test values by temp boot only, flash
permanent image only after proven. No existing patch has such a boot-arg
(grep: only 0110 mentions `sweetbl`); `setPanelLevel` callers today are
0104 setProperties/display on-off, 0107, 0143 panel-sleep (`setPanelLevel(0)`).

**Boot partition now = ts image (2026-12-13):** with explicit user
confirmation, phone verified in fastboot, then
`fastboot flash boot shim/out/ginkgo-v0gz-ts.img` -> Sending OKAY 0.188 s,
Writing OKAY 0.027 s, followed by `fastboot reboot` OKAY. Touch + fast UI
should now survive reboots (boot partition no longer the Dec-12 touchless
image). `userdata` untouched. Revert remains `D:\ginkgo\boot.img`.
Awaiting user confirmation after this first permanent boot: home screen,
touch responsive (no lag), brightness still low (expected).
Next work: kernel patch for fixed panel level via boot-arg, temp-boot
tested before any further flash.

**GPU firmware assembled (2026-12-13):** user supplied
`D:\ginkgo\a610_zap-ios\` (a610_zap.mdt 6860 B sha256 3500bdb5...,
a610_zap.b02 2096 B sha256 84c65799...) and `D:\ginkgo\ginkgodisp\a630_sqe.fw`
(32304 B sha256 a0e1b583...). All three verified byte-identical to the stock
vendor copies in `tmp/vendor.raw` /firmware. Staged in `tmp/gpufw/` (the
filenames `tools/mkadt.py` expects for `GINKGO_GPUFW`); patch 0969's driver
requires all three /chosen props (`gpu-zap-mdt`, `gpu-zap-seg` = b02,
`gpu-sqe`) or GPU init fails. Rebuilt ADT `shim/out/ginkgo-ts-gpu.adt`
(169888 B) with both `GINKGO_TSFW` and `GINKGO_GPUFW`; verified by parsing:
touch-firmware 118784 + gpu-zap-mdt 6860 + gpu-zap-seg 2096 + gpu-sqe 32304,
all byte-equal to sources. No kernel rebuild needed for the fw (ADT/payload
only); the Dec-4 kernel already contains patch 0969.

**Kernel CI for 0971 (2026-12-13):** patch committed as `a6340db`
(0971-ginkgo-panel-boot-level.patch only; NOTES.md/tmp not committed),
pushed to `vizPilot/ios-ginkgo` ginkgo, workflow dispatched:
run **49126530823** (macos-15, DEVELOPMENT/SWEET). Previous run took
19m53s. Next when green: download `xnu-kernel` artifact, build payload
with `ginkgo-ts-gpu.adt` + cmdline `... sweettouch=2 sweetbllevel=2047`
(no `sweetbl`), temp-boot test (brightness fixed bright? GPU comes up?
UI fluidez), flash only if proven. Permanent boot image right now remains
`ginkgo-v0gz-ts.img` (touch, fast UI, no GPU fw, low fixed brightness).

**Permanent boot CONFIRMED (2026-12-13, user report):** the flashed
`ginkgo-v0gz-ts.img` in the `boot` partition reached the home screen with
fast/responsive touch. Touch milestone closed permanently; `boot` no
longer needs the temp-boot dance for touch. Remaining: fixed brightness
(0971 kernel in CI run 49126530823) and GPU firmware (ADT ready).

**0971 was SKIPPED by CI (2026-12-13, observed):** run 49126530823 shows
"Skipping patch ...0971... error: patch failed:
iokit/Kernel/arm/SweetFramebuffer.cpp:297" and the build continued
(warning only). Downloaded `xnu/out-0971/kernel.development.sweet` is
18034528 B (same size as Dec-4 kernel) and contains no `sweetbllevel`
string - the panel-boot-level code is NOT in it. Local diagnosis
(unfinished): the hunk context is byte-identical to the real file
(buildtree `xnu/iokit/Kernel/arm/SweetFramebuffer.cpp` lines 364-369,
sha256 956fda03...), yet `git apply` and GNU patch both fail on the full
1647-line file while succeeding on a head-369 prefix and on a synthetic
file; likely the duplicate trailing context line
(`setProperty("IOMFBBrightnessLevel"...` also at line 1102) mis-anchors
the search. Fix candidate: extend trailing context to a unique line
(e.g. `AppleARMBacklight *bl = blOn ? ...` at line 377), retest with
git apply on the real file, commit, redispatch. Do NOT flash any image
expecting `sweetbllevel` until a kernel containing that string is built.

**GPU test as-is approved by user (2026-12-13):** built
`shim/out/ginkgo-v0gz-final.img` (sha256
`332eebf2b5d79c67f2bb432026d85cf3631603d0491f353a44c044d37d0dd76d`) with
the Dec-4 kernel (already contains patch 0969 GPU driver), ADT
`ginkgo-ts-gpu.adt` (touch + GPU fw), cmdline `... sweettouch=2
sweetbllevel=2047` (sweetbllevel inert on this kernel - brightness stays
low this test, expected). Payload sha256
`f17c32abf33e5799d85c75c4667d1e1cc5c49817bb41cc3018b8882eaec4e136`.
Awaiting user fastboot entry for a TEMPORARY boot test of GPU+touch
(permanent `boot` partition still holds the proven ts image).

**Temp-boot GPU test sent (2026-12-13):** phone confirmed in fastboot;
`fastboot boot shim/out/ginkgo-v0gz-final.img` -> Sending OKAY 0.151 s,
Booting OKAY 0.191 s (ABL jumped). This image = Dec-4 kernel (patch 0969
GPU driver present) + `ginkgo-ts-gpu.adt` (touch fw + Adreno zap/SQE fw)
+ `sweettouch=2 sweetbllevel=2047` (inert here). Awaiting user report at
home screen: touch sanity, graphics smoothness vs the CPU-rendered ts
permanent image, any GPU crash/black screen. Brightness expected still
low (0971 not in this kernel). Permanent `boot` partition untouched.

**GPU temp-boot test result (2026-12-13, user report):** home screen
reached; touch responds well; brightness still low (expected - 0971 not
in this kernel); graphics a bit faster than the ts permanent image but
still somewhat slow. No crash/black-screen reported. Interpretation
(guess): Adreno zap/SQE loaded and some acceleration is active, but UI
remains CPU/render bottlenecked elsewhere. Next: fix 0971 context
(extend trailing context to a unique line), rebuild kernel via CI,
temp-test brightness+GPU together, flash only after proven.

**0971 context fixed + CI redispatched (2026-12-13):** regenerated 0971
with extended context taken from the real buildtree file
(`SweetFramebuffer.cpp` lines 362-377; trailing context ends at the unique
`AppleARMBacklight *bl = blOn ? ...` line, avoiding the duplicated
`setProperty("IOMFBBrightnessLevel"...)` anchor at line 1102). Header
@@ -362,16 +362,29 @@. Verified locally on a copy of the real file in native
WSL FS: `git apply --check` OK and GNU `patch --dry-run` OK (the previous
6-line-context version failed both on the full file while passing on a
head-369 prefix). Committed only the patch (`5ef591e`), pushed to
vizPilot/ios-ginkgo ginkgo, dispatched run **49128223847**. When green,
verify the kernel binary contains `sweetbllevel` BEFORE building the
test image (the 49126530823 lesson), then build with ts-gpu ADT +
`sweetbllevel=2047`, temp-boot test brightness/GPU/touch/speed, flash
permanent only after proven.

**Modem/WiFi enablement (2026-12-13, investigated):** user pointed at
`D:\ginkgo\modem` (modem.mdt + modem.b00-b29 segments, 205 modem_pr/mcfg
files; 69133951 B total). The kernel does NOT need these embedded:
patch 0964 (`TopazModem.cpp`) reads firmware read-only from the phone's
stock `modem` GPT partition via `sweet_ufs_read_part` (ginkgo eMMC driver
patch 0960 implements it, sweet_ufs.c line 890), gated by boot-arg
`modem=1`; WiFi (WCN3990 on the modem DSP) gated separately by `wifi=1`,
and `topaz_modem_init` also brings up en0/Apple80211 for wifid (ADT wlan
node already present). The ginkgo `fw_files` table (offsets/sizes/CRC into
a FAT16 volume inside NON-HLOS.bin, HyperOS 2.0.208 layout per source
comment) matches every user file size exactly; zlib CRC32 matches only
9/28 segments, but the loader treats CRC mismatch as non-fatal
("TrustZone checks the signature anyway: say so and go on") - the TZ PAS
auth over the partition contents is the real gate, so success depends on
the phone's current modem partition matching that layout. If it does not,
the fallback (separate explicit decision) would be reconstructing a modem
partition image from the user's files at the table offsets and flashing
`modem` - not done, do not do without confirmation.

**Built (2026-12-13):** `shim/out/ginkgo-v0gz-modem.img` = Dec-4 kernel +
`ginkgo-ts-gpu.adt` (touch+GPU fw) + cmdline `... sweettouch=2
sweetbllevel=2047 modem=1 wifi=1` (sweetbllevel+0971 fix still pending
CI run 49128223847). Awaiting user fastboot entry for temp-boot test;
expect longer boot (modem thread reads ~60 MB via slow eMMC PIO).
Watch for: WiFi in Settings, any modem-related hang/crash.

**Temp-boot modem test sent (2026-12-13):** phone confirmed in fastboot;
`fastboot boot shim/out/ginkgo-v0gz-modem.img` -> Sending OKAY 0.156 s,
Booting OKAY 0.191 s. Cmdline adds `modem=1 wifi=1` (firmware read from
the phone's `modem` partition). Awaiting user report: boot duration,
home screen reached, Settings > Wi-Fi scan/join, touch/graphics sanity,
any modem hang. Brightness still low expected. CI run 49128223847
(0971 brightness fix) still pending in background.

**WiFi off on modem temp-boot (2026-12-13, user report):** with
`modem=1 wifi=1`, Settings Wi-Fi stays off and cannot be turned on.
Hypotheses (unverified): (1) modem thread still loading ~60 MB of
segments via eMMC when checked - WiFi comes up only after the modem DSP
signals READY; (2) PAS/TZ auth failed because the phone's `modem`
partition layout differs from the patch table (HyperOS 2.0.208 NON-HLOS
FAT16 offsets); (3) modem came up but WCN3990/WiFi init or wifid/en0
registration failed. Next: user waits longer on the same boot and
rechecks; offline code inspection of TopazModem sequencing + LOG tags.
Permanent `boot` (ts image) untouched by this temp boot.

**Modem sequencing (from buildtree TopazModem.cpp, 2026-12-13):**
`topaz_modem_thread`: map SoC -> if wifi=1 and no SMMU identity stream
for WLAN SID 0x80, log "wifi: no SMMU stream for WLAN, the radio stays
off" and disable WiFi -> `modem_boot()`: if SMP2P item 435 already
exists, log "modem is not cold, not touching it" and return false
(thread ends; WiFi never starts) -> read modem.mdt from `modem`
partition, check ELF layout inside carveout 0x4B000000+0x7E00000 ->
SCM init_image (+mem_setup) -> copy segments modem.bNN (phdr index) via
fw_read -> SCM auth_and_reset -> `modem_watch`: SMP2P slave-kernel
READY/FATAL, IPA power query; WLFW state machine runs in watch
(cap -> BDF download -> cal_report -> wlan_cfg -> wlan_mode mission ->
"WLAN ON" -> ce_start HTC/WMI/scan). All logs prefix `TopazModem: `.
`topaz_sta_init` (en0/Apple80211 for wifid) runs at modem=1 init.

**Console-visible variant built (2026-12-13):**
`shim/out/ginkgo-v0gz-modemcons.img` = modem image without
`sweetfb_noconsole=1`, so TopazModem LOG lines stay readable on screen.
Plan: user first waits longer on current modem temp-boot and rechecks
WiFi toggle (modem thread may still have been loading segments); if
still off, temp-boot the console variant and photograph/film the
`TopazModem:` lines to identify the exact failure point.

**Kernel 0971fix verified (2026-12-13):** CI run 49128223847 success in
5m50s; log shows "Applying patch: ...0971-ginkgo-panel-boot-level.patch"
with NO skipping warning. Artifact downloaded to `xnu/out-0971fix/`
(kernel.development.sweet sha256
`43fdbdfed69c0e82e8d5220342f1cdb6eee143940f5fe93aaad9fae5a2f658de`);
`strings` contains `sweetbllevel` (count 1) - patch is in this kernel.

**Combined test image built (2026-12-13, not yet booted):**
`shim/out/ginkgo-v0gz-combined.img` (sha256
`72f49c0d0997af905b8a91091b1c5741a7dcafe408bd87020bc8be444900e600`) =
0971fix kernel + `ginkgo-ts-gpu.adt` (touch+GPU fw) + cmdline
`... sweettouch=2 sweetbllevel=2047 modem=1 wifi=1` WITHOUT
`sweetfb_noconsole=1` (console visible for TopazModem logs). One temp
boot tests: fixed panel brightness 2047, WiFi/modem sequencing logs,
touch, GPU fluidez. Sequence: user first rechecks WiFi on the current
modem temp-boot after ~15 min total (previous instruction), reports,
then fastboot entry for the combined temp boot. Flash permanent only
after a proven combined boot.

**Combined temp-boot sent (2026-12-13):** user entered fastboot after the
phone got slow on the modem temp-boot image (user report; hypothesis:
modem thread segment loading/watch competing for the slow eMMC/CPU -
unverified). Verified device in fastboot, then
`fastboot boot shim/out/ginkgo-v0gz-combined.img` -> Sending OKAY
0.152 s, Booting OKAY 0.193 s. Image = 0971fix kernel (verified
`sweetbllevel` present, LSE clean) + ts-gpu ADT + `sweettouch=2
sweetbllevel=2047 modem=1 wifi=1`, console visible (no
sweetfb_noconsole). Awaiting user report + screen photos of
`TopazModem:` lines: brightness fixed at DBV 2047?, touch, WiFi toggle
after modem load wait, graphics fluidez, overall slowness.

**Combined temp-boot result (2026-12-13, user report):** brightness looks
good at fixed DBV 2047 - patch 0971 verified on hardware. Touch works
well. WiFi still does not turn on. (Graphics fluidez / slowness on this
combined boot not yet reported.) Console was visible in this boot, so
`TopazModem:` lines should be photographable on screen; requested a
photo before any reboot. Permanent `boot` still ts image; combined
image is temp-only so far. Candidate permanent flash if modem stays
unresolved: same 0971fix kernel + ts-gpu ADT + cmdline without
modem/wifi (brightness+GPU+touch locked, modem thread not auto-started).

**Combined boot graphics (2026-12-13, user report):** graphics feel the
same as the previous GPU temp test (somewhat faster than CPU rendering,
still slowish); no regression from the 0971 kernel. Photo of the
on-screen `TopazModem:` console lines still pending - requested again;
fallback if not obtainable: pull the persistent kernel log ring from
userdata via a temp-booted Android recovery (patch 0047) and parse with
tools/sweet-log.py, adapted to the eMMC by-name userdata device.

**No TopazModem lines visible (2026-12-13, user report):** on the combined
boot home screen, no `TopazModem:` lines appear. Either they scrolled off
(they print mid-boot; init is called from SweetFramebuffer.cpp:315) or the
modem thread died before its first LOG (topaz_soc_map failure is silent in
the thread). Definitive source: the persistent log ring (patch 0047) in
userdata. Ginkgo geometry from sweet_ufs.c: UFS_BLOCK=512,
SWEET_LOG_SIZE=4 MiB, area = last 8193x512 B of the partition (header block
"SWEETLOG" + ring); tools/sweet-log.py takes HDR=512.

**adb installed (2026-12-13):** no adb.exe existed on this Windows box;
downloaded official platform-tools 37.0.3 to
`D:\fastboot\windows\platform-tools\adb.exe` and verified `adb version`.

**Plan:** user puts phone in fastboot -> temp-boot `D:\ginkgo\recovery.img`
(header v0, 64 MiB, temp-boot only, never flashed) -> in recovery (no wipe!)
`adb exec-out dd if=/dev/block/by-name/userdata bs=512 skip=<blocks-8193>
count=8193` -> decode with sweet-log.py (HDR 512) -> grep TopazModem.
Then `adb reboot bootloader` + `fastboot reboot` back to permanent ts.

**Modem log diagnosis (2026-12-14):** pulled the persistent log via temp
OrangeFox recovery + adb (platform-tools installed on this box;
`dd` of last 8193x512 B of userdata mmcblk0p87, decoded with sweet-log.py
HDR=512; boot total only 302766 B so nothing wrapped). Combined-boot log
lines: `TopazModem: SMEM version 12`, WLAN SMMU identity sid 0x80 OK,
`SMEM apps<->modem partition ...`, `PAS id 4 supported: ret=0 res=0`,
then `modem.mdt: crc32 9526ea41, expected 1b3a131f: modem is not the
image this was made for` and `modem.mdt: bad ELF header` -> modem_boot
fails, thread ends, WiFi never starts. Root cause: phone `modem`
partition (256 MiB) layout differs from the patch fw_files table
(HyperOS 2.0.208 NON-HLOS). Phone partition dumped to
`tmp/phone-modem.bin` (backup!) and parsed: FAT16, /IMAGE dir, all files
contiguous single extents, V12.5.1.0 layout (modem.mdt at 0x533c600 vs
table 0x5324600, b00 at 0x1a14600 vs 0x1a00600, b21 at 0x3624600 vs
0x3610600), sizes mostly equal but several phdr filesz differ from table
sizes. Serving tables fw_ext/fw_all are likewise static HyperOS offsets.
Phone was rebooted from recovery back to fastboot -> permanent ts iOS.

**Fix plan (proposed):** regenerate fw_files + fw_ext + fw_all tables
from the phone dump (recursive FAT walk of /IMAGE + /VERINFO; segment
sizes from phone mdt phdrs; CRCs zlib over partition bytes - kernel crc
matches zlib) into a new kernel patch 0972 diffed against the buildtree
TopazModem.cpp, CI build, temp-boot test with modem=1 wifi=1. No modem
partition flashing needed. Fallback if that fails: park modem, flash
permanent brightness+GPU image (no modem args).

**0972 modem tables regenerated + CI dispatched (2026-12-14):** recursive
FAT walk of the phone modem dump (/IMAGE + /VERINFO, LFN-aware): 498 files,
0 fragmented (single extents), fw_all path set identical to the original
table (496 unique paths; the haventkn.mbn/rtic.mbn duplicates exist in the
original too, same sizes/order - reproduced faithfully). fw_files rebuilt
from the phone mdt phdrs (sizes = p_filesz, offsets from FAT, CRC zlib over
partition bytes; modem.mdt now at 0x533c600). Patch generated as diff
against the buildtree TopazModem.cpp (78 KiB, 1649 lines), validated with
git apply and GNU patch on a copy of the real file. Committed only the
patch (`e0f61fb`), pushed, CI run **49285818140** dispatched (watch in
background). When green: verify log shows Applying patch 0972 (no skip),
download kernel to xnu/out-0972, build image (new kernel + ts-gpu ADT +
sweettouch=2 sweetbllevel=2047 modem=1 wifi=1, console hidden), temp-boot
test WiFi/modem with log pull via recovery if still failing.

**CI 49285818140 failed without running (2026-12-14):** job annotation
"The job was not acquired by Runner of type hosted even after multiple
attempts" (macOS runner capacity) - no build steps ran, no patch/compile
error. Redispatched as run **49288650614** (watch in background). Same
commit e0f61fb (0972). If the runner is acquired and the build then fails
on TopazModem compile errors, diagnose from that log instead.

**Kernel 0972 verified + test image built (2026-12-14):** CI run
49288650614 success (7m2s; first attempt 49285818140 died with runner
not acquired, no build ran). Log shows Applying patch 0972 with no skip.
Kernel `xnu/out-0972/kernel.development.sweet` sha256
`44f25041458bf179ba14c1227631d5e90e567f90b715fe60ad773d9260f9f74d`:
contains `sweetbllevel`, contains new modem.mdt offset 0x533c600 (LE)
in fw_files table, LSE check clean (llvm-objdump-18, 0 hits).
Test image `shim/out/ginkgo-v0gz-modem2.img` (sha256
`73e710750335dc422e0682e0d3a75a85f6d0e476e5bc537f0ec10cd01c42420c`) =
0972 kernel + ts-gpu ADT + cmdline `... sweetfb_noconsole=1
sweettouch=2 sweetbllevel=2047 modem=1 wifi=1`. NOT booted yet (user
out). Next when user returns: fastboot entry -> temp-boot modem2 ->
wait ~15 min for modem load -> check WiFi toggle/brightness/touch ->
if WiFi still off, recovery log pull (routine established) to find the
new failure point (init_image/auth/READY/wlfw). Flash permanent only
after a proven boot.

**Modem2 temp-boot sent (2026-12-14):** user returned and phone was
already in fastboot; `fastboot boot shim/out/ginkgo-v0gz-modem2.img`
(0972 kernel with phone modem tables + ts-gpu ADT + modem=1 wifi=1
sweetbllevel=2047 sweettouch=2, console hidden) -> Sending OKAY 0.179 s,
Booting OKAY 0.193 s. Awaiting user report after ~15 min total:
WiFi toggle/scan/join?, brightness fixed bright?, touch ok?, slowness?
If WiFi still off: recovery log pull (routine: temp OrangeFox, adb dd
last 8193x512 B of userdata, sweet-log.py HDR=512, grep TopazModem) to
find the new failure point (init_image/auth/READY/wlfw/WLAN ON?).

**WiFi ON + scan works, join fails (2026-12-14, user report on modem2
temp boot):** with 0972 tables the modem DSP boots (no more bad ELF),
WLAN turns on automatically, Wi-Fi settings lists networks - but joining
a network errors. Failure is downstream of scan: association/WPA/BDF-cal
or regdomain (patches 0965-0968 cover join logging/regdomain). Next:
user quick tests (exact iOS error text; join an open/no-password network
if available; forget + retry; note 2.4 vs 5 GHz), then pull the
persistent log via recovery (routine) and grep TopazModem wlfw + sta join
lines. Brightness/touch on modem2 boot not yet re-reported.

**Join failure follow-up (2026-12-14):** user confirms the Wi-Fi password
entered was correct - not a typo. Proceeding to persistent-log pull via
temp OrangeFox recovery (established routine) to inspect TopazModem wlfw
steps (BDF/cal/WLAN ON) and topaz_sta join/assoc lines around the failed
join. Phone still on modem2 temp boot; user to re-enter fastboot.

**Join failure pinpointed (2026-12-14, from modem2-log.txt):** modem boot
clean with 0972 tables (init_image/mem_setup/auth ret=0, READY, WLFW up,
chip 120 family 4007 fw 30218290, BDF bdwlan.bin 26328 B sent cal_report
ok, WLAN ON, WMI READY, passive scans 1-17 all ok, en0 up). Join to
JUANSAVEDRA172 (82:60:36:xx, 2412 MHz ch1, WPA2): ATTEMPT 1 regdomain 0 ->
VDEV_START_RESP status -1 -> join failed (5) state 1; ATTEMPT 2 regdomain
0x6c sent ok -> same VDEV_START_RESP -1 -> failed (5). WPA/password never
reached. Distinguish regdomain/channel vs vdev-start params: next test
join any 5 GHz (or other-channel) SSID on modem2 boot; offline: read the
join attempt/variant/regdomain logic in TopazModem.cpp. Phone rebooted
from recovery back to permanent ts iOS after the log pull.

**0973 regdomain cycling (2026-12-14):** join logic inspection: attempts
alternate no-regdomain (o=0) and regdomain-only (o=2) via order {2,0,2,0}
indexed by g_join_variant (incremented per join); g_rd_cand had only
{0x6c} and g_rd_used always cand[0]. Patch 0973 (generated as diff against
the post-0972 TopazModem.cpp, git-apply validated) expands candidates to
{0x6c,0x60,0x37,0x10,0x64,0x69} and selects cand[((variant-1)/2)%6] when
not forced by wifi_rd - so repeated join taps cycle world/WOR0/ETSI/FCC/
WOR4/WOR9 in one boot. Committed `728d31c`, pushed, CI run **49308077818**
dispatched (watch in background). When green: verify Applying patch 0973
in log, download kernel, build test image (0973 kernel + ts-gpu ADT +
modem=1 wifi=1 sweetbllevel=2047 sweettouch=2), temp-boot and tap join
repeatedly (each tap = next attempt); pull log after to see which
(if any) regdomain gets VDEV_START_RESP status 0.

**Boot partition now = modem2 image (2026-12-14):** user chose to flash
instead of temp-booting. Verified phone in fastboot, then
`fastboot flash boot shim/out/ginkgo-v0gz-modem2.img` (0972 kernel,
sha256 73e71075...) -> Sending OKAY 0.154 s, Writing OKAY 0.028 s,
then `fastboot reboot` OKAY. Permanent boot now: fixed brightness
(DBV 2047), touch fw, GPU fw, phone modem tables with modem=1 wifi=1
(WiFi scans; join still failing VDEV_START -1 until 0973 regdomain
cycling, CI 49308077818 in background). Reverts: reflash
`shim/out/ginkgo-v0gz-ts.img` (touch only) or stock `D:\ginkgo\boot.img`.
`userdata` untouched. Awaiting user verification after this first
permanent modem2 boot: brightness, touch, WiFi auto-on + scan list.

**CI 49308077818 failed without running (2026-12-14):** again "job was
not acquired by Runner of type hosted even after multiple attempts"
(macOS capacity) - no build ran, 0973 not yet compiled. Redispatched as
run **49311291032** (watch in background). Same commit 728d31c. Phone is
meanwhile on the flashed permanent modem2 image awaiting user
verification (brightness/touch/WiFi scan).

**Permanent modem2 boot VERIFIED (2026-12-14, user report):** flashed
0972 image boots from `boot` partition to home screen; brightness looks
good (a bit lower than perceived in the combined temp boot - same DBV
2047 setting; if wanted later, the kernel clamps sweetbllevel to 0x7ff
and a higher panel DBV would need a clamp patch), touch works and
responds well, WiFi turns on automatically and lists networks as in the
temp test. Remaining known defect: Wi-Fi join fails VDEV_START -1
(regdomain cycling patch 0973 in CI run 49311291032, watch running).
Graphics feel = GPU-test level (somewhat faster than CPU, still slowish).

**Audio inventory (2026-12-14, user request queued after WiFi):** kernel
already contains TopazAudio (patches 0144 ADSP PAS via the modem-partition
firmware reader - image/adsp.* serving now correct with 0972 tables,
0145 codec bring-up: RPM L14, PRM/TX clocks, SoundWire, WCD937x - same
codec family as ginkgo DTB bolero-cdc wcd937x, sia8159 amp in topaz tree;
0146 stream /dev/topaz-audio; 0935 /dev/redwood-audio alias for HackiOS
RedwoodAudio.driver HAL). Boot args: adsp=1, adsp_vol, adsp_tone=N
(kernel test tone on speaker, no userland needed). Gaps for ginkgo:
(a) HAL: sweet-root-tweaks.py only disables VirtualAudio; RedwoodAudio.
driver presence in the flashed ios16-root.simg unverified - check HAL
dir in root image; (b) topaz constants in TopazAudio (SWR macro bases,
amp type/GPIOs, RPM rails) may need ginkgo retarget (DTB: tx-macro
0x0a460000, rx-macro 0x0a440000, wsa-macro 0x0a480000, wcd937x reset
pinctrl, DMIC pins); user has D:\ginkgo\audio (ACDB cal files, adsp.mbn)
and empty max98927 dir. Plan after WiFi join: (1) temp boot adsp=1
adsp_tone=10, listen for tone + TopazAudio log lines; (2) fix constants
as logs dictate; (3) add RedwoodAudio HAL to root (rebuild/reflash root
only with explicit confirmation); (4) mic capture path investigation.

**CI 49311291032 failed without running (2026-12-14):** same runner
acquisition failure (15m, "job was not acquired by Runner of type
hosted"). Redispatched as run **49314513607** (watch in background).
0973 commit 728d31c unchanged. Phone remains on permanent modem2 image
(verified: brightness ok slightly low, touch ok, WiFi on + scans).

**CI 49314513607 failed without running (2026-12-14):** third consecutive
runner-acquisition failure for the 0973 commit (49308077818,
49311291032, 49314513607 - all ~15m "job was not acquired by Runner of
type hosted"). Redispatched as run **49317824078** (watch in
background). No code change between attempts; earlier runs today did get
runners (49128223847, 49288650614 successes), so retry is the procedure.
Phone unaffected (permanent modem2 image).

**CI 49317824078 failed without running (2026-12-14):** fourth consecutive
runner-acquisition failure for 0973 (49308077818, 49311291032,
49314513607, 49317824078 - all ~15m "job was not acquired by Runner of
type hosted"). Redispatched as run **49321183838** (watch in
background). No code changes between attempts; successes earlier today
(49128223847, 49288650614) prove the pipeline works when a runner is
acquired. Phone remains on permanent modem2 image, unaffected.

**CI 49321183838 failed without running (2026-12-14):** fifth consecutive
runner-acquisition failure for 0973 (49308077818, 49311291032,
49314513607, 49317824078, 49321183838 - all ~15m "job was not acquired by
Runner of type hosted"). Redispatched as run **49324667952** (watch in
background). Same commit 728d31c. Phone remains on permanent modem2 image.
If capacity drought persists, consider retrying less frequently; do not
change runner label without evidence macos-14 works for this workflow
(Dec-4 macos-14 attempts were cancelled with no runner either).

**CI 49324667952 failed without running (2026-12-14):** sixth consecutive
runner-acquisition failure for 0973 (49308077818, 49311291032,
49314513607, 49317824078, 49321183838, 49324667952 - all ~15m "job was
not acquired by Runner of type hosted"). Redispatched as run
**49328017987** (watch in background). Sustained macOS runner capacity
drought since ~14:22Z; successes earlier today prove pipeline when
acquired. Phone remains on permanent modem2 image, unaffected.

**Server/laptop restart (2026-12-14):** user restarted the laptop while
CI run 49328017987 (0973) was queued/running; the local gh watch died
(exit 1073807364) but the GitHub run continued server-side. On resume,
`gh run view 49328017987` showed the build job still in progress
(triggered ~12 min earlier). Watch relaunched in background. Phone
remains on permanent modem2 image, unaffected by the restart.

**CI 49328017987 failed without running (2026-12-14):** seventh
consecutive runner-acquisition failure for 0973 (49308077818,
49311291032, 49314513607, 49317824078, 49321183838, 49324667952,
49328017987 - all ~15m "job was not acquired by Runner of type hosted";
drought since ~14:22Z despite successes earlier today). Redispatched
as run **49331363533** (watch in background). Same commit 728d31c.
Phone remains on permanent modem2 image, unaffected.

**Kernel 0973 verified + modem3 image built (2026-12-14):** CI run
49331363533 success (6m8s) after seven runner-acquisition failures; log
shows Applying patch 0973, no skip. Kernel `xnu/out-0973/` sha256
`3814c2c4f61dc7caa7b3edf3b02f3a8c378b770f36aebe8f964e411bc90e40ed`:
contains sweetbllevel, phone modem.mdt offset 0x533c600, regdomain cycle
array {0x6c,0x60,0x37,0x10,0x64,0x69} (LE bytes verified), LSE clean.
Image `shim/out/ginkgo-v0gz-modem3.img` (sha256
`c283cb727938df23b9f873784265850c80136364072fd03573b44521db5e05d3`) =
0973 kernel + ts-gpu ADT + modem=1 wifi=1 sweetbllevel=2047 sweettouch=2.
Not yet flashed/booted: awaiting user confirmation (flash vs temp).
Test: tap Join repeatedly; each tap cycles to next regdomain attempt
(2=o2 with 0x6c, 4=0x60, 6=0x37, 8=0x10, 10=0x64, 12=0x69); log pull via
recovery afterwards shows which attempt (if any) passed VDEV_START.

**Boot partition now = modem3 image (2026-12-14):** user confirmed flash
(rather than temp boot). Verified fastboot, `fastboot flash boot
shim/out/ginkgo-v0gz-modem3.img` -> Sending OKAY 0.186 s, Writing OKAY
0.028 s, `fastboot reboot` OKAY. Permanent boot now: 0973 kernel
(regdomain cycling), phone modem tables, GPU+touch fw (ts-gpu ADT),
sweetbllevel=2047, modem=1 wifi=1. Reverts: modem2/ts/stock images on
disk. Awaiting user test: after modem load (~15 min), tap Join on
JUANSAVEDRA172 repeatedly - attempts 2/4/6/8/10/12 cycle regdomains
0x6c/0x60/0x37/0x10/0x64/0x69; if all fail, recovery log pull shows each
VDEV_START_RESP status.

**Join still failing on modem3 (2026-12-14, user photo):** iOS alert
"Unable to join the network JUANSAVEDRA172. This network is operating on
Wi-Fi channels in use by several other nearby networks..." (generic iOS
join-failure alert). Unknown how many Join taps were made (attempts
cycle regdomains only on even attempts: 2=0x6c, 4=0x60, 6=0x37, 8=0x10,
10=0x64, 12=0x69). Next: recovery log pull (routine) to count attempts
and VDEV_START_RESP status per regdomain on the 0973 kernel.

**Join attempts count = 4 (2026-12-14, user report):** on modem3 boot the
user tapped Join 4 times total. With 0973 cycling (order {2,0,2,0},
variant increments per join): attempt1 no-regdomain, attempt2 0x6c,
attempt3 no-regdomain, attempt4 0x60. Candidates 0x37/0x10/0x64/0x69 not
yet tried (attempts 6/8/10/12). Pulling log via OrangeFox to confirm
per-attempt VDEV_START_RESP statuses before more taps.

**Modem3 join attempts 1-3 (2026-12-14, log):** attempt1 no-regdomain,
attempt2 regdomain 0x6c sent ok, attempt3 no-regdomain - ALL fail
VDEV_START_RESP status -1 (join failed 5 state 1). No attempt4 line in
log (user tapped 4x total; 4th may have missed the 10 s log flush or
never reached the driver). Untried join-time candidates: 0x60 (attempt4),
0x37 (6), 0x10 (8), 0x64 (10), 0x69 (12). Code notes: station MAC is
hardcoded our_mac 02:54:4F:50:41:5A used in mgmt frames; fw-reported MAC
is 00:00:00:00:00:00 (WMI READY log); WMI INIT flow (SERVICE_READY ->
INIT) sends NO regdomain (ath10k sends SET_REGDOMAIN at init) - if
join-time cycling fails all candidates, next patch 0974: send regdomain
at INIT (wifi_rd forced or per-boot candidate) instead of/in addition.
Phone rebooted from OrangeFox back toward permanent modem3 boot
(fastboot reboot status-read error after adb reboot bootloader; device
then absent from fastboot/adb = booting iOS).

**Modem3 fresh-boot join still failing (2026-12-14, user report):** after
rebooting back to permanent modem3 and tapping Join repeatedly (up to 8
attempts instructed; exact count to confirm from log), join still fails
same way; touch and brightness remain good. If log confirms attempts
1-8 all VDEV_START_RESP -1 across regdomains none/0x6c/0x60/0x37/0x10,
join-time regdomain is exonerated -> next suspects: regdomain must be
set at WMI INIT (ath10k style, currently INIT sends none), fw MAC zero,
or BDF/board mismatch. Plan: pull log via OrangeFox (again), inspect
INIT/MAC code, patch 0974 = send regdomain at INIT honoring wifi_rd
(default 0x6c), then test codes via cmdline-only variant images (no CI
per code).

**0974 regdomain-at-INIT prepared (2026-12-14):** code inspection showed
WMI INIT flow sends no regdomain (SERVICE_READY -> INIT -> READY ->
htt_start/scan), while ath10k sends SET_REGDOMAIN right after init. The
station MAC is set at VDEV_CREATE (our_mac 02:54:4F:50:41:5A), so the
zero fw-reported MAC is likely cosmetic. Patch 0974 (diff vs post-0973
source, git-apply validated) sends w_set_regdomain at READY before
htt_start: code = wifi_rd boot arg (decimal) if forced else default
0x6c, with a TopazModem log line. Committed `1bf2016`, pushed, CI run
**49338331222** dispatched (watch in background; expect runner roulette).
Next: pull log of the current modem3 boot (user to reboot into OrangeFox)
to confirm attempts 1-8 statuses; when 0974 CI is green, build variant
images per wifi_rd code (108 world default, 55 ETSI, 16 FCC, 96 WOR0 -
cmdline only, no CI per code) and test join per code.

**Modem3 join attempts 1-9 all fail VDEV_START -1 (2026-12-14, log
modem3b):** fresh modem3 boot, user tapped repeatedly; driver logged
attempts 1-9 for JUANSAVEDRA172 2412 MHz WPA2: 1 none, 2 regdomain 0x6c
sent ok, 3 none, 4 0x60 ok, 5 none, 6 0x37 ok, 7 none, 8 0x10 ok, 9 none
- EVERY attempt VDEV_START_RESP status -1 (tlv 40), join failed (5)
state 1. Join-time regdomain cycling exonerated. Next: 0974 sends
regdomain at WMI READY/INIT (CI run 49338331222 in background); test
matrix via cmdline-only variant images (wifi_rd decimal: default world
0x6c, ETSI 55, FCC 16, WOR0 96). If INIT-time also fails, remaining
suspects: BDF board_id ff generic data, HT/extended vdev-start params
(authors variants tested pre-0973), chain masks (fw crashes per source
comment), MAC zero fw-reported (host sets our_mac at VDEV_CREATE).
Phone rebooted from OrangeFox back toward permanent modem3 boot.

**CI 49338331222 failed without running (2026-12-14):** runner
acquisition failure again (~15m, "job was not acquired by Runner of type
hosted") on first 0974 attempt. Redispatched as run **49341680293**
(watch in background). Same commit 1bf2016. Phone on permanent modem3
image (attempts 1-9 all VDEV_START -1; join-time regdomain exonerated).

**CI 49341680293 failed without running (2026-12-14):** second
runner-acquisition failure for 0974 (49338331222, 49341680293 - both
~15m "job was not acquired by Runner of type hosted"). Redispatched as
run **49345066497** (watch in background). Same commit 1bf2016. Phone
remains on permanent modem3 image (join attempts 1-9 all VDEV_START -1).

**CI 49345066497 failed without running (2026-12-14):** third
runner-acquisition failure for 0974 (49338331222, 49341680293,
49345066497 - all ~15m "job was not acquired by Runner of type hosted").
Redispatched as run **49348427831** (watch in background). Same commit
1bf2016. Phone remains on permanent modem3 image.

**CI 49348427831 failed without running (2026-12-14):** fourth
runner-acquisition failure for 0974 (49338331222, 49341680293,
49345066497, 49348427831 - all ~15m "job was not acquired by Runner of
type hosted"). Redispatched as run **49351641214** (watch in
background). Same commit 1bf2016. Phone remains on permanent modem3.

**CI 49351641214 cancelled by user request (2026-12-14):** user asked to
cancel the queued 0974 run and relaunch. Cancelled 49351641214 and
redispatched as run **49352950193** (same commit 1bf2016, SWEET,
DEVELOPMENT, keep_going=true). Watch started in background.

**CI 49352950193 failed without running (2026-12-14):** runner-acquisition
failure for 0974 (~15m, "job was not acquired by Runner of type hosted").
Redispatched as run **49356126203** (same commit 1bf2016, SWEET,
DEVELOPMENT, keep_going=true). Watch started in background.

**CI 49356126203 failed without running (2026-12-14):** runner-acquisition
failure for 0974 (~15m, "job was not acquired by Runner of type hosted").
Background relaunch command redispatched as run **49359306678** (same commit
1bf2016, SWEET, DEVELOPMENT, keep_going=true); run was queued at last check.
No active watch on 49359306678 (user paused for later).

**Handoff (paused):** device `boot` remains `shim/out/ginkgo-v0gz-modem3.img`
(0973, modem=1 wifi=1 sweetbllevel=2047 sweettouch=2). WiFi scans; join to
JUANSAVEDRA172 fails with VDEV_START_RESP status -1 on attempts 1-9 across
regdomains none/0x6c/0x60/0x37/0x10 (join-time regdomain exonerated). Patch
0974 (`1bf2016`) sends regdomain at WMI READY (default 0x6c, override via
`wifi_rd=` decimal) but no green CI artifact yet due to repeated runner
acquisition failures. Next when resuming: check run 49359306678; if green,
download kernel artifact, verify strings (`sweetbllevel`, regdomain-at-READY
log), build cmdline-only wifi_rd variant images (default/world 0x6c, ETSI 55,
FCC 16, WOR0 96) and test join (confirm before any flash). If still failing,
inspect INIT/BDF/chain-mask/MAC suspects in TopazModem.

**Resumed 2026-12-14 (later):** run 49359306678 confirmed failed without
running (runner acquisition, ~15m, plus macOS arm64 capacity annotation).
Redispatched 0974 (commit 1bf2016) as run **49373071180** (SWEET,
DEVELOPMENT, keep_going=true); watch in background. Phone unchanged on
permanent modem3 image (join attempts 1-9 all VDEV_START_RESP -1;
join-time regdomain exonerated). Next on green CI: download artifact,
verify 0974 strings, build wifi_rd cmdline variant images only (default
0x6c, ETSI 55, FCC 16, WOR0 96), confirm with user before any flash.

**CI 49373071180 failed without running (2026-12-14):** runner-acquisition
failure for 0974 (~15m, "job was not acquired by Runner of type hosted").
Redispatched as run **49376273434** (same commit 1bf2016, SWEET,
DEVELOPMENT, keep_going=true). Watch started in background.

**CI 49376273434 failed without running (2026-12-14):** runner-acquisition
failure for 0974 (~15m, "job was not acquired by Runner of type hosted").
Redispatched as run **49379454268** (same commit 1bf2016, SWEET,
DEVELOPMENT, keep_going=true). Watch started in background.

**CI 49379454268 failed without running (2026-12-14):** runner-acquisition
failure for 0974 (~15m, "job was not acquired by Runner of type hosted").
Redispatched as run **49382733012** (same commit 1bf2016, SWEET,
DEVELOPMENT, keep_going=true). Watch started in background.

**CI 49382733012 failed without running (2026-12-14):** runner-acquisition
failure for 0974 (~15m, "job was not acquired by Runner of type hosted").
Redispatched as run **49385844025** (same commit 1bf2016, SWEET,
DEVELOPMENT, keep_going=true). Watch started in background.

**CI 49385844025 GREEN (2026-12-14):** 0974 kernel finally built (runner
acquired after ~10m queue, build 6m25s, all steps OK) on commit 1bf2016.
Artifact downloaded to `xnu/out-0974/`; kernel sha256
`11bc0516820dc241d43c99a0688e4f8fd57c802595d396fc8cc4eda7ccb2cba3`:
contains sweetbllevel, wifi_rd, `TopazModem: t=%u ms: wmi: REGDOMAIN %#x
at READY sent %s`, phone modem.mdt offset 0x533c600, and the 0973
regdomain cycle array {0x6c,0x60,0x37,0x10,0x64,0x69}.

**Modem4 images built + verified (2026-12-14, NOT flashed):** recipe =
tmp/build_0973test.py adapted (tmp/build_0974test.py): 0974 kernel +
ginkgo-ts-gpu ADT + modem3 cmdline, payload swapped into the Dec-4 pure
shim Image (167936 B), size@16 patched, gzip-9 + stock-ginkgo.dtb,
mkbootimg v0 (ramdisk.bin, console=null).
- `shim/out/ginkgo-v0gz-modem4.img` (default: code sends 0x6c at READY,
  no wifi_rd arg) sha256 `510ecf9ae3e62eb6cd4aee180a70cd72ba854bf0499229d22387dd6bfeac57ec`
- `shim/out/ginkgo-v0gz-modem4-rd55.img` (wifi_rd=55 ETSI) sha256 `c9f92a572840ea677fe64a3f45ffe41249c390c6e2ebbe4a18d4b71a46a85615`
- `shim/out/ginkgo-v0gz-modem4-rd16.img` (wifi_rd=16 FCC) sha256 `5966e3a21b4da982731778287906d283d8aa29198eb250862e8dd6dbd833a23f`
- `shim/out/ginkgo-v0gz-modem4-rd96.img` (wifi_rd=96 WOR0) sha256 `e15b754805751b2542ee0af5a94e60ab52ff4f85629368a3833f75312821374a`
Verification (tmp/verify0974.py): unpack_bootv2 header v0/console=null,
DTB tail == stock-ginkgo.dtb, gunzip(Image) == Image-modem4*, size@16 ==
len, payload tail byte-identical, cmdline exact per variant, ADT needles
(touch-firmware/gpu-zap-mdt/gpu-zap-seg/gpu-sqe) present. Modem3 ref sha
still c283cb72... Phone `boot` unchanged (still modem3/0973).
Next: user confirmation to flash (preferred so far) or temp-boot modem4
default; then ONE Join tap on JUANSAVEDRA172 (clean READY-time test -
0973 join-time cycling still active on later attempts), report result;
recovery log pull shows `REGDOMAIN %#x at READY sent ok` + VDEV_START.
If default fails, test rd55/rd16/rd96 cmdline variants (no CI needed).

**Boot partition now = modem4 image (2026-12-14):** user confirmed flash
(rather than temp boot). Verified fastboot, `fastboot flash boot
shim/out/ginkgo-v0gz-modem4.img` (0974 kernel, default wifi_rd=0x6c sent
at WMI READY, ts-gpu ADT, sweetbllevel=2047 sweettouch=2 modem=1 wifi=1)
-> Sending OKAY 0.180 s, Writing OKAY 0.023 s; `fastboot reboot` OKAY.
Permanent boot now: 0974. Reverts on disk: modem3 (0973), modem2 (0972),
ts, stock D:\ginkgo\boot.img.
**Test instructions given:** wait for home screen + WiFi auto-on/networks
(modem load ~15 min), then ONE Join tap on JUANSAVEDRA172 (clean
READY-time regdomain test; 0973 join-time cycling only kicks in on later
even attempts). Report: connected or exact iOS error; brightness/touch.
Then recovery log pull shows `wmi: REGDOMAIN 0x6c at READY sent ok` and
VDEV_START_RESP status per attempt. If default fails, flash rd55/rd16/
rd96 cmdline variants in turn (images already built/verified).

**Modem4 (0974) default boot result (2026-12-14, user report):** user
flashed modem4 and rebooted. Brightness and touch still good. Wi-Fi
"still the same" (join fails) on default image (wifi_rd default 0x6c
sent at WMI READY). Number of Join taps / exact iOS error not captured
yet. Next: pull log via OrangeFox to confirm `REGDOMAIN 0x6c at READY
sent ok` line present and see VDEV_START_RESP for the attempt(s); then
try cmdline variants (wifi_rd=55 ETSI, 16 FCC, 96 WOR0) one by one,
confirming each flash with user.

**Modem4 (0974) log pulled (2026-12-14, OrangeFox):** log shows
`TopazModem: t=2670 ms: wmi: REGDOMAIN 0x6c at READY sent ok` (0974
worked as intended). Single clean join attempt: JUANSAVEDRA172 2412 MHz
WPA2, ATTEMPT 1 params 0 regdomain 0 (join-time regdomain not applied on
attempt 1, as before) -> VDEV_START_RESP status -1 (tlv 40), join failed
(5) state 1. So READY-time regdomain 0x6c did NOT fix VDEV_START -1.
Phone rebooted from OrangeFox back toward fastboot/iOS after log pull.
Next: try cmdline wifi_rd variants (images ready): rd55 (ETSI 0x37),
rd16 (FCC 0x10), rd96 (WOR0 0x60) - one at a time, confirm before each
flash; each test = one clean Join tap then log pull. If all regdomains
fail at READY too, suspect BDF/board-id-ff generic, vdev start params,
or chain-mask/FW config (not regdomain).

**Audio test image built + TEMP-BOOTED (2026-12-15, user requested):**
`shim/out/ginkgo-v0gz-modem4-audio.img` (sha256
`d2e183bb73840ecee75aacb3485885acc93531517f5b5861a98258669d9fc5a2`,
6545408 B) = 0974 kernel (sha256 11bc0516..., same as modem4) +
ginkgo-ts-gpu ADT + modem4 cmdline plus `adsp=1 adsp_tone=10` (10 s 1 kHz
tone once codec up, per 0145). Verified: cmdline exact, ADT needles
present, gunzip(Image-dtb minus stock dtb) == Image-modem4-audio, payload
tail matches. Build script: `tmp/build_0974audio.py`.

User confirmed "armarla pero lo arrancas temporalmente" (no flash).
Phone was in fastboot (1803370c); ran `fastboot boot
shim/out/ginkgo-v0gz-modem4-audio.img` -> Sending OKAY 0.158 s, Booting
OKAY 0.192 s. Boot partition remains modem4 default (0974, wifi_rd 0x6c
READY) from previous permanent flash; userdata untouched. On reboot/power
cycle the device returns to permanent modem4.

Test: listen for ~10 s 1 kHz tone after boot/modem+adsp load (may take
minutes). Then pull persistent log via OrangeFox temp boot + adb dd +
`python3 tools/sweet-log.py ... 512` and grep `TopazAudio|adsp|SPF|codec|sia8159|WCD937|PAS|SMP2P|GLINK|QRTR|GPR`.
Risk: TopazAudio constants are topaz/SM6225 (ADSP carveout/addr/SWR/RX/TX/
WCD937 reset/amp I2C path) and may not match ginkgo/SM6125; tone may not
play but log should show where it fails.

**Next patch (2026-12-15): ginkgo ADSP carveout for audio.** From the temp-boot
`adsp=1 adsp_tone=10` log (`tmp/logarea6.bin` -> `tmp/audio-log.txt`):
`TopazAudio: phdrs=29 hash=1 region 55300000..57500000 relocate=1` then
`no hash segment, or segments outside the carveout 53800000+2300000` (topaz
constants) -> PAS never ran, no tone. Ginkgo DT `pil_adsp_region@55300000`
is only 0x1e00000 (30MB), but `image/adsp.mdt` phdrs span 0x55300000..0x57500000
(34MB). Patch 0975 (`xnu/patches/0975-ginkgo-adsp-carveout-sm6125.patch`,
commit `310fde2`, pushed to `mine/ginkgo`) changes `ADSP_CARVE_PA/SIZE` to
`0x55300000/0x02200000`. It deliberately extends 4MB past the DTB ADSP
reservation into unused `ips_fw`/`ipa_gsi` small reservations; this is a
temp-boot experiment only. Started CI run `49616269519` (queued, commit
`310fde2`) via GitHub API. Next: wait for CI, download kernel artifact,
build `modem4-audio2` temp-boot image, `fastboot boot` only with user
confirmation, then pull log and inspect `TopazAudio:` PAS/SMP2P/SPF/codec.

CI retry for 0975 (2026-12-15): first run `49616269519` completed failure
(job `152798970694` cancelled; runner acquisition, no compile log available
via token). User asked me to relaunch: `49621257561` queued at
2026-12-15T18:57:34Z, same commit `310fde2`, workflow xnu.yml inputs
13.5/DEVELOPMENT/SWEET/keep_going=true. Awaiting result; next is kernel
download + temp-boot image `modem4-audio2` only after user confirmation.

CI 0975 status (2026-12-15): run `49621257561` failed after 15m2s with
annotation `The job was not acquired by Runner of type hosted even after
multiple attempts` (macOS runner capacity), not a compile error; `gh` is
now available in WSL (`gh version 2.45.0`, logged in as vizPilot), so this
is confirmed via `gh run view`. Relaunched with `gh workflow run xnu
--repo vizPilot/ios-ginkgo --ref ginkgo -f macos_version=13.5
-f kernel_config=DEVELOPMENT -f machine_config=SWEET -f keep_going=true`:
run `49627552617` queued at 2026-12-15T19:28:06Z. Previous `49616269519`
also failed the same way. Next: wait for green, download kernel, build
temp-boot `modem4-audio2`, ask user before `fastboot boot`.

CI 0975 status (2026-12-15): `49627552617` also failed after 15m5s with
the same annotation `The job was not acquired by Runner of type hosted even
after multiple attempts` (macOS runner capacity, not compile). Three
consecutive failures: `49616269519`, `49621257561`, `49627552617`; last
green was `49385844025` (2026-12-14). User asked for the commands to
relaunch/watch themselves; provided `gh workflow run xnu --repo
vizPilot/ios-ginkgo --ref ginkgo -f macos_version=13.5 -f
kernel_config=DEVELOPMENT -f machine_config=SWEET -f keep_going=true`,
`gh run list ...`, `gh run view <ID> ...`, `gh run watch <ID> --exit-status`,
and `gh run download <ID> -n xnu-kernel -D xnu/out-0975`. No further CI run
launched by me. Next: wait for a green run, download kernel, build
temp-boot `modem4-audio2`, ask user before `fastboot boot`.

CI retry loop started (2026-12-15, user asked "puedes reintentarlo muchas
veces?"): `tmp/retry_ci_0975.sh 20` running in background (shell id
`sh_27b5a9f42001aTyxvpzAUWOHAb`, WSL PID 17968). It watches the newest xnu
run; if completed/failed it relaunches with the same inputs, up to 20
attempts, logging every run id + conclusion to `tmp/ci0975-retry.log`, and
exits 0 on first `success`. No device changes. To stop:
`pkill -f retry_ci_0975.sh` inside WSL. Next after success: download
`xnu-kernel` artifact, build temp-boot `modem4-audio2`, ask user before
`fastboot boot`.

CI retry loop result (2026-12-15): background loop `tmp/retry_ci_0975.sh 20`
(shell `sh_27b5a9f42001aTyxvpzAUWOHAb`) finished exit 0. Runs:
`49637761921` failure (attempt 1), `49640869580` failure (2),
`49643994457` failure (3), `49647087472` **success** (4), commit `310fde2`
(0975). Green run URL: https://github.com/vizPilot/ios-ginkgo/actions/runs/49647087472.
Downloaded `xnu-kernel` to `xnu/out-0975/`: `kernel.development.sweet`
sha256 `9119d887e3faa487f05ec5d98639f1a19c243f499ca7083615945b95af8461c2`.
Next: build temp-boot `modem4-audio2` (0975 kernel + ginkgo-ts-gpu.adt +
same modem4 cmdline plus `adsp=1 adsp_tone=10`), verify, then ask user
before `fastboot boot`.

**0976 (2026-12-15): ADSP GPR channel up on client OPEN_ACK.** From 0975
temp-boot log (`tmp/audio2-log.txt`): ADSP PAS/SMP2P/GLINK/QRTR/pd-mapper
all up, but `adsp_apps` (GPR) stayed `lcid 2 rcid 0 down rx 0 tx 0,
remote intents 0` and `SPF -1` at 60s because we sent OPEN and got OPEN_ACK
but ADSP never sent its own OPEN, so `chan_up()` (remote_open && open_acked)
was false. Patch `0976-ginkgo-adsp-gpr-client-open.patch` makes `chan_up()`
return true for an acked client-opened channel (open_acked && (open_sent ||
remote_open)). Commit `eff274d` pushed to `mine/ginkgo`. Launched CI run
`49653035167` (queued). Next: wait for green, download kernel, build
`modem4-audio3` temp-boot image (`adsp=1 adsp_tone=10`), verify, ask user
before `fastboot boot`, then pull log and confirm SPF/codec/tone.

**0976 image built (2026-12-15):** CI run `49653035167` success (commit
`eff274d`). Kernel `xnu/out-0976/kernel.development.sweet` sha256
`f47bc62703e9e43e65c9f054eb4974e3a05779aa97c0581fb552b6c47f00308b`.
Built temp-boot `shim/out/ginkgo-v0gz-modem4-audio3.img` (len 6541312,
sha256 `225a967c97e3515618661f0b53679e92b398b17bb62d85b3091200bd50b8cc37`)
from 0976 kernel + `ginkgo-ts-gpu.adt` + modem4 cmdline plus
`adsp=1 adsp_tone=10`; gunzip+dtb roundtrip verified, touch/gpu needles
present. Not booted yet; awaiting user confirmation (device must be in
fastboot). `boot` permanent still modem4; `userdata` untouched.

Booted temp (2026-12-15): user confirmed fastboot was ready; `fastboot boot
shim/out/ginkgo-v0gz-modem4-audio3.img` -> Sending OKAY 0.152s, Booting OKAY
0.191s (no flash). Awaiting user report: did tone play? then reboot to
OrangeFox for log pull.

**0976 boot result (2026-12-15, log `tmp/logarea8.bin` -> `tmp/audio3-log.txt`):**
no sound. ADSP PAS/SMP2P/QRTR/pd-mapper still up, but `adsp_apps` remained
`lcid 2 rcid 0 down rx 0 tx 0, remote intents 0` and `SPF -1` at 60s —
identical to 0975, meaning 0976 did NOT take effect. Root cause: committed
patch `0976-ginkgo-adsp-gpr-client-open.patch` (commit `eff274d`) had a bad
hunk header (`+555,14` but actual new-line count is 13) so `git apply`
reports `corrupt patch at line 37`; CI run `49653035167` was green but the
patch was likely not applied by the build script. Local patch fixed to
`+555,13` and verified with `git apply --check/apply` against a synthetic
before-tree. Next: commit fixed patch, push, relaunch CI, rebuild
`modem4-audio3b` temp-boot image, ask user before fastboot boot.

**0976b (2026-12-16): fixed corrupt 0976 patch.** After 0976 temp boot no
tone and log unchanged; found committed `0976-...patch` had hunk header
`+555,14` with 13 actual new lines, so `git apply` said `corrupt patch at
line 37`; CI green run `49653035167` therefore did not include the code
change. Fixed local patch to `+555,13`, verified with git apply on a
synthetic before-tree, committed as `3a11850` (includes NOTES), pushed to
`mine/ginkgo`. CI run `49801938306` completed success (commit `3a11850`,
6m54s). Kernel `xnu/out-0976b/kernel.development.sweet` sha256
`3ea2b1894804bc63cd7745428bf9b21636d3ea50590fedf21f424af6e3cd602b`.
Built temp-boot `shim/out/ginkgo-v0gz-modem4-audio3b.img` (len 6545408,
sha256 `9034515db6a1dc640978a3e93c3f8d9434b052e0a96f35025ad393a379684034`)
with modem4+`adsp=1 adsp_tone=10`; cmdline/ADT needles/gunzip+dtb verified.
Not booted yet; awaiting device in fastboot and user confirmation.

Booted temp 0976b (2026-12-16): user confirmed `fastboot boot` of
`shim/out/ginkgo-v0gz-modem4-audio3b.img` -> Sending OKAY 0.150s, Booting
OKAY 0.194s (no flash). Awaiting user: did the 1 kHz / 10 s tone play?
Then reboot to OrangeFox and pull persistent log for `TopazAudio`
(`adsp_apps`, GPR/APM, SPF state, codec/sia8159/WCD937/tone). Permanent
`boot` remains modem4; `userdata` untouched.


**0977 (2026-12-16): switch ginkgo ADSP audio from topaz GPR to APR.** The
0976b log (`tmp/audio3b-log.txt`) had GLINK OPEN/OPEN_ACK on `adsp_apps`
followed immediately by `*** ADSP FATAL (slave-kernel 00000007) ***` and
`EX:kernel:0x0:irq18:0x12b:PC=0x0`: sending GPR to that channel is wrong
for ginkgo. Stock DTB has no `adsp_apps`; `/soc/qcom,glink/adsp`
declares `qcom,apr_tal_rpmsg { qcom,glink-channels = "apr_audio_svc";
qcom,intents = <0x200 0x14>; }`. Reference implementation
`oosexgang/hakios-xnu-kernel` `drivers/board/adsp.c` has the full APR
bring-up for this channel (20-byte APR header, domains ADSP 4 / APPS 5,
core service 3, opcode `AVCS_CMD_ADSP_EVENT_GET_STATE` = 0x0001290c,
response 0x0001290d with a 32-bit state word). Patch
`xnu/patches/0977-ginkgo-adsp-apr.patch` (commit `f67b43c`, pushed to
`mine/ginkgo`) registers `apr_audio_svc`, restores the normal GLINK
`chan_up()` rule (remote OPEN + OPEN_ACK; 0976b's ack-only rule is
reverted), asks the ADSP core service for audio state every 500 ms
(up to 120 asks), logs the first state change, then asks for the service
versions once state == 1. No AFE/ASM/ADM packets are sent yet and all
old GPR/codec/tone code is left compiled but uncalled. The status line
now reports `APR state` instead of `SPF`.

Verified patch with `git apply --check` + `git apply` on a synthetic
before-tree and byte-compared the result to the edited source tree.
CI retry loop `tmp/retry_ci_0977.sh 20` finished exit 0
(log `tmp/ci0977-retry.log`): run `49806710587` (commit `f67b43c`)
completed **success**. Downloaded `xnu-kernel` to `xnu/out-0977/`:
`kernel.development.sweet` sha256
`e04d1c312bba1a190161fb96d8bd1399a5107d63445cb4701a8314c691f26be1`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio4.img`
(len 6537216, sha256
`61413519bb9b5c19170e3468a26b7d4eae210fe33c06b244d3cda39479a5c2c7`)
from 0977 kernel + `ginkgo-ts-gpu.adt` + modem4 cmdline plus `adsp=1`
(no `adsp_tone`/codec path yet).

Temp-booted 0977 as `modem4-audio4` (user confirmed `fastboot boot`;
OKAY 0.180s/0.195s). Log `tmp/logarea10.bin` -> `tmp/audio4-log.txt`:
`apr_audio_svc` opened both ways (rcid 5, lcid 2); first GET_STATE reply
was BASIC_RSP_RESULT status 22 (not ready), second ask got opcode
`0x0001290d` with state `1` -> logged `APR ADSP audio state = 1 (services
UP) (after 2 asks)`; versions reply opcode `0x00012906` (80 B) followed.
No `ADSP FATAL`. At 60s/120s status: `APR state 1 (2 asks, rx 3 tx 3)`,
channel `apr_audio_svc` UP, remote intents 116. This confirms ginkgo APR
control path is correct.

Next: implement minimal ginkgo speaker bring-up on top of APR READY.
Do not use adsp_apps/GPR. Use `hakios-sound.c` as reference but retarget
for ginkgo: APR domains/services are same IDs but channel is apr_audio_svc;
keep SMMU stream from DTB (`qcom,msm-audio-ion` iommus sid 0x41);
map WCD937x/Bolero macro addrs from ginkgo DTB (`rx-macro@0a440000`,
`tx-macro@0a460000`, `wsa-macro@0a480000`, sound `qcom,sm6150-asoc-snd`);
determine speaker path (TDM/WSA/internal PA vs external amp GPIO120 reset)
before sending AFE/ASM/ADM config. Add conservative logs for each APR
command and keep `adsp_tone` off until graph start is proven safe.
Permanent `boot`/`userdata` still untouched.


Research after the 0977 boot (read-only, no code changes yet):
- `tmp/real0971/xnu/iokit/Kernel/arm/TopazAudio.cpp` has NO AFE/ASM/ADM
  code at all (only the 0977 APR core probe; grep AFE|ASM|ADM finds only a
  comment). The intended implementation reference is
  `tmp/reference/hakios-sound.c`: APR svc AFE=4 / ASM=7 / ADM=8; core
  domains ADSP=4, APPS=5. Minimal tone order: AFE service CLOCK_SET
  (0x000100F3, module 0x0001028F/param 0x00010290) -> group TDM config
  (0x00010254/0x0001029E) -> group enable (0x00010256) -> port TDM config
  (0x000100EF, 0x0001020C/0x0001029D) -> port slot map (0x0001028A/
  0x00010297) -> AFE port start (0x000100E5) -> ASM shared mem map
  (0x00010D92/93) -> ADM device open v5 (0x00010326/29, gives copp) ->
  ASM stream open write v3 (0x00010DB3) -> ADM matrix map (0x00010325) ->
  ASM media fmt (0x00010D98) -> ASM run (0x00010DAA) -> ASM write v2
  (0x00010DAB) with WRITE_DONE event 0x00010D99. Hakios uses TDM RX_0
  port 0x9000 / group 0x9100 and 48 kHz / 32-bit slots; that is NOT yet
  confirmed for ginkgo (vendor XML points at SLIMBUS/PRIM_MI2S/CDC DMA).
- Ginkgo DT (`tmp/stock-ginkgo.dts`): audio-ion `iommus=<0x62 0x41 0x00>`,
  `qcom,smmu-sid-mask=<0x00 0x0f>`; bolero macros RX 0a440000, TX
  0a460000, WSA 0a480000; WCD937x reset GPIO 120; spkr sd GPIO 91; no
  topaz SIA8159 I2C 0x2b node. The old topaz LPASS 0a600000 / GPIO92 /
  SMMU SID 0x1C1 constants must not be reused. ADSP carveout DT says
  0x55300000 + 0x1e00000.
- Do not guess AFE port ids. Next decision depends on confirming the
  ginkgo speaker backend/port from vendor XML (investigation in progress).
  Safest next stage after confirmation: SMMU + ASM shared-mem map only
  (no port start/tone), then AFE/ADM/ASM graph one command at a time with
  basic-rsp checks and abort on any nonzero status or ADSP FATAL.


**0978 (2026-12-17): validate ginkgo ASM shared-memory map over APR.** Added
`xnu/patches/0978-ginkgo-asm-shared-mem.patch` (no GPR/adsp_apps, no AFE
port, ADM routing, ASM stream or tone). After APR state 1 and the versions
reply, it calls `topaz_smmu_identity(0x41, 0x0f, "audio")` (DT `audio-ion`
SID/mask), allocates 64 KiB from the existing physically-contiguous pool,
encodes the SID low nibble in DSP address bits 32..35 and sends
`ASM_CMD_SHARED_MEM_MAP_REGIONS` (0x00010D92, pool 3) to ASM service 7
port 0. The 60 s status line now also reports `ASM map <status> handle
<handle>` (status 0 = success). Verified: patch applies byte-for-byte to
the 0977 CI buildtree source, and `tools/xnu-cc.py` with the ios-ginkgo
path fix compiled `TopazAudio.cpp` syntax-only with 0/1 failures
(`tmp/xnu-cc-ginkgo2.py`, buildtree `tmp/bt0977`, log `tmp/run0977.log`).
Speaker-path research conclusion: ginkgo stock playback routes to
`PRI_MI2S_RX` (AFE port 0x1000 externally corroborated), 24-bit/48 kHz,
and the vendor ACDB `IDP/IDP_Speaker_cal.acdb` carries the real topology;
hakios TDM 0x9000 constants are NOT ginkgo speaker values. Next after a
green 0978 CI: build a temp-boot `modem4-audio5.img` (modem4 + `adsp=1`),
ask user before `fastboot boot`, then decode `logarea11.bin` and verify
`ASM shared mem mapped` with no ADSP FATAL before attempting any graph
start. Permanent `boot`/`userdata` remain untouched.


Speaker-path research added while 0978 CI was pending:
- ginkgo stock `speaker` usecase routes to `PRI_MI2S_RX` (AFE port
  0x1000); `audio_platform_info_intcodec.xml` says `SND_DEVICE_OUT_SPEAKER`
  = 24-bit, `interface="PRI_MI2S_RX"`, mono/thermal parameters, and
  ACDB id 10011. Real topology/calibration lives in
  `/vendor/etc/acdbdata/IDP/IDP_Speaker_cal.acdb`; a hand-built graph is
  not stock-equivalent unless it reproduces that topology.
- WSA/speaker-protected is disabled (`vendor.audio.feature.wsa.enable=false`,
  `spkr_prot.enable=false`, `external_speaker_tfa.enable=false`). DT has
  `spkr_1_sd_n` on GPIO20 (active-high output) and WCD937x reset GPIO120.
- Qualcomm `apr_audio-v2.h` (fetched to `tmp/apr_audio-v2.h`) gives the
  ginkgo-relevant constants: `AFE_PORT_ID_PRIMARY_MI2S_RX 0x1000`,
  `Q6AFE_LPASS_CLK_ID_PRI_MI2S_IBIT 0x100`, `AFE_MODULE_AUDIO_DEV_INTERFACE
  0x0001020C`, `AFE_PARAM_ID_I2S_CONFIG 0x0001020D`, and an AFE DTMF
  generator `AFE_PORTS_CMD_DTMF_CTL 0x00010102` with payload
  `{s64 duration_ms (-1 = continuous), u16 high, u16 low, u16 gain,
  u16 num_ports, u16 port_id, u16 reserved}`. Linux usage confirmed in
  `tmp/q6afe.c` (`afe_dtmf_generation()` sets src/dst port 0). This may
  allow a tone without ASM/ADM after AFE port config/start, but the
  speaker amp/codec still needs its own enable/init.
- I2S config payload (`struct afe_param_id_i2s_cfg`): version 1,
  bit_width 24, channel_mode 1 (SD0), mono_stereo 0 (mono), ws_src 1
  (internal), sample_rate 48000, data_format 0. AFE port-set wrapper is
  `u16 port,u16 payload_size,u32[3]=0; u32 module,param,size,reserved`.


0978 CI result: run `50069595553` (commit `cb187f8`) completed **success**
(`tmp/ci0978-retry.log`). Kernel `xnu/out-0978/kernel.development.sweet`
sha256 `3e19c659c15d1df44e912aac61df3e0364fcc67d76891e413e64a55b2371e88c`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio5.img`
(len 6537216, sha256 `64e9187bced151e004fc3b4568a0e90988da91c6f04035bba571cb0333d2f1c0`)
via `tmp/build_0978audio.py`: modem4 cmdline + `adsp=1`, no tone/codec/GPR.
Next: ask user to confirm `fastboot boot` (temporary only), let it run
~60 s, reboot to OrangeFox, pull logarea to `tmp/logarea11.bin`, decode with
`python3 tools/sweet-log.py tmp/logarea11.bin tmp/audio5-log.txt 512`, and
check `ASM shared mem mapped` / `ASM map` status, `ADSP FATAL`, and GLINK.
Permanent `boot` and `userdata` remain untouched.


Temp-booted 0978 as `modem4-audio5` (user confirmed `fastboot boot` OKAY
0.179s/0.195s). `tmp/logarea11.bin` -> `tmp/audio5-log.txt`: APR state 1
again, versions reply present, no `ADSP FATAL`. The ASM map stage failed
before sending anything: `TopazModem: smmu: audio identity (sid 41 mask f)
CB5 SMR6: SMR 00000000 S2CR 00000005 SCTLR 000000e0 -> NOT as written`,
then `ASM map: audio SMMU identity failed`; 60 s/120 s status
`ASM map 1 handle 00000000`. WLAN identity (sid 80 mask 1, CB4 SMR5) was
OK. So S2CR write took but SMR read back zero. Next: 0979 diagnostic with
mask 0 (exact SID 0x41 is enough for one buffer) plus SMR-before/after
reads; do not send ASM packet until identity reports OK. boot/userdata
untouched.


**0979 (2026-12-17): audio SMMU exact-SID diagnostic.** Added
`xnu/patches/0979-ginkgo-audio-smmu-exact.patch`: after the 0978 code path,
use `AUDIO_SID_MASK = 0` (exact SID 0x41, sufficient for one buffer) and
log SMR5/SMR6/SMR7 plus S2CR6 from the apps SMMU at 0x0C600000 immediately
before/after `topaz_smmu_identity()`. No extra APR packets; ASM map is
still only sent if identity succeeds. Verified with `git apply --check`
against the 0978 source and a local syntax-only compile (0/1 failures).
Next after green CI: temp-boot `modem4-audio6.img` (`adsp=1`), decode
`logarea12.bin`, and read the SMMU before/after dumps to choose either a
different SMR slot/mask or a direct SMR write fix.


0979 CI: run `50072993423` (commit `c9ae585`) success. Kernel
`xnu/out-0979/kernel.development.sweet` sha256
`cd1388e217dfefa665e584a918b24552d586f8d585a86914a9950208e9063ae9`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio6.img`
(len 6537216, sha256 `70afb975628244697b92ed216a99c3c76608481bea2a7e009ee3a5e6e1ae40e9`)
via `tmp/build_0979audio.py` (modem4 + `adsp=1`). Next: user-confirmed
`fastboot boot`, ~60 s, reboot to OrangeFox, pull `logarea12.bin`, decode,
and read `SMMU before/after` plus `smmu: audio identity` / `ASM map`.
boot/userdata untouched.


**0979 boot result (2026-12-17): ASM shared-memory map WORKS.** User-confirmed
temporary `fastboot boot` of `ginkgo-v0gz-modem4-audio6.img` OKAY
0.149s/0.194s, no flash. `tmp/logarea12.bin` -> `tmp/audio6-log.txt`:
- `t=0.550 SMMU before: SMR5 80010080 SMR6 00000000 SMR7 00000000 S2CR6 000200ff`
- `smmu: audio identity (sid 41 mask 0) CB5 SMR6: SMR 80000041 S2CR 00000005 SCTLR 000000e0 -> OK`
- `t=0.552 SMMU after:  SMR5 80010080 SMR6 80000041 SMR7 00000000 S2CR6 00000005`
- `t=0.554 apr rx: ... token 4 opcode 00010d93 4 B: b09640d8 ...`
- `*** ASM shared mem mapped: handle b09640d8 (sid 41 mask 0, pa 17c006000) ***`
- 60 s/120 s status: `APR state 1 (2 asks, rx 4 tx 4), ASM map 0 handle b09640d8`
- No `ADSP FATAL`. Conclusion: the 0978 failure was only the SMR mask
  bits (mask f requires EXID handling); exact SID 0x41/mask 0 writes SMR
  cleanly and the DSP accepts the ASM map. APR/SMMU/DSP control path is
  now proven end to end. Speaker is still silent because no AFE port,
  codec/amp init, or stream has been started. Next: configure AFE
  `PRI_MI2S_RX` (0x1000) 24-bit/48 kHz, enable WCD937x reset GPIO120 and
  `spkr_1_sd_n` GPIO20, then try the AFE DTMF generator
  (`0x00010102`) before building a full ASM/ADM/ACDB graph. boot/userdata
  untouched; device back in OrangeFox.


**0980 (2026-12-17): ginkgo speaker - MAX98927 amp + PRI MI2S AFE port.**
The amplifier is the **MAX98927** (user-confirmed; vendor `audio_max98937.ko`,
`maxim,max98927L/R`, DAI `max98927-aif1`). Real wiring from the ginkgo DTS
source (`ginkgo-trinket-audio.dtsi`, fetched from the LineageOS sm6125 kernel
tree): amp at **i2c 0x3a on qupv3_se1 (0x4a84000)**, reset **TLMM GPIO 27**,
`mono_stereo_mode = 0`, `interleave_mode = 0`; it is the codec of the
**PRI_MI2S_RX** backend; `dai_mi2s0` has RX lines 1 (SD0) and TX lines 2 (SD1,
IV feedback); `qcom,msm-mi2s-master = <1 ...>`, so the MSM drives IBIT.
PRI MI2S pins: SCK gpio113, WS gpio114, SD0 gpio115, SD1 gpio116,
function `pri_mi2s`. Add `xnu/patches/0980-ginkgo-speaker-max98927-afe.patch`
(two files): `bsd/dev/sweet_i2c1.c` gets 16-bit-register I2C helpers, and
`iokit/Kernel/arm/TopazAudio.cpp` gets a gated speaker sequence that only
runs after the ASM map succeeds: GPIO27 reset pulse (low 1 ms, high), read
REV_ID 0x1FF, Linux max98927 init/DAI sequence (I2S slave, 24-bit stereo
48 kHz, 48 BCLK/LRCLK), MI2S pin mux, AVS framework version query, MI2S
IBIT clock 2.304 MHz, AFE port 0x1000 I2S config + start on APR service 4,
amp enable (0x3A/0xFF), and a 300 ms quiet DTMF tone (gain 0x20).
Verified: patch applies byte-for-byte to the 0979 tree, and
`tools/xnu-cc.py` (ios-ginkgo path fix) compiled both files with 0/2
failures. Next after green CI: build `modem4-audio7.img` (`adsp=1`),
user-confirmed temp boot, decode `logarea13.bin`, and read the amp revision,
AFE results and fwk service versions. boot/userdata untouched.


0980 CI: attempts 1-3 failed (same commit, runner/infra), attempt 4 run
`50119159135` (commit `5cb12d8`) success. Kernel
`xnu/out-0980/kernel.development.sweet` sha256
`33aa6bdc31f5450d55befbaf6bf1463a2326ff45ea95fcfa7a1accf9d840c66f`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio7.img`
(len 6537216, sha256 `45fd90f1c6d93caa1372ebf0893747186d640e229c0ef872fb98e40d9be2dfa0`)
with `tmp/build_0980audio.py` (modem4 + `adsp=1`). Next: user-confirmed
`fastboot boot`, ~60 s, reboot to OrangeFox, pull `logarea13.bin`, decode,
and read `amp: MAX98927 revision`, `afe ... result`, `fwk svc`, MI2S clock,
port start and DTMF. boot/userdata untouched.


**0980 boot (2026-12-17): PANIC - kmem_alloc, not audio.** User-reported
kernel panic on the audio7 temp boot. The panic text on screen read
`panic(cpu 2 caller 0xffffffe007b6d520): kmem_alloc(0xffffffe10d6f6800):
failed with 3 @vm_kern.c:178` right after `ASM shared mem mapped: handle
b0964f18`. `tmp/logarea13.bin` was stale (byte-identical decoded log to
audio6: the panic happened before the ring was flushed to userdata), so
the screen text was the only evidence. Cause: `ml_io_map(TLMM,
0x00C00000)` asked for 12 MiB of kernel VA and the allocation failed.
Fix in `xnu/patches/0981-ginkgo-speaker-tlmm-stage.patch`: TLMM map is
512 KiB (covers GPIO 27 and 113..116), the speaker sequence is bisectable
with boot arg `spk=0..7` (1 TLMM+reset, 2 revision ID, 3 amp init, 4 MI2S
pins+bit clock, 5 AFE port start, 6 amp enable, 7 DTMF), and
`AFE_PORTS_CMD_DTMF_CTL` is sent as a bare AFE packet instead of a
parameter-wrapped one. Verified: patch applies byte-for-byte on the 0980
tree and compiles syntax-only with 0/1 failures. Next: CI, build
`modem4-audio8.img`, temp boot with `spk=1` first if the full boot panics
again (the `spk=` argument needs no rebuild). boot/userdata untouched.


0981 CI: run `50180669964` (commit `2e4c718`) success on attempt 1.
Kernel `xnu/out-0981/kernel.development.sweet` sha256
`684d9940f3098aa18d1f246ca63f6c8b4adcb507731aefcb773faa81614b6464`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio8.img`
(len 6537216, sha256 `95ba1877c28c613d787246935ff82e8ad58119556d756a08373bee75f7a79d15`)
with `tmp/build_0981audio.py` (modem4 + `adsp=1`, default `spk=7`). If it
panics again, rebuild the same kernel locally with `spk=1..6` in the
cmdline to bisect (no new CI needed). boot/userdata untouched.


**0981 boot (2026-12-17): no panic, no sound, bring-up thread blocked in
I2C.** audio8 (sha256 `95ba1877...`) booted; `tmp/logarea14.bin` ->
`tmp/audio8-log.txt` (flush #23) ends the TopazAudio lines at
`t=0.553 speaker: stage 7` and shows no 60 s/120 s status lines, so the
thread never returned from the speaker stage - it blocked in the I2C part,
silently (no revision/no-error line). System otherwise booted fine.
Suspicion: `sweet_i2c1_init` muxes GPIO4/5 at the topaz TLMM WEST base
`0x500000`, but ginkgo's TLMM is `0x400000`, so SE1 may never be
connected. Added `xnu/patches/0982-ginkgo-speaker-i2c-mux.patch`: mux
GPIO4/5 as qup01 at the correct TLMM, read the fsa4480 at 0x43 on the same
bus as a bus check, log each MAX98927 ID attempt error (2 attempts), and
add checkpoints around reset/ID so the flushed log shows the last
completed step. Verified: applies byte-for-byte on the 0981 tree,
compiles 0/1.


0982 CI: run `50183308685` (commit `d0669a4`) success on attempt 1.
Kernel `xnu/out-0982/kernel.development.sweet` sha256
`e7f454713a29328e930fb0991c74a205fe5eaebda08495db1ad20648089f1c1b`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio9.img`
(len 6541312, sha256 `f111bde53749dd30b4278a2c0c88bf4704e7a7aea4295be2173dfdaa5538f66f`)
with `tmp/build_0982audio.py` (modem4 + `adsp=1`, `spk=7`). The log of
this boot will show the SE1 pin mux fix, the fsa4480 bus check and the
MAX98927 ID error, so the next step is decided from its checkpoints.
boot/userdata untouched.


**0982 boot (2026-12-17): still hung in SE1, now localized.** audio9
(sha256 `f111bde5...`) booted; `tmp/logarea15.bin` -> `tmp/audio9-log.txt`
ends the TopazAudio lines at `t=0.553 speaker: tlmm mapped` - the
fsa4480 read checkpoint never printed, no 60 s/120 s status, system
otherwise booted. `SWEET I2C1: SE1 ready` had printed earlier, so the
controller was initialized, but the transfer (or the shared lock held by
the battery driver) never returned. Added
`xnu/patches/0983-ginkgo-speaker-i2c-diag.patch`: `sweet_i2c1_diag()`
dumps SE1 status/irq/ctrl/rx/tx, uses `lck_mtx_try_lock` (never blocks
forever) and runs one verbose 0x43 probe with per-phase prints; the
speaker sequence now runs the AFE part even if the amp is missing, and
the amp enable + tone only if the amp answered. Verified: applies
byte-for-byte, compiles 0/2.


0983 CI: run `50186523388` (commit `637397c`) success on attempt 1.
Kernel `xnu/out-0983/kernel.development.sweet` sha256
`9f89de24bbb99b969a36c6f8c64151e6387907ee7ceb4d3289b1d6eee6c39f49`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio10.img`
(len 6541312, sha256 `388ffcbafefcb8194aa89a0aa9ba56d8bc812fcf80443ff531925c952de99b75`)
with `tmp/build_0983audio.py` (modem4 + `adsp=1`). Next boot's log shows
the SE1 register dump, whether the shared lock is busy, the verbose probe
phases, and (independently of the amp) the AFE service/port results.
boot/userdata untouched.


**0983 boot (2026-12-17): the TLMM tile was the hang, not I2C.** audio10
(sha256 `388ffcba...`) -> `tmp/logarea16.bin` -> `tmp/audio10-log.txt`
(flush #24) stops at `speaker: tlmm mapped`; even the `pins readback`
line is missing, so the very first TLMM pin access hung the thread.
Root cause found in `pinctrl-trinket.c`: the pin space is tiled over
0x400000 with NORTH 0, **WEST +0x100000, SOUTH +0x500000, EAST
+0x900000**. GPIO 27 is WEST (0x51b000) and 113..116 are EAST
(0xd71000..), so 0979/0981-0983 wrote at the NORTH base and stalled the
bus. The original `sweet_i2c1_init` WEST writes (0x504000) were correct.
Added `xnu/patches/0984-ginkgo-speaker-tlmm-tiles.patch`: tile-aware
`tlmm_pin`, correct tiles for amp reset and MI2S pins, GPIO4/5 mux
dropped, and pin-config readbacks as checkpoints. Verified: applies
byte-for-byte, compiles 0/1.


0984 CI: run `50189017800` (commit `0856ef6`) success on attempt 1.
Kernel `xnu/out-0984/kernel.development.sweet` sha256
`6d934eda1f4eea3ac916364720da70f78814a4e9adac911b32532dae68e14666`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio11.img`
(len 6541312, sha256 `b26512f1304ad69511acca541bfb9f7d9c65171437de5a07359bcd68b8ac563e`)
with `tmp/build_0984audio.py` (modem4 + `adsp=1`). Expected log: pin
readbacks from WEST/EAST, SE1 diag, MAX98927 revision, and the AFE
service/fwk/port results. boot/userdata untouched.


**0984 boot (2026-12-17): PANIC - TLMM access outside the mapping.** User
photo: `panic(cpu 2 caller 0xffffffe007b6d520): Kernel data abort` right
after `speaker: tlmm mapped`, esr `0x96000007` (same-EL data abort,
translation fault). 0983's 512 KiB mapping at 0x400000 covers the NORTH
tile only; the WEST readback (0x504000) and EAST (0xd71000) faulted.
Added `xnu/patches/0985-ginkgo-speaker-tlmm-pages.patch`: map only 4 KiB
at 0x51b000 (GPIO 27) and 16 KiB at 0xd71000 (GPIO 113..116), with
tile-local pin indices; no full-range TLMM mapping. Verified: applies
byte-for-byte, compiles 0/1.


0985 CI: run `50191613432` (commit `bd3a0d1`) success on attempt 1.
Kernel `xnu/out-0985/kernel.development.sweet` sha256
`86541286adb0470abf97275f18f7798576edc0c28d89c7a43884e032ed36478e`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio12.img`
(len 6541312, sha256 `38ee1f3b37a2a32f3677c664227f3bce03123a5cbf809935fd16715fb78bd331`)
with `tmp/build_0985audio.py` (modem4 + `adsp=1`). This boot should reach the
amp reset and MI2S pins with correctly mapped TLMM pages; the log
checkpoints will show whether the MAX98927 answers I2C and how far the
AFE sequence gets. boot/userdata untouched.


**0985 boot (2026-12-17): TLMM fixed; AFE service confirmed; clock packet
rejected.** audio12 (sha256 `38ee1f3b...`) -> `tmp/logarea17.bin` ->
`tmp/audio12-log.txt` (flush #40, ran to 360 s, no panic, no ADSP FATAL):
- TLMM pages OK: `pins readback amp 00000001 mi2s 00000001`.
- SE1 registers readable: `diag: status 00000000 irq 00000000 ctrl
  00000000`; shared lock free; probe to the fsa4480 at 0x43 gets a NACK
  (`probe err 6`), so that device does not answer - not a bus hang.
- Framework: `fwk version ... build 2.9.0.0 services 8`, `svc 3 api 3`,
  `svc 4 api 3` (AFE), `svc 7 api 2` (ASM), `svc 8 api 3` (ADM),
  `svc 13 api 2` (LSM), `svc 9/10/11`.
- First AFE clock packet `000100f3` -> `result 2` (EBADPARAM).
The vendor audio source (`MiCode/vendor_qcom_opensource_audio-kernel`,
branch `ginkgo-q-oss`, full tree now in `tmp/gk-audio/`) shows the exact AFE
formats: `AFE_SVC_CMD_SET_PARAM 0x100f3` = payload_size + mem_hdr +
param_hdr_v1; `AFE_SVC_CMD_SET_PARAM_V2 0x100fc` = mem_hdr +
payload_size + param_hdr_v3 (16 B with instance id); port set-param
`0x100ef` = port_id + payload_size + mem_hdr + header. My first packet
used the port wrapper for a service command, so the DSP read
payload_size = 0x001C0000. Added
`xnu/patches/0986-ginkgo-speaker-afe-formats.patch`: try v3 then v1 for
both the MI2S clock and the I2S config, log which works, and run the
MAX98927 reset/ID even when the 0x43 probe NACKs. Verified: applies
byte-for-byte, compiles 0/1.


0986 CI: attempt 1 failed (runner), attempt 2 run `50197853279` (commit
`a0a597b`) success. Kernel `xnu/out-0986/kernel.development.sweet` sha256
`838881feea478e2ca64bed0adac5e1465728be0fec60ae689c31bc4267b74cc0`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio13.img`
(len 6541312, sha256 `67e4e8b5df57b39b58b46ed68aa9acd98a6a8c28923630a84d27c628a63ac8fc`)
with `tmp/build_0986audio.py` (modem4 + `adsp=1`). Vendor max98937 driver
source is now in `tmp/gk-audio/asoc/codecs/max98937/`: mono channel map +
common map registers extracted, presence = REV_ID & 0x40, enable =
0x3A bit0 then 0xFF bit0 (plus DSP writes 0x0600/0x030d), MANUAL_DVDD off
(no regulators). Next boot tells whether the amp ACKs and which AFE
header (v3/v1) the DSP accepts. boot/userdata untouched.


**0986 boot (2026-12-17): amp ACKs but ID reads 0; clock still EBADPARAM.**
audio13 (sha256 `67e4e8b5...`) -> `tmp/logarea18.bin` -> `tmp/audio13-log.txt`
(flush #42). No sound (user), no panic:
- `amp id try 0: err 0 val 00` - the MAX98927 at 0x3a ACKs on I2C, but
  REV_ID (0x1ff) read 0x00. The vendor driver retries with delays
  `{10,20,30,40,50}` ms and accepts when `(reg & 0x40)`, so one attempt was
  too few.
- AFE clock: `000100fc: result 2` and `000100f3: result 2` - both header
  formats (v3 with instance id, v1) rejected as EBADPARAM, so the wrapper
  was not the (only) problem. The vendor ginkgo sources were pulled
  (`MiCode/vendor_qcom_opensource_audio-kernel`, branch `ginkgo-q-oss`,
  full tree in `tmp/gk-audio/`): service ids AFE 4 / ASM 7 / ADM 8 are
  confirmed, and the vendor max98937 driver (`asoc/codecs/max98937/`)
  gives the exact mono channel map + common map, presence = `REV_ID &
  0x40`, enable = 0x3a bit0 then 0xff bit0, `MANUAL_DVDD_ENABLE 0` (no
  regulators), 24-bit mapped to 32-bit slots (64 fs), retry delays.
Added `xnu/patches/0987-ginkgo-speaker-vendor-amp-clock.patch`: vendor
amp retries/tables and 64 fs DAI, and an AFE experiment that configures
the port first (v3 then v1) and then tries clock variants
(IBIT/EBIT, attri 1/4, enable 1/0, v3/v1), logging every result.
Verified: applies byte-for-byte, compiles 0/1. User went to sleep after
the 0986 boot; audio14 is built and ready for the next confirmed boot.


0987 CI: run `50201282849` (commit `69c7105`) success on attempt 1.
Kernel `xnu/out-0987/kernel.development.sweet` sha256
`f89df1fc705e1b733c2871e56b1863edd20ee0b54d662c6fa7de985333d46347`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio14.img`
(len 6541312, sha256 `8375bf0d0e11bc16f1cace74c81f94889c5f3406260adfb031d18b1b561ebbdc`)
with `tmp/build_0987audio.py` (modem4 + `adsp=1`). READY, NOT BOOTED: the
user went to sleep after the 0986 boot; next session asks for
confirmation, boots it, pulls the log (expect amp revision with 0x40,
the i2s v3/v1 result and the clock variant results), and decides the
next step. boot/userdata untouched.


**0987 boot (2026-12-18): AFE path WORKS; amp still reads 0x00; SE1 bus
suspect.** audio14 (sha256 `8375bf0d...`) -> `tmp/logarea19.bin` ->
`tmp/audio14-log.txt` (flush #31), no sound, no panic:
- AFE: port I2S with **v1 header** `000100ef: result 0` (v3 was result 2);
  **clock v3** `000100fc: result 0` for IBIT 3.072 MHz attri 1 enable 1
  (first variant tried); **port start** `000100e5: result 0`. So
  PRI_MI2S_RX is configured and running on the DSP.
- Amp: `amp id try 0..5: err 0 val 00` -> `no revision at 0x3a`; all reads
  "succeed" but return 0x00 (no `0x40` revision bit) and no tone because
  the amp never came up.
- `SWEET BATTERY: static fallback, 100% 4200mV`: the battery driver also
  cannot read its gauge over SE1, so the bus may never have actually
  worked in this port. The fsa4480 at 0x43 also does not complete.
Added `xnu/patches/0988-ginkgo-speaker-i2c-pullup.patch`: enable the
internal pull-up on GPIO4/5 after SE1 init (external pull-up rail may be
off, so the bus never idles high), log the pin cfg/io readbacks, cap
diagnostic transfers at 2000 iterations (2 s instead of 20 s on a stuck
bus), and prefer the AFE combinations that were just accepted. Verified:
applies byte-for-byte, compiles 0/2.


0988 CI: run `50302274505` (commit `ef2293b`) success on attempt 1.
Kernel `xnu/out-0988/kernel.development.sweet` sha256
`9a1e7b946d4b0f2e9c7eae1599a243a60177972b0ac6234f8f80db5a11a90629`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio15.img`
(len 6541312, sha256 `d9316aa5be6697010046d7febba7b022c40eea2af3dd5efcbaf529b153e49ec6`)
with `tmp/build_0988audio.py` (modem4 + `adsp=1`). This boot tests the SE1
internal pull-up: if the bus then answers, the amp ID and tone follow; if
not, the pin cfg/io readbacks decide the next step. boot/userdata
untouched.


**0988 boot (2026-12-18): pull-up alone does not fix the amp reads.**
audio15 (sha256 `d9316aa5...`) -> `tmp/logarea20.bin` -> `tmp/audio15-log.txt`
(flush #33):
- pin cfg readback `gpio4 00000007/00000001 gpio5 00000007/00000001`:
  function 1 + internal pull-up, and both lines read HIGH, so the bus is
  not stuck low.
- fsa4480 probe still NACKs (`probe err 6`).
- amp: `id try 0..5: err 0 val 00` again; AFE unchanged and still OK
  (port v1 result 0, clock v3 result 0, port start result 0). No tone
  (no amp).
Also resolved the dtbo fragment target from `__fixups__`: fragment@37
(MAX98927) targets `qupv3_se1_i2c` (0x4a84000) and its reset gpio is the
`tlmm` phandle, confirming SE1 + GPIO 27. Added
`xnu/patches/0989-ginkgo-speaker-i2c-100k.patch`: `sweet_i2c1_set_speed`
and probe SE1 at 100 kHz (400 kHz may corrupt reads with weak pull-ups),
dump known-default amp registers (0x17, 0x39, 0x3d, 0x20, 0x21, 0x36,
0xff) whenever a read completes, and log GPIO27 cfg/io after the reset
pulse. Verified: applies byte-for-byte, compiles 0/2.


0989 CI: run `50306222969` (commit `e2be730`) success on attempt 1.
Kernel `xnu/out-0989/kernel.development.sweet` sha256
`1aa862b35aed515ebd03c931e67ee2b8284531214fa113415daa7cb17a6bf715`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio16.img`
(len 6541312, sha256 `cc49c6a1d99d0e93371882c65d2b14ca00f7a1bde0429786b7615dd04b56da94`)
with `tmp/build_0989audio.py` (modem4 + `adsp=1`). This boot runs SE1 at
100 kHz with the pull-up and dumps the MAX98927 register set plus the
GPIO27 state after reset. boot/userdata untouched.


**0989 boot (2026-12-18): SE1 works; the amp is a MAX98937.** audio16
(sha256 `cc49c6a1...`) -> `tmp/logarea21.bin` -> `tmp/audio16-log.txt`
(flush #25):
- `amp reset released (gpio27 cfg 000002c0 io 00000003)`: GPIO 27 is
  driven high, output enabled.
- 100 kHz SE1 reads: `reg 0017 = 55` (exact PIN_CFG default),
  `0039 = 81`, `003d = 03`, `0020 = 00`, `0021 = 00`, `0036 = 40`,
  `00ff = 00`; `REV_ID 01ff` stays 0x00. The I2C data path is real.
- The vendor driver checks a second ID for the MAX98937 at **0x0600**;
  0x3d = 0x03 and 0x20/0x21 = 0x00 match exactly what its MAX98937 common
  map programs (the 98927 map differs), so the chip is a MAX98937 with
  state left from Android.
- AFE again fully accepted (port v1, clock v3, start).
Added `xnu/patches/0990-ginkgo-speaker-max98937.patch`: read both IDs,
pick the family, write the matching vendor mono channel map + common map,
program the DAI by read-modify-write (slave, 32-bit slots, 48 kHz,
64 BCLK/LRCLK), and enable by family (0x39/0x500 vs 0x3a/0xff) before
the DTMF tone. Verified: applies byte-for-byte, compiles 0/1.


0990 CI: run `50309052223` (commit `857bb0b`) success on attempt 1.
Kernel `xnu/out-0990/kernel.development.sweet` sha256
`34cf1e1b41a00d7d17ba63db25ad335ae80fb0885038d57ab52c2137e3df1299`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio17.img`
(len 6545408, sha256 `6b94cb235ec04efe95103a3341c4cbe1a307857eb6451849d47a4f5269b1e2fb`)
with `tmp/build_0990audio.py` (modem4 + `adsp=1`). If the MAX98937 path
is right, this boot enables the amp and plays the 300 ms DTMF tone; the
log shows the family chosen, the DAI readbacks, the enable writes and
the tone result. boot/userdata untouched.


**0990 boot (2026-12-18): FIRST SPEAKER SOUND.** audio17 (sha256
`6b94cb23...`) -> `tmp/logarea22.bin` -> `tmp/audio17-log.txt` (flush #9).
The user heard the tone ("creo que sonó"). The full chain logged:
- `amp id try 0: 1ff 00 (0) 600 43 (0)` -> `amp: MAX98937 revision 43
  at i2c 0x3a` (so the chip really is a MAX98937; 0x1ff is not its ID).
- `amp: configured (937, 23 c0 25 44)`: vendor mono channel map +
  common map written, DAI 32-bit slots (0x23 = 0xc0), bsel 64 fs
  (0x25 = 0x44 after RMW).
- AFE: port 0x1000 I2S v1 `result 0`, IBIT clock 3.072 MHz v3
  `result 0`, port start `result 0`.
- `amp enabled` (0x39/0x500), then DTMF `00010102: result 0`.
This closes the speaker bring-up path: TLMM pages, SE1 I2C, MAX98937
init, PRI_MI2S AFE port and the AFE tone generator all work. Next steps:
longer/louder tone if wanted, then a real PCM path (ASM stream + ADM
routing to port 0x1000) and hooking it to the iOS audio stack; mic and
Wi-Fi remain.


**0991 (2026-12-18): real PCM path over ASM/ADM.** Added
`xnu/patches/0991-ginkgo-speaker-pcm-asm-adm.patch` on top of the working
tone path: keep the mapped ASM buffer and DSP address, fill it with a
1 kHz -20 dBFS 16-bit stereo sine, clean caches (`dc civac` + `dsb sy`),
then ADM device open V5 (playback COPP to AFE port 0x1000, APR port
0x1000, topology none, 2 ch, 24-bit, 48 kHz, FL/FR), ASM open write V3
on APR port 0x101 (session 1 stream 1, 16-bit, multi-channel PCM V2),
ADM matrix map (matrix 0, session 1 -> COPP), ASM media format update
V2, ASM run V2, and 16 queued 4 KiB ASM write commands (write-done
events counted in the APR receiver). Stage `spk=8` is the default;
`spk=7` stops after the DTMF tone. Verified: applies byte-for-byte,
compiles 0/1.


0991 CI: run `50312388997` (commit `8f97c11`) success on attempt 1.
Kernel `xnu/out-0991/kernel.development.sweet` sha256
`98bacf5b508ea4a0f1a26a162f1ee72c3635f8904cde1e3af5bad4f7abbd1b77`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio18.img`
(len 6545408, sha256 `ef0297b3fbcb737ea643cdeae83a309af66ac514802b669d2017a210d336d6e4`)
with `tmp/build_0991audio.py` (modem4 + `adsp=1`, stage default 8).
READY, NOT BOOTED (user left). Next: confirm boot, listen for the PCM sine
after the DTMF tone, pull the log and read `pcm: COPP`, the ASM/ADM
results and `pcm: N of 16 writes done`. boot/userdata untouched.


**0991 boot (2026-12-18): PCM PLAYBACK WORKS.** First boot of audio18
missed the stage because speaker_stage defaults to 7; rebuilt the same
kernel locally with `spk=8` (`modem4-audio18b`, sha256
`408e5c9707ba0d856fd509b99fb9e9bd1ff4b58f2baf15c9a4c5ce6c341609a2`).
User heard the DTMF tone and then the PCM sine ("sonó 2 veces").
`tmp/logarea24.bin` -> `tmp/audio19-log.txt` (flush #5):
- `amp enabled`, DTMF `00010102: result 0`
- `pcm: buffer filled, ADM open`, `pcm: COPP 0`
- `pcm: stream running, 16 periods`
- `pcm: 0 of 16 writes done` - the DSP consumed the writes and played the
  sine, but WRITE_DONE events were not observed with our counter (the
  basic write flow works without them; flow control can be refined).
So the full path MAX98937 <- PRI_MI2S AFE port 0x1000 <- ADM COPP 0 <-
ASM session 1 is functional for real PCM. Next possible steps: refine
write flow control, feed the path from the iOS audio stack, or move to
the mic / Wi-Fi.


**0992 (2026-12-18): iOS audio integration - ring PCM into ASM/ADM.**
Investigated the existing stream path: `/dev/topaz-audio` (cdev) and its
ring buffer are the iOS-facing PCM interface, but `audio_dev_init`,
`stream_open` and `stream_poll` were never called on ginkgo and the
stream used the GPR AudioReach graph (PULL module). Also re-read the 0991
log: all 16 ASM write-done events DID arrive (tokens 80000000..f at
t=1.138-1.263), only after our 500 ms log, so event-based flow control is
viable. Added `xnu/patches/0992-ginkgo-ios-audio-ring.patch`: RING_BYTES
192512 (47 x 4 KiB), ring mapped once into ASM shared memory, cdev
installed at boot with open/write logging, shared `pcm_path_on` for the
ADM COPP -> AFE port 0x1000 + ASM session 1 path, MAX98937 enable on
stream start, ring pump with write-done flow control (max 6 periods in
flight) and DSP-read position updates, stop after 500 ms of no writes
once all sent periods returned. Verified: applies byte-for-byte,
compiles 0/1.


0992 CI: run `50344800615` (commit `0ef0d3f`) success on attempt 1.
Kernel `xnu/out-0992/kernel.development.sweet` sha256
`aaf8cc94138283f37d59ff0d55b072e39cfeda1963d99653737c276e3e3122ad`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio19.img`
(len 6545408, sha256 `2ba0d84491a19e55a160fa50b4e1ddd9c2c42ec34c07a5a01ace5efa12486142`)
with `tmp/build_0992audio.py` (modem4 + `adsp=1`, stage default 8).
Next boot: the DTMF and direct PCM tests still run; the ring/cdev
integration then logs `/dev/topaz-audio open` and `topaz-audio write N`
if an iOS daemon uses it, and `stream: playing` / `stream: stopped` with
the pump. boot/userdata untouched.


**0992 boot (2026-12-18): cdev alive, ring map refused, no userland use.**
audio19 (sha256 `2ba0d844...`) -> `tmp/logarea25.bin` ->
`tmp/audio20-log.txt` (flush #18): `/dev/topaz-audio: ready` (the cdev is
now installed), then `stream: ring map failed` - the 47-region (192 KiB)
ASM map of the ring was refused - and no `topaz-audio open`/`write` line,
so no iOS daemon touched the device during this boot (nothing was playing
either). Added `xnu/patches/0993-ginkgo-ios-audio-ring8.patch`: ring is
32 KiB (8 regions) and the DSP reply is logged on failure. Next boot:
play UI sounds on the device so a daemon writes to the ring, then read
the log. Verified: applies byte-for-byte, compiles 0/1.


0993 CI: run `50349541269` (commit `7aa5e83`) success on attempt 1.
Kernel `xnu/out-0993/kernel.development.sweet` sha256
`5b87cf37927123373b7830565575ffba18f84f55537cc213e96a72a8eac01cd0`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio20.img`
(len 6545408, sha256 `0dbf7aa1147687af35f8b49ea2da59e0ea1da7efca5dbc0a372b2fb5bdf70f55`)
with `tmp/build_0993audio.py` (modem4 + `adsp=1`). Boot with UI sounds so a
daemon writes to the ring; the log shows the ring map reply and the
stream activity. boot/userdata untouched.


**0993 boot (2026-12-18): ring map rejected with ADSP_EFAILED; userland
plugin located.** audio20 (sha256 `0dbf7aa1...`) -> `tmp/logarea26.bin` ->
`tmp/audio21-log.txt` (flush #14): `/dev/topaz-audio: ready` and
`/dev/redwood-audio: ready` (cdev + alias), then `stream: ring map
failed: rsp 000110e8 8 B: 00010d92 00000001` (status 1 = ADSP_EFAILED).
Still no `topaz-audio open/write` even after UI interaction.
The iOS-facing bridge is `userland/audio/audio_plugin.c`
(RedwoodAudio.driver, a HAL plug-in): it opens `/dev/redwood-audio`
(ioctl `REDWOOD_AUDIO_SET_VOLUME` = `_IOW('r', 1, ...)`, identical to our
cdev), writes 16-bit stereo 48 kHz frames and reads `/dev/redwood-mic`;
`mediaserverd` runs but the plug-in's `redwood: audio:` messages are
absent, so the plug-in did not start in this boot. The vendor header
shows the ring map needs one `avs_shared_map_region_payload` per region,
so `xnu/patches/0994-ginkgo-ios-audio-ring1.patch` maps the contiguous
32 KiB ring as ONE region (as the working 64 KiB test map). Verified:
applies byte-for-byte, compiles 0/1.


0994 CI: run `50353866392` (commit `3dc6ead`) success on attempt 1.
Kernel `xnu/out-0994/kernel.development.sweet` sha256
`4d1cc618c5567e12512fe190fc67f2122717be128eb3ee2a26a56c88981a4aa4`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio21.img`
(len 6545408, sha256 `b5a06533d2470c885a79e0e4e5c428fcf1f4a42853468cbbacc8e923c2959de9`)
with `tmp/build_0994audio.py` (modem4 + `adsp=1`). During this boot try to
play a real sound (Safari/Photos video, volume keys) so the RedwoodAudio
HAL plug-in starts I/O and opens /dev/redwood-audio; the log then shows
`redwood: audio:` messages, `topaz-audio open/write`, `stream: playing`
and the pump. boot/userdata untouched.


**0994 boot (2026-12-18): ring mapped; HAL plug-in absent in the rootfs.**
audio21 (sha256 `b5a06533...`) -> `tmp/logarea27.bin` ->
`tmp/audio22-log.txt` (flush #16): `stream: ring pa 7c016000 dsp
17c016000 handle b0968db8: ready` (the one-region map is accepted), both
cdev names ready, but after trying to play real sounds there is still no
`topaz-audio open/write` and no `redwood: audio:` message: the
RedwoodAudio HAL plug-in (userland/audio/audio_plugin.c) is not running
from the installed rootfs, so mediaserverd never opens /dev/redwood-audio.
Kernel side of iOS audio is now complete up to the cdev/ring/DSP pump
(pending a userland writer); the remaining gap is the rootfs plug-in
installation, which is outside this kernel repo. boot/userdata
untouched.


**Rootfs/HAL check (2026-12-18): RedwoodAudio HAL plug-in is NOT installed.**
On-device scan of the 16 GiB HFSX iOS root at userdata[0] (recovery dd +
grep; note busybox dd rejects `bs=1M`, use numeric sizes):
`AudioServerPlugIn` 276, `CoreAudio` 1983, `VirtualAudio` 592,
`redwood-audio` 46, `topaz-audio` 36, and **`RedwoodAudio` 0**. All
Redwood tokens found are kernelcache strings (RedwoodGPU, RedwoodWLAN,
redwood-audio...): the HAL plug-in from `userland/audio/audio_plugin.c`
is not in the rootfs, and `tools/sweet-root-tweaks.py` moves Apple's
`VirtualAudio.plugin` to `HAL.disabled`, so iOS has no audio device that
would ever open /dev/redwood-audio. This is why no daemon touched the
cdev. Getting system audio needs the plug-in built with an iOS toolchain
and installed in the rootfs (outside this kernel repo); no prebuilt
binary exists in the project. Kernel side is ready (cdev, alias, ring
mapped, ASM/ADM pump).


**0994 boot + rootfs plug-in (2026-12-18): iOS SYSTEM AUDIO WORKS.**
Installed the compiled HAL plug-in into the iOS root and re-enabled
VirtualAudio (root image pulled to `tmp/iosroot.img`, repaired with
fsck (journal), mounted rw in WSL as root, `RedwoodAudio.driver` added,
`VirtualAudio.plugin` moved back from HAL.disabled, unmounted, fsck OK,
and only the 71 changed block ranges (607 blocks, 2.5 MB) written back
to userdata after verifying the read-back md5s against the image). The
plug-in was built in WSL with the downloaded iPhoneOS16.5 SDK
(`D:\ios-sdk`), clang 18 targeting arm64-apple-ios16.5 and ld64.lld-18:
`RedwoodAudio` Mach-O arm64 bundle, 68488 bytes, md5
`1bfa2e2273f26599d1afac3880035b24` (unsigned; the unsealed root and the
AMFI stub accepted it). User reports "sonó" (system sounds audible).
`tmp/logarea28.bin` -> `tmp/audio23-log.txt` (flush #11) confirms:
`/dev/topaz-audio open` at t=17.5, first `topaz-audio write` at t=59.6,
`pcm: COPP 0`, `pcm: stream running`, `stream: playing`, then
`stream: stopped (155648 frames in, 0 dropped)`; further sessions on
COPP 1 and 2, 405504 frames total, 0 dropped. The chain HAL plug-in ->
/dev/redwood-audio (cdev alias) -> ring -> ASM/ADM -> PRI MI2S AFE port
0x1000 -> MAX98937 works. Note: the boot must still carry `adsp=1`
(current temp images do; the permanent boot cmdline may need it too).


**Permanent boot flashed (2026-12-18): audio survives a normal boot.**
The boot partition on the device did NOT match the old
`ginkgo-v0gz-modem4.img` (sha 1927367a... vs 510ecf9a...), so the real
backup is `tmp/boot-backup.bin` (64 MiB, dumped from `/dev/block/by-name/
boot` in recovery). Flashed `shim/out/ginkgo-v0gz-modem4-audio21.img`
(kernel 0994, cmdline modem=1 wifi=1 adsp=1 sweet settings) with
`fastboot flash boot` (OKAY) and rebooted. The user heard sounds on the
normal boot; `tmp/logarea29.bin` -> `tmp/audio24-log.txt` (flush #8)
shows the boot-args with `adsp=1`, `/dev/topaz-audio open` at t=16.4 and
`topaz-audio write` at t=62.2. Rollback if ever needed:
`fastboot flash boot tmp/boot-backup.bin`. Remaining objective items:
microphone and Wi-Fi.


**0995 (2026-12-19): Wi-Fi - create the station vdev before start.**
Resumed the VDEV_START status -1 problem.  Verified against ath10k that
the WMI ids and TLV tags in the driver are correct (0x5003 =
VDEV_START_REQUEST, event 0x5001 = START_RESP, channel TLV 24 B,
vdev_start fixed part 72 B matching the official struct), but the driver
never sends VDEV_CREATE (0x5001 command, TLV tag 0x56), which ath10k
sends when the interface is added - before any start.  Added
`xnu/patches/0995-ginkgo-wifi-vdev-create.patch`: send vdev create once
(vdev 0, WMI_VDEV_TYPE_STA 2, subtype 0, our_mac 02:54:4f:50:41:5a)
right before the first vdev start, logging its result.  Verified:
compiles 0/1.  Next boot: tap Join on a network and read whether
VDEV_START_RESP status changes from -1.


0995 CI: run `50485727400` (commit `81bf1ac`) success on attempt 1.
Kernel `xnu/out-0995/kernel.development.sweet` sha256
`9b7a716955fef743bb2fc961ac2eb8aa3938faecd6cec7d36f9449fc70d03443`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio22.img`
(len 6545408, sha256 `114a080dccb710f5f6a4bb81245705711054794fde9cf63f5439d6c6f03711eb`)
with `tmp/build_0995audio.py` (modem4 + `adsp=1`). Boot it, Join a
network, and read `join: vdev create sent ...` plus the VDEV_START_RESP
status in the next log pull. boot/userdata untouched.


**0995 fix (2026-12-19): the patch was silently skipped by CI.** The
audio22 boot showed no `vdev create` line and `strings` of the CI kernel
had no `vdev create sent`: the dxb build applies patches with `git apply`
and only WARNS when one fails, so the kernel was 0994 plus nothing.
`gh run view` showed `Skipping patch ... 0995 ... patch failed:
iokit/Kernel/arm/TopazModem.cpp:4812`. My baseline for the diff had been
reconstructed by hand and had one extra blank line; regenerated the
patch against the pristine `TopazModem.cpp` from
`xnu/buildtree-49806710587/buildtree.tgz`, verified `git apply --check`
on a clean copy and that the result matches the edited source. LESSON:
always verify a new patch against the pristine 0977 buildtree (or any
clean tree), never a hand-reconstructed baseline, and check the CI log
for `Skipping patch`.


0995b CI: run `50489254203` (commit `f4f4b09`) success; the log shows
`Applying patch: .../0995-ginkgo-wifi-vdev-create.patch` with no skip
warning. Kernel `xnu/out-0995b/kernel.development.sweet` sha256
`caa3f4f2553273c4b325a5cf2bc46a9604db7e2a316a4ce6b07a48e0f29eed0a`
(verified: contains `join: vdev create sent`). Built verified temp-boot
image `shim/out/ginkgo-v0gz-modem4-audio23.img` (sha256
`ff57d46ef35d6a0e3b88fdbd86662564ad026fab1a52c5b579e4b987d3f833d1`)
with `tmp/build_0995b_audio.py`. Boot it, Join a network, and read
`vdev create sent ok/FAILED` plus the VDEV_START_RESP status.


**0995b boot (2026-12-19): create sent, firmware restarted, no start resp.**
audio23 (sha256 `ff57d46e...`) -> `tmp/logarea31.bin` ->
`tmp/wifi-v23-log.txt` (flush #13): `join: vdev create sent ok` at
t=83472, then NO VDEV_START_RESP; the same log shows the WLFW firmware
restarting right there (`WLFW back on port 65 (restart 1, last step:
WLAN ON (mission))`, bdwlan reload, `waiting for FW_READY`) and the join
ends `failed (60)` (timeout) in state 1. So the create (or the start
right behind it) made the firmware restart. Added
`xnu/patches/0996-ginkgo-wifi-create-vs-start.patch`: 300 ms after the
create, compare `w_arrivals` (WLFW service-up counter) and log
`stable`/`FIRMWARE RESTARTED`; on a restart drop the vdev and end the
join so no start goes into a restarting firmware. Verified against
pristine+0995: applies byte-for-byte, compiles 0/1.


0996 CI: run `50490962609` (commit `64d82a4`) success; log shows
`Applying patch: .../0996-ginkgo-wifi-create-vs-start.patch` (no skip).
Kernel `xnu/out-0996/kernel.development.sweet` sha256
`a253735e79327d8fe0734401d6e99c7041fe02efbbfaa7b7544fd277f032a600`
(contains `after create wlfw arrivals`). Built verified temp-boot image
`shim/out/ginkgo-v0gz-modem4-audio24.img` (sha256
`3a5d6a80702ac459b9a6d7af39aa13cc4b986012c388de3b9ee65b9f9379ce83`) with
`tmp/build_0996audio.py`. Boot it, Join, and read whether the WLFW
counter stays stable after the vdev create.


**0996 boot (2026-12-19): the start crashes the firmware; a bad TLV tag.**
audio24 (sha256 `3a5d6a80...`) -> `tmp/logarea32.bin` ->
`tmp/wifi-v24-log.txt` (flush #13): `vdev create sent ok`, then
`after create wlfw arrivals 1 (was 1): stable`, and 53 ms later
`WLFW back on port 65 (restart 1, last step: WLAN ON (mission))` - so the
create is fine and VDEV_START makes the firmware restart. Compared every
TLV tag with ath10k's enum: TAG_CHANNEL 0x50, VDEV_START 0x58,
VDEV_CREATE 0x56 are right, but `TAG_ARRAY_STRUCT` was 0x12, which is not
a valid tag (official 0x02). Scan commands skip unknown tags by length,
but vdev start ends with the nested noa array where the firmware expects
ARRAY_STRUCT. Added `xnu/patches/0997-ginkgo-wifi-array-struct-tag.patch`
(0x12 -> 0x02). Verified against pristine+0995+0996: applies
byte-for-byte, compiles 0/1.


0997 CI: run `50492926003` (commit `29ef68b`) success; log shows
`Applying patch: .../0997-ginkgo-wifi-array-struct-tag.patch`. Kernel
`xnu/out-0997/kernel.development.sweet` sha256
`ed214c2b97950810a9f78ca86f31da2ec76c4ca2adda646383704d6cf644ce70`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio25.img`
(sha256 `4f6b7f80724a4e1cb25ac9a52ab51124d11e3f4f6bbe1a70e45f6372392168ec`)
with `tmp/build_0997audio.py`. Boot it and Join: expect either a
VDEV_START_RESP (status 0 or a real error) or another WLFW restart, and
the log tells which.


**0997 was WRONG; 0998 corrects it (2026-12-19).** A full parse of ath10k's
WMI-TLV enum (comments stripped first) shows `WMI_TLV_TAG_ARRAY_STRUCT =
0x12`, not 0x02: the earlier parser had been truncated by a `};` inside a
comment. The audio25 boots (tag 0x02) showed an early WLFW restart and
Wi-Fi that never came back. `xnu/patches/0998-ginkgo-wifi-vdev-start-96.patch`
restores 0x12 and fixes the real VDEV_START problem found in the device's
own WLAN source (`MiCode/vendor_qcom_opensource_wlan`, branch
`ginkgo-q-oss`, `fw-api/fw/wmi_unified.h`):
`wmi_vdev_start_request_cmd_fixed_param` is 100 bytes including the TLV
header, i.e. a **96-byte TLV value**, with preferred_tx/rx_streams, he_ops,
cac_duration_ms, regdomain and min_data_rate after disable_hw_ack; the
vendor driver also sets `flags |= WMI_UNIFIED_VDEV_START_LDPC_RX_ENABLED`
(1 << 3). We had been sending 72 bytes, so the firmware read the first 24
bytes of the channel TLV as fixed parameters and crashed. LESSON:
strip comments before parsing enums; verify against the device's own
vendor source, not only ath10k. Verified against the post-0997 tree:
applies byte-for-byte, compiles 0/1.


0998 CI: run `50495661778` (commit `755d134`) success; log shows
`Applying patch: .../0998-ginkgo-wifi-vdev-start-96.patch`. Kernel
`xnu/out-0998/kernel.development.sweet` sha256
`42b994bf623bc9388461a9c8143778f84c11fd6e7907a1f52e021d884dd2db07`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio26.img`
(sha256 `d188da94e306f4435e84628f46dcbd43d54f9f6364cea8a0f678beee769b3f64`)
with `tmp/build_0998audio.py`. Boot it and Join: expect a real
VDEV_START_RESP or a clean error instead of the firmware restart.


**0998 boot (2026-12-19): 96-byte start still restarts the firmware.**
audio26 (sha256 `d188da94...`) -> `tmp/logarea35.bin` ->
`tmp/wifi-v26-log.txt` (flush #25): `vdev create sent ok`, `after create
wlfw arrivals 1 (was 1): stable`, then `WLFW back on port 65 (restart 1)`
at t=90600 (46 ms after the start) and `join: failed (60)` in state 1.
So the fixed-param size was not the whole story. From the vendor WLAN
source, `wma_pre_vdev_start_setup` creates a peer for the vdev
(`wma_create_peer`, WMI_PEER_TYPE_DEFAULT) BEFORE the vdev start, and
qcacld has a long pdev/regulatory init sequence before any connect; the
FW may assert because one of those preconditions is missing. Wi-Fi
association is still blocked; next candidate is the pre-start peer (and
the regulatory database download), but each test is a boot cycle.


**Permanent boot now 0998 (2026-12-19).** User asked to flash the test
permanently: `fastboot flash boot shim/out/ginkgo-v0gz-modem4-audio26.img`
(kernel 0998, sha256 `d188da94...`) OKAY, then reboot. The previous
permanent image was audio21 (`b5a06533...`) and the original boot is
`tmp/boot-backup.bin`; either can be re-flashed for rollback. Joins can
now be attempted on normal boots; the FW restart on vdev start is still
unresolved.


**Mined welderporto/ios-ginkgo patches (2026-12-20).** Compared that repo's
`xnu/patches` with ours: 204 identical, 1 different
(0905 GPU step markers), 12 only theirs. Against our full 0977 buildtree
only 0202/0204 (touch variants) and 0209 (IORPC) apply; the rest conflict
with our 09xx series. `0207-ginkgo-modem-wlan-addresses` was mined as
asked: its "addresses" are physical (not MAC) and match what our tree
already has - WLFW MSA 0x53300000, WLAN SID 0x80/1 are identical, and our
modem pool 0x7c000000 is a working equivalent of theirs 0x80000000. No
code ported.

**0999 (2026-12-20): self peer before vdev start.** Added
`xnu/patches/0999-ginkgo-wifi-self-peer.patch`: the vendor's
wma_pre_vdev_start_setup creates a peer for the vdev's own MAC
(WMI_PEER_TYPE_DEFAULT) before VDEV_START; we only created the AP peer
after the start response. Verified: applies byte-for-byte on the
post-0998 tree, compiles 0/1.


0999 CI: run `50675539550` (commit `3aa4782`) success; log shows
`Applying patch: .../0999-ginkgo-wifi-self-peer.patch`. Kernel
`xnu/out-0999/kernel.development.sweet` sha256
`cecc942e164a355205a1d21f6bc15b6b2cf1ee8b749b1cf52701c9d420c754ff`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio27.img`
(sha256 `3c73638f8158f8cb77d3596b1525b05773a6b4a257e7b0ecc08e42d5898a4353`)
with `tmp/build_0999audio.py`. Boot it and Join: the log shows
`self peer ok/FAILED` and whether the firmware still restarts on start.


**0999 boot (2026-12-20): self peer ok, firmware still restarts on start.**
audio27 (sha256 `3c73638f...`) -> `tmp/logarea36.bin` ->
`tmp/wifi-v27-log.txt` (flush #26): `vdev create sent ok`, `after create
wlfw arrivals 1 (was 1): stable`, `self peer ok`, then `WLFW back on port
65 (restart 1)` 54 ms after the start and `join: failed (60)`. A second
join at t=98704 could not even send the start (`vdev start command not
sent`) because the FW was restarting. No WMI debug/assert event arrived
before the restart (the existing unknown-event logger printed nothing).
So the pre-start peer was not the missing precondition either. Remaining
hypotheses: the pdev/regulatory initialization qcacld does before a
connect (regdb download etc.), the channel TLV parameters, or a FW quirk.
Wi-Fi association is still blocked; each further test is a build + boot
cycle.


**Permanent boot now 0999 (2026-12-20).** User asked to flash the latest
test permanently: `fastboot flash boot shim/out/ginkgo-v0gz-modem4-audio27.img`
(kernel 0999, sha256 `3c73638f...`) OKAY, then reboot. Previous permanent
images kept as rollback: audio26 (`d188da94...`), audio21
(`b5a06533...`), original boot `tmp/boot-backup.bin`. Wi-Fi association
is still blocked on the VDEV_START firmware restart.


**1000 (2026-12-20): SIM - QMI UIM probe.** The modem (modem=1) boots and
announces QMI services including `uim` (0xb:1), but nothing initializes
the SIM: iOS has no baseband/SIM driver in this port, and the kernel had
no QMI telephony client at all. Added
`xnu/patches/1000-ginkgo-sim-uim-probe.patch`: capture the UIM service
node/port from QRTR NEW_SERVER, send one UIM Get Card Status request
(0x002f, no input TLVs, client id 1 - libqmi's QRTR endpoint allocates
cids locally, no CTL round-trip), and hex-dump the response TLVs. This
only proves the modem's UIM stack and the physical SIM; bringing the SIM
to iOS would need Apple's baseband interface (CommCenter), a much larger
project. Verified: applies byte-for-byte on the post-0999 tree,
compiles 0/1.


1000 CI: run `50681243232` (commit `ea69ee2`) success; log shows
`Applying patch: .../1000-ginkgo-sim-uim-probe.patch`. Kernel
`xnu/out-1000/kernel.development.sweet` sha256
`17586beef4e5b29e498699f209013f79c5faf2031e6667cb6385522c270c1db0`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio28.img`
(len 6549504, sha256 `8a4ddceed62c1bae61d9b1b62c16dba96d4b4dd347e8c04df813b07c57ddf9a9`)
with `tmp/build_1000audio.py`. Boot it with the SIM inserted and read the
`uim:` request/response dump (card status TLVs) in the next log pull.


**1000 boot (2026-12-21): UIM answers, request rejected.** audio28 ->
`tmp/logarea38.bin` -> `tmp/uim-log.txt` (flush #34): `uim service inst 1
node 0 port 32`, `card status request`, and a response
`02 01 00 2f 00 07 00 | 02 04 00 01 00 02 00` = msg 0x002f, operation
result TLV with result 1 (failure), error 2. So the modem's UIM service
is reachable and the SIM stack is alive, but the request (8-byte header
with client id 1, no TLVs) was rejected. Added
`xnu/patches/1001-ginkgo-sim-uim-variants.patch`: send the same request
with cid 1, cid 0, no client id (7-byte header) and cid 0x10, each with
its own txn id, and log each response's txn, to find the framing the
modem accepts in one boot. Verified: applies byte-for-byte on the
post-1000 tree, compiles 0/1.


1001 CI: attempt 1 failed (runner), attempt 2 run `50822259345` (commit
`ab36568`) success; log shows `Applying patch: ...
/1001-ginkgo-sim-uim-variants.patch`. Kernel
`xnu/out-1001/kernel.development.sweet` sha256
`96ccba09f66f68dbeb42144f0b845e3d76b6aff4755210c7a9061ad09de5c9a9`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio29.img`
(sha256 `3e621dbf3d985b9363c8eabafb59c5731b259d50d308bdf7222c17128c589f73`)
with `tmp/build_1001audio.py`. Boot it with the SIM inserted; the `uim:`
lines show one response per header variant.


**1001 boot (2026-12-21): no client id; card reported absent.** audio29 ->
`tmp/logarea39.bin` -> `tmp/uim2-log.txt` (flush #19). Four variants of
the 0x002f request: cid 1, cid 0 and cid 0x10 all got the operation-result
failure (error 2), while the **7-byte header with no client id** got a
real success (result 0) with a card-status TLV: 4 index fields 0xffff,
card count 2, and both card entries `card_state 0` = absent. So the
modem's QMI framing here carries no client id, and the modem does not
detect the inserted SIM (electrical/slot issue, not iOS). Added
`xnu/patches/1002-ginkgo-sim-uim-power-on.patch`: Power On SIM (0x0031,
TLV slot) for both slots with 400 ms spacing, then Get Card Status again.
Verified: applies byte-for-byte, compiles 0/1.


1002 CI: run `50826841332` (commit `06b4952`) success; log shows
`Applying patch: .../1002-ginkgo-sim-uim-power-on.patch`. Kernel
`xnu/out-1002/kernel.development.sweet` sha256
`d643039a87623e70bebc150678c74b2facec63fc1998bc4f17f688c15be921b1`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio30.img`
(sha256 `2bea5f59cb68fdcd4862317396333cac3ed9b4ff207b79bbf81288c12a2886b1`)
with `tmp/build_1002audio.py`. Boot it with the SIM in and read the
`uim:` sequence (power on slot 1/2, then card status again).


**1002 boot (2026-12-21): the modem sees the SIM after Power On.** audio30
with the SIM inserted -> `tmp/logarea40.bin` -> `tmp/uim3-log.txt`
(flush #20): after `card status/power on`:
- txn 2 `Power On SIM` slot 1 -> operation result failure, error 0x1a
- txn 3 `Power On SIM` slot 2 -> success
- txn 4 `Get Card Status` -> the card-status TLV (81 bytes) now reports
  card[0] `card_state 1` (present) with 2 applications whose AIDs are
  USIM (`a0 00 00 00 87 10 02 ff 56 f0 01 89 ..`) and another USIM/ISIM
  one, instead of the earlier all-absent result.
So the physical SIM and the modem's UIM stack work; the initial status
simply needed a Power On (slot index 2 in QMI terms). iOS still cannot
use the SIM: no baseband/CommCenter interface exists in this port.


**1003 (2026-12-21): SIM - read ICCID and IMSI.** To read files from the
card the QMI UIM interface needs a Read Transparent request (0x0020,
libqmi qmi-service-uim.json) with three input TLVs: session 0x01
{session type u8, aid length u8, aid}, file 0x02 {file id u16, path length
u8, path}, and read information 0x03 {offset u16, length u16}. Added
`xnu/patches/1003-ginkgo-sim-read-iccid-imsi.patch`: after the working
card status + Power On slot 2 sequence it reads ICCID (0x2fe2) under MF
(path 0x3f00), ICCID under ADF USIM (path 0x7fff) and IMSI (0x6f07) under
ADF USIM, using the USIM AID seen in the card status
(a0 00 00 00 87 10 02 ff 56 f0 01 89 00) and 300 ms spacing; every
response is hex-dumped (read result TLV 0x11 + SW1/SW2). ICCID/IMSI are
BCD, so they are decoded from the dump. Verified: applies byte-for-byte,
compiles 0/1.


1003 CI: run `50880167613` (commit `5da98ab`) success; log shows
`Applying patch: .../1003-ginkgo-sim-read-iccid-imsi.patch`. Kernel
`xnu/out-1003/kernel.development.sweet` sha256
`8e19de28c2267a90ebd665f0056e95fc25526954c68d5b54eecaeed04aae273b`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio31.img`
(sha256 `7048e474ac4bf39671dacf03819cefbced93aebd74dad5245997d229ef528d27`)
with `tmp/build_1003audio.py`. Boot it with the SIM in; the `uim:` dump
shows the ICCID/IMSI read results.


**1003 boot (2026-12-21): card present, but file reads rejected (0x30).**
audio31 with the SIM -> `tmp/logarea41.bin` -> `tmp/uim4-log.txt`
(flush #20): Power On slot 2 succeeded this time and the card status again
shows the card present with USIM applications, but all three Read
Transparent requests (ICCID under MF, ICCID under USIM, IMSI under USIM)
were rejected with operation result `result 1, error 0x30`.  So the card
is up; file access needs a different session/path form (or an APDU
channel).  Added `xnu/patches/1004-ginkgo-sim-read-variants.patch`: five
read variants in one boot (card-slot sessions 1 and 2, empty vs MF path,
the response-in-indication token TLV, and the IMSI AID read).
Verified: applies byte-for-byte, compiles 0/1.


1004 CI: run `50887481979` (commit `3ee758d`) success; log shows
`Applying patch: .../1004-ginkgo-sim-read-variants.patch`. Kernel
`xnu/out-1004/kernel.development.sweet` sha256
`05d058d6d697ad6c41ef9813cedab4b5365a38ffe1e5d6e97e5de54de12f936a`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio32.img`
(sha256 `f775b22e7da9648538c8247141224b7764e78dc8604deee44d9af1303acdeacc`)
with `tmp/build_1004audio.py`. Boot with the SIM; the `uim:` lines show
which read variant is accepted.


**1004 boot (2026-12-21): ICCID READ WORKS.** audio32 with the SIM ->
`tmp/logarea42.bin` -> `tmp/uim5-log.txt` (flush #19). Variant with
session type CARD_SLOT_1 (6), no AID, file 0x2fe2, no path, read 10 B:
operation result success, read result TLV `11 0c 00 0a 00 | 98 65 90 00
00 70 48 16 74 10`, card result `90 00`. BCD with reversed nibbles:
ICCID `89560900000784614701`. The other variants (path 0x3f00, slot 2,
token, IMSI with AID) still failed with error 0x30. So the modem's UIM
can read the card; the working form is the card-slot session without a
path. Added `xnu/patches/1005-ginkgo-sim-imsi-logical.patch`: open a
logical channel (0x0042, slot 1 + USIM AID) and read IMSI (0x6f07, path
0x7fff) on logical-channel session type 8 (aid field = channel 1), plus
an IMSI read on the card-slot session with the AID. Verified: applies
byte-for-byte, compiles 0/1.


1005 CI: run `50890653754` (commit `03b4c4e`) success; log shows
`Applying patch: .../1005-ginkgo-sim-imsi-logical.patch`. Kernel
`xnu/out-1005/kernel.development.sweet` sha256
`9132b9eda31186aa43c9be71824e3df1e2c3d18967a0d02056c8761d2fc373c5`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio33.img`
(sha256 `3cd7c220ed693b8ab810d1debeb1560f77d0d20c6757b3842b258587deda6d24`)
with `tmp/build_1005audio.py`. Boot with the SIM; the `uim:` dump shows
the logical channel response and the IMSI read results.


**1005 boot (2026-12-21): ICCID again, logical channel refused.** audio33
with the SIM -> `tmp/logarea43.bin` -> `tmp/uim6-log.txt` (flush #19):
the working ICCID read (card-slot session, 0x2fe2, no path) succeeded
again, but Open Logical Channel (0x0042, slot 1 + USIM AID) got the
7-byte error response, and both IMSI reads (logical-channel session 8,
card-slot with AID) failed with the same error. So the modem's UIM stack
reads files on the card session but will not open a logical channel or
read IMSI for us with these parameters. Further SIM work would need the
exact session/app state qcril establishes (or the APDU path), and iOS
still cannot consume the SIM at all (no baseband interface).


**1006 (2026-12-22): SIM - IMSI by GSM path and raw APDUs.** Also fixed a
real bug in the read-TLV builder: with `path_len 1` it wrote two path
bytes and overwrote the next TLV, so the MF-path variants of 1003-1005
had never actually been sent correctly. Added
`xnu/patches/1006-ginkgo-sim-imsi-apdu.patch`: IMSI read on the card-slot
session with path 0x3f00/0x7f20 (DF GSM) and with the USIM ADF path
0x7fff; then raw APDUs through Send APDU (0x3b, slot 1, channel 0):
SELECT MF, SELECT DF GSM, SELECT EF IMSI, READ BINARY 9. All responses
are dumped. Verified: applies byte-for-byte, compiles 0/1.


1006 CI: attempts 1-3 failed (runner), attempt 4 run `51179014395`
(commit `1fed147`) success; log shows `Applying patch: ...
/1006-ginkgo-sim-imsi-apdu.patch`. Kernel
`xnu/out-1006/kernel.development.sweet` sha256
`ff5290a2d4bfae179b2c429738b3a49261a95f5e0bd5dddac4bac9b49547412e`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio34.img`
(sha256 `4aa06c76efab936399e1cf0a58cd44279bdf8e8b0f04c42c3205c0c0d49cd2fd`)
with `tmp/build_1006audio.py`. Boot with the SIM; the dump shows the GSM
path reads and the APDU responses.


**1006 boot (2026-12-22): ICCID only; IMSI and APDUs refused.** audio34
with the SIM -> `tmp/logarea44.bin` -> `tmp/uim7-log.txt` (flush #20):
the card-slot ICCID read succeeded again (txn 3), but the IMSI reads with
the GSM path (3f00/7f20) and the USIM ADF path, and all four Send APDU
requests (SELECT MF / DF GSM / EF IMSI / READ BINARY on slot 1, channel
0), got only the 7-byte error response. So this modem's UIM stack lets us
power the card and read ICCID on the card session, but refuses IMSI
reads, logical channels and raw APDUs with these parameters. Further
progress would need the exact application/session state qcril sets up;
iOS still cannot consume the SIM at all (no baseband interface).


**1007 (2026-12-23): SIM framing bugs fixed - qmicli path encoding + APDU/OLC arrays.**
Reviewing 1005/1006 revealed request-framing mistakes that invalidated the
IMSI/APDU conclusions:
- QMI UIM Read Transparent file paths are 16-bit words in little-endian
  byte order (`3F00` -> `00 3F`); 1006 sent them big-endian. libqmi's
  `qmicli --uim-read-transparent` uses session type 0
  (PRIMARY_GW_PROVISIONING) with an empty AID and a path that lists the
  directory/file words (`0x3F00,0x7F20,0x6F07` -> file id 0x6f07, path
  bytes 00 3f 20 7f).
- `Send APDU` (0x003b) and `Open Logical Channel` (0x0042) array TLVs
  carry an inner size prefix (guint16 / guint8); 1006 omitted it, which
  is why the modem answered error 1 (malformed message), not a card
  rejection.

Added `xnu/patches/1007-ginkgo-sim-apdu-framing.patch`: Get Card Status ->
Power On slot 2 -> wait 800 ms -> Get Card Status (with application/PIN
state) -> ICCID and IMSI reads on the qmicli-style provisioning session
and card-slot session with LE paths -> Open Logical Channel -> raw APDUs
(SELECT MF, DF GSM, EF IMSI, READ BINARY 9) on slot 2 and slot 1. Every
response is hex-dumped. Verified: applies byte-for-byte, compiles 0/1.


1007 CI: run `51800042363` (commit `26d1eed`) success; log shows
`Applying patch: .../1007-ginkgo-sim-apdu-framing.patch`. Kernel
`xnu/out-1007/kernel.development.sweet` sha256
`d4b8e460b1cb75704f9c614ff47143a66b1ac992bdc99403b49a892b33574695`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio35.img`
(sha256 `bc1b43ad89cfa3728ba580266b4925375ad9f884ece51f9d578934facffa40eb`)
with `tmp/build_1007audio.py`. Boot with the SIM; the dump shows the
post-power-on card status/PIN state, the LE-path read transparent results
and the framed APDU/Open Logical Channel responses.


**1007 boot (2026-12-25): ICCID + IMSI BOTH READ.** audio35 with the SIM ->
`tmp/logarea45.bin` -> `tmp/uim8-log.txt` (flush #30):
- status before Power On still all-absent; Power On slot 2 success;
- status after (txn 3, 122 B, dump capped at 112) reports card present with
  two applications: USIM AID `a0 00 00 00 87 10 02 ff 56 f0 01 89 00 00 01 ff`
  (type 2) and ISIM AID `a0 00 00 00 87 10 04 ff 56 f0 01 89 00 00 01 ff`
  (type 5), state byte 1, no PIN-required flag;
- txn 6 Read Transparent, session 6 (CARD_SLOT_1), no AID, file 0x6f07,
  path bytes `00 3f 20 7f` (LE words 3F00/7F20), 9 bytes: result success,
  read result `09 00 08 79 03 90 00 87 64 41 07`, card result `90 00`.
  Low-nibble-first BCD = `809730090078461470`; ModemManager confirms
  EF_IMSI has a length byte + parity nibble, so discard the first 3 digits:
  **IMSI = 730090078461470** (MCC 730 Chile, MNC 09; matches ICCID suffix
  78461470). ICCID from 1004 remains `89560900000784614701`.
- still failed: ICCID with session 0/empty AID (error 3), IMSI with
  session 0/6 plus AID/provisioning variants (3 or 0x30), Open Logical
  Channel 0x42 correctly framed (0x30), all Send APDU 0x3b correctly
  framed on slot 2 and slot 1 (0x30).  So the modem's working form is the
  card-slot session without AID and a little-endian path.
- qmicli reference: `uim-read-transparent` uses session 0 PRIMARY_GW_
  PROVISIONING and packs each path word low byte first; ModemManager
  `uim_get_imsi_ready` (mm-sim-qmi.c) skips 3 chars after BCD conversion.

Added `xnu/patches/1008-ginkgo-sim-identity-clean.patch`: status -> Power
On slot 2 -> wait 800 ms -> status -> ICCID (session 6, 0x2fe2, no path,
10 B) -> IMSI (session 6, 0x6f07, path 00 3f 20 7f, 9 B); UIM dump limit
raised from 112 to 256 bytes so the full 122-byte card status is logged.
Verified: applies byte-for-byte, compiles 0/1.


1008 CI: attempt 1 run `51803708234` failed (runner), attempt 2 run
`51805672033` (commit `15e683c`) success; log shows
`Applying patch: .../1008-ginkgo-sim-identity-clean.patch`. Kernel
`xnu/out-1008/kernel.development.sweet` sha256
`2235229d81305f5b55f453ab02bed2aaefb2d03f7a26618d5115e4be6ff8c526`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio36.img`
(sha256 `6a1a057635824f0f014f2a4e10e51d332de7c63835ba35f858a1a112badd151a`)
with `tmp/build_1008audio.py`. Boot with the SIM to confirm the clean
sequence logs full card status plus the successful ICCID/IMSI reads.


**1008 boot (2026-12-25): clean ICCID+IMSI sequence confirmed.** audio36
with the SIM -> `tmp/logarea46.bin` -> `tmp/uim9-log.txt` (flush #27):
- txn1 status before card: all absent (as expected);
- txn2 Power On slot 2: success;
- txn3 status after (full 128 B now logged, 122 B TLV captured): card0
  present (state 1), 2 applications:
  USIM type 2 AID `a0 00 00 00 87 10 02 ff 56 f0 01 89 00 00 01 ff`,
  ISIM type 5 AID `a0 00 00 00 87 10 04 ff 56 f0 01 89 00 00 01 ff`;
  app state 1, personalization state 0/feature 0x0b, PIN1/PIN2 state 0
  with 0 retries (no PIN lock); card1 absent;
- txn4 ICCID (session 6, 0x2fe2, no path): read result `0a 00 98 65 90
  00 00 70 48 16 74 10`, SW 9000 -> `89560900000784614701`;
- txn5 IMSI (session 6, 0x6f07, path bytes 00 3f 20 7f): read result
  `09 00 08 79 03 90 00 87 64 41 07`, SW 9000 -> skip 3 BCD digits ->
  `730090078461470`.
So the SIM probe is complete for ICCID and IMSI using the modem UIM QMI
path.  iOS still has no baseband/CommCenter integration to consume it.


Added `xnu/patches/1009-ginkgo-sim-more-files.patch`: keeps the verified
1008 status/Power On/status + ICCID/IMSI sequence and adds 52 probes in
one boot (card-slot session 6, no AID, LE paths): DF GSM transparent
(LP, HPPLMN, SST, GID1/2, PUCT, SPN, BCCH, ACC, LOCI, AD, Phase) and
records (PLMNsel, FPLMN, ECC via attributes + Read Record 1 len 0), DF
TELECOM records (MSISDN, SMSP, ADN, FDN, LND attrs + Read Record 1 len
0; SMSS transparent), ADF USIM via path 00 3F FF 7F without AID (LI,
IMSI, UST, PLMNwAcT lists, PSLOCI, LOCI, AD, EPSLOCI, ECC) and full
16-byte USIM/ISIM AID session variants (USIM IMSI/UST; ISIM IMPI, DOMAIN,
IST, IMPU attrs + record 1). Response hex dump limit raised 256 -> 640 B.
Verified: applies byte-for-byte on verify1008, compiles 0/1, strings in
the CI kernel include the new probe names.


1009 CI: attempt 1 run `51959050589` (commit `9ad9983`) success; log shows
`Applying patch: .../1009-ginkgo-sim-more-files.patch` (the 4 skipped
patches are the usual unrelated iobuffermemd/skywalk/syntax_checker/
TrustCache ones). Kernel `xnu/out-1009/kernel.development.sweet` sha256
`c1651a72ef94f0b13a9b8a3fc58fe698acfc84947b79dcddfa68efd54f54ba64`.
Built verified temp-boot image `shim/out/ginkgo-v0gz-modem4-audio37.img`
(sha256 `c3d1c4f50cdd3fc739b652f2ac4c611f777988fa26d375e56c05840a91f7d1c7`)
with `tmp/build_1009audio.py`. Next: ask user confirmation for temporary
`fastboot boot` with the SIM, then pull logarea47 and decode; parser
helper `tmp/parse_uim10.py` maps txn names and prints results/attrs.


**1009 boot (2026-12-26): 19 of 55 UIM responses; flow-control bottleneck.**
User booted `audio37` with SIM and returned to OrangeFox recovery. WSL
could not see the phone (`usbipd` not bound), so pulled the log with a
Windows-native `adb.exe` from Google's `platform-tools-latest-windows.zip`
(`C:\Users\vicen\AppData\Local\Temp\opencode\pt\platform-tools\adb.exe`):
`adb exec-out "dd if=/dev/block/by-name/userdata bs=512 skip=52236993 count=8193"`
-> `tmp/logarea47.bin` -> `tmp/uim10-log.txt` (flush #22, 274272 bytes).
All 19 responses were SW=9000: ICCID `89560900000784614701`, IMSI
`730090078461470`, SPN `"WOM"` (GSM 7-bit `57 4f 4d`), SST 15 B, LP
`040801ff`, HPPLMN=1, ACC=0001, LOCI TMSI `441be345`, AD `00ffff02`,
Phase=3, GID1/2 empty, PUCT=0000, PLMNsel FCI 120 B / 5 records of 24 B,
TEL-LND-r1 empty. `tmp/decode_sim_files.py` decodes requests/responses
(ICCID/IMSI/SPN/SST/UST/LOCI/AD/PLMN/FCI).
Cause of missing 36 responses: `uim_probe()` sent all 55 QMI requests
back-to-back with `IOSleep()` between the first three, so `glink_poll()`
could not process RX packets or recycle GLINK RX intents with RX_DONE;
telemetry showed 90 RESUME_TX events and only txns 1..18 + 33 answered.

Added `xnu/patches/1010-ginkgo-sim-uim-flow.patch` (commit `4096767`):
`uim_probe()` is now a state machine driven from `radio_poll()` once per ms
with at most one outstanding UIM transaction. `uim_rx()` clears
`uim_waiting` on `uim_last_txn`; delays: 250/800/250 ms around Power On,
8 ms between file reads, 800 ms timeout per transaction. All 55 steps
(status, power-on, status, 52 file probes) are in one table. Verified:
applies byte-for-byte on `tmp/verify1010/xnu`, compiles 0/1. CI watcher
`tmp/retry_ci_1010.sh` (`tmp/ci1010-retry.log`), attempt 1 run
`51966755522` pending.
1009 CI success on attempt 1: run `51966755522` (head `4096767`),
kernel `xnu/out-1010/kernel.development.sweet` sha256
`0ab2c92cda8b50ed94c127aec6a47a1a6f91429ff598c7dfa002d4e7791775d8`
(strings include `uim: timeout txn %u, continuing`). Built verified temp
image `shim/out/ginkgo-v0gz-modem4-audio38.img` sha256
`47da093c8d86510e98eed04f7eef7354c8f2a756e9697c57317b876b84a46ac4`
with `tmp/build_1010audio.py`. Next: ask user confirmation for temporary
`fastboot boot` with SIM, then pull `logarea48` with Windows-native
`adb.exe` and decode with `tmp/decode_sim_files.py`.


**1010 boot (2026-12-26): 55/55 UIM responses, 30 files OK.** User asked us
to run `fastboot boot` from fastboot directly (Windows platform-tools
`fastboot.exe`, `1803370c fastboot`) with SIM; `audio38` booted OKAY in
0.358 s. User returned to OrangeFox; `tmp/logarea48.bin` pulled via
Windows-native `adb.exe` -> `tmp/uim11-log.txt` (flush #11, 282935 bytes).
One-outstanding-transaction state machine works: all 55 requests got
responses (no timeouts), 30 SW=9000:
- DF GSM: ICCID `89560900000784614701`, IMSI `730090078461470`, SPN "WOM",
  LP `040801ff`, HPPLMN=1, SST 15 B, GID1/2 empty, PUCT=0000, BCCH empty,
  ACC=0001, LOCI TMSI `441be345` LAI `37f0900020`, AD `00ffff02`, Phase=3.
- DF TELECOM: MSISDN record alpha "MSISDN", number field empty (no MSISDN
  provisioned); SMSP record alpha "SMSC", param_ind `f1`, SMSC number
  `+56964100020` (BCD `91 65 69 14 00 20 f0`); ADN/FDN/LND record 1 empty;
  SMSS `28ff`; FCI: MSISDN 60 B desc 4221, SMSP 80 B, ADN 6000 B, FDN 380 B,
  LND 380 B desc 4621.
Errors (25): `GSM-PLMNsel`/`GSM-FPLMN` FCI desc `4121` = transparent, so
Read Record (0x0021) returned error 3; `GSM-ECC` absent; ADF USIM via path
`00 3F FF 7F` on session 6 (CARD_SLOT_1) returned error 3; AID probes on
session 6 returned error `0x30` (48, AID not valid for CARD_SLOT session).

Added `xnu/patches/1011-ginkgo-sim-aid-session.patch` (commit `0d26185`,
verified byte-for-byte on `tmp/verify1011/xnu`, compiles 0/1): PLMNsel and
FPLMN switched to Read Transparent (0x0020); new Change Provisioning
Session (0x0038) with full 16-byte USIM/ISIM AIDs from Card Status
(TLV 0x01 `{sess_type=0, activate=1}`, TLV 0x10 `{slot=2, aid_len, aid}`)
followed by 11 USIM + 7 ISIM probes on session 0 (PRIMARY_GW_PROVISIONING)
and 3 non-provisioning session 4 fallbacks. CI watcher
`tmp/retry_ci_1011.sh` (`tmp/ci1011-retry.log`) running.
1011 CI success on attempt 1: run `51969984400` (head `0d26185`),
kernel `xnu/out-1011/kernel.development.sweet` sha256
`502f73a16605ddf82c437ff975671ca1d70273ebfc2e943a6cd70244188c1df4`
(strings include `ACT-PROV-USIM`, `USIM-IMSI`, `ISIM-IMPI`, `GSM-PLMNsel`).
Built verified temp image `shim/out/ginkgo-v0gz-modem4-audio39.img` sha256
`9a23ed0bd178b87a38a804f577bd4662bc329ef8ba2ee2c3ffc28e1ad7e7745b`
with `tmp/build_1011audio.py`. Next: ask confirmation for temporary boot
with SIM, pull `logarea49`, decode with `tmp/decode_sim_files.py`.


**1011 boot (2026-12-26): 52/52 responses, 30 OK; PLMNsel/FPLMN decoded,
AID provisioning still blocked.** User confirmed boot; phone was already in
fastboot, `audio39` booted OKAY 0.360 s. User returned to OrangeFox;
`tmp/logarea49.bin` -> `tmp/uim12-log.txt` (flush #15, 293727 bytes).
- GSM-PLMNsel (0x0020, 120 B) decoded 36 PLMNs (730/0, 722/3, 716/1,
  334/0, 724/0, 310/4, 748/0, 748/1, ...); GSM-FPLMN (12 B) 4 entries
  (730/0, 730/0, 730/2, 730/2). Confirms transparent reads fix.
- `0x0038` Change Provisioning Session with slot=2 returned error 1
  (`QMI_ERR_NO_EFFECT`), so all session-0 AID reads returned error 3 and
  non-provisioning session 4 with AID returned error 0x30 (48).
Added `xnu/patches/1012-ginkgo-sim-apdu-probe.patch`: retries `0x0038`
with slot=1/session=4, session 0 + AID with explicit ADF path (3F00/7FFF
and 7FFF), Open Logical Channel (0x0042) with full 16 B AID, and raw
Send APDU (0x003B) SELECT AID / SELECT EF / READ BINARY on basic channel
for slots 1 and 2, with exact IDL TLVs (including 1-byte TLV lengths and
channel ID TLV 0x10, which 1005-1007 omitted). Signature
`uim: request txn N msg MMMM NAME slot S aid A ch C file FFFF (N B)`.
Found the 1011/1012 `Change Provisioning Session` (0x0038) bug from
`QMIEnum.h`: QMI error 1 is `MALFORMED_MSG` (3 is `INTERNAL`, 48 is
`INVALID_ARG`). IDL TLV 0x10 `{slot u8, AID array (u8 size prefix + AID)}`
has value length `2 + aid_len`, but 1011/1012 declared `1 + aid_len`; also
physical slot is 0 (Power On slot 0), not 2. Cancelled 1012 CI run
`51977904272`; added `xnu/patches/1013-ginkgo-sim-provisioning-fix.patch`
(commit `cdb28c3`, compiled 0/1, verified on `tmp/verify1013/xnu`) with the
TLV length fixed, slot 0, 19 USIM/ISIM EF probes on session 0 after
activation, and slot-0 logical-channel/APDU fallbacks. CI watcher
automatically launched attempt 2 run `51978728797` on head `cdb28c3`
(`tmp/ci1012-retry.log`).
1013 CI success on attempt 5: run `51984346667` (head `bf45d73`),
kernel `xnu/out-1013/kernel.development.sweet` sha256
`f6a2ce47dc0711e3ded5c3cf6ffdca1ba3392da1faee160dffeb2d08ec026240`
(strings include `ACT-PROV-USIM-slot0`, `APDU-RD-IMSI-slot0`).
Built verified temp image `shim/out/ginkgo-v0gz-modem4-audio40.img` sha256
`270754839fe1bf340b6e9edec5cecc232b7c56a82298166d3c7d00ecf407beff`
with `tmp/build_1013audio.py`. Next: ask confirmation for temporary boot
with SIM, pull `logarea50`, decode with `tmp/decode_sim_files.py`.


**1013 boot (2026-12-27): ADF USIM unlocked! 45/68 OK, 68/68 responses.**
User confirmed boot; phone was in fastboot, `audio40` OKAY 0.363 s. User
returned to OrangeFox; `tmp/logarea50.bin` -> `tmp/uim13-log.txt` (flush #15,
297002 bytes). Key finding: `0x0038` with **slot=1** (not 0), sess 0,
activate 1, 16-byte USIM AID and the corrected `2 + aid_len` TLV succeeded
(txn 31 OK); slot=0 gave `QMI_ERR_INVALID_ARG` (48). Once session 0 is bound
to USIM, reading with sess 0 + AID + path 3F00/7FFF works:
- USIM-LI `65737074656e` ("espten"), USIM-IMSI `730090078461470`,
  USIM-UST `1fca147ca3f6010000021000`,
  USIM-OPLMNwAcT 395 B (27 PLMNs, starting 730/03, 730/02, 722/340),
  USIM-HPLMNwAcT `37f0904000 37f0908000` (730/09 ACT 4000/8000),
  USIM-PSLOCI PTMSI `f6be3ff8`, RAI 730/09 LAC 7679 RAC 11,
  USIM-LOCI TMSI `441be345` LAI 730/09 LAC 0020, USIM-AD `00ffff02`,
  USIM-EPSLOCI GUTI `0bf6ffffffffffffffffffff`, TAI 730/09 TAC fffe,
  USIM-ECC FCI 60 B desc 4221, r1 `31f3...` = 133 "Policia".
- ISIM activation with slot=0 failed (48), so 6F02/6F03/6F04 returned
  `SW=6a82` (SIM_FILE_NOT_FOUND, QMI 80) on the still-USIM-bound session;
  `0x0042 OPEN-LC-USIM-s1` (slot 1) succeeded, raw APDUs failed.
QMI errors decoded from `tmp/QMIEnum.h`: 1 MALFORMED_MSG, 3 INTERNAL,
16 NOT_PROVISIONED, 48 INVALID_ARG, 80 SIM_FILE_NOT_FOUND, 82 ACCESS_DENIED.
Fixed `plmn()` MNC digit order in `tmp/decode_sim_files.py` plus PSLOCI/EPSLOCI/
ECC/UST decoding. Added `xnu/patches/1014-ginkgo-sim-maximal-sweep.patch`
(commit `34e1dd4`, verified on `tmp/verify1014/xnu`): drops failing probes,
adds DF TELECOM (MSISDN/SMSP r2, ADN r2..5, FDN/LND r2..3, SMS, EXT1/2),
DF GSM (CNL, ARR), full ADF USIM (12 transparent + ECC r1..4 + CNL + PCSCF)
and ADF ISIM (IMPI, DOMAIN, IST, IMPU) with slot=1 provisioning. CI watcher
`tmp/retry_ci_1014.sh` (`tmp/ci1014-retry.log`) running.
1014 CI success on attempt 3: run `52125134070` (head `0ac2b04`),
kernel `xnu/out-1014/kernel.development.sweet` sha256
`aa78983660d6222a9cdeb33798a762d87d8575398866c6375f02a618af4e0158`.
Built verified temp image `shim/out/ginkgo-v0gz-modem4-audio41.img` sha256
`786ce28e47d21f36599e4853b5aa5435600fcc4795905d86fc38b96ab4c65156`
with `tmp/build_1014audio.py`. Next: ask confirmation for temporary boot
with SIM, pull `logarea51`, decode with `tmp/decode_sim_files.py`.


**1014 boot (2026-12-27): 63/80 OK, 80/80 responses.** User confirmed boot;
`audio41` OKAY 0.355 s (re-extracted `fastboot.exe` from platform-tools.zip
after temp cleanup). `tmp/logarea51.bin` -> `tmp/uim14-log.txt` (flush #22,
324923 bytes). Newly read:
- DF TELECOM: MSISDN r2 empty, SMSP r2 empty, ADN r2..5 empty, FDN/LND r2..3
  empty, EF.SMS (6F3C) FCI 2640 B desc 4221 / r1 176 B status 00 (empty),
  EF.EXT1 (6F4A) FCI 130 B / r1 13 B, EF.EXT2 (6F4B) FCI 65 B / r1 13 B.
- DF GSM: EF.CNL (6F32) FCI 24 B desc **4121** = transparent (Read Record
  returned INTERNAL 3).
- ADF USIM: SPN "WOM", UST bits `1fca147ca3f6010000021000`, ECC 3 records:
  r1 133 "Policia", r2 131 "Ambulancia", r3 132 "Bomberos" (r4 SW=6a83).
  USIM-ARR ACCESS_DENIED (82), PLMNwAcT/CNL NOT_PROVISIONED (16), PCSCF
  SW=6a82. Rebinding session 0 from USIM to ISIM with `0x0038` returned
  INTERNAL (3), so ISIM files stayed 6a82.
Fixed EPSLOCI TAI decoding in `tmp/decode_sim_files.py` and added CNL/SMS/
ECC-rN decoders. Added `xnu/patches/1015-ginkgo-sim-cnl-isim.patch`
(commit `a5bb18d`, compiled 0/1, verified on `tmp/verify1015/xnu`):
GSM-CNL uses Read Transparent; tries ISIM activation after deactivating
session 0, on SECONDARY_GW_PROVISIONING (sess 2) and logical channel (8);
sweeps ADN r6..10 and EXT3..9. CI watcher `tmp/retry_ci_1015.sh`
(`tmp/ci1015-retry.log`) running.
1015 CI success on attempt 1: run `52127787349` (head `a5bb18d`),
kernel `xnu/out-1015/kernel.development.sweet` sha256
`c61df85142ac3aef0d92d7a42533d7930b849e18c614373ddac0ac868cd6a7e9`.
Built verified temp image `shim/out/ginkgo-v0gz-modem4-audio42.img` sha256
`a13941b944284767de5454c7f2514ec57f4bf128855f639124272ccef79b53ce`
with `tmp/build_1015audio.py`. Next: ask confirmation for temporary boot
with SIM, pull `logarea52`, decode with `tmp/decode_sim_files.py`.


**1015 boot (2026-12-27): 79/102 OK, 102/102 responses.** User confirmed boot;
`audio42` OKAY 0.351 s. `tmp/logarea52.bin` -> `tmp/uim15-log.txt` (flush #24,
330435 bytes). Newly read: ADN r6..10 empty, SMS r2..3 empty, EXT3..6 FCI +
r1 (EXT7..9 SW=6a82), GSM-CNL 24 B transparent all FF (empty carrier
whitelist). Card Status confirms both USIM (type 2) and ISIM (type 5) apps
READY with 16-byte AIDs; `0x0042 OPEN-LC-ISIM` (slot 1) returned
**Channel ID 2, SW 9000**, but `0x0038` activation of ISIM AID on session
0 or 2 returned QMI_ERR_INTERNAL (3) even after DEACT-PROV-USIM, so ISIM
files stayed unreachable via provisioning sessions (sess 8 = INVALID_ARG 48).
Fixed `parse_fci()` in `tmp/decode_sim_files.py`: TLV `0x82` = `[42/46, 21,
rec_size_hi, rec_size_lo, num_records]`, `0x8a 01 05` is constant and NOT
the record count (e.g. ADN 200 rec x 30 B, SMS 15 rec x 176 B, ECC 5 x 20).
Also fixed APDU response TLV 0x10 (u16 len + data/SW) parsing.
Added `xnu/patches/1016-ginkgo-sim-isim-apdu.patch` (commit `8d8b9b5`,
compiled 0/1, verified on `tmp/verify1016/xnu`): uses `0x003B Send APDU`
on logical channel 2 (SELECT EF by FID + READ BINARY `00 B0` + READ RECORD
`00 B2`) to read ADF ISIM 6F02/6F03/6F04/6F07/6F06, and probes extra
DF GSM / ADF USIM EFs plus DF TELECOM EF.SDN. CI watcher
`tmp/retry_ci_1016.sh` (`tmp/ci1016-retry.log`) running.

**GPU/userland integration from MomenMM/ios-ginkgo (2026-12-27).** User
approved bringing all GPU work: fork `ginkgo` head `bcd6ad4` (fork of
`ecbea38`) cherry-picked onto our `ginkgo` as commits `4a4e133`
(userland Mesa/EAGL build CI), `7bc0d5b`, `0c899d0` (Mesa patch/drm path
fixes), `1ea3858` (EAGL timing hooks), `60a9063` (GPU SMC convention +
exec-inject diagnostics), then `0273256` renumbered the two kernel patches
to `xnu/patches/1017-ginkgo-gpu-scm-probe-convention.patch` (SMC64/SMC32
probe + skip cold-boot PIL_SHUTDOWN in `TopazAdreno.cpp`) and
`xnu/patches/1018-ginkgo-exec-inject-diagnostics.patch` (`kern_exec.c`).
Both verified clean on `tmp/verify1017/xnu` and local compile 0/2 failed
(`tmp/cc1017`). Userland CI run `52135800324` on head `0273256`:
**success** (Mesa OSMesa + injection libraries). 1016-only xnu run
`52133922980` was cancelled by GitHub after 15m queue ("job was not
acquired by Runner of type hosted" - macOS arm64 capacity), so a combined
xnu CI retry for head `0273256` (1016+1017+1018) is running via
`tmp/retry_ci_1017.sh` / `tmp/ci1017-retry.log`. Next: once green, build
temp image `ginkgo-v0gz-modem4-audio43.img` with `tmp/build_1016audio.py`,
confirm boot with user, then decode `tmp/logarea53.bin`.

**Resumed 2026-12-28.** The queued attempt 2 run `52138216713` also failed
after 15m4s with the same macOS arm64 runner capacity annotation ("The job
was not acquired by Runner of type hosted even after multiple attempts");
code was never built. Relaunched `bash tmp/retry_ci_1017.sh 10` (background
shell `sh_2bdc1f9f3001VLa7Wz8ZOyU8Fx`), attempt 1 = run `52350731268`
(queued at 17:45:41Z, head `92b2a10`, 1016+1017+1018). Device unchanged in
OrangeFox recovery. Next: wait for a green xnu run, then `gh run download
<id> --repo vizPilot/ios-ginkgo -n xnu-kernel -D xnu/out-1016` and
`python3 tmp/build_1016audio.py` to produce `audio43`.

**1016+1017+1018 xnu CI green (2026-12-28).** After 2 more runner-capacity
failures (`52350731268`, `52353370652`), attempt 3 **run `52356125623`
succeeded** on head `303aa8a` (1016 SIM APDU + 1017 GPU SMC + 1018 exec
diagnostics). `xnu-kernel` artifact downloaded to `xnu/out-1016/`:
`kernel.development.sweet` sha256
`7f958db871e8bc5abd63d4c055e04b4f5de876972d5edb5d9ec3483bd7178116`
(verified strings: `ISIM-RD-IMPI`, `OPEN-LC-ISIM`, `scm probe`,
`topaz: inject parse`). `python3 tmp/build_1016audio.py` produced
`shim/out/ginkgo-v0gz-modem4-audio43.img` (6553600 B, sha256
`09c8b762372ba070c3b5a7b60d27c182defa582aac520c3633c1cae42d498a8f`,
VERIFY_OK, same cmdline as audio42). Awaiting user confirmation before
temporary `fastboot boot`; device still in OrangeFox, permanent boot
untouched (`audio27`).

**1016+1017+1018 audio43 temporary boot (2026-12-28).** User confirmed;
`fastboot.exe boot D:\ginkgo-ios\shim\out\ginkgo-v0gz-modem4-audio43.img`
-> OKAY 0.193 s (total 0.499 s). Platform-tools had been cleaned from
Temp, so re-downloaded `platform-tools-latest-windows.zip` (8188601 B) and
re-extracted `fastboot.exe` 37.0.3 / `adb.exe` into
`C:\Users\vicen\AppData\Local\Temp\opencode\pt\platform-tools`.
Device is now booting iOS (no adb/fastboot enumeration); awaiting the user
returning it to OrangeFox/fastboot to pull `tmp/logarea53.bin` (dd
skip=52236993 count=8193 from `userdata`).

**1016 boot decode (2026-12-28): 93/127 OK, 127/127 responses.** User
returned to OrangeFox; `tmp/logarea53.bin` (4194914 B) -> `tmp/uim16-log.txt`
(flush #30, 357966 B) -> `tmp/uim16-decoded.txt`. New files read:
TEL-SDN (6F49, 14 x 48 B) r1 `"Ambulancias"`/131; GSM-Kc `04a14929d46c614c00`,
GSM-ACM `000000`, GSM-CBMI `0397039911041112ff...`; USIM-OPLMNwAcT 395 B
(79 entries, 27 PLMNs starting 730/03, 730/02, 722/340, 716/17, 724/02...),
USIM-HPLMNwAcT (730/09 x2), USIM-PSLOCI/LOCI/AD `00ffff02`/EPSLOCI,
USIM-ACC `0001`, USIM-HPPLMN `01`, USIM-FPLMN (4 PLMNs). Not present:
GSM-CBMID/ARR (INTERNAL 3), USIM-GID1/GID2/PUCT/CNL/PLMNwAcT
(NOT_PROVISIONED 16), USIM-BCCH/PCSCF (6a82, wrong path; GSM copies exist).
`OPEN-LC-ISIM` OK again (TLV 0x10 = ch 02, TLV 0x11 = 9000), but all 15
`0x003B Send APDU` calls returned `QMI_ERR_INVALID_ARG` (48) immediately:
bug in 1016 - `p->path_len` was used as channel id (0 for SELECT rows, 1
for `{2}` rows), whereas the opened logical channel is **2**, so the exact
APDU channel id was never sent. 1017/1018: `topaz: inject parse=0 conf=''`,
`topaz: backboardd starts without DYLD_INSERT_LIBRARIES` (no `topaz_inject`
boot arg in our cmdline); no `TopazGPU` lines in this ring (GPU init not
reached / logged before ring window).

Added `xnu/patches/1019-ginkgo-sim-apdu-channel2.patch` (commit `f985566`,
compiled 0/1, verified on `tmp/verify1019/xnu`): `0x003B` takes Channel ID
from `p->path[0]` (log too), all ISIM steps use `{0x02}` = channel 2, and
four SELECT EF framing variants on 6F02 (ch=2, ch=2 + procedure bytes
TLV 0x11=0, no Channel ID TLV, ch=1) diagnose any remaining INVALID_ARG(48).
CI watcher `tmp/retry_ci_1019.sh` / `tmp/ci1019-retry.log`, attempt 1 =
run `52361951793`. Next: once green -> `xnu/out-1019`, `tmp/build_1019audio.py`
(`ginkgo-v0gz-modem4-audio44.img`), confirm boot with user, decode
`tmp/logarea54.bin`.

**1019 CI green (2026-12-28): run `52361951793`** on head `67ca45b`;
`xnu-kernel` -> `xnu/out-1019/` (`kernel.development.sweet` sha256
`958bf78200c31e2675e962a466a33250366f44c07ea24c777d82560f5f935cfe`);
`tmp/build_1019audio.py` -> `shim/out/ginkgo-v0gz-modem4-audio44.img`
(6553600 B, sha256 `693f9b1870f4dbd45692e8e3f9495f8611d4b15995226c85f18f74539ead846e`,
VERIFY_OK). Awaiting user confirmation for temporary `fastboot boot`.

**1019 audio44 temporary boot (2026-12-28).** User confirmed;
`fastboot.exe boot D:\ginkgo-ios\shim\out\ginkgo-v0gz-modem4-audio44.img`
-> OKAY 0.193 s (total 0.359 s). Awaiting user returning to OrangeFox to
pull `tmp/logarea54.bin` (dd skip=52236993 count=8193 from `userdata`).

**1019 boot decode (2026-12-28): 93/131 OK, 131/131 responses.** User
returned to OrangeFox; `tmp/logarea54.bin` (4194914 B) -> `tmp/uim17-log.txt`
(flush #26, 375792 B) -> `tmp/uim17-decoded.txt`. Channel ID TLV 0x10 = 2
is now accepted: `SELECT EF 00 A4 02 00 02 <fid>` on ch 2 returned
**SW=6B00** (wrong P1/P2) and READ BINARY / READ RECORD returned **SW=6986**
(no EF selected), while ch=1 gave `INVALID_ARG(48)` and procedure-bytes /
no-channel variants gave `ACCESS_DENIED(82)`. Root cause: ISO 7816-4 encodes
the logical channel in the low nibble of the APDU **CLA** byte (CLA=0x02),
which 1019 left at 0x00. Added `xnu/patches/1020-ginkgo-sim-apdu-cla-channel.patch`
(CLA = path[0], SELECT EF P2 = rec_no for FCI/no-FCI variants), compiling
locally in `tmp/cc1020`.

`1020-ginkgo-sim-apdu-cla-channel.patch` (commit `0f9cf0d`, compiled 0/1,
verified on `tmp/verify1020/xnu`). CI watcher `tmp/retry_ci_1020.sh` /
`tmp/ci1020-retry.log`, attempt 1 = run `52365661001`. Next: once green ->
`xnu/out-1020`, `tmp/build_1020audio.py` (`ginkgo-v0gz-modem4-audio45.img`),
confirm boot, decode `tmp/logarea55.bin`.

**Paused 2026-12-28 (user went out).** Tracked tree clean at `1b6b69c`
(pushed to `mine ginkgo`). Device in OrangeFox recovery; permanent boot
still `audio27`, untouched. Background CI watcher `tmp/retry_ci_1020.sh`
(shell `sh_2be0fd3bf001jv4GH6FsYZikmy`) still running: attempt 1 run
`52365661001` (head `1b6b69c`, 1020 CLA patch) was queued at 19:10:39Z.
On resume: check `tmp/ci1020-retry.log` / `gh run view 52365661001`; if
green, `gh run download 52365661001 --repo vizPilot/ios-ginkgo -n xnu-kernel
-D xnu/out-1020` and `python3 tmp/build_1020audio.py` ->
`shim/out/ginkgo-v0gz-modem4-audio45.img`; ask user to confirm temporary
`fastboot boot`; pull `tmp/logarea55.bin` with Windows `adb.exe` (dd
skip=52236993 count=8193 from `userdata`), decode with `tools/sweet-log.py`
+ `tmp/decode_sim_files.py`.

**1020 CI green (2026-12-28): run `52371015769`** on head `72432b0`
(after 2 macOS runner-capacity failures `52365661001`, `52368351647`).
`xnu-kernel` -> `xnu/out-1020/` (`kernel.development.sweet` sha256
`bc424cc3cc61865d01cf5ff43b7ca929b2a6a400f2e73736a0f54e7c4bb0e720`);
`tmp/build_1020audio.py` -> `shim/out/ginkgo-v0gz-modem4-audio45.img`
(6553600 B, sha256 `31106af2f5400ad63cd906dff0c030861ecb116db63460f256d210bbd0c598a6`,
VERIFY_OK). Built while the user was out; device untouched in OrangeFox,
permanent boot still `audio27`. Awaiting user confirmation before temporary
`fastboot boot` and `tmp/logarea55.bin` decode.

**1020 audio45 temporary boot (2026-12-28).** User confirmed;
`fastboot.exe boot D:\ginkgo-ios\shim\out\ginkgo-v0gz-modem4-audio45.img`
-> OKAY 0.193 s (total 0.359 s). Awaiting user returning to OrangeFox to
pull `tmp/logarea55.bin` (dd skip=52236993 count=8193 from `userdata`).


**1020 boot decode (`audio45`, 2026-12-28): 93 OK, 36 errors, 129/129
responses.** `tmp/logarea55.bin` -> `tmp/uim18-log.txt` (flush #22,
339323 B) -> `tmp/uim18-decoded.txt` (re-decoded with updated
`tmp/decode_sim_files.py` -> `tmp/uim18-decoded-v2.txt`). `OPEN-LC-ISIM`
still opens channel 2 with card `SW=9000`. With APDU CLA=`0x02` AND Channel
ID TLV `0x10`=2, QMI returns Operation Result OK (our `ERR(0,0,SW=...)` is
**card** status, not QMI error), but SELECT EF still returns `SW=6B00`
for both P2=00 and P2=04 (`6F02/6F03/6F04/6F07/6F06`), and all
READ BINARY / READ RECORD return `SW=6986`.

Root cause found from Osmocom `pySim` (`ts_102_221.py`, `commands.py`,
`ts_31_103.py`, verified from raw.githubusercontent.com):
- ETSI TS 102 221 (UICC) `SELECT` by FID uses **P1=0x00**, P2=0x04 (return
  FCP) and a trailing **Le=0x00** byte (`02 A4 00 04 02 <fid> 00`).
  `P1=0x02` (select EF) was GSM 11.11 only and is RFU on UICC -> `6B00`.
- `SW=6986` in TS 102 221 literally means **"Command not allowed (no EF
  selected)"**: because SELECT failed, channel 2 had ADF ISIM selected
  (from `0x0042`) but no EF current -> reads rejected with `6986`.
- ADF ISIM real files per `ts_31_103.py`: IMPI `6F02` (transparent, TLV
  tag `0x80` UTF-8 NAI), DOMAIN `6F03` (transparent, TLV `0x80` domain),
  IMPU `6F04` (**linear fixed**, records, TLV `0x80` `sip:`/`tel:` URI),
  IST `6F07` (transparent service table), AD `6FAD` (transparent), ARR
  `6F06` (linear fixed), **P-CSCF is `6F09`** (linear fixed, TLV `0x80`
  type u8 0=FQDN/1=IPv4/2=IPv6 + address; `6FD7` in ISIM is GBANL, whereas
  `6FD7` was USIM PCSCF). pySim `read_record` uses `02 B2 <rec> 04 <len>`,
  `read_binary` uses `02 B0 <off16> <len>`; Le larger than remaining data
  returns file data plus `SW=6282` (end of file/record before Le bytes).
- Additional independent path: QMI UIM Session Type **`8` =
  `LOGICAL_CHANNEL_SLOT_1` (`LCS1`)** (confirmed in libqmi
  `qmi-enums-uim.h` and oFono `drivers/qmimodem/uim.h` `QMI_UIM_SESSION_TYPE_LCS1
  = 0x08`) lets `0x0020`/`0x0021`/`0x0024` read directly over the opened
  logical channel; Session TLV `0x01` is `{sess_type u8, aid_len u8,
  aid[]}` where LCS1 can carry the logical channel id in `aid` (to probe:
  `{8,1,2}`, `{8,0}`, `{8,16,ISIM_AID}`). Also `0x0042` FCI input TLV `0x11`
  = 2 (`QMI_UIM_FILE_CONTROL_INFORMATION_FCI`) requests Select Response
  TLV `0x12` (ADF ISIM FCP).
- Reference check: `lpac` (`driver/apdu/qmi_common.c`) also opens via
  `0x0042` (slot+AID) and sends `0x003B` with slot TLV `0x01`, APDU TLV
  `0x02`, Channel ID TLV `0x10` (no procedure bytes TLV).

**1021 in progress:** `xnu/patches/1021-ginkgo-sim-isim-ts102221-select.patch`
(applied + verified identical on `tmp/verify1021/xnu`, source in
`tmp/work1021`, 151 total steps = 111 base + 40 ISIM/LCS1 steps):
`OPEN-LC-ISIM-FCI` (TLV `0x11`=2) -> SELECT ADF ISIM by AID (16B & 7B) ->
per-file TS 102 221 SELECT (`P1=00`, `P2=04` FCP + Le=00, plus P2=00
fallback) immediately followed by its READ in channel 2 -> Session Type 8
reads via `0x0024`/`0x0020`/`0x0021` (path_len=0). Decoder updated to
parse FCP, `TLV80` strings, P-CSCF IPv4/IPv6/FQDN, IST services and accept
`SW=6282` data reads (regression-tested on `uim18-log.txt`: same
93/36). CI script `tmp/retry_ci_1021.sh`, image script
`tmp/build_1021audio.py` (`TAG=modem4-audio46`, kernel `xnu/out-1021/`).

1021 status update: compiled locally **0 of 1 files failed**
(`tmp/cc1021`), `git apply` verified byte-identical on `tmp/verify1021`.
Committed patch `17cf326` + notes `cbf2ee8` and pushed to `mine ginkgo`
(branch head `17cf326`, tracked tree clean). CI watcher running in
background via `wsl.exe -e bash /mnt/d/ginkgo-ios/tmp/retry_ci_1021.sh 12`
(shell `sh_2beedd519001LU8U6tPAxvdjJi`, log `tmp/ci1021-retry.log`).
Device still untouched in OrangeFox recovery; permanent boot `audio27`.
Next when CI green: `gh run download <run> --repo vizPilot/ios-ginkgo -n
xnu-kernel -D xnu/out-1021`, `python3 tmp/build_1021audio.py` ->
`shim/out/ginkgo-v0gz-modem4-audio46.img`, ask user confirmation before
temporary `fastboot boot` (remind 1-3 min then back to OrangeFox), pull
`tmp/logarea56.bin`, `tools/sweet-log.py tmp/logarea56.bin tmp/uim19-log.txt
512`, `tmp/decode_sim_files.py tmp/uim19-log.txt > tmp/uim19-decoded.txt`.

**1021 CI green:** run `52406166575` (conclusion success). Kernel downloaded to `xnu/out-1021/` (`kernel.development.sweet` sha256 `8a43e60435361b52b6d4f0b543e77c4e84cce244bfb47b4d20f462d977721b41`); `tmp/build_1021audio.py` built `shim/out/ginkgo-v0gz-modem4-audio46.img` (sha256 `c8d148dd1631371f1983a043df3794a990c3cc6e707fd6449c98d6140cb32366`, VERIFY_OK). Device still in OrangeFox, permanent boot `audio27` untouched; awaiting user confirmation for temporary boot.

**1021 audio46 temporary boot (2026-12-28).** User confirmed; fastboot boot ginkgo-v0gz-modem4-audio46.img -> OKAY 0.193 s (total 0.386 s). Reminded user 1-3 min then back to OrangeFox; next pull tmp/logarea56.bin (dd skip=52236993 count=8193) and decode -> tmp/uim19-log.txt / tmp/uim19-decoded.txt.


**1021 boot decode (`audio46`, 2026-12-28): 100 OK, 51 errors, 151/151
responses.** `tmp/logarea56.bin` (4194914 B) -> `tmp/uim19-log.txt` (flush
#23, 367874 B) -> `tmp/uim19-decoded.txt` (re-decoded with updated decoder).
Observations:
- `OPEN-LC-ISIM-FCI` opened channel 2 (`ch=2`, SW=9000) and returned ADF ISIM
  FCP in TLV `0x12` (u8 length prefix `0x2b`=43, then `62 29 82 02 78 21 84 10
  <ISIM AID> 8a 01 05 8b ... c6 ...`, SW TLV `0x11`=9000, channel TLV `0x10`=2).
- **TS 102 221 SELECT by FID (`P1=0x00`, `P2=0x04` FCP + Le=00) SUCCEEDED for
  every file**: `SW=61xx` (command executed OK, FCP bytes pending):
  `6119` (25 B FCP) for IMPI `6F02`, DOMAIN `6F03`, IST `6F07`, AD `6FAD`
  (also `SELP0` with P2=00 gave `6119`); `611c` (28 B) for IMPU `6F04` and
  ARR `6F06`; `611b` (27 B) for P-CSCF `6F09`; `612b` (43 B) for SELECT ADF by
  AID (both 16 B and 7 B AID gave `612b`).
- READ RECORD (`02 B2 <rec> 04 FF`) on channel 2 returned **SW=9000 with
  full records**: IMPU r1..r4 = 60 B (`rec_size=60`), P-CSCF r1..r2 = 200 B
  (`rec_size=200`), all `80 00` + `FF` padding (**empty TLV80: unprovisioned
  on this WOM SIM** — IMS public identities / P-CSCF not stored in ISIM).
  ARR `6F06` r1 = 80 B (`rec_size=80`, SW=9000) with real access-rule TLVs
  (`80 01 1a a4 06 83 01 0a 95 01 08 80 01 01 90 00 84 01 d4 a4 06 ...`).
- READ BINARY (`02 B0 00 00 FF`) failed with **SW=6700 (wrong length)** on
  IMPI/DOMAIN/IST/AD because Le=255 exceeded file size and SELECT's FCP was
  left pending (`61xx`) instead of retrieving it via GET RESPONSE.
- Session Type 8 (LCS1) QMI `0x0020`/`0x0021`/`0x0024` all failed with
  `INVALID_ARG(48)` because `path_len=0` (empty File Path TLV) is rejected.
- Real QMI UIM TLV layout confirmed from raw bytes: header `d[0]` type=2,
  `d[1..2]` txn LE, `d[3..4]` msg LE, `d[5..6]` tlv_len LE; Result TLV is
  **tag `0x02`** (len 4); `0x003B` APDU response TLV `0x10` = u16 LE len +
  data+SW; `0x0042` Select Response TLV `0x12` = u8 len + FCP, SW TLV `0x11`,
  channel TLV `0x10` (u8). Session types (libqmi `qmi-enums-uim.h`): 0=PRIMARY_GW_PROV,
  4=NONPROV_SLOT_1, 6=CARD_SLOT_1, 8=LOGICAL_CHANNEL_SLOT_1. FCP tags (pySim
  `ts_102_221.py`): `0x80`=File Size (u16 BE), `0x81`=Total File Size,
  `0x82`=File Descriptor (`v[0]` byte0 low 3 bits structure 1=transparent
  2=linear-fixed, `v[1]`=0x21, `v[2..3]`=rec_len BE, `v[4]`=num_rec),
  `0x83`=File Identifier (FID). Additional ADF ISIM FIDs from pySim
  `ts_31_103.py` / `ts_31_103_shared.py` / `ts_31_102.py`: IMSDCI `6F0B`,
  FromPreferred `6FF7` (trans), IMSConfigData `6FF8` (BER-TLV transparent),
  XCAPConfigData `6FFC` (BER-TLV transparent), WebRTCURI `6FFA` (lin fixed),
  MuDMiD `6FFE` (BER-TLV transparent), UICCIARI `6FE7` (lin fixed, TLV 0x80
  string), GBANL `6FD7` (lin fixed, service 2), NAFKCA `6FDD` (lin fixed,
  TLV 0x80 BSF FQDN).

**1022 generated & locally compiled 0/1 failed**:
`xnu/patches/1022-ginkgo-sim-isim-get-response-size.patch`, verified
byte-identical via `git apply` on `tmp/verify1022` (`tmp/work1022` source).
243 table steps (111 GSM/USIM prefix + 75 Prong B channel-2 APDUs + 57 Prong A
native QMI). Prong B: `OPEN-LC-ISIM-FCI` then per file SELECT (P1=00 P2=04)
-> GET RESPONSE (`02 C0 00 00 <sw2>` via `p->aid==10`) -> READ with exact Le
from FCP (`uim_note_fcp` in `uim_rx` tracks SW1/SW2, FCP `0x80`/`0x82`/`0x83`,
skips chunk-2 READ BINARY past file size). Prong A (after channel 2 is done):
`ACT-PROV-ISIM` (`0x0038` sess=0, ISIM AID, activate=1, slot=1, 600 ms settle)
then `0x0024`/`0x0020`/`0x0021` with `aid=2` (ISIM AID in Session TLV) across
8 `(sess, path)` combinations (non-empty `path` `3F00`, `3F00 7FFE`, `3F00 7FFF`
with sess 0, 6, 8 and `aid=9` `{8,1,2}`). Decoder updated for `61xx` OK, FCP
summary, BER-TLV summaries, ARR/IST/TLV80 parsing (regression-tested on
`uim19-log.txt`: same 100 OK / 51 errors).

1022 status: pushed in commit 31c1af8 (local compile 0/1 failed). CI watcher running via retry_ci_1022.sh 12 (log tmp/ci1022-retry.log). Next when green: gh run download <run> --repo vizPilot/ios-ginkgo -n xnu-kernel -D xnu/out-1022, python3 tmp/build_1022audio.py (TAG modem4-audio47), ask user confirmation for temporary fastboot boot, remind 1-3 min then OrangeFox, pull tmp/logarea57.bin -> tmp/uim20-log.txt / tmp/uim20-decoded.txt.

Paused 2026-12-28 (user out to park). Tracked tree clean, pushed to mine ginkgo (head see git log; 1022 patch commit 31c1af8, notes 912f1fe). Device untouched in OrangeFox recovery (USB 1803370c), permanent boot audio27. CI watcher shell sh_2bf0ae34f001gV8Ij8Tcmdqhp6 (tmp/retry_ci_1022.sh 12, log tmp/ci1022-retry.log) is running and will notify on completion. When green: download artifact xnu-kernel to xnu/out-1022 (verify SHA256SUMS), run python3 tmp/build_1022audio.py (TAG modem4-audio47 -> shim/out/ginkgo-v0gz-modem4-audio47.img, VERIFY_OK), update NOTES.md and push. DO NOT fastboot boot without explicit user confirmation (user is away; must confirm on return).

**1022 CI green:** run `52419617913` (head `31c1af8` patch; watcher retried 4 failures then success). Kernel downloaded to `xnu/out-1022/` (`kernel.development.sweet` sha256 `3cdf46b80776ab5dfb80c60b6c4851e16217f6eebaf650eaef732db6505e522a`, SHA256SUMS verified); `tmp/build_1022audio.py` built `shim/out/ginkgo-v0gz-modem4-audio47.img` (sha256 `3743a576eb3943f573554e62172dd8155effe033c2c9cb9eb47c1741a28a6536`, VERIFY_OK). Device still in OrangeFox, permanent boot `audio27` untouched. **Do not fastboot boot without explicit user confirmation** (user was out; ask when back).

**1022 audio47 temporary boot (2026-12-29).** User returned and confirmed; fastboot boot ginkgo-v0gz-modem4-audio47.img -> OKAY boot (0.193 s, total 0.547 s) using C:\Users\vicen\AppData\Local\Android\Sdk\platform-tools\fastboot.exe (opencode temp fastboot missing, adb present). Remind user 1-3 min then back to OrangeFox; next pull tmp/logarea57.bin (dd skip=52236993 count=8193) and decode -> tmp/uim20-log.txt / tmp/uim20-decoded.txt.


**1022 boot decode (`audio47`, 2026-12-29): 130 OK, 109 errors, 239/239
responses.** `tmp/logarea57.bin` (4194914 B) -> `tmp/uim20-log.txt` (flush
#28, 392691 B) -> `tmp/uim20-decoded.txt`. Channel-2 APDU path (1022
GET RESPONSE + FCP-sized READ) worked:
- `OPEN-LC-ISIM-FCI` -> ch=2 SW=9000; `SELECT ADF ISIM by AID16` -> `SW=612b`
  then `GET RESPONSE` returned FCP (`DF no-info fd=7821 AID=a0000000871004ff56f00189000001ff LCSI=05`, 43 B, SW=9000).
- `IMPI 6F02` transparent size **60 B** fid=6f02 LCSI=05: READ 60 B `SW=9000`
  = `80 00` + `FF` padding (**empty TLV80, unprovisioned**).
- `DOMAIN 6F03` transparent size **40 B**: READ 40 B `SW=9000` empty TLV80.
- `IST 6F07` transparent size **4 B**: READ `00 00 00 00` (`IST available
  services (0)`) — **no ISIM services enabled**.
- `AD 6FAD` transparent size **3 B**: `00 ff ff` (`OP_MODE=0x00`).
- `IMPU 6F04` linear-fixed rec_len **60**, num_rec **5** (300 B): r1..r5 all
  empty TLV80 (60 B each, SW=9000); r6 -> `6A83` (record not found). **No
  IMS public identities stored.**
- `P-CSCF 6F09` linear-fixed rec_len **200**, num_rec **3** (600 B): r1..r3
  all empty TLV80 (200 B), r4 -> `6A83`. **No P-CSCF addresses stored.**
- `ARR 6F06` linear-fixed rec_len **80**, num_rec **7**: r1 has 27 B rules +
  FF padding, r2/r3 22 B rules — real access-rule data present.
- `NAFKCA 6FDD` linear-fixed rec_len **128**, num_rec **3**: r1..r2 all FF
  (unprovisioned). `GBANL 6FD7` rec_len **250**, num_rec **10**: r1..r2 all FF.
- `UICCIARI 6FE7`, `WEBRTC 6FFA`: SELECT returned `6A82` (file not found),
  but subsequent READ RECORD still returned `9000` with all-FF 128 B records
  (stale EF selection after failed SELECT — note for 1023: only READ after
  SELECT SW=9000/61xx/6282; skip read when SELECT failed).
- `IMSDCI 6F0B`, `FROMPREF 6FF7`, `IMSCFG 6FF8`, `XCAPCFG 6FFC`, `MUDMID 6FFE`:
  SELECT `6A82` (file not found on this ISIM) / GET RESPONSE `6F00` / READ
  `6700` / READ255 `6B00` as expected for absent files.
- Prong A (native QMI, ISIM AID): `ACT-PROV-ISIM` (`0x0038`) -> `ERR(1,3)
  INTERNAL` (modem refuses ISIM AID provisioning session on this card).
  Most `0x0020/0x0021/0x0024` with ISIM AID + non-empty paths returned
  `ERR(1,80,SW=6A82)`. **Anomalous but interesting:** `P0-7FFF` (sess=0,
  ISIM AID, path `3F00 7FFF`) returned IST 9 B
  `087903900087644107` (services bits set incl. 5/10/11/12/13/16 + high bits)
  and AD 4 B `00ffff02`, and P-CSCF r1 33 B opaque — these do **not** match
  channel-2 ISIM reads and likely map to USIM/other DF content via QMI
  routing; treat as untrusted until confirmed by a dedicated path-aware read.

**Conclusion (evidence, not guess):** ADF ISIM is present/selectable on this
WOM Chile SIM (`89560900000784614701`, IMSI `730090078461470`) and its files
are readable over QMI UIM + logical channel 2, but **IMPI/DOMAIN/IMPU/P-CSCF
are unprovisioned (empty TLV80 / FF)** and **IST reports 0 services**. ARR is
provisioned. This means no IMS identities are stored in ISIM on this card
(VoLTE/IMS would need network/USIM-side provisioning, not readable here).

**Permanent boot is now `audio47` (1022), user-approved 2026-12-29.**
Before flashing (read-only `dd` from OrangeFox) confirmed `/dev/block/by-name/boot`
started with `audio27.img` byte-for-byte (`3c73638f...`); full 64 MiB pre-flash
backup saved to `tmp/boot-current-backup.bin` (sha256 `387b1a8c5299fffa7862719da22f38e6d0510c5cd4f4a94f7760fb38b8a3d433`)
and `audio27.img` still in `shim/out/`. Executed `tmp/flash_audio47.ps1`:
`adb reboot bootloader` -> fastboot `1803370c`, `partition-size:boot` = `0x4000000`
(64 MiB), `fastboot flash boot ginkgo-v0gz-modem4-audio47.img` OKAY, then
`fastboot reboot recovery` (returned OKAY but Xiaomi ABL booted `boot`/system
instead — user reported it booted into system and entered OrangeFox manually).
Post-flash read-only `dd` of `boot[:6553600]` in OrangeFox sha256 =
`3743a576eb3943f573554e62172dd8155effe033c2c9cb9eb47c1741a28a6536` = EXACT MATCH
with `shim/out/ginkgo-v0gz-modem4-audio47.img`. Device currently in OrangeFox
(`1803370c recovery`). `userdata` (iOS root), recovery, modem, persist, GPT
untouched. Rollback commands if ever needed (in fastboot):
`fastboot flash boot shim/out/ginkgo-v0gz-modem4-audio27.img` (or `tmp/boot-current-backup.bin`).
Note: `audio47` cmdline is unchanged (no `topaz_inject`), includes 1022 ISIM
sweep + 1017/1018 GPU/exec-inject patches. To enter OrangeFox reliably after
fastboot, `fastboot reboot recovery` is NOT reliable on this ABL — user used
manual button combo.


## Handoff - ISIM EF_ARR `6F06` decoded (2026-12-29, offline analysis of uim20 log)

No device boot, flash, or reboot was performed. Analysis done purely on `tmp/uim20-log.txt` (from
kernel `1022` / `audio47` boot) plus ETSI TS 102 221 V17.0.0 and ETSI TS 102 222 V17.0.0 official PDFs
and pySim `ts_102_221.py` (decoder cross-checked against pySim unit vectors and TS 102 221 Annex G examples).

Artifacts (untracked in `tmp/`): `tmp/decode_arr_6f06.py` (standalone decoder, validates 80 B records and
`FF` padding with 0 leftover bytes), `tmp/arr_6f06_decoded.txt` (full human-readable report).

### Verified facts (observations)
- `EF_ARR 6F06` FCP: size 560 B, `rec_len=80` (`0x50`), `num_rec=7`, `8B` self-ref -> record `1`.
  Only records **1-3** were read in 1022 (`ISIM-RREC-ARR-r1..r3`, all `SW=9000`). Records **4-7 unread**.
  MF `EF_ARR` `2F06` (referenced by ADF ISIM FCP `8B = 2F06 rec 29`) was **never read**.
- ARR `8B` tag in FCP maps each file to `ARR file ID + record number`:
  - Record 1 protects: `ARR 6F06` itself.
  - Record 2 protects: `IMPI 6F02`, `DOMAIN 6F03`, `IMPU 6F04`, `P-CSCF 6F09`, `GBANL 6FD7`.
  - Record 3 protects: `IST 6F07`, `NAFKCA 6FDD`.
  - Record 4 (**unread**) protects: `AD 6FAD`. Records 5-7 have no mapping among FCPs read.
- Record contents (trailing `FF` padding removed) and decoded AM-DO / SC-DO (ETSI TS 102 221 cl. 9.2/9.5):
  - **r1** (`80011AA40683010A95010880010190008401D4A40683010A950108`):
    - `80 01 1A` (ACTIVATE `44` + DEACTIVATE `04` + UPDATE/ERASE `D6`/`DC`) -> **ADM1** (`A4` keyref `0x0A`, `95 01 08` verify).
    - `80 01 01` (READ/BINARY/RECORD/SEARCH) -> **ALWAYS** (`90 00`).
    - `84 01 D4` (**RESIZE FILE** `INS D4`, TS 102 222 cl. 6.10 — NOT `DELETE FILE`, which is `E4`!) -> **ADM1**.
    - Unlisted bits/commands (`WRITE BINARY`/`APPEND RECORD` `0x04`, `TERMINATE EF` `0x20`, `DELETE FILE` `E4`): **NEVER** by default (TS 102 221 cl. 9.2.2).
  - **r2** (`80011AA40683010A950108800101A406830101950108`):
    - `80 01 1A` -> **ADM1**.
    - `80 01 01` -> **PIN1** (keyref `0x01`, verify).
    - `WRITE/APPEND`, `DELETE FILE`, `TERMINATE EF` -> **NEVER** (unlisted).
  - **r3** (`80015AA40683010A950108800101A406830101950108`):
    - `80 01 5A` (`0x5A` = `0x40` DELETE FILE `E4` + `0x1A` activate/deactivate/update) -> **ADM1**.
    - `80 01 01` -> **PIN1** (keyref `0x01`).
    - `WRITE/APPEND`, `TERMINATE EF` -> **NEVER** (unlisted).
- Why reads of `IMPI`/`DOMAIN`/`IMPU`/`P-CSCF`/`GBANL` (r2) and `IST`/`NAFKCA` (r3) returned `SW=9000`
  without any `VERIFY` APDU (observed) — **NOT** because PIN1 was verified:
  - ADF ISIM FCP `C6` = `90 01 40 83 01 01 83 01 81` (observed). Per TS 102 221 cl. 9.5.2 bit `b8` = first
    `83` keyref (`0x01` = PIN1) = `0` -> **PIN1 is DISABLED**; bit `b7` = second `83` keyref (`0x81` = local PIN2)
    = `1` -> local PIN2 enabled.
  - Per TS 102 221 cl. 11.1.11 (`DISABLE PIN`), files protected by a disabled PIN become accessible as if
    `ALWAYS`. So effective READ of all files using r1/r2/r3 is **open without PIN right now**.
- All modifications (`UPDATE`/`ERASE`, `ACTIVATE`/`DEACTIVATE`, `DELETE` where listed, `RESIZE FILE`) require
  **ADM1** (operator admin PIN; unknown value — do NOT brute-force, 3 wrong tries block ADM1). No write APDUs sent.
- Conclusion on ISIM provisioning: `IMPI 6F02`, `DOMAIN 6F03`, `IMPU 6F04`, `P-CSCF 6F09` empty contents are
  **real unprovisioned data** (reads allowed and returned `SW=9000`, not security errors `6982`/`9808`).
  WOM SIM (`89560900000784614701`) has ISIM unprovisioned (IST=`00000000`, 0 ISIM services).

### Unfinished / next optional step (needs explicit user confirmation for boot)
- To read remaining ARR `6F06` records **r4-r7** (r4 governs `AD 6FAD`) and MF ARR `2F06` **record 29**
  (governs ADF ISIM selection itself; `2F06` lives under MF `3F00` on logical channel 2 / `MF` context per
  TS 102 221 cl. 9.2.7), extend the ch-2 APDU sweep table in kernel patch (currently `1022` table only reads
  ARR r1-r3) or do a `fastboot boot` test image with explicit user approval. Current `boot` remains `audio47`.

**1023 ISIM ARR r4-r7 + MF 2F06 r29 sweep committed (2026-12-29).**
Patch `xnu/patches/1023-ginkgo-sim-arr-full-and-mf-2f06.patch` committed as `874d75e` and pushed to `mine` (`vizPilot/ios-ginkgo` branch `ginkgo`). `1022` patch and permanent `boot` `audio47` untouched.
Read-only changes on ch 2 (after 1022 ISIM steps, before Prong A native QMI): read `6F06` r4-r7 right after r3 while 6F06 is selected; probe 6 remaining TS 31.103 EFs (`GBABP 6FD5`, `SMS 6F3C`, `SMSS 6F43`, `SMSR 6F47`, `SMSP 6F42`, `GBAUAPI 6F0A`) with SELECT+GR+1 sample read for `8B` ARR mapping; then MF `3F00` SELECT(+GR) -> `2F06` SELECT+GR+RREC r29 (exact FCP `rec_len` as Le), fallback SELECT by path from MF (`P1=08`, `aid=11`) + GR + RREC r29 if `2F06` not already selected.
Guards: `uim_sel_valid` tracked from SELECT SW (`61xx`/`9000`), cleared on failed SELECT/timeout; `GET RESPONSE` skipped unless last `SW1=0x61`; `READ` skipped when `!uim_sel_valid` or `rec > numrec` or no FCP `reclen`. `READ RECORD` uses FCP `rec_len` as Le.
Verified locally: `git apply` clean + byte-identical on pristine post-1022 `TopazModem.cpp`; local cross-compile (`tmp/xnu-cc-local.py`) `0 of 1 files failed`; `tmp/sim1023.py` state simulation passed 5 scenarios with zero stale reads; `tmp/decode_arr_1023.py` regression on `uim20-log.txt` reproduced r1-r3 identically.
CI pipeline `tmp/ci1023_pipeline.py` running single-watcher build + `audio48` packaging (`tmp/ci1023-pipeline.log`). Device remains untouched in OrangeFox recovery (`1803370c`). Temporary `fastboot boot` requires explicit user confirmation.

**1023 CI green + audio48 built (2026-12-29).** Patch commit `874d75e` (branch head at build `baff020`). CI run `52530391511` conclusion `success` (single pipeline, no competing watchers). Kernel `xnu/out-1023/kernel.development.sweet` sha256 `915eaa1bf95bc0aba9ea941ba9ca69556aeded6f62fed1fffb3521b46719a608` (SHA256SUMS verified + all 6 new 1023 step-name strings verified present in binary). Temporary image `shim/out/ginkgo-v0gz-modem4-audio48.img` sha256 `4629829819a8c66d0db336757e2db74c6e9fabb6bbca0b21a676ff30cdb461b2` (size 6557696, `VERIFY_OK` from build_1023audio.py). Permanent `boot` still `audio47` (untouched). Device still in OrangeFox recovery (`1803370c`). **Waiting for explicit user confirmation before temporary `fastboot boot`** via `tmp/boot_audio48_temp.ps1` (adb reboot bootloader + fastboot boot only, NO flash). After 2-3 min user returns to OrangeFox manually; then `tmp/pull_logarea58.ps1` -> `tmp/logarea58.bin` -> `tmp/uim21-log.txt` -> `tmp/arr_1023_decoded.txt`.

**1023 audio48 temporary boot (2026-12-29).** User confirmed via question dialog; ran `tmp/boot_audio48_temp.ps1`: `adb reboot bootloader` from OrangeFox -> fastboot -> `fastboot boot shim/out/ginkgo-v0gz-modem4-audio48.img` -> `Booting OKAY` (0.194 s, total 4.187 s, exit 0). sha256 verified `4629829819a8c66d0db336757e2db74c6e9fabb6bbca0b21a676ff30cdb461b2` before boot. NO flash performed; permanent `boot` remains `audio47`. Waiting for user to leave 2-3 min then return manually to OrangeFox recovery; then run `tmp/pull_logarea58.ps1` (dd bs=512 skip=52236993 count=8193 from `userdata` -> `tmp/logarea58.bin` -> `tmp/uim21-log.txt` -> `tmp/arr_1023_decoded.txt` via `tmp/decode_arr_1023.py`).

**1023 audio48 temporary boot executed and extracted (2026-12-29) -> 1024 prepared.**
- `audio48` (`shim/out/ginkgo-v0gz-modem4-audio48.img`, sha256 `4629829819a8c66d0db336757e2db74c6e9fabb6bbca0b21a676ff30cdb461b2`) temporary `fastboot boot` OKAY after explicit user confirmation. Device returned manually to OrangeFox recovery (`1803370c`). NO flash; permanent `boot` still `audio47`.
- Log pulled read-only (`tmp/pull_logarea58.ps1`; note `adb exec-out` passes args without shell so `2>/dev/null` had to be removed). `tmp/logarea58.bin` (`SWEETLOG` flush #22, total 382531 B) -> `tmp/uim21-log.txt` -> `tmp/arr_1023_decoded.txt`.
- **Observed in `uim21` (1023)**:
  - All ch-2 SELECTs and GET RESPONSEs worked, including MF `3F00` (SW=61xx, FCP `8B=2f0602`) and MF `2F06` (FCP `reclen=110`, `numrec=34`, `size=3740`, `8B=2f0601`). ADF ISIM FCP `8B=2f061d` and `C6=900140830101830181` (PIN1 keyref `0x01` disabled => PIN1 CRT acts as ALWAYS; keyref `0x81` enabled).
  - 6F06 ARR FCP: `reclen=80`, `numrec=7`, `size=560`, self `8B=6f0601` (r1). File -> ARR record mapping via FCP `8B`: r1=`ARR`; r2=`DOMAIN`, `IMPU`, `PCSCF`, `GBANL` (and `IMPI` per uim20 r2); r3=`IST`, `NAFKCA`; **r4=`AD`**; **r5=`GBABP`, `SMS`, `SMSS`, `SMSR`, `SMSP`**; r6 and r7 have no mapped owner among probed FCPs. `GBAUAPI (6F0A)`, `UICCIARI`, `WEBRTC` SELECT failed `6A82` (absent).
  - Known r1-r3 read rules (from uim20): r1 READ=ALWAYS (update ADM1); r2 READ=PIN1 (disabled -> ALWAYS, update ADM1); r3 READ=PIN1 (disabled -> ALWAYS, update ADM1). Unknown still: r4 (`AD`), r5 (SMS/GBABP group), r6, r7, and MF `2F06` r1/r2/r29.
  - **Bug in 1023 found**: all READ (`aid=5/6`) steps were skipped (`last SELECT failed`) despite SELECT returning `61xx`. Root cause: in `1023` send block (`0x0042 || 0x003B`), `uim_cur_apdu_aid = 0;` was placed immediately after `qrtr_send()` right after `uim_cur_apdu_aid = (p->mid == 0x003B) ? p->aid : 0;`. So `uim_rx` never saw `uim_cur_apdu_aid` in `{3,4,11}` and never set `uim_sel_valid = true`. The stale-EF guard itself worked as designed (zero stale reads on absent `GBAUAPI`/`UICCIARI`/`WEBRTC`). Also `ISIM-GR-IMPI` had a one-off QMI error response (`tlv len 7`, no `0x10` TLV) and `MF-GR-ARR2F06-PATH` ran as harmless duplicate read setup.
- **`1024` fix (`1024-ginkgo-sim-fix-sel-aid-tracking.patch`, incremental on post-1023)**: removes that stray `uim_cur_apdu_aid = 0;` after `qrtr_send` in `0x003B` branch; logs SELECT state transitions (`SELECT state txn ... sw=... -> VALID/INVALID`) and includes last SW in skip reasons; adds `MF-RREC-ARR2F06-r1` and `-r2` next to `r29` plus `MF-RREC-ARR2F06-PATH-r1`/`-r2` in path fallback.
- Local verification of `1024` (`tmp/run_local_1024.py`): `git apply` clean + byte-identical on post-1023 `TopazModem.cpp`; `tmp/sim1024.py` faithful C-state simulation (including `uim_rx` SW/TLV-0x10 reset semantics, FCP cache reset on SELECT only, 800 ms timeout invalidation, QMI error without TLV 0x10) passed 5 scenarios with ZERO stale reads; local cross-compile `tmp/xnu-cc-local.py` on full tree `bt1022` `0 of 1 files failed` (`bt1022` restored to pristine post-1022 after compile, sha verified). `tmp/decode_arr_1024.py` smoke-tested on `uim21`.

**1024 CI green + audio49 built (2026-12-29).** Note: first attempt run `52534931889` was cancelled by GitHub after 15m02s in `queued` with `runner_id=0` and 0 steps executed (`macos-15` hosted-runner queue starvation, NOT a code failure). Green CI run `52537883430` conclusion `success` on branch HEAD `5dca450` (after 0 queue-only timeouts). Kernel `xnu/out-1024/kernel.development.sweet` sha256 `7efd9b11c1ddc00deb159c3e1d12b46ac1a7beb8689b2c7a6e3275241487d792` (SHA256SUMS verified + all 6 1024 strings verified in binary). Temporary image `shim/out/ginkgo-v0gz-modem4-audio49.img` sha256 `a12067a665f5911465b6aa336386d2b99a1dc68c91d464b8f54dbbc30641d144` (size 6557696, `VERIFY_OK` from build_1024audio.py). Permanent `boot` still `audio47` (untouched). `tmp/boot_audio49_temp.ps1` expectedSha set. **User is away ('voy a salir'); device remains untouched in OrangeFox recovery (`1803370c`). Do NOT run `fastboot boot` without fresh explicit user confirmation.** After confirmation: `tmp/boot_audio49_temp.ps1`, wait 2-3 min in iOS, user returns manually to OrangeFox, then `tmp/pull_logarea59.ps1` -> `tmp/logarea59.bin` -> `tmp/uim22-log.txt` -> `tmp/arr_1024_decoded.txt`.

**1024 audio49 temporary boot (2026-12-29).** User returned and explicitly confirmed via question dialog; ran `tmp/boot_audio49_temp.ps1`: `adb reboot bootloader` from OrangeFox -> fastboot -> `fastboot boot shim/out/ginkgo-v0gz-modem4-audio49.img` -> `Booting OKAY` (0.193 s, total 6.883 s, exit 0). sha256 verified `a12067a665f5911465b6aa336386d2b99a1dc68c91d464b8f54dbbc30641d144` before boot. NO flash performed; permanent `boot` remains `audio47`. Waiting for user to leave 2-3 min then return manually to OrangeFox recovery; then run `tmp/pull_logarea59.ps1` (dd bs=512 skip=52236993 count=8193 from `userdata` -> `tmp/logarea59.bin` -> `tmp/uim22-log.txt` -> `tmp/arr_1024_decoded.txt` via `tmp/decode_arr_1024.py`).
