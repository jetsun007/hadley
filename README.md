# Hadley: the Moon, in Falcon BMS

We wanted to see whether BMS would hold up on the Moon. So we tried.

Hadley is a theater for Falcon BMS 4.38.2: a square of the Moon 1,024 km wide, centred on Hadley Rille, where Apollo 15 landed in July 1971. The ground comes from real measurements of the Moon, and the lower half of the lunar module, the part that stayed there, stands where it landed.

![Take-off from Hadley, with the rocket on its pad](takeoff.jpg)

## What you'll find

- **The real ground.** Heights from SLDEM2015, a map of the Moon with a point about every 60 m, by NASA's LOLA team and JAXA's Kaguya team. Hadley Rille, Mons Hadley and Hadley Delta are where they should be.
- **Finer light at the landing site.** In a strip of 5 by 29 km around it, the light and shadows come from heights measured every 2 m by the LROC cameras of the Lunar Reconnaissance Orbiter. The ground picture itself has a point about every 16 m.
- **The lower half of the lunar module**, the part that stayed on the Moon, from NASA's own 3D model, at the Apollo 15 landing site.
- **The Earth, high in the black sky.** Look up: it is there in missions Hadley-5 to Hadley-8.
- **Stars** from the HYG catalogue.
- **Two runways on the plain**, to take off from and to land on. We have done both.
- **A rocket on its launch pad**, next to the base, drawn by us.

## What it isn't (yet)

- The sunlight is painted on the ground: the Sun is low in the east, and the shadows don't move. Your aircraft doesn't get that light, so it stays dark.
- Close to the ground, away from the landing site, the ground gets blurry.
- The flight model is untouched. Your F-16 flies in Earth air and Earth gravity. It doesn't know.
- The pebbles and small craters next to the runways and the module are ours. A few deep craters far away are filled flat.
- BMS needs its 5,999 Korean places, so they are still there. Nearly all are parked in the north-east corner, more than 600 km from the module. One became our base, and one airfield, Dalian, still shows on the map 93 km away.
- The theater picture, the menu banner, the small map and the tower's name (Kalma) are still Korean. The mission map says "Map Source: SkyVector.com": BMS writes that line by itself. Our map is made from the NASA and JAXA data below.

## How it held

The first time, the AI F-16 took off well, then dived into the plain at exactly 1,000 ft above the ground, every time. Our runway was at 10,000 ft. We lowered the whole Moon by about 2.5 km, and it climbed.

On our PC (GTX 1080 Ti, 11 GB), 60 frames per second everywhere we measured, which is probably our screen's limit. The card held 8 to 9 GB, other programs included. We haven't tried an 8 GB card.

## Install

1. Download the package and unzip it in a folder of your choice. Not inside the BMS folder.
2. Close Falcon BMS.
3. Double-click `Install.cmd` and answer the question.
4. Start BMS, open the Theater page, choose Hadley and click OK. BMS closes: start it again. (The BMS launcher can also choose a theater; we haven't tried it with Hadley.)

It needs Falcon BMS 4.38.2 with its original Korea files (if a mod changed the ones Hadley uses, the installer stops and names them), and about 10 GB free on the BMS disk. The download is about 1 GB. The first installation takes two to fifteen minutes.

If Windows shows a blue warning, that is because the package is not signed. You can read everything it does: `Hadley.ps1` and `Hadley.cs` are plain text.

**To fly:** Tactical Engagement, SAVED, choose a mission, COMMIT. In `Hadley-7-decollage` you start on the runway: take aircraft no. 2, and the game flies no. 1. In `Hadley-8-approche` you start in the air, 18 km from it. `Hadley-1` to `Hadley-6` start in the air too, to look around. Fly these missions: the Moon is made for the night sky of BMS, and by day the ground is plain grey.

**If your BMS is new:** BMS makes a few files by itself at its first flight. If they are not there yet, Hadley is installed without them and the installer says so. Fly once in Korea, close BMS, and run `Install.cmd` again.

**If something stops it:** start `Install.cmd` again: it goes on from where it was.

The runways, taxiways and frequencies are on one page to print: [airfield card](hadley-airfield-card.pdf).

**To remove it:** first, in BMS, open the Theater page, choose Korea and click OK. BMS closes. Then double-click `Remove.cmd`. Your saved missions and the files you changed are first copied to `Data\Hadley saved files`.

**What it touches:** `Data\Add-On Hadley`, `Data\Hadley installer`, and one line in `Data\TerrData\TheaterDefinition\theater.lst`, taken away by `Remove.cmd`. `Data\Hadley saved files` appears only if you have files to keep. Nothing else. No file of Falcon BMS is in the package: what comes from BMS is linked, copied or rebuilt from your own BMS.

## Coming next

A guided flight around the valley, stop by stop. We are working on it.

## Credits

- Ground: SLDEM2015, NASA's LOLA Team and JAXA's SELENE/Kaguya Team; Barker et al. 2016, Icarus 273, 346-355. Modified.
- Pictures of the Moon (LROC WAC) and fine heights at the landing site (LROC NAC): NASA/GSFC/Intuitive Machines. Modified.
- Lunar module, lower half: NASA 3D Resources, NASA. Modified.
- Earth: "We acknowledge the use of imagery provided by services from NASA's Global Imagery Browse Services (GIBS), part of NASA's Earth Science Data and Information System (ESDIS)." Blue Marble: NASA. Modified.
- Stars: HYG database 4.4, astronexus (https://codeberg.org/astronexus/hyg), CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Modified. The file made from it, Star.dat, stays under the same licence.
- NASA and JAXA do not endorse this theater.
- Hadley is not made by Benchmark Sims. Falcon BMS is their work: thank you.

Made by Didier, with Claude doing much of the digging and the scripts.
