## Dungeon Tracker
The Dungeon Tracker is a simple overlay window for tracking daily dungeon completion status. Each dungeon is listed with it's various paths.

* **Daily Path Tracking**: You can keep track of which dungeon paths have completed in the current day by clicking on the path located just to the right of the dungeon's name. These icons will automatically reset with the server-reset time of midnight UTC.

* **Completion Auto-Detection**: _New for version 3.0_ - If enabled in the Dungeon Settings, daily completion of dungeons will automatically be marked when completing a dungeon path. This is done using positional tracking within each dungeon path. The Dungeon Tracker will highlight the dungeon name & path that it has detected as being in-progress.

* **Path ToolTip**: Positioning the mouse on top of a path in the list displays some basic information about the path, including:
  * Alternate Name
  * Daily Gold Reward

* **Right-click Menu**: Right-clicking on a dungeon displays a menu with the following options:
  * Hide - Hides the dungeon and removes it from the dungeon tracker list
  * Minimum Level - Indicates the minimum level required for the dungeon
  * Located in... - Displays the map/zone name in which the dungeon is located
  * Copy Waypoint Code - copies the code of the nearest in-game waypoint, which can then be pasted into the in-game chat
  * Open Wiki Page - Opens the GW2 Wiki page for the dungeon

* **Main Menu**: Clicking on the icon in the top left corner of the window opens a menu with the following options:
  * Reset Hidden Dungeons - Resets all dungeons hidden via the right-click menu
  * Reset Completed Paths - Resets the state of all paths that have been marked as completed
  * Close - Closes the dungeons tracker window


## Dungeon Timer
_New for version 3.0_, the Dungeon Timer is a tool that is designed to help time your dungeon runs. While not designed to be a timer for "official" speed runs, it can be used for practice or as a tool to challenge yourself. Alternatively, you can use the timer to time anything else. The Dungeon Timer is fully resizable so that you can make it as big or as small as you would like.

* The Dungeon Timer includes 3 simple buttons: Start, Pause, and Stop. Stop will reset the displayed dungeon time.

* **Auto Start/Stop**: When enabled in the Dungeon Settings, the Dungeon Timer will automatically start running when a dungeon is started and will automatically pause when the dungeon is completed. If the detected time is a best time for that path, it will then be stored and will be available for viewing in the Dungeon Settings.

* **Best Time**: When running a dungeon, the Dungeon Timer will display the past best time for that dungeon path just above the primary timer value.

## Dungeon Settings
Detailed Dungeon Settings are located within the Settings window and allow additional customization of the Dungeons Tracker and Timer.

* **Dungeon Timer Settings**
  * Auto-Start - Enables/Disables automatic start of the dungeons timer when the player starts a dungeon. This is enabled by default.
  * Auto-Stop - Enables/Disables automatic pause of the dungeons timer when the player completes a dungeon path. This is enabled by default.

* **Dungeons Tracker Settings**
  * Auto-Detect Completion - Enables/Disables the completion auto-detection feature. This is enabled by default.

* **Best Times**: A list of best dungeon-completion times are displayed in this box on a per-path basis. Best-completion times can be reset either all-together using the Reset All button, or on a per-path basis using each individual Reset button.