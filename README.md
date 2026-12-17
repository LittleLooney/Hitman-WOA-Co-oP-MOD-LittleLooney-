# Looney Multiplayer for HITMAN World of Assassination

**One mission. Two plans. Somebody forgot to hide the body.**

Looney Multiplayer is an unofficial co-op mod for HITMAN World of Assassination on Windows. Invite a friend through Steam, split up across a Story mission, or join the host’s Freelancer campaign and help them through a Showdown.

> [!IMPORTANT]
> **Closed testing** · Each player needs an authorized Discord account and a matching build from Looney Launcher. This page is public, but access to the test builds is limited to approved testers.

[Start playing](#start-playing) · [Freelancer co-op](#freelancer-co-op) · [Known issues](#known-issues) · [Report a bug](#report-a-bug)

## What can we do together?

One player walks into a restricted area in disguise while the other watches the guards. When a patrol turns the corner, your partner creates a distraction. You slip through the door, finish the objective, and head for the exit. If things go sideways, you’ve got backup.

| Feature | How it plays |
| --- | --- |
| **Story co-op** | Take different routes, divide up targets, and coordinate mission objectives and extraction. |
| **Steam lobbies** | Keep your party private with Steam invites or a join code. Browse public lobbies by mode, tags, and available player slots. Public visibility still requires test access. |
| **Teammate actions** | Follow your partner’s movement, see their disguise and held equipment, and turn on teammate names to see what they’re doing. |
| **Guards and civilians** | Watch NPC patrols and reactions to distractions. Both players can draw attention, so check where the guard went before making your move. |
| **Bodies and evidence** | Coordinate knockouts, drag bodies out of sight, hide them in containers, and keep track of security cameras. |
| **Team feedback** | Follow eliminations and reported causes in the team feed. HITMAN’s own HUD and mission results determine your Silent Assassin rating. |

## Start playing

### What each player needs

- A Windows PC with a supported Steam installation of HITMAN World of Assassination and access to the mission you plan to play.
- Steam running, an internet connection, and a Discord account with the appropriate Looney Mods testing role.
- Looney Launcher from the closed testing channel.

### Your first Story mission

1. **Sign in.** Open Looney Launcher, sign in through Discord, and select **Closed Testing**.
2. **Check for updates.** Confirm the game location and approve setup. The launcher manages the required SDK and multiplayer files, checks compatibility, and repairs missing or outdated files.
3. **Compare versions.** Make sure everyone has the same multiplayer build. Disable any older standalone copy of the co-op mod.
4. **Launch the game.** Each player selects **Play** in Looney Launcher. Keep the launcher running during the session.
5. **Form your party.** The host creates a Story lobby. Friends accept a Steam invite, enter the join code, or find the public lobby in the browser.
6. **Choose a mission.** Let everyone finish loading before you split up. For your first run, pick a map you both know well.

## Freelancer co-op

**Experimental · Uses Peacock**

Help a friend work through their campaign, from the safehouse board to the next territory. The host chooses the destination. The guest joins through a temporary Peacock profile designed to keep the host’s campaign separate from the guest’s personal progress.

> [!WARNING]
> Use a disposable test campaign while Freelancer is experimental. If you see a personal profile warning, different targets, or a different campaign board, stop before traveling.

1. The **host** selects **Play**. The **guest** selects **Play as Freelancer Guest** in Looney Launcher before starting HITMAN.
2. Join the same multiplayer party. The host can already be in the safehouse or enter after the party forms.
3. From the main menu, the guest selects **Sync & Join** once. Allow up to five minutes for the host’s safehouse and campaign data to become available.
4. Compare the territory, targets, objectives, and Showdown suspects. Check your loadout on each PC, then confirm the plan and travel together.

If the host changes the destination, wait for the updated plan before confirming again.

## Known issues

| What you might see | What to check |
| --- | --- |
| A guard takes a different route or skips an animation | Compare both screens during the same interaction, especially in crowds or combat. |
| A locker closes but the body shifts or clips outside | Check the container again after ten seconds and compare both players’ Instinct views. |
| A teammate’s item looks right but behaves differently | Gunfire, explosive effects, scripted gadgets, and briefcase contents still have gaps. Check what each player saw, heard, and could interact with. |
| The team feed and Silent Assassin indicator disagree | Record both HUDs and the action immediately before the change. A team feed entry alone doesn’t establish a scoring error. |
| Freelancer stalls or a player exits during travel | Note who left the safehouse first, how long the other player waited, and whether HITMAN closed or the party disconnected. |

## Report a bug

If your screens disagree, **collect diagnostics on both PCs before starting another mission**. Two reports from the same moment help identify where the games diverged.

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

Looney Multiplayer is an independent, closed-source project by **Little Looney**. This repository is the public home for player documentation and testing information. Test builds are distributed through Looney Launcher.

Built with [ZHMModSDK](https://github.com/OrfeasZ/ZHMModSDK) by **Orfeas Zafeiris (OrfeasZ)** and contributors. Looney Mods maintains its own compatibility changes. Experimental Freelancer support uses [The Peacock Project](https://github.com/thepeacockproject/Peacock).

Thanks to everyone in closed testing for helping reproduce issues from both sides of a mission.

Looney Mods is unofficial and is not affiliated with or endorsed by IO Interactive, the ZHMModSDK team, or The Peacock Project. Third-party projects retain their respective licenses and notices.
