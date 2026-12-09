# Retroid Pocket 6: Dolphin Back-button experiment

This branch is an **unofficial, experimental** modification of Dolphin Emulator for a console-like experience on the Retroid Pocket 6. Dolphin is not affiliated with this project.

## Behaviour changes

- While playing a game, **Back** does not open the emulator menu.
- Holding **Back** no longer exits emulation.
- Once the menu is intentionally opened, **Back** closes submenus first, then the main menu.
- Dolphin's configurable **Emulation Menu** hotkey from upstream remains available. **Configure and verify that hotkey before relying on this build**.
- The startup toast telling the player to use Back to open the menu is suppressed.

## Test-build isolation

The Android **debug** build uses the upstream package ID suffix `.debug` (`org.dolphinemu.dolphinemu.debug`), so it can coexist with the original Dolphin installation. This is not an automatic migration of saves, settings, or controller bindings. Test with expendable progress first.

## Build

GitHub Actions workflow: **RP6 Android debug APK**, in `.github/workflows/rp6-android-debug.yml`.

The workflow checks out the repository with submodules, installs the Android toolchain, and runs `:app:assembleDebug`. When successful, the **dolphin-rp6-debug** artifact contains the installable APK. Build availability and success are not guaranteed until the workflow completes.

## First-run checklist

1. Install the debug APK alongside official Dolphin, not over it.
2. Grant access to the GameCube game library and configure controller bindings.
3. Under Hotkeys, bind **Emulation Menu** to a deliberate controller shortcut, then launch a game and verify the shortcut opens the menu.
4. Verify short Back and long Back do nothing during gameplay.
5. Verify Back navigates menus normally after opening them with the hotkey.
6. Test ordinary saves, quitting and relaunching, then check Console Launcher integration. Keep official Dolphin as a fallback.

## Reproducibility

This experiment is based on the fork's `master` at creation (upstream commit `5ebf34ea805068f7847869de8a4ff6f2522d95d6`), with changes isolated in `rp6/back-button-experiment`. Avoid merging upstream changes while validating this first APK.
