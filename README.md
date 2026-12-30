<div align="center">

# HITMAN World of Assassination · Looney Multiplayer

Play HITMAN with up to three friends or join a public lobby.

Windows · Steam · Closed testing

[![Join the Looney Mods Discord](https://img.shields.io/badge/Join_our_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/rampKvFRWr)

[![HITMAN Co-op by Looney Multiplayer · 48-second looping trailer](images/hitman-co-op-trailer.webp)](https://raw.githubusercontent.com/LittleLooney/Hitman-WOA-Co-oP-MOD-LittleLooney-/main/videos/HITMAN-Co-op-Trailer.mp4)

**[Download the HITMAN Co-op trailer with sound](https://raw.githubusercontent.com/LittleLooney/Hitman-WOA-Co-oP-MOD-LittleLooney-/main/videos/HITMAN-Co-op-Trailer.mp4)** · 0:48 · MP4 · 8 MB

![HITMAN’s Co-op tab with Find Lobbies, Create Lobby, My Party and Co-op Settings](images/co-op-menu.webp)

*Development preview · Open the Co-op tab between Featured and Live.*

[Public lobbies](#finding-and-hosting-lobbies) &nbsp;·&nbsp; [Game modes](#game-modes) &nbsp;·&nbsp; [Freelancer](#how-freelancer-works) &nbsp;·&nbsp; [Get started](#start-playing) &nbsp;·&nbsp; [Known issues](#known-issues) &nbsp;·&nbsp; [Report a bug](#report-a-bug)

</div>

I started working on this mod because I wanted to play HITMAN with my girlfriend. We still test it together, and comparing what we see on our screens is how we catch a lot of the sync issues.

You can split up in Story missions or join a friend's Freelancer campaign. Looney Launcher finds HITMAN, installs the SDK and the mod, and handles updates and repairs.

**The mod is still in closed testing.** Even public lobbies require a tester role and a matching build. [Join the Discord](https://discord.gg/rampKvFRWr) for testing updates or [follow the setup instructions](#start-playing) if you already have access.

<a id="find-your-kind-of-crew"></a>

## Finding and hosting lobbies

![Create Lobby with Story, Friends only and four players selected, plus optional playstyle tags](images/create-lobby.webp)

In **Find Lobbies**, search by mission, host, or lobby name. You can see how many spots are open and filter by mode or tags like **Silent Assassin**, **Stealth**, **Casual**, and **Beginners Welcome**. The list refreshes every 30 seconds while it's open. You can also refresh it yourself.

In **Create Lobby**, pick a mode, name the lobby, and set the party size to 2–4 players, including yourself. Choose **Private**, **Friends only**, or **Public**. You can invite friends through Steam, share a lobby code, or open the remaining spots to other testers without starting over.

<a id="choose-your-mission"></a>

## Game modes

Open **My Party** to pick a mission. Under **Play with Friends**, you can create a friends lobby, find Steam friends, or enter a lobby code.

![My Party showing the Story mission browser with Arrival selected, a mission preview and Steam friend controls](images/my-party.webp)

| Mode | How it works | Testing status |
| --- | --- | --- |
| Story | The host picks the mission and difficulty. Each player chooses a loadout. | Tested in co-op |
| Freelancer | Guests join the host's campaign through Peacock. | Tested in co-op, still experimental |
| Contracts | Find a contract by ID or browse featured contracts. Check that everyone has access before choosing loadouts. | In development |
| Live Elusive Targets | Everyone needs an available attempt and has to confirm Play in HITMAN. | In development |
| Elusive Target Arcade | Pick a collection and check that everyone has access to the same level. | Solo launch tested. Co-op testing pending. |

Build **0.2.208** listed 42 Story entries and 19 Freelancer territories, including missions we hadn't tested together yet. Story covers the trilogy, bonus missions, Patient Zero, Special Assignments, and The Sarajevo Six. What's available depends on your build and testing channel.

<a id="bring-backup-to-a-showdown"></a>

## How Freelancer works

Guests use a temporary Peacock profile to load the host's campaign. Everyone sees the same territories, alerted locations, targets, and mission objectives. Your own campaign stays separate.

Each guest gets a copy of every gun on the host's safehouse wall. If you both want to bring the same rifle, take it from your own wall before you travel. The host keeps the originals. The usual loadout, capacity, and gear loss rules still apply.

During a Showdown, you can split up and share clues about suspects. There are 23 options covering appearance, habits, and meeting types. Back at the safehouse, check the next assignment together. Each player decides when to travel.

[Set up a Freelancer guest session](#freelancer-co-op)

## Playing together

[![Early co-op gameplay showing two players moving through a backstage corridor](images/coop-preview.webp)](https://www.reddit.com/r/HiTMAN/comments/1y7eyqt/hitman_multiplayer_mod_update_contracts_silent/)

**[▶ Watch the full 3:17 gameplay video on Reddit](https://www.reddit.com/r/HiTMAN/comments/1y7eyqt/hitman_multiplayer_mod_update_contracts_silent/)**  
*Early development build · Contracts and Silent Assassin update*

In Dartmoor, one player can look for the case file while another goes after Alexa Carlisle. Where the mission allows it, you can pick different starting points and loadouts.

- **Teammates** show up on the map. Optional outlines and activity labels help you see who's climbing, changing disguises, getting frisked, or dragging a body. Each player can customize their HUD.
- **Key sharing** lets teammates use supported keycards that someone else picked up. You can turn it on in Party settings.
- **Guards and civilians** can investigate distractions while another player slips past. You can also watch a teammate take down a guard, drag the body away, and hide it. Some animations and hiding spots still have [sync issues](#known-issues).
- **Shared objectives** include the New York data core and the clues in Whittleton Creek.
- **Pausing and leaving** work across the party. You can pause together and follow a teammate through an eligible exit, or disable exit following and leave separately.
- **The debrief** shows mission time, targets, kills, and knockouts. The team feed can update who got credit when more information comes in. HITMAN determines the Silent Assassin rating.

## Start playing

You’ll need a Windows PC, Steam running, a supported copy of HITMAN World of Assassination with access to the mission you want to play, and Looney Launcher from the closed testing channel.

1. **Sign in with Discord.** Select **Closed Testing**, confirm your game folder, and approve the initial setup.
2. **Click Play.** Looney Launcher checks compatibility, verifies signed downloads, and repairs managed files. Leave it running while you play.
3. **Open Co-op.** Choose **Find Lobbies** to join a public game or **Create Lobby** to host. You can also accept a Steam invite. For Story, the host picks the mission and difficulty. Each player chooses a loadout and readies up.

Already have an older standalone copy of the co-op mod? Disable it before your first launch. For future sessions, the launcher takes care of updates.

## Freelancer co-op

For a shared campaign, the host plays on their chosen test campaign and the guest uses a separate temporary Peacock profile.

**Use a disposable test campaign while Freelancer is experimental.** Stop before traveling if you see a personal profile warning or if the targets or campaign boards don't match.

1. The **host** selects **Play**. The **guest** selects **Play as Freelancer Guest** in Looney Launcher before starting HITMAN.
2. Join the same multiplayer party. The host can already be in the safehouse or enter after the party forms.
3. From the main menu, the guest selects **Sync & Join** once. Allow up to five minutes for the host’s safehouse and campaign data to become available.
4. Compare the territory, targets, objectives, and Showdown suspects. Check your loadout on each PC, then confirm the plan and travel together.

If the host changes the destination, wait for the updated plan before confirming again.

## Known issues

**Crashes have been rare in our playtests**, including when loading missions, saving, and changing scenes. We’ve also returned to the menu and restarted missions together in the same session. Freelancer travel is one transition we’re still testing closely.

| What you might see | What to check |
| --- | --- |
| A guard takes a different route or skips an animation | Compare both screens during the same interaction, especially in crowds or combat. |
| A locker closes but the body shifts or clips outside | Check the container again after ten seconds and compare both players’ Instinct views. |
| A teammate’s item looks right but behaves differently | Gunfire, explosive effects, scripted gadgets, and briefcase contents still have gaps. Check what each player saw, heard, and could interact with. |
| The team feed and Silent Assassin indicator disagree | Record both HUDs and the action immediately before the change. A team feed entry alone doesn’t establish a scoring error. |
| Freelancer stalls or a player exits during travel | Note who left the safehouse first, how long the other player waited, and whether HITMAN closed or the party disconnected. |

## Report a bug

If your screens disagree, **collect diagnostics on each affected PC before starting another mission**. Reports from the same moment help identify where the games diverged.

Open **Collect Diagnostics** in Looney Launcher. Use the private reporting option if your role has access. Keep diagnostic archives, account details, and personal saves out of public issues.

```text
Game, launcher, and multiplayer versions:
Mode, mission, and location:
Host or guest / who acted first:
What the host saw:
What the guest saw:
How to reproduce it:
Approximate time and time zone:
Support code, if shown:
```

## About the project

Looney Multiplayer is an unofficial, closed-source co-op mod for HITMAN World of Assassination created by **Little Looney**. This repository is the public home for player documentation and testing information. Test builds are distributed through Looney Launcher.

<p align="center">
  <a href="https://www.reddit.com/r/HiTMAN/comments/1xbwk8u/multiplayer/"><img src="images/prototype-0.png" height="255" alt="Early Player 2 pose test on the Paris red carpet"></a>
  <a href="https://www.reddit.com/r/HiTMAN/comments/1xdu7zr/multiplayer_update_on_my_progress/"><img src="images/prototype-1.jpg" height="255" alt="Two players facing each other at the Paris gates in an early synchronization test"></a>
</p>

*Early development builds · Select either screenshot to read the original post.*

The first thing I got working was [Player 2 standing on the red carpet in Paris](https://www.reddit.com/r/HiTMAN/comments/1xbwk8u/multiplayer/). By [the next update](https://www.reddit.com/r/HiTMAN/comments/1xdu7zr/multiplayer_update_on_my_progress/), we could see each other move, knock out guards, and take down targets. The animations still had a mind of their own.

Built with [ZHMModSDK](https://github.com/OrfeasZ/ZHMModSDK) by **Orfeas Zafeiris (OrfeasZ)** and contributors. Looney Mods maintains its own compatibility changes. Experimental Freelancer support uses [The Peacock Project](https://github.com/thepeacockproject/Peacock).

## Thanks to our Twitch playtesters

Thanks to [**Sephiroth333**](https://www.twitch.tv/sephiroth333), [**VoidAspect220**](https://www.twitch.tv/voidaspect220), and [**GrogTheBountyHunter**](https://www.twitch.tv/grogthebountyhunter) for taking early builds live on Twitch. You tried routes I hadn’t thought of, pulled off Silent Assassin together, and showed me where the mod needed work.

Thanks to everyone in closed testing for helping reproduce issues from both sides of a mission.

Looney Mods is unofficial and is not affiliated with or endorsed by IO Interactive, the ZHMModSDK team, or The Peacock Project. Third-party projects retain their respective licenses and notices.
