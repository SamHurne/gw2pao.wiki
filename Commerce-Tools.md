## Trading Post Price Tracker
_New for version 3.0_, the Price Tracker is an overlay window that displays up-to-date highest Buy Order and lowest Sale Listing prices for any number of items. 

* **Live Prices**: Retrieved via the official GW2 API, the highest Buy Order and lowest Sale Listing is displayed for each item added from the Commerce Settings.

* **Past-value Graphs**: Clicking on the graph icon for each item will open a pop-up graph that displays past Buy Order and Sale Listing prices for the item. Note that this only keeps track of items while the application is running, and no information is saved when the application is closed. Plot points are added at a rate of once per minute for a maximum of 10 hours. The graph supports zooming with a mouse-wheel and will pan while holding the right-mouse button.

* **Out-of-Limit Glow**: If an item's Buy Order or Sale Listing is out of the thresholds defined within the Commerce Settings, the corresponding value will be displayed with a yellow glow.

* **Main Menu**: Clicking on the icon in the top left corner of the window opens a menu with the following options:
  * Configure - Opens the Commerce Settings
  * Sort By... - Provides the ability to sort items by Name, Buy Price, Sell Price, and Profit.
  * Close - Closes the Price Tracker window

## Trading Post Price Notifications
Price Notifications are used to notify a user when an item's highest Buy Order or lowest Sale Listing reaches a certain value.

* **Configuration**: Price Notifications are configured via the Commerce Settings, where you can add, remove, or adjust the thresholds for each item.

* **Current Price**: When a notification is shown for a Buy Order price or Sell Listing price, the current price that triggered the notification is shown.

* **Copy Button**: To quickly copy/paste the name or chat-code of the item, you can click on the icon in the bottom-right corner of the notification. This copies the name or chat-code to the clipboard for copy/pasting into the in-game chat.

* **Configured Limits ToolTips**: When mousing over the item's image within a notification, the configured notification limits that resulted in the notification are shown.

## Trading Post Calculator
The Trading Post Calculator is an overlay window for calculating profit margins, break-even values, and Trading Post taxes.

* **Profit Calculation**: The Trading Post Calculator automatically calculates profit as you enter values in the Buy Price, Sell Price, and Quantity boxes.

* **Calculation Breakdown**: Mousing-over the Profit value displays a tooltip showing the full breakdown of the profit calculation, including Revenue, Cost, Listing Fee, and Sale Fee.

* **Break Even Prices**: Mousing-over the "Buy Price" or "Sell Price" shows the value required to break-even. As an example, If a Buy Price of 10 silver, 5 copper is entered, the Sell Price tooltip will show a break-even value of 11 silver, 82 copper.

## Commerce Settings
Under construction