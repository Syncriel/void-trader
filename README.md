# Void Trader

A space trading game for the PS Vita: trade between real nearby stars, fight pirates, mine
asteroids, take missions for the powers and factions of a living galaxy, and dock by hand with
spinning stations. An unofficial fan homage to Elite and Frontier.

![Docking at a Halo orbital](images/docking-halo.png)

**Watch the trailer:** [Void Trader on YouTube](https://youtu.be/d2UAO6ZqYh0) (3:36): the living galaxy, a war won by missions, combat, mining and all three graphics modes.

[![Void Trader trailer](images/trailer.jpg)](https://youtu.be/d2UAO6ZqYh0)

**This repository holds releases only.** Download the game from the
[latest release](../../releases/latest), or with VitaDB Downloader on your Vita. The game's source code
is not published, and pull requests aren't accepted.

## What's in the game

- 1,000 real star systems out to about 52 light years: the 100 nearest are the settled heart, each with its
  own economy, planets, gas giants, asteroid belts and six kinds of station; past them a ring of frontier
  worlds, then hundreds of empty systems with rich belts, stars you can't always scoop, rising danger, three
  dead zones and a fuel tender if you run dry. A 3D galaxy map with filters, trade routes, a star finder
  and favourites.
  A tank of fuel lasts several jumps, and a plotted route shows where you'll need to refuel.
- A living galaxy: three rival powers and the independents, with factions in every system that fight
  wars, hold elections, boom, bust and expand week by week. Your missions and trade change who rules.
- Conflict zones: in a system at war, fly to its battles, choose a side, fight alongside its ships and
  earn combat bonds; your wins move the war, and the battles you skip are fought without you.
- Capital ships: in the biggest battles of a war between the powers, a 1,600 m battlecruiser,
  dreadnought or carrier holds the line or jumps in mid-fight, launching its side's ships; sometimes
  both sides bring one and they trade broadsides. Bring down its heat relays and its shield falls; break
  its hull for a combat bond while its turrets fire back. Battles fly in wings, so you fight alongside
  your side instead of drawing every enemy.
- Trading, a bulletin board of missions (deliveries, couriers, passengers, bounty hunts), smuggling,
  reputation with every faction, and a news feed of what's happening near you.
- Newtonian flight, docking by hand (or with a docking computer), lasers, an autocannon, missiles and
  chaff, power management, ranked pirates and police, interdictions, and mining with lasers and charges.
  In big fights, a hostiles-only filter and auto target by threat or by wing; stay out of a battle and
  you can still join it before it's decided.
- Ranks for combat, trade and exploration, past ELITE to APEX, PARAGON and MYTHIC, each marked by a
  ceremony once you dock; reach MYTHIC on all three to be SOVEREIGN.
- 27 ships to buy, outfit, paint and name; a cockpit with holograms of your ship and your target.
- Six languages (from v1.6.8): English, plus German, French, Spanish, Italian and Brazilian Portuguese
  as first drafts made with AI. Some lines will be clumsy or wrong: corrections and new languages are very
  welcome, see [Translating Void Trader](translations/). From v1.6.9, Settings > Copy for editing puts a
  language's file in your save folder so you can try your corrections on your Vita.
- Three graphics modes: Classic wireframe, Enhanced, and Ultra with painted ships and stations, docking
  hangars and planet surfaces down to low orbit.

| | |
|---|---|
| ![The target hologram in a fight](images/target-hologram.png) | ![Low orbit over an earth-like world](images/low-orbit.png) |
| ![A docking hangar](images/hangar.png) | ![The galaxy map's POWERS tab](images/galaxy-powers.png) |

![A HIGH intensity conflict zone](images/conflict-zone.png)

![Firing on a capital ship's shield while its relays stand](images/capital-fight.png)

![Two capital ships face off over a battle](images/capital-ships.png)

![The 1,000-star galaxy map, with the dead zones in red](images/galaxy-1000-stars.png)

![A fuel tender comes out to you in an empty system](images/fuel-tender.png)

![A station market](images/market.png)

## The living galaxy

The galaxy doesn't wait for you. Powers and factions compete for every system, week after week, and what
you do (the jobs you take, the goods you sell, the wars you fight in) decides which way it goes.

![A galaxy that lives](images/living-galaxy-1-a-galaxy-that-lives.jpg)
![Reading the galaxy: which screen tells you what](images/living-galaxy-2-reading-the-galaxy.jpg)
![Turn the tide: missions, trade, bounties and crime](images/living-galaxy-3-turn-the-tide.jpg)
![War: conflict zones, from finding a war to holding the zone](images/living-galaxy-4-war.jpg)
![Defend and hold: frontiers, expansion and standing](images/living-galaxy-5-defend-and-hold.jpg)

## Roadmap

What's being worked on now, what's next and what's further off. There are no dates: plans change with
play-testing and players' feedback. Each release lists its changes on the [releases page](../../releases).

![The Void Trader roadmap: released, in testing, now, next and later](images/roadmap.png)

## Report a bug or suggest a feature

Found a bug, or have an idea? Open an issue with one of the forms:

- [Report a bug](../../issues/new?template=bug_report.yml): include the version and build from the title screen.
- [Suggest a feature](../../issues/new?template=feature_request.yml): check the roadmap above first.
- [Offer a translation](../../issues/new?template=translation.yml): corrections to a language, or a new one. The [translation guide](translations/) explains how.

From v1.5.8 you can also do it from the game: the pause menu's REPORT A BUG OR IDEA button shows a QR
code that opens the right form on your phone, with the version already filled in.

You need a GitHub account, and issues are public. New reports are read every week. Thanks for helping.

## Installing

1. Your PS Vita needs homebrew enabled (HENkaku or Ensō) and VitaShell.
2. The game needs Sony's shader compiler, `libshacccg.suprx`, in `ur0:data/` (vitaGL compiles its
   shaders on the Vita). Most vitaGL games need it, so you may have it already; if not, extract it
   once with a tool such as ShaRKF00D. Without it the game won't start.
3. Download `voidtrader-vX.Y.Z.vpk` from the latest release.
4. Copy it to your Vita (for example over USB or FTP with VitaShell) and install it from VitaShell.
   VitaShell will warn that "this package requests extended permissions". That is expected: the
   game is built as an "unsafe" homebrew, like most vitaGL games, because it loads the shader
   compiler from `ur0:data/` in step 2. It doesn't use the extra access for anything else, and it
   only writes its own saves and settings. Press Cross (Yes) to continue.
5. Void Trader appears on the home screen. Your saves are kept in `ux0:data/` and survive updates.

The Pilot's Manual (`VoidTrader-Manual-vX.Y.Z.pdf`) is on the same release page, and the game has
a Pilot's Handbook in its pause menu.

### Checking for new versions

From v1.6.10 the title screen can tell you when a new version is out. It asks once whether you want
that; you can change it any time in Settings > Updates, or with L on the title screen. When it's on,
once a day and only when the Vita is on Wi-Fi, the game reads one small file, `latest.json`, from this
repository and nothing else is sent. If a newer release is out, a box says so once, with a code to scan
for the download and whether VitaDB Downloader has it yet.

### Your saves and backups

Saves and settings are in `ux0:data/VoidTrader/VoidTrader/` (`save.dat`, `save2.dat`, `save3.dat`
for the three slots, and `settings.dat`). From v1.6.1 the title screen keeps backups for each slot
there too: press R (or tap BACKUPS) to back up or restore one. The game also backs up a commander
by itself before a new version first saves over it, and once a day. Each slot keeps at most seven
backups (newer ones replace older ones), so they never pile up; to remove one, delete its
`slotN_backupK.dat` file with VitaShell. For extra safety you can copy the whole folder to your PC.

**Don't go back to an older version.** An older version can't read a save from a newer one. It shows
the slot as empty, and a new commander saved there replaces yours for good. If VitaDB Downloader offers
an "update" to a lower version number, skip it.

## Made with AI

Void Trader is written with an AI assistant (Claude, by Anthropic): it is "vibecoded". Created by
Syncriel & Claude.ai.

## Licences and notices

- The game: free to download, all rights reserved - see [LICENSE](LICENSE).
- The libraries it is built with (SDL2, vitaGL, vitaShaRK, SceShaccCgExt, math-neon, taiHEN) and
  the font and star data: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and
  [licenses/](licenses).
- Three of those libraries are under the LGPL. Each release has a **relink kit**
  (`voidtrader-relink-kit-vX.Y.Z.zip`) so you can rebuild the game against your own modified
  versions of them; its `README.md` explains how.

## Trademarks

Elite and Frontier are trademarks of Frontier Developments plc. Void Trader is not affiliated with
or endorsed by Frontier Developments. PlayStation and PS Vita are trademarks of Sony Interactive
Entertainment Inc.; Void Trader is unofficial homebrew, not affiliated with or endorsed by Sony.
