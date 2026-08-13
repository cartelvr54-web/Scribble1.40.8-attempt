### Compat: target Beat Saber 1.40.8

This PR updates mod metadata and qpm dependencies to declare preliminary compatibility with Beat Saber 1.40.8.

Changes included (branch: compat/1.40.8)
- mod.template.json: set `packageVersion` → `1.40.8`
- qpm.json: conservative dependency bumps
  - beatsaber-hook: `^3.8.1` → `^3.8.3`
  - questui: `^0.13.2` → `^0.13.4`
  - codegen: `^0.22.0` (unchanged)
  - custom-types: `*` (unchanged)
  - sombrero: `*` (unchanged)

Notes for reviewers and testers
- This is intentionally a minimal compatibility PR. It does not change source code or native builds.
- Runtime testing on a Quest device with Beat Saber 1.40.8 is required. If runtime issues appear (MissingMethodException, resolve_icall failures, shader/Material errors, or native crashes), the mod will need code-level fixes (icall name updates, custom-type wrapper changes, or rebuilding the native .so against correct headers).

Test checklist
1. Build
   - Run the repo build script to produce `build/libscribble.so` (or `build/debug_libscribble.so`).
   - Command: `./build.ps1` (PowerShell) or your usual build steps.
2. Deploy
   - Push the .so to the Quest device:
     `adb push build/libscribble.so /sdcard/Android/data/com.beatgames.beatsaber/files/mods/libscribble.so`
   - Ensure ModData assets are installed per `mod.template.json` (fileCopies).
3. Launch & log
   - Clear logs: `adb logcat -c`
   - Start game: `adb shell am start com.beatgames.beatsaber/com.unity3d.player.UnityPlayerActivity`
   - Stream logs: `adb logcat | tee scribble_logcat.txt`
4. Look for errors
   - MissingMethodException, MissingFieldException, TypeLoadException
   - `resolve_icall` failures or icall warnings
   - Shader/material property warnings
   - Native crashes / tombstones
5. Functional checks
   - Mod initializes (look for INFO logs from the mod)
   - UI (if any) opens and is responsive
   - Brushes load and drawings render correctly
   - Effects animate (rainbow, dotbpm, lollypop, outline)
   - Saving and loading brushes works

How to open the upstream PR (one-click)
- Compare URL (opens PR to RedBrumbler/Scribble):
  `https://github.com/RedBrumbler/Scribble/compare/main...cartelvr54-web:compat/1.40.8`

Suggested PR title/body
- Title: `Compat: target Beat Saber 1.40.8`
- Body: See above (this template) — include the full test checklist and notes.

If you paste logs here (or add scribble_logcat.txt to this issue/PR), I will triage and propose code fixes (icall changes, wrappers, or shader fallbacks).