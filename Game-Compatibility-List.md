✅ - reported as working /❓- not reported or not possible to check (lack of HDR display etc) / ❌ - reported not working
  
  
Prerequisites:
- [Enabling Frame Generation](https://github.com/Nukem9/dlssg-to-fsr3/issues/15) (mandatory)
- Ensure you have the latest version of your game (highly recommended)
- Disable overlays if you are using any, such as MSI Afterburner, RTSS, Steam overlay, GeForce Experience, etc.

(Outdated if you are using v0.90 and up:
[Using the Epic Game Store Launcher for your games? Delete the overlay for the frame generation to work.](https://github.com/Nukem9/dlssg-to-fsr3/wiki/EGS-overlay))

Miscellaneous:
- In most cases, if DLAA is available, choosing DLAA (instead of DLSS) with the DLSSFG mod minimizes (but does not avoid) artifacts or ghosting in-game.
- If your game suddenly crashes, install [HWiNFO](https://www.hwinfo.com/download/) and check that the resolution and your graphic settings ingame do not exceed your graphics card's VRAM.
  
  
<h1>Official DLSSFG implementation</h1>

| Game                        | Game version tested | Mod version | Mod install | FrameGen Works | Ingame HDR | Details                                   |
|-----------------------------|---------|-------------|-------------|-------|------------|----------------------------------------------------------------------|
| 3DMark DLSS3 Benchmark        | 1.0.6.1 (latest)      | 0.70-0.80         | nvngx.dll method            | ❓     | Unavailable | [Click](https://github.com/Nukem9/dlssg-to-fsr3/issues/121) |
| A Plague Tale: Requiem      | 1.06 (latest)    | 0.50-0.80    | nvngx.dll method       | ✅     | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/A-Plague-Tale:-Requiem) |
| Alan Wake 2                 | 1.0.13  | 0.50-0.90        | both methods      | ✅     | ✅   | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Alan-Wake-2) |
| Bright Memory: Infinite |  BuildID 9703838 (or latest)  | 0.41-0.90         | nvngx.dll method  | ✅     | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Bright-Memory:-Infinite) |
| Cyberpunk 2077              | 1.61 and later     | 0.50-0.90    | both methods           | ✅     | ✅    | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Cyberpunk-2077) |
| Deliver Us Mars             | newest (epic store)  | 0.81 | DLSSTweaks ini method | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Deliver-Us-Mars) |
| DESORDRE                    | 1.3.7 (latest) | 0.50-0.90 | both methods | ✅ | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/DESORDRE) |
| Dying Light 2               | 1.14 (latest)      | 0.90          | Universal, version.dll| ✅  | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Dying-Light-2) |
| Forza Horizon 5 | latest (xbox app/steam)   | 0.90        | both methods                       | ✅ | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Forza-Horizon-5) |
| Fort Solis               | 1.2 | 0.90 | nvngx.dll method | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Fort-Solis) |
| HITMAN 3                    | 3.170.1 | 0.60-0.80  | nvngx.dll method | ✅ | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/HITMAN-3) |
| Hogwarts Legacy             | 1145908 (latest)     | 0.41-0.90  | both methods  | ✅ | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Hogwarts-Legacy) |
| ICARUS                      | REV. 2.13.118586-SHIPPING-HYPATIA | 0.70-0.90  | nvngx.dll method | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/ICARUS) |
| Lords of The Fallen (2023) | v1.1.430 | 0.70-0.90 | nvngx.dll method | ✅     | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Lords-of-The-Fallen) |
| Jurassic World Evolution 2                      | 1.9.0 (latest) | 0.80 | DLSSTweaks method + Spoofer Injection | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Jurassic-World-Evolution-2) |
| Jusant                      | v1.02.1431188/v1.04 (xbox store) | 0.60-0.90 | both methods | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Jusant) |
| Layers of Fear Remastered   | 1.6.1 | ❓ | nvngx.dll method | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Layers-of-Fear-Remastered) |
| Marvel's Midnight Suns        | June 2023 Update   | 0.90       | universal, dbghelp.dll        | ✅ |   ✅  | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Marvel's-Midnight-Suns) |
| Microsoft Flight Simulator 2020 | ❓   | ❓         | ❓                       | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Microsoft-Flight-Simulator-2020) |
| Need for Speed Unbound | Vol 5 | 0.70-0.80     | nvngx.dll method | ✅ | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Need-for-Speed-Unbound) |
| Ratchet & Clank: Rift Apart | v1.922  | 0.50-0.90         | DLSSTweaks ini method  | ✅     | ✅          | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Ratchet-&-Clank:-Rift-Apart) |
| Remnant 2        | 400,313 (latest) | 0.80 | nvngx.dll method | ✅ | ❓ |  |
| Returnal        | April 25th Patch (11083317)   | 0.90       | universal, version.dll       | ✅ |   ❓  |  |
| RoboCop - Rogue City        | Ptach #03 (latest)| 0.80 | nvngx.dll method | ✅ | ❓ |  |
| Sackboy: A Big Adventure        | March 30th Patch | 0.90 | universal, winhttp.dll | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Sackboy:-A-Big-Adventure) |
| Slender: The Arrival        | newest  | 0.41       | DLSSTweaks ini method  | ✅     | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Slender:-The-Arrival) |
| Spider-Man Remastered       | v2.1012.0.0 (latest)  | 0.50-0.90   | both methods  | ✅     | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Spider%E2%80%90Man-Remastered) |
| Spider-Man: Miles Morales   | v1.1130.0.0 and later  | 0.70-0.91  | both methods  | ✅     | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Spider%E2%80%90Man:-Miles-Morales) |
| STAR WARS Jedi: Survivor    | 7.5     | 0.60-0.80       | DLSSTweaks ini method  | ✅     | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/STAR-WARS-Jedi:-Survivor) |
| Starfield                   | newest  | 0.81-0.90         | both methods           | ✅     | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Starfield) |
| The Talos Principle 2       | 1.0.2 | 0.60-0.90  | nvngx.dll method | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/The-Talos-Principle-2) |
| The Witcher 3 NextGen       | 4.04 (latest)    | 0.60-0.90       | both methods      | ✅     | ✅          | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/The-Witcher-3-NextGen) |
| Warhammer 40000: Darktide   | 1.2.1763.0 (Xbox store) | 0.90 | nvngx.dll method | ✅     | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Warhammer-40000:-Darktide) |
| Witchfire | latest | 0.90 | nvngx.dll method | ✅     | ❓ |  |
| Like a Dragon 8: Infinite Wealth | latest | 0.90 | both methods | ✅     | ✅ |  |

<h1>Unofficial DLSSFG implementation</h1>

| Game                        | Game Version | Mod version | Mod install | FrameGen Works | Ingame HDR | Details                                   |
|-----------------------------|---------|-------------|-------------|-------|------------|----------------------------------------------------------------------|
| Assassin's Creed Mirage| latest | 0.90 | nvngx.dll method | ✅     | ❓ | |
| Elden Ring                  | 1.10 (latest) | 0.50-0.90 | nvngx.dll method | ✅ | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Elden-Ring) |
| Ghostrunner 2               | 0.40183.400 (latest) | 0.90 | both methods | ✅ | ✅ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Ghostrunner-2) |
| Lies of P                      | 1.4.0.0 (latest) | 0.90 | both methods | ✅ | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/lies-of-p) |
| Portal: Prelude RTX | RTX Remix Version: v1.9.3 (latest) | 0.50-0.80          | both methods            | ❌     | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Portal:-Prelude-RTX) |
| Red Dead Redemption 2| 1436.28 | 0.80 | nvngx.dll method | ✅     | ❓ | [Click](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Red-Dead-Redemption-2) |
