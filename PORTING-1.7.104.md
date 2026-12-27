# Skyrim AE 1.7.104.0 porting / GitHub build notes

## Target environment

- Skyrim AE 1.7.104.0
- SKSE 2.3.1 (as supplied by the user)
- RaceMenu 0.5.0.0-beta (Nexus mod 19080; supplied by the user)
- RaceMenu Atelier source archive supplied by the user

## Important: compile success is not runtime compatibility

The supplied Atelier source has four engine-function relocations in `src/FaceExport.cpp` for
`NiStreamCtor`, `NiStreamDtor`, `NiStreamAddObject`, and `CreateFadeNode`, plus the
`UpdateModelFace` relocation. The source currently declares the 1.5.97 / 1.6.1170
Address Library IDs. Do not replace those IDs with guessed values. They must be checked against
the Address Library database for the exact 1.7.104.0 executable before enabling FaceGen export.

The normal UI path and FaceGen-for-NPC path are separate features. A successful link only proves
that the C++ project compiled; it does not prove those engine addresses are correct or that the
FaceGen export is safe in-game.

## GitHub Actions build

This repository includes `.github/workflows/windows-build.yml`. It builds on a Windows 2022
GitHub-hosted runner, clones the two dependencies listed in `.gitmodules`, applies the CommonLib vtable patch, builds
`RaceMenuAtelier`, and uploads the DLL and MO2-style staged files as a workflow artifact.

1. Create a **private** or public empty repository on GitHub. Do not upload any game files,
   SKSE binaries, Address Library binaries, or RaceMenu binaries.
2. On the PC, install GitHub Desktop and sign in.
3. In GitHub Desktop choose **File > Add local repository** and select this source folder.
   If GitHub Desktop says it is not a repository, choose **Create a repository** for this folder.
4. Commit the supplied source plus this workflow and this note, then choose **Publish repository**.
5. On GitHub open **Actions**. Enable Actions if prompted, then choose **Windows x64 build**
   and press **Run workflow**. A push to `main` / `master` also starts the build automatically.
6. Open the completed run and download the artifact named
   `RaceMenuAtelier-Windows-x64-<commit>`. The MO2 folder is under `RaceMenu Atelier/`.

If the workflow fails, open the failed job and copy the first compiler/linker error and the
submodule checkout output. Those logs identify whether the failure is toolchain, dependency,
upstream API, or source-related.

## Local Windows build (alternative)

Requires Visual Studio 2022 with **Desktop development with C++**, Git, and xmake 3.0+:

```powershell
git clone --depth 1 --branch ng https://github.com/alandtse/CommonLibVR.git lib/CommonLibSSE-NG
git clone --depth 1 https://github.com/QTR-Modding/SKSE-Menu-Framework-3-API.git lib/SKSE-Menu-Framework-3-API
git -C lib/CommonLibSSE-NG apply ../../patches/CommonLibSSE-NG-TESObjectREFR-Unk_8C.patch
xmake f -m releasedbg --skyrim_vr=n
xmake build RaceMenuAtelier
powershell -NoProfile -ExecutionPolicy Bypass -File tools/package.ps1 -NoArchive
```

## Before calling this a 1.7.104.0 port

- Confirm the Address Library package installed by the user actually contains the exact runtime
  version `1.7.104.0`.
- Resolve and verify all five relocations in `FaceExport.cpp` for that executable.
- Build and launch with the exact RaceMenu 0.5.0.0-beta and SKSE 2.3.1 combination.
- Test the Atelier UI, F4 handoff to RaceMenu, morph editing, preset load/save, and FaceGen export
  separately. FaceGen export must first be tested on a disposable NPC / test profile.
