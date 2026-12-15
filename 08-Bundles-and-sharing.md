A **Bundle** is the single project package that groups your **Logical Packs** (which become **Mission Packs** in the game), your missions, and any modified maps or custom resources they require.

Click **Bundle** on the top-center mode switcher to open the split workspace: the Bundle manager on the left and **BUILD / TEST** on the right.

---

## Create, open, and save a Bundle

- **Create**: click **New Bundle...**, choose a new `.json` filename inside your project's `output` folder (outside the game folder), and confirm.
  The editor creates a Bundle with one starter pack named `Main`.
- **Open**: click **Open Bundle...**, or double-click a project under **Recent Bundles** on **EDF6 > Start Page...**.
- **Save**: click **Save Bundle**.

---

## Organize packs and missions

Each **Logical Pack** in your Bundle becomes a selectable pack under **Select Game Mode > Offline Mission Mode > Mission Packs** in **EARTH DEFENSE FORCE 6**. **Mod Platform** assigns physical MissionPack slots automatically.

> [!NOTE]
> Inside a single Mission Pack, **EARTH DEFENSE FORCE 6** locks mission #2 until the player clears mission #1. If you want players (or yourself during testing) to launch different missions independently right away, put them in separate **Logical Packs**.

### Edit Bundle and Pack settings

1. Select the root Bundle or a pack in the left Bundle tree.
2. Under **Missions and packs**, expand **Bundle and Pack Settings (edit)**.
3. Fill in the Bundle ID, display name, version, author, or the selected pack's ID and display name.
4. Optionally, enter a multi-line description (up to 500 characters) in **Selected pack: game mode description (optional)**.
   - The game shows this text on the **Select Game Mode** screen across all languages, both offline and online (when left empty, the loader shows the default bundle name and pack ID).
   - Longer descriptions over 500 characters are rejected during validation.
   - Older **Mod Platform 1.0.0** ignores this field and shows the default campaign description instead; **Mod Platform 1.1.0** or newer is required.
5. Click **Apply + Save Bundle/Pack Settings**, then **Publish Bundle...** when ready.

### Weapon, armor and enemy limits of a pack

A pack uses the limits of the base campaign until you change them. To set your own:

1. Select the pack in the Bundle tree.
2. Under **Missions and packs**, expand **Bundle and Pack Settings (edit)** and click **Weapon / Armor / Enemy Limits...**.
3. Change the values for each difficulty and click **Save Limits**. **Campaign Values** brings the campaign's numbers back.
4. Click **Publish Bundle...** again.

| Column | What it does | Where it works |
| --- | --- | --- |
| **Drop, first mission** and **Drop, last mission** | Lowest and highest level of weapons that drop | Offline and online |
| **Online weapon limit** | Highest weapon level allowed | Online only |
| **Online armor limit** | Most armor boxes that count | Online only |
| **Enemy HP**, **Enemy attack** | Percent of the campaign's value for that difficulty | Offline and online |

- The limits are for the whole pack. The first mission uses the **first mission** values, the last one the **last mission** values, and the missions between them go evenly from one to the other. A pack with one mission uses the first value.
- For the same limit in every mission, enter the same number twice.
- `0` in both boxes of a weapon or armor limit means no limit. Online, the game then lets players use everything they have.
- For example, to get weapons of level 85 to 99 in every mission, enter `85` and `99` for both the first and the last mission.
- The drop range is equally wide in every mission of a difficulty, because the game keeps one width. When you change one range, the lowest level of the other mission moves with it.
- The strongest base-game weapon that drops is level 95, and only a few are above 92. If the lowest level is above 95, no weapon drops and the window warns you.
- The armor limit counts armor boxes, and the game shows armor points. Armor points are 200 + 0.56 per box for Ranger and Air Raider, 150 + 0.35 for Wing Diver, 250 + 0.595 for Fencer. A limit of 500 shows as 480, 325 and 547.
- A pack with its own limits shows **[own limits]** in the Bundle tree.
- Every player needs **Mod Platform 1.2.1** or newer. An older version ignores these limits and the pack plays with the campaign's.
- The limits cannot be used together with a donor `CONFIG.SGO`. Saving limits removes the donor from the pack.

### Add, open, refresh, and reorder missions

- **Add the open mission**: open a mission scene, switch to **Bundle**, select the target pack in the Bundle tree, and click **+ Current Mission Scene** (or click **Add to Bundle** at the top of **Inspector** on **EDF6 Mission Project**).
- **Add another pack**: click **+ Logical Pack**.
- **Open a mission from the Bundle**: select it in the Bundle tree and click **Open Selected Mission Scene**.
- **Sync title or changes**: after editing and saving a mission scene (`Ctrl+S`), select it in the Bundle tree and click **Refresh Selected Mission from Scene**.
- **Drag and drop**: drag a mission in the Bundle tree to change its place, also into another pack. `Ctrl+Z` undoes it.
- **Reorder or transfer**: expand **Pack Order and Mission Transfer** to use **Mission Up**, **Mission Down**, **Pack Up**, **Pack Down**, or choose a destination pack and click **Move Selected Mission to Pack**.
- **Remove**: select an item and click **Remove Selected** (this only removes the link from the Bundle; it does not delete your `.tscn` scene files).

---

## Manage maps in a Bundle (`Bundle Maps`)

Every **Map Copy** or custom map used by a mission in your Bundle must be registered in the Bundle so its map files are packaged together.

- **Add a map copy**: under **Maps** -> **Bundle Maps**, click **Add / Refresh Map Workspace in Bundle...** and select the map copy folder inside `res://native_forks/`.
  (If the active mission already uses a map copy, you can click **Add / Refresh Active Mission Map in Bundle**.)
- **Update after rebuilding a map**: if you edit a map and run **Build Map Copy...** with a new revision, click **Refresh Bundle from Latest Mission Map Build** (or **Add / Refresh Map Workspace in Bundle...**).
- **Reuse one map for many missions**: select the map in the **Bundle Maps** dropdown and click **Create Mission on Selected Bundle Map** (in a saved empty scene) or **Bind Active Mission to Selected Bundle Map**.
- **Check every pack at once**: click **Review Map Coverage** to inspect all enabled missions, their map families, and any missing map resources across every pack. Double-click any row in the coverage list to jump to it in the Bundle tree.

> [!IMPORTANT]
> **Two copies of the same game map in one pack**: you can include two copies of the same base game map in one **pack** only when their unchanged shared files remain identical. If two copies modify shared terrain files differently, put the second copy in its own pack—a separate Bundle is not needed.

---

## Validate, build, and publish

1. Make sure all open mission scenes are saved (`Ctrl+S`).
2. Click **Validate Bundle**.
   The editor checks mission IDs, enabled missions (at least one mission must be enabled per published pack), map coverage, and whether every **Map Copy** has rebuilt **NAV**.
3. For a quick build check without preparing for **Stage Test**, you can click **Build Current Pack...** or **Build Bundle...**.
4. When ready to test or share, click **Publish Bundle...** and choose your project's `output` folder (`<project>\output`).
   The editor writes the finished Bundle to `<project>\output\MissionBundles\<bundle_id>\`.

> [!WARNING]
> Do not point **Publish Bundle...** into your **EARTH DEFENSE FORCE 6** folder. The editor blocks any output path inside the game installation.

---

## Bundle tools

- **EDF6 → Campaign...** shows every pack with its missions, maps and weather, descriptions, pictures and what is still missing (**To do**). Drag missions to reorder them, also between packs; `Ctrl+Z` undoes it.
- **EDF6 → Check Bundle...** reads the missions and files and lists the Mod Platform version the Bundle needs, missing files with the chain that needs them, and conflicts.
- **EDF6 → Files of the Bundle...** shows **What each mission uses**: the mission, its map or units, and the files they need. Maps and unit files are followed; models, archives and textures are listed but not read. Missing files are marked **MISSING**. The **Not used** tab is described below.
- **EDF6 → Build Several...** builds the checked packs and missions, each into its own folder with its own result. Choose **Folder for the builds** and click **Build checked...**. It does not build maps.
- **EDF6 → Plugins of the Bundle...** adds plugin DLLs (**Add DLL...**) and takes them out (**Take out of the Bundle**). See below.

### Plugins in a Bundle

A plugin DLL goes into `<Bundle>\plugins` and is recorded with its SHA-256. Mod Platform loads it for every player of the Bundle.

> [!WARNING]
> A plugin runs in the whole game, not only in the missions of your Bundle. A plugin that fails to load stops the game from starting. Add only DLLs you trust and have tested. The editor only reads the DLL, it never runs it. A Bundle takes up to 64 plugins.

### Removing unused maps

Save mission scenes and refresh the asset index. After removing the last mission using a map, open **EDF6 → Files of the Bundle... → Not used**. Check the map and click **Take checked out of the Bundle**. This removes its entries from the Bundle and updates the map list. The files remain on disk. Undo restores the map and a second Undo restores the mission. Publish to an empty folder and check the map files in **shared**. Timing depends on disk speed and cached hashes.

## Share your Bundle with other players

Players who want to play your Bundle need **EDF6 Mod Platform 1.2.3** installed in their **EARTH DEFENSE FORCE 6** folder (see [01. Install and first start](01-Install-and-first-start#install-mod-platform-123-once)).

1. Zip the published folder `<project>\output\MissionBundles\<bundle_id>\` (keep the `<bundle_id>` folder with `bundle.json` inside it).
2. Players extract `<bundle_id>` into `<EDF6 game folder>\Mods\MissionBundles\<bundle_id>\` while the game is closed.
3. Players launch **EARTH DEFENSE FORCE 6**, go to **Select Game Mode > Offline Mission Mode**, and select your pack from **Mission Packs**.

## Next step

Learn every detail of **Stage Test**, **Finish Test**, **Abort Test**, and **Recover Test** in [09. Testing in the game and going back](09-Testing-in-the-game-and-going-back).
