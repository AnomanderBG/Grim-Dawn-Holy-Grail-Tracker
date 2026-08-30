# Grim Dawn Holy Grail Tracker --- Community Edition

A standalone, browser-based **Holy Grail tracker for Grim Dawn**,
created by **Anomander**.

Track your personal collection of **3,168 Epic and Legendary items**
across:

-   Base Game
-   Ashes of Malmouth
-   Forgotten Gods
-   Fangs of Asterkarn

The Community Edition starts completely fresh: **0 items found, empty
character rosters, and no activity history**.

Every item in the Main Collection is mapped to its exact **GrimTools**
database entry.

## Download & Start

1.  Download
    `Grim_Dawn_Holy_Grail_Tracker_by_Anomander_Community_Edition_v1_0.html`.
2.  Save the HTML file somewhere convenient on your computer.
3.  Double-click the file to open it in your web browser.
4.  Start marking items as found.

No installation, account, server, or additional software is required.

> **Important:** Your progress is stored locally by your browser. Use
> **Export progress** regularly to create a backup.

## Items

The **Items** tab contains the complete Holy Grail collection.

Hardcore (**HC**) and Softcore (**SC**) progress are tracked
independently. Each item can therefore be:

-   Missing in both modes
-   Found in HC only
-   Found in SC only
-   Found in both HC and SC

The summary cards show filtered totals, Epic and Legendary counts, HC/SC
found and remaining totals, completion percentages, items found in both
modes, and the number of visible rows.

When an entire 3,168-item collection is completed, the tracker displays
a special **Holy Grail completion state** for HC or SC. Completing both
unlocks the **Ultimate Holy Grail --- SC + HC Complete** state.

### Item Filters

You can narrow the collection using:

-   Item name search
-   Collection View
-   Slot
-   Rarity
-   Minimum and maximum item level
-   HC/SC found or missing status

Available collection views include:

-   **Main Collection (All expansions)** --- all 3,168 tracked items
-   **Fangs of Asterkarn only**
-   **Base Game + Ashes of Malmouth + Forgotten Gods**
-   **Target Farm**

**Target Farm is a reference subset.** Items shown there already belong
to the Main Collection and do not increase the 3,168-item total.

Use **Clear filters** to return to the default collection view.

### GrimTools Links

Item names with verified mappings are clickable.

Click an item name to open its **exact item entry on GrimTools** in a
new browser tab.

All **3,168 Main Collection items** are mapped.

## Collection Summary

The Collection Summary provides a slot-by-slot overview of your current
collection.

It displays:

-   Total items
-   Epic items
-   Legendary items
-   HC found
-   HC missing
-   HC completion %
-   SC found
-   SC missing
-   SC completion %

HC progress is displayed in **green** and SC progress in **purple**.

The Collection Summary responds to the same filters currently active on
the Items page, so you can analyze specific expansions, rarities,
levels, slots, searches, or progress states.

You can also:

-   Sort the summary columns
-   Switch the summary focus between HC, SC, and Both
-   Click a slot to filter the item list to that slot

## Recent Finds

Below the Collection Summary are two activity panels:

-   **Last 5 items**
-   **New items found today**

New entries are added when an item is marked as found.

Epic items are shown in blue and Legendary items in purple. Verified
item names can be clicked to open their exact GrimTools entry.

If you accidentally mark an item, use **Undo last mark**.

Unchecking a previously found item also removes the corresponding
activity entry.

## Legendary Sets

The **Legendary Sets** tab tracks the Level 94 Legendary sets included
in the collection.

The tracker currently contains:

-   **86 Legendary sets**
-   **342 set pieces**

Set progress uses the same underlying item collection as the Items tab.
If you mark a set piece as found in the Items tab, the Legendary Sets
tab updates automatically, and vice versa.

You can:

-   Track sets in HC or SC mode
-   Search by set name
-   Show complete or incomplete sets
-   Find sets missing exactly one piece
-   Find sets missing two or more pieces
-   Sort by completion, missing pieces, name, or level

Set names link to a GrimTools search for that set.

## Characters

The **Characters** tab contains separate Hardcore and Softcore character
trackers.

### Adding a Character

To add a character:

1.  Choose a class from the dropdown.
2.  Enter the character's name.
3.  Enter the character's level.
4.  Click **Add**.

Completion milestones become available for **level 100 characters**.

You can also add:

-   A **GrimTools build link**
-   A **character screenshot**

Click a screenshot thumbnail to enlarge it.

The tracker supports all current mastery combinations, including
**Berserker** combinations from Fangs of Asterkarn.

### Level 100 & Mastery Progress

Character statistics include:

-   Number of characters
-   Number of unique classes at level 100
-   Number of level 100 characters
-   Visible character cards

The mastery overview tracks unique level-100 class coverage out of the
**45 dual-mastery classes**.

Multiple level-100 characters of the same class do not increase the
unique-class total more than once.

### Completion Milestones

Level 100 characters can track two milestone groups:

**Ultimate milestones** cover campaign completion, roguelike dungeons,
Shattered Realm, Celestials and other major endgame challenges.

**Ascendant milestones** track the corresponding Ascendant
boss/challenge progression.

Use the Ultimate / Ascendant selector on a character card to switch
between the two checklists.

### Hardcore Characters

Hardcore characters have additional support for:

-   Alive / RIP status
-   RIP filtering
-   Optional RIP comments
-   Separate level-100 statistics for living and dead characters

### Softcore Characters

Softcore characters are maintained separately and do not affect Hardcore
character statistics.

## Saving Your Progress

The tracker saves progress automatically using your browser's
**localStorage**.

There is no Save button required during normal use.

Your tracker data remains on your device and is not uploaded to a server
by the HTML application.

### Export Progress

Use **Export progress** to download a JSON backup of your item progress.

The **Last backup** indicator records when you most recently used Export
progress.

Creating regular backups is strongly recommended, especially after
significant collection progress.

### Import Progress

Use **Import progress** to restore an exported progress JSON file.

This is also useful when moving your collection progress to another
browser or computer.

### Reset Item Progress

**Reset item progress** clears HC and SC item progress and returns the
collection to a fresh-start state.

Character rosters and screenshots are not removed by this button.

Be careful when resetting progress and keep a recent export backup.

## Screenshots & Browser Storage

Character screenshots are stored locally in the browser and are
compressed before being saved.

Because browsers impose storage limits, very large numbers of
screenshots may eventually consume available local storage.

The tracker will warn you if a screenshot cannot be saved because
browser storage is full.

## Privacy

The Community Edition is a standalone HTML application.

Your collection progress, character information, screenshots,
milestones, and activity history stay in your browser unless you
explicitly export data yourself.

No account is required.

## Updating to a New Version

When a newer Community Edition is released:

1.  **Export progress** from your current tracker first.
2.  Download the new HTML version.
3.  Open the new version in your browser.
4.  If your existing progress is not already available, use **Import
    progress** with your exported JSON backup.

Keep your previous HTML file and latest progress backup until you have
confirmed everything is working correctly in the new version.

## Recommended Backups

For a long-running Holy Grail, it is a good idea to keep occasional
exported progress files somewhere safe, for example:

-   A dedicated backup folder
-   Cloud storage
-   Another computer or external drive

The HTML tracker itself can always be downloaded again; your personal
progress is the important part to back up.

## Credits

**Grim Dawn Holy Grail Tracker --- Community Edition**

Created by **Anomander** with development assistance from ChatGPT.

Steam profile:\
https://steamcommunity.com/profiles/76561198106751228/

Item database links and item reference information use **GrimTools**:

https://www.grimtools.com/

Grim Dawn is developed by **Crate Entertainment**. This tracker is an
independent community project and is not affiliated with or endorsed by
Crate Entertainment or GrimTools.

## Version

**Community Edition v1.0**

-   3,168 Epic & Legendary Main Collection items
-   3,168 / 3,168 exact GrimTools item mappings
-   86 Legendary sets
-   342 Legendary set pieces
-   Independent HC and SC tracking
-   Character and mastery tracking
-   Ultimate and Ascendant milestones
-   Local browser saving
-   Progress Import / Export
-   Fresh-start public release
