# HDR/SDR and refresh-rate switching: session notes (2026-11-07/08)

Goal: one single app that, like Stremio on an Nvidia Shield, switches the TV
between SDR and HDR and matches the refresh rate (23.976 / 24 Hz...) to each
video. Andrea's setup: PS5 Pro, FW 13.60, "HDR: On When Supported", LG OLED.

## Starting point

- Local folder and fork were reset to upstream `main` (f6e43e65, release
  0.13.5). Old branches deleted, locally and on GitHub.
- Reported problem: the TV goes to HDR as soon as EVO opens and never returns
  to SDR (even for SDR anime); upscaling was skipped for 10-bit anime.

## Results that held up

1. **Upscaling fix (done, tested on the PS5 Pro).** The upscaler was disabled
   for every 10-bit video. Now only real HDR (PQ/HLG) turns it off. Azumanga
   Daioh (1440x1080 10-bit SDR) runs Anime4K UL 2x at ~6 ms/frame.
   File: `media/src/evo_agc_runtime.c` (`agc_upscale_plan` call).
2. **Stutter was the `--usb-remote` test build**, not the fix. The same build
   without it is smooth (Andrea confirmed). Saved as a memory note.
3. **Script fix.** `tools/evo_lifecycle.py` read a pre-reboot ShadowMount log and
   thought EVO was still resident; it now treats a boot banner as "free", and
   `foreign()` also counts "finalizing stopped application" as an app exit.
4. **Root cause of "always HDR":** `param.json` `attribute` bit `0x20000000`
   marks the app HDR-capable. With it, the PS5 holds HDR for the whole
   session. Without it, EVO is SDR but the PS5 refuses the HDR10 buffer
   attribute (`0x80290003`). Bits `0x02000000` and `0x40000000` change
   nothing. So no `param.json` flag alone gives per-video switching.
5. **Media-app category is the key lead.** YouTube has the same `attribute` as
   EVO but category 65536 and a different executable identity. After copying
   ProsperoTV's media-app recipe, EVO launches as a media app:
   - `applicationCategoryType` 65536, `contentBadgeType` 2
   - no `gameIntent`, `attribute3` 0x100000
   - the PS5's registry (`app.db`, `appinfo.db`, `appmeta/.../param.json`) edited
     to match (originals backed up in `output/re/`).
   The decisive missing piece before was removing `gameIntent`
   (without it the launch fails with CE-105760-9).
6. **As a media app, `sceVideoOutConfigureOutputEx` (Blu-ray player's call) is
   accepted** for the modes the TV already runs (`rc=0`), where it returned
   `0x80290016` as a game. Calling it makes the screen go black ~2 s and the TV
   switch picture mode (Andrea saw Filmmaker change): the HDMI signal is really
   re-sent. An options block with only the content type (`SetContentType`) is
   accepted too.

## Dead ends

- Gemini's answer and the Reddit/AVS threads: about tone-mapping and the
  console's HDR->SDR conversion, not about changing the TV mode. No use.
- Web search: no published homebrew does HDR/SDR or 24 Hz switching. The Kodi
  port only does 60/119.88 Hz and holds HDR for the session.
- Two separate apps/titles (SDR + HDR): ruled out by Andrea (non-negotiable).
- Category 65536 alone, or with YouTube's executable identity (authority
  `0x4400001084c20672`, type 4): the PS5 still refused to launch until
  `gameIntent` was removed. The identity patch was probably not needed.
- Still refused as a media app: 23.976 Hz (`0x2`, `0xb00000802`) with
  `0x80290016`, and the Blu-ray options flags (`0xb`) with `0x80290001`. The
  SDR 4K 59.94 mode (`0xb0000080a`) returns `rc=0` but the reported range
  stays HDR (probably "nothing to change").
- Direct call to the unnamed capability setter `Jl91AhxKc0w` (libSceVideoOut
  +0x6560 on 13.60, sets VideoOut capability bit `0x80` that the option flags
  need): **EVO crashed** (killed by the system, PS5 fine). Cause not known: the
  log line was lost, either the computed address was wrong or the function
  faulted.

## Assumptions I made (not all verified)

- The media category is what lets YouTube/Blu-ray/citroncore switch modes.
  Partly confirmed (Ex call now accepted), not for real mode changes.
- The jailbreak EVO requests at boot may rewrite the process identity and
  cancel any media-app privilege. Not tested.
- The capability bit `0x80` is the remaining gate for options flags and for
  non-default modes. Based on the older refresh-rate doc plus disassembly.
- `0x80290016` comes from the kernel video driver, so it may depend on
  process credentials, not on the library.
- The Disc Player/citroncore analysis (decrypted with ftpsrv `SELF`, in
  `output/re/`) shows the call pattern: `InitializeOutputOptions`,
  `SetContentType`, flag setter, `ConfigureOutputEx(1)` then
  `ConfigureOutputEx(mode)`. I copied it but not the capability/auth steps.

## Current state of the working tree (uncommitted, experimental)

- Real changes worth keeping: upscaling fix (`evo_agc_runtime.c`),
  `tools/evo_lifecycle.py` fixes.
- Experiment-only: `projects/evoplayer/sce_sys/param.json` is in media-app
  mode (category 65536, badge 2, no gameIntent, attribute3 0x100000); the
  PS5 registry is patched the same way; `scripts/package-app.sh` has
  `EVO_PARAM_CATEGORY_ANY=1`, `EVO_SELF_AUTHORITY`/`EVO_SELF_PTYPE` hooks
  (and the native tool a `--program-type` option); `evo_agc_runtime.c` has
  probe functions (`probe_output_mode`, `_opts`, `probe_vo_cap`);
  `evo_usb_remote.c` + `tools/evo-remote.sh` have `voex`, `voplain`, `voexo`,
  `vocap`.
- Before shipping anything normal: restore `param.json` (git checkout),
  restore the PS5 registry from `output/re/*.backup*` (then reboot), rebuild
  with `--pro-memory`. Andrea's release copy is renamed `.off` in
  `/data/homebrew`.
- Tools I wrote in `output/re/` (not committed): `pull_self.py`, `ftpls.py`,
  `imports.py`, `nidcalc.py`, `callsites.py`, `stubs.py`, `export_dis.py`,
  `appdb*.py`, `patch_media*.py`, and the decrypted modules.

## 2026-11-08 session

- `--pro-memory` sets `attribute3` 0x500000; the patched registry says
  0x100000, so the launch fails with CE-105760-9. Test without it.
- `vocap`: `sceKernelDlsym` (names and NIDs) returns `0x80020003` with EVO's
  normal identity. Reading EVO's own import stub crashes EVO (execute-only);
  that path is off. An older run with dlsym working reached
  `Jl91AhxKc0w(0x80)` and got `0x8029001c` (no crash).
- ProsperoTube (manoma080 fork; original repo and releases gone) is EVO 0.11.0
  plus patch scripts: EVO's own buffer-attribute HDR retype, 60/120 Hz only
  (no 24 Hz), media category 65536 / badge 2 / no gameIntent, original
  `attribute3`, plus a Lapy elevation client for filesystem access only.
  Nothing new for TV switching.
- Same setup tested on the TV (LG): menu HDR, HDR10 clip HDR, SDR clip
  still HDR. The SDR buffer is accepted but `dynamic_range` stays 2. So the
  ProsperoTube method does not switch the TV back to SDR.

- YouTube's identity in the eboot (`EVO_SELF_AUTHORITY=0x4400001084c20672`,
  `EVO_SELF_PTYPE=4`) with the media-app param: launch refused,
  CE-100008-9. Dead end; the normal media-app build is back on the PS5.
- ProsperoTube's Lapy elevation only offers `filesystem` (capability 1): no
  video capability.

- The jailbreak EVO requests at boot (`src/evo_jailbreak.c`, Lapy/etaHEN
  file drop) writes `sceAuthId = 0x4801000000000013` and `sceCaps` all 0xFF
  (third_party/SharpProspero/docs/app-promotion.md). Caps are already full;
  the media-app identity is what gets lost.

## Plan: test without the jailbreak (no kernel writes)

1. Build flag `EVO_NO_JAILBREAK=1`: skip the file drop. EVO then cannot see
   `/data` or `/mnt/usb0`, so the USB remote and `evo.log` are gone; lines
   still reach klog.
2. With that flag, an automatic probe runs ~10 s after the first frame, with
   5 s between steps, logged to klog: output status, then
   `ConfigureOutputEx` SDR 4K 59.94, back to default, then 23.976.
   The owner watches the TV at each step.
3. Without the remote there is no `quit`, and a kill while the GPU submits
   has panicked the console. So the probe build parks itself (the soft
   close: stop, drain the GPU, park) after the last step and logs `parked`
   to klog; only then `evo-remote.sh close`.
4. If modes are accepted: keep the jailbreak but find a way to restore the
   original authid after it (daemon side), or do the mode switch before the
   jailbreak. If still refused: the authid is not the gate, and we stop.

### Result of the no-jailbreak build (2026-11-08)

- klog at boot: `jailbreak: sandbox already open`. EVO was already
  unjailed before asking (by ShadowMount+/etaHEN at launch, probably), so the
  launch identity was NOT kept and this test did not isolate the authid.
- Same answers as before: SDR 4K 59.94 (`0xb0000080a`) rc=0 but
  `dynamic_range` stays 2; default `0x1` rc=0; 23.976 (`0xb00000802`, `0x2`)
  IsOutputSupported `0x8029001e`, Ex `0x80290016`. Refresh stays 3 (59.94).
- Mistake: a second `launch` was sent after the first failed (mount error
  0x80020008); it started EVO. No harm, but never repeat.
- Owner's tests: PPSA99350 (ytps5-sponsorblock) SDR only; PPSA98260 (a
  YouTube launcher) holds HDR like EVO. Neither switches per video.

- Owner, during the probes in EVO's home: the screen went black a couple of
  times; the TV stayed HDR but switched picture mode (Filmmaker -> HDR
  personal). The HDMI signal is re-sent, the range is not changed.
- Who unjailed? Nobody that logs it: the launch controller has no unjail
  code, ShadowMount's log has none, klog shows none. The media category
  launches with `sandboxType=0x2` (games 0x1), which likely exposes `/data`
  by itself. So the no-jailbreak run probably DID keep the launch identity,
  and the identity is not the gate.
- klog at launch shows the real decider, the shell's AvControl:
  `app[0](appid=0x2019 attr=0x8360197)(MEDIA RUNNING)(HDR:o HFR:x VR:x VRR:x 8K:x)`
  then `3840_2160P_5994 RGB444 limited RGB2100_PQ`. HDR and HFR are a per-app
  policy taken from the param attributes at launch. Also
  `ERROR unknown vrr parameter(0x100000)`: our `attribute3` 0x100000 is read
  as a VRR value.
- Next lead: how a running media app asks AvControl to change that policy
  (`libSceAvSetting.sprx` is already decrypted in `output/re/`).

### AvControl / Blu-ray study (2026-11-08)

- The Blu-ray player (`UHDBdPlayerCore.elf`) imports no AvSetting call. Its
  switch at 0x18c200..0x18c400: status read (`y4l-VBLsNio`) and a wait loop
  (`d7eh3psk1J8`, `q9HFykGcuWU`, up to 30 s), `InitializeOutputOptions`,
  `SetContentType(0)`, flag setter `0xb`, `sceVideoOutSysSetHdrMetadata`
  (HDR content only), then `ConfigureOutputEx(mode)`; mode e.g.
  `0xc00000402 + 0x400` = HDR 4K 23.976. It never calls `Jl91AhxKc0w`, so
  its VideoOut capability comes from the process, not from a call.
- docs/hardware/refresh-rate-modes.md (12.70): the setter once returned 0 and
  the `0xb` flags still failed with `0x80290001`. So bit 0x80 alone is not the
  gate; the driver checks something about the process/app.
- YouTube's own param (`params/PPSA01650.json`): category 65536, badge 2,
  `attribute` 0x62000000 (same as EVO), **`attribute3` 0x200**. Disc Player
  (NPXS40140): category 0x10100, attribute 0x62800038, attribute3 4.
  EVO's experiment uses `attribute3` 0x100000 (from ProsperoTV), which
  AvControl logs as `unknown vrr parameter`.
- Next test: `attribute3` = 0x200 like YouTube, in `param.json` AND the
  PS5 registry (app.db / appinfo.db / appmeta, as before, then reboot),
  then the same probes plus `voexo` with flags `0xb`.

### attribute3 = 0x200 result (2026-11-08)

- param.json + registry (app.db, appinfo.db, appmeta) set to 0x200, reboot.
  Copies before the change: `output/re/*.now2`; patcher `patch_attr3.py`.
- EVO launches, but `sceVideoOutOpen` fails with `0x80290001`; the AGC UI
  shuts down, the probes return early, soft close never parks (no frames).
  AvControl still logs `(MEDIA RUNNING)(HDR:o HFR:x ...)`. So 0x200 is not
  usable as is: revert to 0x100000 (or the original 0x480040) next.

## Hypothetical next steps

1. Make the `vocap` probe safe: log synchronously before the call, verify the
   function's address by reading its first bytes through a harmless path
   (execute-only code cannot be read directly: derive the base from the GOT
   and check alignment), then call with `op 0, bits 0x40` before `0x80`.
2. If the call faults or returns an error, read how Sony's media apps get the
   capability (`get_authinfo` caps bit 62, per the old refresh-rate doc);
   check whether the media category or the jailbreak changes that bit, and
   whether the jailbreak call can be skipped for this test.
3. Retry `voexo` with the flags `0xb` and the content type once the capability
   works; then full modes (`0xb...` SDR, `0xc...` HDR, `0x...802` 23.976).
4. Test with a real HDR10 clip and an SDR clip: HDR -> SDR -> HDR in one
   session, plus a 23.976 clip with the TV's own refresh readout.
5. If it works: wire it into `Application.cpp` (replace the buffer-attribute
   HDR retype and the `set_output_rate` refusals), keep a setting, add a
   safe fallback to today's behaviour when a call is refused.
6. If it cannot work: restore everything; the only remaining honest option is
   an SDR-only build (no HDR flag) vs. the current HDR-held build, chosen by
   the user.
7. Other ideas not tried: the other repos Andrea listed (ProsperoPlayer,
   Prospero-Hi-Fi, ProsperoCore, ProsperoTube 404'd) for how they set the
   category and any mode switching; `citroncore`'s full call sequence around
   `0x7000` monitor info.
