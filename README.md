# Fisch Macro

A portable Windows 10/11 macro for the Roblox desktop player. The click-through overlay appears inside the Roblox window while Roblox is in front. It follows the window and disappears when you switch apps. Use windowed or borderless Roblox so the desktop overlay can render.

## Get started

1. Extract the ZIP, close any older copy, and open **FischMacro.exe**. Switch to Fisch to see the overlay.
2. Close menus and face open water with your line reeled in. Finish the in-game reel tutorial once if you are new to fishing.
3. Hover over the water and press **F6**. In Rod mode the default equip setting tries **T**, then tries slot **1** if the rod does not appear equipped. The macro verifies the selection and can click the configured hotbar slot if it identifies the slot and the key did not work. The macro maximizes the Roblox window and zooms to one scroll step out from the closest view, keeping the pointer available for SHAKE.
4. Press **F8** to stop. Switching away or opening settings pauses Rod mode. It resumes when you return to Fisch. If Roblox opens in a new process, press **F6** in Fisch to attach the existing session to the new client.
5. Press **F9** or open the Fisch Macro tray menu to access **Rod profiles and settings**. Change the equip hotkey to a number slot or **Manual** there, and toggle **Close camera** and **Maximize Roblox** per profile. The tray also has **Start in 3 seconds** and **Exit**. Use **Start in 3 seconds** with Fisch in front by the end of the countdown if the shortcuts are unavailable. [Fisch keybinds](https://fischgame.wiki/guides/controls/), [Roblox camera controls](https://create.roblox.com/docs/workspace/camera)

## Harpoon mode

1. With the macro stopped, press **F10** in Roblox to switch modes. You can also choose **Harpoon mode** in **F9** settings. Pick your harpoon preset or use **Automatic harpoon** for standard PULL prompts.
2. Equip your Harpoon Gun and start with **F6**. Hold right mouse and aim at a roaming fish. With **Auto-fire on the red reticle** enabled, the macro fires after it confirms the red aiming cue.
3. Release right mouse once hooked. The macro sends a Windows mouse-move event onto one PULL prompt and clicks as soon as a fresh capture shows the button blue under that pointer. If the button stays gray, the macro sends one small movement inside it to refresh the hover. The pointer stays still through the click. If the prompt moves away or disappears, the macro looks for the next one.

Harpoon mode automatically adjusts to the rate of visible game updates. Slower updates extend the click hold and give the hover more time to register. For standard PULL prompts it checks the button under the fixed pointer first and can click on the first frame that confirms blue. It searches the surrounding area if the prompt shifts.

After you switch away or minimize the game, Harpoon mode pauses and resumes when the same Roblox window comes back. Press **F8** in Roblox or use **Stop** in the tray to end the session.

If a PULL stays gray after a hover refresh, Harpoon mode briefly skips that prompt and scans the game window for another size or position. The original prompt becomes eligible again after a short delay.

The app includes 16 named presets. Choose **Trident Striker** for that harpoon and leave **Click when the hovered prompt is blue** enabled. A single-pull preset can retry once if the same prompt stays available after the click. Reload timing and repeat-click limits vary by preset. The **Halibut Harpoon Gun** uses Harpoon mode. The **Halibut Harpoon** fishing rod uses Rod mode. [Harpoon Gun catalog](https://fischgame.wiki/guides/harpoons/), [Trident Striker passive](https://progameguides.com/roblox/how-to-perform-the-trident-striker-ritual-in-fisch-roblox/)

## Casting and reeling

Press **F7** while Rod mode is running to toggle the live black-and-white reel overlay. It draws the detected control bar in white on a black track and marks the fish line and progress. The debug overlay targets 60 Hz. The controller still adapts to game updates. Press **F7** with the macro stopped to start Observe, then press **F6** to switch straight to automatic fishing. The reel overlay is excluded from screen capture so the macro can read the original game UI.

The macro checks the hotbar and bait cues before casting. With **Close camera** enabled, it backs the zoom off a step if the pointer becomes locked or casts keep failing. The cursor settles over the water and the macro aims to release in the green zone based on the observed cast-meter speed and frame timing. If the meter is unclear, it uses the rod profile’s **Fallback cast** time. The overlay displays **Checking cast** after release. If the cast fails, the macro checks the rod and retries. It can take over a reel that is already active when you start. [Illustrated Fisch casting guide](https://robloxden.com/game-codes/fisch/guides/how-to-fish)

The controller adjusts steering to the visible frame rate and keeps the cursor still while reeling. It detects bright, colored, rounded, and dark textured bars on the standard reel layout. It reads the current edges as fish attacks shrink or move the bar and keeps tracking the fish while the width changes. The Black Fairy reel uses the same automatic controls. Soul Judgement uses its in-game special action key. [Black Fairy gameplay](https://www.youtube.com/watch?v=wmdBbGZPYok), [Black Fairy abilities](https://fisch.wiki/wiki/black-fairy-rod/), [Leviathan’s Whip](https://fisch.wiki/wiki/leviathan/)

Turn off **Detect and click SHAKE** in **F9** to skip SHAKE detection entirely. The macro still checks for the reel and retries an unconfirmed cast.

For a timed throw, stop with **F8**, open **F9**, uncheck **Perfect throw**, and set **Fixed hold (ms)**. The default is 1000 ms, and the range is 100–5000 ms per rod profile. Save and press **F6** in Fisch. With **Perfect throw** enabled, the green-zone timing and the separate fallback hold apply.

After a catch, the macro releases the mouse and watches the reel bar slide away before starting the next cast. The catch notice can stay visible during the next throw. If the previous reward and idle hotbar remain on screen after an unconfirmed throw, the macro retries. SHAKE checks resume when those reward cues clear.

## Rod profiles

- Leave **Rod profile** on **Automatic** when switching rods. Each reel starts with fresh measurements, and a visible change of hotbar slot or reel skin resets the steering response for the new rod. To save response settings for an individual rod, type its name and click **Save**.
- The reel controller measures the current control-bar width and learns the motion caused by holding and releasing the mouse. It brakes earlier to stay closer to a slow marker and revises its steering when bait, enchantments, or passives change the bar.
- Set **Reel scan FPS** in **F9** to cap Rod mode reel capture at 15–120 scans per second. It defaults to 120 and is saved with each profile. The debug overlay retains its 60 Hz target.
- Each named profile keeps its own cast hold, maximum wait for a bite, retry delay, SHAKE setting, reel colors, and learned movement. Use the dropdown after you change rods. You can keep separate names for different builds of the same rod.
- The default fallback charge is 550 ms, the bite timeout is 105 s, and the retry delay is 1150 ms. A slower client can extend the fallback charge and cast verification window. The short verification window applies until the cast meter clears, SHAKE responds, or the reel starts.
- **Reel colors** lets you keep optional samples for a named profile. Click a solid pixel inside the control bar, the vertical fish marker, and the filled portion of the lower progress bar. If a custom palette stops matching, the next reel can use automatic detection. Rod-specific bonus actions such as the Oppressor parry use their in-game controls. [Fisch stats](https://fisch.wiki/wiki/stats/), [Oppressor mechanics](https://fisch.wiki/wiki/oppressor/)
- For a two-tone skin, select **Second bar color** and sample the other shade inside the control bar. Both shades count toward its width and center.

Named profiles are stored locally in `%LOCALAPPDATA%\FischMacro\rods.xml` and are available after restarting or updating the app.

## Resolution

The app measures the live game client in physical pixels and recomputes its scan areas, target sizes, and click positions when you change window size, resolution, or monitor. The panel shows the current Windows display resolution and the connected monitor’s preferred resolution when Windows supplies it. The game client needs to be at least 480 × 320 and visible on your desktop.

## Verification

Tests used the supplied recordings and an illustrated Black Fairy reel from the linked video. They covered skin changes, tapered bars growing and shrinking between frames, a fish marker near a bar edge, and steering through sudden width changes. Harpoon timing was simulated from 10 to 125 FPS. Live results for every rod skin and attack remain unverified. [Black Fairy test illustration](https://cixgaming.com/articles/fisch-black-fairy-mastery/#knife)

## Source

The `source` folder contains the C# files and Windows manifest. To rebuild with the Windows .NET Framework compiler, open PowerShell in that folder and run the command below.

```powershell
& "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe" /nologo /target:winexe /optimize+ /out:FischMacro.exe /win32manifest:FischMacro.exe.manifest /r:System.Windows.Forms.dll /r:System.Drawing.dll /r:System.Xml.Linq.dll FischMacro.cs FishingEngine.cs FishingVision.cs DecoratedReelVision.cs CastingVision.cs FishingHud.cs WindowsDesktop.cs RodProfiles.cs RodSetup.cs PaletteEditor.cs GameOverlay.cs HarpoonEngine.cs HarpoonVision.cs
```
