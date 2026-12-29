# FischFlow

FischFlow is a portable Windows 10/11 fishing macro for Fisch on Roblox. It automates casting, SHAKE, reeling, and Harpoon Gun PULL prompts. The click-through overlay follows the Roblox window and disappears when you switch apps. Use windowed or borderless mode so the overlay can render.

## Get started

1. Download a build and close any older copy. Run `FischMacro.exe`, or extract the .NET 10 package and run `Launch-.NET10.cmd`. [GitHub Releases](https://github.com/NotZingerBurger/FischFlow/releases)
2. Open Fisch, close any menus, and face open water with your line reeled in. Finish the in-game reel tutorial if you’re new to fishing.
3. Hover over the water and press **F6**. The default equip setting tries **T**, then hotbar slot **1** if the rod does not appear equipped.
4. Open **F9** to change your equip key, select a profile, or toggle **Close camera** and **Maximize Roblox**. You can also equip the rod yourself by selecting **Manual**.
5. Press **F6** again to stop. Switching away from Roblox pauses the macro, and returning to Fisch resumes it.

| Hotkey | Action |
| --- | --- |
| **F6** | Start or stop |
| **F7** | Toggle debug guides |
| **F9** | Open settings |
| **F10** | Switch between Rod and Harpoon modes while stopped |

If the hotkeys are unavailable, open the tray menu and choose **Start in 3 seconds**, then bring Fisch to the foreground. [Fisch keybinds](https://fischgame.wiki/guides/controls/) · [Roblox camera controls](https://create.roblox.com/docs/workspace/camera)

## Casting and reeling

FischFlow checks that the rod is equipped before casting. With **Perfect throw** enabled, it aims to release in the green zone based on the cast meter’s movement. If the meter is unclear, it uses the profile’s **Fallback cast** time. For a timed throw, turn off **Perfect throw** and set **Fixed hold (ms)**. The default is 1,000 ms and the range is 100–5,000 ms.

The reel controller adjusts to game updates, reads changing bar widths, and learns how the rod moves when you hold and release the mouse. It supports standard and several skinned reel bars. If a throw fails to register, the macro checks the rod and retries. The previous catch notice can stay on screen during the next cast. [Illustrated Fisch casting guide](https://robloxden.com/game-codes/fisch/guides/how-to-fish)

### SHAKE

Open **F9 → Rod mode** and choose a SHAKE method.

- **Mouse click** moves the pointer to a detected SHAKE prompt and clicks it.
- **Navigate** presses your configured Roblox UI navigation key, checks a fresh scan for SHAKE, then presses **Enter**. It keeps responding to visible prompts until reeling starts. Enable **UI Navigation Toggle** in Roblox and set **Nav key** to match your keyboard. The default is apostrophe (`'`).
- **Off** skips SHAKE detection while continuing to check for the reel and retry a failed cast.

## Harpoon mode

1. With the macro stopped, press **F10** or select **Harpoon mode** in **F9**. Choose your harpoon preset or use **Automatic harpoon**.
2. Equip your Harpoon Gun and press **F6**. Hold right mouse to aim. With **Auto-fire on the red reticle** enabled, FischFlow fires after confirming the reticle. Turn auto-fire off to shoot manually and let FischFlow handle the PULL prompts.
3. Release right mouse once hooked. With blue hover confirmation enabled, FischFlow parks the pointer on the PULL prompt and checks for the blue hover cue before clicking.

The PULL scan narrows around the tracked button and widens when it loses the prompt. Hover and click timing adapt to the rate of visible game updates. Choose **Trident Striker** or **Halibut Harpoon Gun** for those weapons. The **Halibut Harpoon** fishing rod uses Rod mode. [Harpoon Gun catalog](https://fischgame.wiki/guides/harpoons/) · [Trident Striker passive](https://progameguides.com/roblox/how-to-perform-the-trident-striker-ritual-in-fisch-roblox/)

## Rod profiles

- **Automatic** learns separate reel responses for recognized rods during a session. Use a named profile to keep learned tuning between sessions.
- **Named profiles** save casting times, bite and retry timers, SHAKE preferences, equip keys, reel colors, and learned movement. You can save separate profiles for different builds of the same rod.
- **Reel colors** lets you sample the control bar, fish marker, and progress bar for a custom skin. Use **Second bar color** for two-tone bars.
- **Halibut Harpoon** tracks the blue exclamation marks above the reel and shows the selected target in F7.
- **Lullaby** checks the moving pendulum against its timing marks. F7 shows the latest note result and reads the buff timer when it can identify it.

## Debug, scan areas, and resolution

Press **F7** to toggle the live debug guides. They show the cast meter, SHAKE and PULL targets, reel bar, fish marker, progress, and supported rod cues. F7 stays enabled until toggled off. The guides are excluded from screen capture so the detectors can read the original game UI.

Open **F9 → Scan area** to preview and adjust the **SHAKE**, **Reel and rod cues**, and **Harpoon PULL** regions. The areas resize with the Roblox window and update when its resolution or monitor changes. Roblox must be visible and the client area must be at least **480 × 320**.

**Reel scan FPS** lets you cap Rod mode scanning between **15 and 120 FPS**. The F7 guide follows completed scans. In Harpoon mode, **Debug cap** limits overlay updates to **60–120 FPS**.

After stopping a run, use **Export last session diagnostics** in the tray to save a CSV or JSON report with timing, tracking, input, and capture statistics.

## Source and verification

The source package contains the C# project, build script, and recorded-frame test runners. From the extracted source folder, run either command in PowerShell.

```powershell
.\Build.ps1 -Runtime Compatibility -Verify
.\Build.ps1 -Runtime Modern -Verify
```

The Modern build requires the .NET 10 SDK. Tests cover SHIFT-free pointer handling, SHAKE navigation, recasting, reel tracking, Halibut PULL prompts, and Lullaby timing. Gameplay results can vary with the rod, skin, game updates, and how quickly your PC can capture new frames.
