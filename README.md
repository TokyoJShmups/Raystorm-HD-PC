RayStorm HD - PC build kit (ReXGlue)
====================================

This kit turns YOUR OWN copy of RayStorm HD (Xbox 360 / Xbox Live Arcade) into a native
Windows program, RayStormHD.exe. It contains no game code and no game files: you supply the
game, and the recompile runs on your own PC (or in your own private GitHub repository).

You need the RayStorm HD game package from your Xbox 360: the file named 584109BC000D0000
(it is in Content\0000000000000000\584109BC\000D0000\ on the console's drive).
An extracted folder with default.xex also works. Extract any .zip or .rar first.

The kit checks that your default.xex is the RayStorm HD version it was made for.


OPTION A - Build on your PC (Windows 10/11, 64-bit)
---------------------------------------------------
1. Unzip this kit to a folder with a short path, e.g. C:\RayStormKit
   (not inside OneDrive). Put your 584109BC000D0000 file in the same folder, or next to it.
2. Double-click Build-RayStormHD.bat
   (or drag your 584109BC000D0000 file onto it).
3. The first time, it installs free build tools with winget: Git, CMake, Ninja, LLVM, and
   Visual Studio 2022 Build Tools (C++). That is a few GB of downloads; Windows may ask for
   permission. Then it builds the ReXGlue SDK once (20-60 minutes) and recompiles the game
   (10-30 minutes). Later builds skip the tool installs and the SDK build.
4. When it says Done, RayStormHD.exe is next to your game file. Double-click it to play.

If something fails, the log is in _build\build-log.txt. Run Build-RayStormHD.bat again
after fixing the problem; finished steps are skipped.
If you have no winget, install "App Installer" from the Microsoft Store.


OPTION B - Build with GitHub (no tools on your PC)
--------------------------------------------------
1. Create a new PRIVATE repository on github.com (it must be private: it will hold
   your game file).
2. Upload into it: the "project" and "tools" folders from this kit, and the ".github"
   folder from the kit's "github" folder (so the repository has
   .github/workflows/build-raystorm.yml at the top).
3. Make a folder "assets" and upload your default.xex (2.8 MB) into it. Uploading the
   package file (about 420 MB) needs Git LFS or the command line; default.xex is easier:
   option A's tools, or any STFS extractor, can take it out of the package.
4. Open the Actions tab. The "Build RayStorm HD" run starts by itself (about 40 minutes
   the first time). When it is green, open the run and download the "RayStormHD"
   artifact. Unzip it to get RayStormHD.exe.


PLAYING
-------
Put RayStormHD.exe next to your game: the package 584109BC000D0000 (or an "extracted"
folder holding it), or a "game" folder that contains default.xex.
On first start the EXE unpacks its runtime to %LOCALAPPDATA%\RayStormHD\.
Settings, saves and logs are kept next to RayStormHD.exe.

  - Full version; the extras are unlocked (stage select, 13 Plane Mode, R-GRAY 0, R-GEAR,
    kill-ratio display, unlimited credits). Turn off with --raystorm.unlock_extras=false
  - Fullscreen (--ui.fullscreen=false for a window)
  - Escape quits (--raystorm.escape_quits=false to turn off)
  - Controller: any XInput or SDL gamepad. Keyboard when no pad: Space = A,
    Return = Start, WASD = stick, Shift+arrows = D-pad.
  - Graphics: Direct3D 12; try --gpu.driver=vulkan if the picture looks wrong.


IMPORTANT
---------
Do not share the RayStormHD.exe you build, or your game files: the EXE is a translation
of the game's program. Share this kit instead.

Built with the ReXGlue SDK (https://github.com/rexglue/rexglue-sdk, BSD 3-Clause), which
builds on Xenia. RayStorm is a trademark of TAITO Corporation; this kit is not affiliated
with or endorsed by TAITO or Microsoft.
