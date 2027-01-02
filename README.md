# Better Vehicle Cam

**New driving cameras for GTA VI.** First person where the driver really steers, six third person cameras, a real motion blur, and dash cam and VHS looks. No game files changed.

![All cameras at the same moment](media/all-cams.jpg)

### [⬇ Download the latest version](https://github.com/dtrack2/better-vehicle-cam/releases/latest) · [Installation guide](#installation-guide) · [What's new](CHANGELOG.md)

The showcase video with every camera next to the game's own is on the [5.30 release page](https://github.com/dtrack2/better-vehicle-cam/releases/tag/v5.30).

## What it does

**First person**
- **Hands that steer:** the driver turns the wheel all the way round, hand over hand, and changes gear.
- **A moving neck:** the head reacts to braking, corners, bumps and gear changes, and the eyes look into turns. Low, Medium, High, Extreme or your own.
- **Cockpit 2:** a calmer head and a wider view for driving fast.
- **Your seat:** field of view, seat position and mirrors you can aim.

**Third person** (off until you pick one)
- **Street:** wide and close.
- **Drift:** swings around the car and leans, so you see the slide.
- **Cruise:** calm and further back.
- **360 Cam** and **360 Cam 2:** a low wide lens you can turn all the way round the car.
- **My own:** set distance, height, swing, lean and more yourself.
- **Hold view with weapons:** with a gun out the camera stays where you turned it. Works in planes and helicopters too.

![Stock camera and Drift](media/stock-vs-drift.jpg)
![Stock camera and 360 Cam](media/stock-vs-360.jpg)

**Enhanced Motion Blur** (off until you turn it on)

The road and the roadside streak with your speed, the car stays sharp.

![No blur, the game's motion blur and Enhanced Motion Blur](media/blur.jpg)

*Same camera and same moment. The weather was a bit cloudier in the right one.*

**Looks** (off until you pick one): GoPro, Dash cam, VHS, Cinematic, or your own.

**A menu for everything:** press **Shift + Numpad 5** in a car. Changes show right away and are saved.

![The in-game menu](media/menu.jpg)

## Keys

| Key | What it does |
|---|---|
| **Shift + Numpad 5** | Menu. Xbox controller: LB + RB + D-pad up |
| **8**, or tap **RB / R1** while driving | Next camera |
| **7** | First person on / off |
| **F8** | Enhanced Motion Blur on / off |
| **F9** | Whole mod on / off |

In the menu: arrows move and change, Tab goes to the next page, Backspace closes. You can change the camera key and button on the **General** page.

## Installation guide

You need **game version 1.0.2.1** in **story mode**, on Windows, with any 64-bit CPU, running through a PC build that supports [VISE](https://github.com/letilav0/VISE) 0.7.1 or newer.

**Enhanced Motion Blur** also needs DirectX 12 and DLSS Super Resolution turned on. Everything else works without them.

| PC build | Status |
|---|---|
| **CNF** (new build, `cnf.exe`) | 5.33 tested in game |
| **VODKA** | 5.30 tested in game |
| Larp More Better, Tequila, LarpCity, CNF-Larp, Clancy, VIctory, ReVIctory, Vesper, LARPSLOP | Not tried yet. They run the same game version and support VISE, so it should work |

Tried it on another build? Please [say how it went](https://github.com/dtrack2/better-vehicle-cam/issues).

1. **Close the game.**
2. **Install VISE** if you don't have it: get the `Runner-Bundle` zip from the [VISE download page](https://github.com/letilav0/VISE/releases/latest), extract it and run `Install-VISE.cmd`. Larp More Better and Clancy can install it from their launcher.
3. Download `BetterVehicleCam-5.33.zip` from the [release page](https://github.com/dtrack2/better-vehicle-cam/releases/latest). Don't pick "Source code".
4. Right-click the zip and choose **Extract All**.
5. Double-click `Install.cmd` and pick your build.
6. Start the game, get in a car and press **Shift + Numpad 5**.

### Manual install

Don't want to use `Install.cmd`? Do steps 1 to 4 above, then:

1. Open your PC build's folder and find **`vise_core.dll`**. That is the folder you need:

   | PC build | Folder with `vise_core.dll` |
   |---|---|
   | **VODKA** | next to `vodka.exe` |
   | Larp More Better, CNF-Larp | `bin` |
   | **CNF** (new build) | `bin`, next to `cnf.exe` |
   | LarpCity | `Larp\bin` |
   | Clancy | `mods\vise` |
   | Tequila, VIctory, ReVIctory, Vesper, LARPSLOP | next to the build's `.exe` |

2. Copy the **`plugins`** and **`scripts`** folders from the zip into that folder. If Windows asks, choose to merge the folders and replace the files. Your other mods stay.
3. Check that the files are here:

   ```
   vise_core.dll
   plugins\BetterVehicleCam.asi
   plugins\BetterVehicleCam-MinHook-LICENSE.txt
   scripts\better_vehicle_cam.luau
   scripts\lib\better_vehicle_cam_menu.luau
   scripts\lib\better_vehicle_cam_mirrors.luau
   ```

4. Used a test version before? Delete `BetterCam.asi`, `DriverPOV.asi` and `Track2Blur.asi` from `plugins`, and `driver_pov.luau` from `scripts`. Two versions at once don't work together.
5. Start the game, get in a car and press **Shift + Numpad 5**.

**Updating by hand:** close the game and copy both folders again. Your settings are kept.

## It's not working

| Problem | What to do |
|---|---|
| The menu doesn't open | Get in a car first. Then check that `BetterVehicleCam.asi` is in the `plugins` folder next to `vise_core.dll`, and restart the game. |
| The third person camera is still the game's | Those cameras are off at first. Pick one in the menu on the **Chase** page. |
| Enhanced Motion Blur does nothing | Turn on DLSS Super Resolution and use DirectX 12. |
| The hands miss the wheel | Hold the wheel straight, then use **Learn the grip again** on the **Hands** page. |
| `vise.log` says "NOT RUNNING" | The same line says why: wrong game version, or VISE is too old. |

Still stuck? Open an [issue](https://github.com/dtrack2/better-vehicle-cam/issues) with your PC build, the car, a short clip, and the lines with `Better Vehicle Cam` from `vise.log`.

## Remove

Close the game and delete `BetterVehicleCam.asi` and `BetterVehicleCam-MinHook-LICENSE.txt` from `plugins`, `better_vehicle_cam.luau` from `scripts`, and the two `better_vehicle_cam` files from `scripts\lib`.

## Credits

By **track2**. Built on [VISE](https://github.com/letilav0/VISE) by letilav0 and [MinHook](https://github.com/TsudaKageyu/minhook) by Tsuda Kageyu, see [THIRD-PARTY.txt](THIRD-PARTY.txt). Fan-made, not affiliated with Rockstar Games or Take-Two.
