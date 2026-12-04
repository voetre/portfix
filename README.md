# portfix

Fixes for graphics that the PC version of FINAL FANTASY XI draws incorrectly. The affected effects were written for the PS2 renderer and were not adapted to PC depth buffers and resolutions.

Initially created to fix the Port Bastok water, it has evolved into fixing other effects as well.

All fixes are on by default. The water, halo and shine fixes only change the order, texture, position, batching or blend stages of draws the game already makes. The disintegrate fix restores a PS2 effect the PC skips: it patches two places in the game's code and draws the effect's pieces itself. The summon lighting fix rewrites one branch of the game's lighting code to the PS2's rule. The effect depth fix hooks the game's effect drawing to apply the depth bias the PS2 applies. The night lighting fix hooks the game's hourly lighting update to leave the moon out where the PS2 does.

Builds: Ashita v4 plugin, Windower 4 addon.

Installation: [docs/INSTALL.md](docs/INSTALL.md).
Technical details: [docs/TECHNICAL.md](docs/TECHNICAL.md).

## Fixes

### Black water

Layered water, for example in Port Bastok and Bastok Markets, renders black near the camera. The fix restores the intended colour.

| Off | On |
|---|---|
| ![Water, fix off](media/water-off.jpg) | ![Water, fix on](media/water-on.jpg) |

### Summon halos

Summons such as Carbuncle are drawn with a stair-stepped outline. The PS2 version draws a soft outline halo. The fix restores the halo.

| Before and After |
|---|
| ![Carbuncle, fix off on the left, fix on on the right](media/halo-off-on.jpg) |

Halos stay the same width on screen as the model shrinks, on the PS2 as well, so a distant summon looks more haloed. To keep the close-up look at any distance, use `/portfix halomax on`, or give your own limit in yalms.

| Comparison Video |
|---|
| https://github.com/user-attachments/assets/ef2ff32c-264b-4fc0-bbfc-3d6319ae7ff3 |
| PS2 at 3x resolution, PC with no fix, PC with portfix |

### Sphere-map shine

Metal parts of some models, such as Warlord Rojgnoj's gold armour, reflect a sphere map. On the PC the reflection reads the wrong part of the map at half the PS2 strength, so the metal looks dull. The fix restores the PS2 shine.

| Comparison |
|---|
| ![Warlord Rojgnoj: PS2, PC with no fix, PC with portfix](media/shine-ps2-off-on.jpg) |
| PS2 at 3x resolution, PC with no fix, PC with portfix |

### Weapon shine

Shiny weapons such as the Claymore gleam on the PS2 as they catch the light. On the PC they stay flat grey: the highlight is aimed away from the light at half strength, and in many weapon models the PC files lost the boundary between the plain and shiny parts, so the shiny part is drawn as plain. The fix aims the highlight at the light with the PS2's spread and colour, and draws each part with its own material again.

| Comparison |
|---|
| https://github.com/user-attachments/assets/b21fc8d0-696a-4abd-a1d5-a881a23c1e8c |
| PS2 at 3x resolution, PC with no fix, PC with portfix. |

### Disintegrate

Some effects break a model up, most notably the Shadow Lord's change of form in the Throne Room. On the PS2 the first form comes apart into dark shards with purple smoke. On the PC it stays whole. The fix restores the break-up, smoke and haze.

| Shadow Lord Comparison |
|---|
| https://github.com/user-attachments/assets/e4dc0fc8-a7fa-40bc-849b-1b7e05213d57 |
| PS2 at 3x resolution, PC with no fix, PC with portfix |

### Menu button rims

The buttons on the title and character screens (the title menu, the config window, Load and Save, Yes and No) have a light, see-through rim along their top and left edges, brighter over a bright background. The PS2 buttons have none. The fix removes the rim.

| PS2, PC with no fix, PC with portfix |
|---|
| ![Title menu buttons: PS2, PC fix off, PC fix on](media/buttons-ps2-off-on.jpg) |

### Summon lighting

Carbuncle is drawn darker on the PC, and its glow lights only part of its body, so its light cyan reads as a greener teal. Titan and other summons are lit a neutral grey at every hour, where the PS2 lights them with the zone's own light, bluish at night. Two fixes put this right: the summon lighting fix lights them the way the PS2 does (Carbuncle and the other self-lit models at full brightness, the rest by the zone), and the effect depth fix lays glows over the whole body, as the PS2 does. With both, Carbuncle's body measures 99 to 101% of the PS2's colour.

| Comparison |
|---|
| ![Carbuncle: PS2, PC with no fix, PC with portfix](media/summon-ps2-off-on.jpg) |
| PS2 at 3x resolution, PC with no fix, PC with portfix |

### Night lighting

At night the PC lights every zone with the moon, which brightens the ground and characters and casts sharp shadows. The PS2 lights only some zones with the moon; in the others, such as Port Bastok, nights are lit by the ambient light alone and are much darker. The fix follows the PS2's list of moonlit zones.

| Port Bastok at 22:00 |
|---|
| ![Port Bastok at night: PS2, PC with no fix, PC with portfix](media/night-ps2-off-on.jpg) |
| PS2 at 3x resolution, PC with no fix, PC with portfix |

### Menu mouse position

In a window, the mouse is measured against a window frame of the standard size. When the real frame differs, as it does under Wine or Proton, the title screen's buttons highlight when the pointer is above them. The fix measures against the window's real frame.

## Commands

Ashita: `/portfix`. Windower: `//portfix` in chat, `portfix` in the console.

| Command | Action |
|---|---|
| `/portfix` | List fixes and their state. |
| `/portfix water [on\|off]` | Black water fix. No argument toggles. |
| `/portfix halo [on\|off]` | Summon halo fix. No argument toggles. |
| `/portfix halomax [yalms\|on\|off]` | Limit how far halos spread from the model. Off by default. `on` keeps the spread seen with the default camera (0.018 yalms). No argument shows the setting. |
| `/portfix shine [on\|off]` | Sphere-map and weapon shine fixes. No argument toggles. |
| `/portfix buttons [on\|off]` | Menu button rim fix. No argument toggles. |
| `/portfix disint [on\|off]` | Disintegrate effect fix. No argument toggles. |
| `/portfix mouse [on\|off]` | Menu mouse position fix. No argument toggles. |
| `/portfix aura [on\|off]` | Summon lighting fix. No argument toggles. |
| `/portfix depth [on\|off]` | Effect depth fix (summon glows). No argument toggles. |
| `/portfix night [on\|off]` | Night lighting fix. No argument toggles. |
| `/portfix debug [on\|off]` | Log details for a bug report. Off by default. |
| `/portfix help` | List commands. |

Settings are not saved. All fixes are on each time the plugin loads.

## Reporting a problem

Open an issue on GitHub with:

- what you saw, and where (zone, item or effect), with a screenshot or video if you can;
- Ashita or Windower, the portfix version (the first line of the debug log below), your resolution, and any graphics wrapper such as dgVoodoo or ReShade;
- whether turning that fix off (`/portfix water off`, for example) makes it go away;
- a debug log: type `/portfix debug on` (Windower: `//portfix debug on`), do what causes the problem, then `/portfix debug off`.
  - Ashita: send the newest file in `Ashita\logs`.
  - Windower: send `portfix.log` from `Windower\addons\portfix`.

The log says which fixes are on, your graphics card and its Direct3D 8 (the game's own, DXVK, dgVoodoo...), and what portfix did, such as which weapon models it redrew. It contains no account details. After a crash, also send any crash dump Ashita left.

## Updates

On load, portfix asks GitHub for the latest release. If it is newer than the one installed, a line in chat says so once you are in game. Nothing else is sent, and nothing is downloaded.

## Licence

MIT.

<a href="https://ko-fi.com/voetre"><img src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white" alt="Support on Ko-fi" height="20"></a>
