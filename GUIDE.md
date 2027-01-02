# Dova Locks 1.25 guide

[Quick start](https://github.com/VariantCreator/Dova-Locks/blob/main/README.md)

## Get started

Close ICARUS. If you host the server, stop it and back up your prospect and both A/B lock saves. Put `Dova-Locks_P.pak` in `Icarus/Content/Paks/mods`, creating the mods folder if needed. Replace the old PAK and keep one active copy. **The server and every player need the same Week 265 build of Dova Locks 1.25 and a compatible mod list.**

For a regular lock, look at a supported door, window, container or bench. Hold **Shift**, then hold your **Interact key**. That's F by default, or your custom key. Set four digits and use **Link connected base** to protect the connected structure.

Doors added to a linked base save their link as soon as the base picks them up. To switch to just one locked door, remove the base lock and set a PIN on that door. You can do this right away.

If a lock was already lost, check who owns the door before setting a new PIN. This update can't recover an erased PIN.

## Joining a server

Dova Locks gives your game up to two minutes to reply. The check finishes as soon as your game responds. If the server's message reaches your game, look for **Base Locking System** on the title screen.

- **DL001** means your version doesn't match. Close ICARUS, replace your PAK with the host's version and restart the game.
- **DL002** means the server didn't receive your reply in time. Try reconnecting. If it happens again, check with the host that you're both using the same file.

If your game doesn't receive a reason, you'll see the usual ICARUS message. Other connection timeouts still apply.

## Base settings

Open a lock or Ward menu and expand **Base Settings**. The owner or a co-owner can turn on either option for that base and its joined Wards. Both start off.

- **Auto-close doors** shuts an open door after five seconds.
- **Craft from shared storage** lets a bench use ingredients from shared chests in the same base. Under **Required Elements**, each ingredient shows the amount available and the amount needed for the selected batch. For example, `170/120` means you have 170 stone and the recipe needs 120. The bench skips private chests, including your own.

### Change one door or chest

If you're the owner or a co-owner, hold **Shift**, then hold **Interact** on the door or chest and open **This Object**.

- Under **Auto-close This Door**, pick **Base** to follow the base setting, **Off** to close it yourself, or **5 s**, **15 s** or **30 s** for a separate timer. You can give one door a timer even if auto-close is off for the base.
- Turn on **Reserve from shared crafting** to keep a shared chest's supplies out of recipe counts and crafting. Everyone who could open it still can.

## Players and sharing

If a lock won't open, try **Lock → Refresh Access**. The server checks your current permissions on that object. If it doesn't reply, try again or reconnect.

Only the claim owner can add players or assign roles. In **Players**, choose a known player or enter their 17-digit Steam ID. Pick a role and a duration, then select **Add Player**. You can add someone while they're offline, even if they've never entered the PIN.

Choose **30 minutes**, **1 hour**, **24 hours** or **Permanent access**. The timer keeps running while they're offline. Changing their role keeps the same end time. A temporary grant won't replace an existing permanent role. To restore a removed player, choose **Permanent access**.

Changing a PIN keeps assigned roles across joined Wards. Anyone who got access by entering the old PIN needs the new one. Older saves didn't record how an Associate got access. To keep an existing Associate through future PIN changes, assign their role once in **Players**.

The owner of the lock protecting a door, chest, or bench can open **This object**. Keep normal permissions, add selected Steam IDs, or choose **Everyone**, then save. Shared doors can be opened and closed. Shared chests and benches allow use and taking items. Moving, pickup and lock controls still require normal permissions. Private chests stay private unless their own owner chooses to share them.

The people icon and **Public use** label identify objects shared with everyone. Removed players stay blocked. Changing the controlling PIN or owner resets object sharing.

As the Ward owner, open **Shared Objects → Load List** to review shared doors, chests and benches across your base and joined Wards. Choose an entry and click **Stop Sharing Selected Object**. Players keep the access their normal base roles allow. Private locks stay separate.

## Dova's Ward

Learn **Dova's Ward** beside Flow Meter in Tier 4 and craft it at a Fabricator or Manufacturer. If you learned Flow Meter on an earlier version, learn Dova's Ward to craft more. Place the Ward and **tap Interact** to use its screen. A new PIN turns protection on. Owners and co-owners can set its radius from **1 to 60 m**, name it, and show or hide the boundary.

Mission gates and structures stay open. Place the Ward far enough from a mission outpost that its radius clears the mission structures. The same rule applies when you reactivate a Ward or expand its radius.

A new Ward on your own linked base reuses its PIN and access. Changes to shared access carry across both. An existing linked base remains protected beyond the Ward radius, and removing the Ward lock does not remove that separate base lock. The menu tells you when it is still active.

Use **Check Protection** to see protected pieces in green and unprotected pieces in red. Choose **Show Gaps Only** to highlight just the unprotected pieces. Owners and co-owners can scan within 70 m for 12 seconds. The scan covers up to 256 structures, 256 placed items and 128 utility lines, including bends and junctions. If you hit a limit, the menu warns you. Unmarked pieces may simply be beyond the scan limit.

Pipes and wires inherit protection from connected protected devices. Loose sections are not protected simply by sitting inside a Ward. Show nearby Wards displays boundaries within 150 m. Hiding a boundary does not turn protection off.

The Ward covers your base, placed equipment and loot bags. Mining, chopping trees and dealing with wildlife work normally. Storms still get a vote. Players with the right access can damage their own protected stuff.

## Joined Wards and personal display

Touching Wards with the same owner join their boundaries and share a name and player access. The default limit is three per connected group. Another owner's claim cannot be absorbed. The menu tells you when the group is full.

Each Ward keeps its own PIN. Installing or changing one does not replace the other devices' PINs. A new Ward can still inherit its owner's linked-base PIN when first placed. Removing a Ward lock turns that Ward off and keeps its lock removed until you explicitly install it again. Other Wards, linked base locks and separate private locks keep their protection.

Open **Your Ward Display** for color, opacity and brightness. These settings only change how Wards look on your screen. Joined Wards have one named lock marker on the map.

**Transfer Ownership** is a dropdown in both menus. Confirm the new owner's 17-digit Steam ID to transfer the claim, its linked base and joined Wards. PINs stay unchanged, the previous owner keeps Member access, and other players' private locks stay separate.

## Who can do what?

- **Guests** can repair and use individual doors, chests or benches shared with them.
- **Associates** can also use doors, windows and benches. This is the starting role after entering a PIN.
- **Members** can also use shared storage, build, upgrade, pick up items and remove crops.
- **Co-owners** can also manage locks, base settings and Ward settings.
- **Owners** have full control, including adding players and assigning roles.

Owners and co-owners can give storage a private lock inside a shared base or Ward. Members can put a private lock on chests they placed, even if they got Member access later. Restoring or relinking the base keeps each private chest's owner, PIN and access list. If an older chest has no recorded placer, someone with pickup permission needs to pick it up so the Member can place it again.

## Server admins

Use the game's `/AdminLogin` with the server admin password, reopen lock controls and choose **Server Admin**. Stand within 5 m of the selected object.

- **Check Player Access** shows what a player can do with the selected object. Search by name or Steam ID. The result excludes temporary admin overrides.
- **Ward Directory** lists loaded Wards. Search by Ward name, owner or Steam ID, or leave the field blank to see them all.
- **Recent activity** can show one claim or the whole server. Filter by failed PINs, ownership changes, permissions or admin actions.

Set **Wards per Connected Base** to 1, 2 or 3, then click **Apply Ward Limit**. If a group already exceeds the new limit, split it before lowering the setting.

The opening override lets you open protected objects in the selected claim for five minutes. Damage, pickup and building still require normal permissions. The panel shows the lock, its owner and the time left. Choose **End My Override** to stop it early.

PIN recovery, disabling a Ward and removing a selected lock require confirmation. Switching locks clears that confirmation. Removing or disabling the selected protection also ends your opening override. Other locks may still protect the area. The activity log leaves out PINs and passwords.

## Saves and support

The host holds the world's lock saves, usually under `%LOCALAPPDATA%/Icarus/Saved/SaveGames`. Look for `DovaLocks_..._A.sav` and `_B.sav`. Some server hosts use a different Saved folder.

Stop the server before editing. For a remote server, download both saves, edit them with the Organizer, then upload both replacements. Editing a client's local files does not edit a remote server.

## Other mods

Dova Locks works on its own. If you also use [Pickup and Move 1.0 by BuggyGames](https://www.nexusmods.com/icarus/mods/338), keep both original mods and add `Dova-Locks-PickupMove_1_P.pak` from the [1.1.6 compatibility ZIP](https://github.com/VariantCreator/Dova-Locks/releases/tag/v1.1.6). Keep its filename and remove it if you uninstall Pickup and Move.

Moving an object requires pickup permission. Opening storage still uses the normal access rules, including private chest access lists.

Other mods can conflict if they replace the same game assets. Game updates may require a mod update.

[Report a problem](https://github.com/VariantCreator/Dova-Locks/issues) with your version, what happened and any other mods involved. Logs and screenshots help. A screenshot of your PIN helps the wrong people, so leave that out.

Unofficial community mod. ICARUS belongs to RocketWerkz.
