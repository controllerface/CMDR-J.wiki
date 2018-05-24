**_Note: This application is still in early development, the UI layout and design is subject to change. The following is a quick and dirty guide to some basic functionality of the app._**

***

When you first open the app, you should see a window with details about your current ship. If you are not currently running the game, you will see the information about whatever ship you were in when you last closed the game. This is the **Ship Loadout** tab. The loadout tab has 4 sub-tabs, the first of which, the **Ship Statistics** tab, is selected by default.

**_NOTE: Some of the stats (resistances, mass) may not be 100% accurate._**

Here's an example of this first panel:

![Ship Statistics](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_1.PNG)

The second, third, and fourth sub-panels are the **Core Internals**, **Core Internals**, and **Hardpoints** respectively. These panels show the modules currently installed in your ship. The modules are displayed in tables with two columns. The left column contains the name of the slot, and the right column contains the name, and if installed, the modification and experimental effects for the module. Modifications appear in dark orange text, experimental effects in dark yellow

Here's some examples of each of the module panels:

![Core Internals](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_2.PNG)

![Optional Internals](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_3.PNG)

![Hardpoints](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_4.PNG)

The text of the module name is a collapsible, **drop-down panel** that when clicked, will expand to show statistics of the module. The statistics will of course vary in number and type based on the module, with some modules having as few as one statistic (like cargo racks) with others (like weapons) having quite a few. If a module DOES have a modification, a **Modification Progress** label will show a percentage toward maxing out the current grade of the mod (or the word Complete if it is maxed out).

Modification and experimental effects will typically modify the stock characteristics of a module. In this pane, any stats that are modified this way will be highlighted in a color depending on whether the effect is positive (blue) or negative (red). If you hover over a modified effect, you will see a tool tip showing the stock value.

Here's an example of an expanded module drop-down:

![Expanded Hardpoint](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_5.PNG)