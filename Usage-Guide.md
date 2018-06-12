**_Note: This application is still in early development, the UI layout and design is subject to change. The following is a quick and dirty guide to some basic functionality of the app._**

**_Note: The various UI elements contain statistics and general information about your ship and modules. Most of these stats should be correct, but some of this information may not be 100% accurate._**


_Short note about terminology:_

_In this guide, I will generally use the term "task" to refer to some task you can do in game. In general, you can consider completing a task as synonymous with "crafting something". In common vernacular, one will say something like "I crafted a G5 efficient beam Laser mod". In this guide, I will generally describe performing a crafting process like this using the more abstract term of "performing a task". I find this helps convey the intent of the app a little better, since you can perform "crafting" tasks to modify a weapon, or synthesize ammo, but also perform an "unlock" task to unlock a weapons at a tech broker, or a "trade" task to trade one material for another. All of these processes are considered "tasks"_

***

# Getting Started

Follow the instructions in the [Installation Guide](https://github.com/controllerface/EDEPS/wiki/Installation-Instructions) to get up and running.

It is worth mentioning that the app itself is generally expected to be run on a second monitor with the window "snapped" (in Windows 10 parlance) to one half of the screen. This is my personal preference for window location and as I have not had much feedback (yet) on this configuration, I have not been thoroughly testing other configurations. That being said, the UI elements will resize correctly to fit the dimensions of the window itself. At a minimum, the UI should look acceptable in the left or right half of a 1920 x 1080 monitor.

# Ship Loadout Tab

When you first open the app, you should see a window with details about your current ship. If you are not currently running the game, you will see the information about whatever ship you were in when you last closed the game. This is the **Ship Loadout** tab. The loadout tab has 4 sub-tabs, the first of which, the **Ship Statistics** tab, is selected by default.

Here's an example of this first panel:

![Ship Statistics](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_1.PNG)

The second, third, and fourth sub-panels are the **Core Internals**, **Optional Internals**, and **Hardpoints** respectively. These panels show the modules currently installed in your ship. The modules are displayed in tables with two columns. The left column contains the name of the slot, and the right column contains the name of the module, and if installed, the modification and experimental effects for the module. Modifications appear in dark orange text, experimental effects in dark yellow

Here's some examples of each of the module panels:

![Core Internals](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_2.PNG)

![Optional Internals](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_3.PNG)

![Hardpoints](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_4.PNG)

The text of the module name is a collapsible, **drop-down panel** that when clicked, will expand to show statistics of the module. The statistics will of course vary in number and type based on the module, with some modules having as few as one statistic (like cargo racks) with others (like weapons) having quite a few. If a module DOES have a modification, a **Modification Progress** label will show a percentage toward maxing out the current grade of the mod (or the word Complete if it is maxed out).

Modification and experimental effects will typically modify the stock characteristics of a module. In this pane, any stats that are modified this way will be highlighted in a color depending on whether the effect is **positive (blue)** or **negative (red)**. If you hover over a modified effect, you will see a tool tip showing the stock value.

Here's an example of an expanded module drop-down:

![Expanded Hardpoint](https://github.com/controllerface/EDEPS/blob/gh-pages/loadout_5.PNG)

# Procurement Tasks

Now, the real "meat" of this application is on the second main tab, which is the **Procurement Tasks** tab. By default, this tab is broken into three vertical sections. 

![Procurement Task Selector](https://github.com/controllerface/EDEPS/blob/gh-pages/proc_1.PNG)

The top section is the **Procurement Task Selector**. This section consists of a tree hierarchy on the left that contains grouped task categories representing all the **procurement task types** that one can track. On the right, a list of possible **procurement tasks** of a selected type is displayed. These tasks have a large **+** button, which will add the task to your list of currently tracked tasks. 

![Procurement Task Type](https://github.com/controllerface/EDEPS/blob/gh-pages/proc_2.PNG)

Similarly to the module drop-downs (and you will find, many other UI elements in this app), the name of a given task can be clicked to expand a drop down, showing the effects of the task and the costs (materials and/or commodities) one must possess in order to complete it. Each task will also have a progress bar indicating the relative progress you have made toward completing the task at least once. If you can complete the task, the bar will be **completely full**, and **blue** in color. If you do not have enough materials to complete the task, the bar will be **partially full** and **red** in color. If you hover over a task, either while expanded or retracted, you will see information about the the item you need, or a count of the number of times you can complete the task.

![Procurement Tasks](https://github.com/controllerface/EDEPS/blob/gh-pages/proc_3.PNG)

## Task List

The Middle section of the **Procurement Task Tab** contains the **Task List**. When you select a task From the **Procurement Task Selector** and click the **+** button next to task, it will add that task to this **Task List**. This list is actually displayed as a table, with 2 main columns (and a third column on the far right, containing an **X** button used to remove the tracked task from the list).

The far left column contains an integer count in the center, with **-** and **+** buttons on the left and right sides of the count. Pressing the **+** in this column will increase the count of the task by one, and likewise clicking the **-** button will decrease the count by one. If clicking **-** would reduce the count to 0, the item is removed from the task list. 

The **center column**, which spans the majority of the list, contains a **description of the tracked task**, and as with other UI elements, is displayed in a **clickable drop-down**, which expanding will display information about the task, including the **costs and effects** of completing the task. Also like other UI elements, a progress bar indicates the relative progress the player has made toward procuring the required materials to complete the task.

## Items Needed List

The bottom section of this tab contains the **Needed Items List** which, as it's name suggests, contains a list of all the accumulated costs which are needed to complete all of the tasks in the **Task List**. As items are added to the task lists, their total costs are calculated and reflected in this list.
Like the task list, this items list is displayed as a table, with 2 main columns. The left-hand **Need Column** contains a total count of exactly how many units of the item are needed. To clarify, items for which you have **met the requirement** will show a **zero** in this column and otherwise, this column will display the **remaining amount you need** in order to have enough of the item to complete any tasks it is used for. 

Note that some items may be required for multiple tracked tasks. The need column reflects the total amount of the item needed to complete ALL tasks that require it. Also, just like other UI elements, there is a progress indicator bar that shows the relatively level of progress you have made toward procuring enough of the item to complete all tasks that require it. There is also a drop down behind the item name that contains more information about the item. These items however have slightly different info than other drop downs and what is listed may vary depending on the state of progress toward procuring enough of the item. 

If the player has enough of the item, the drop down will contain the grade of the item, and some basic information about where the item can be acquired in-game. However, if the player still needs some number of the item, in addition to the location and grade information, there may be one or more drop downs containing information about possible trades one could make to procure the item.

Here is an example showing the result of selecting the G4 Overcharged Beam Laser Modification task. Note the modification task in the center list, and the calculated costs of that task in the bottom list:

![Task List](https://github.com/controllerface/EDEPS/blob/gh-pages/proc_4.PNG)

### Recommended and Other Trades

Within the items needed list, if there are applicable trades for a given item, they will be categorized into **Recommended Trades** and **Other Trades**.

**Recommended Trades**

Trades listed in this drop down are chosen as recommended because they meet the following criteria:
* The item needed in trade is not needed for any tracked task
* The player has enough of the item need for the trade to complete the trade _at least once_<sup>1</sup>

<sup>1</sup>_there are plans to make the calculation consider if the trade cost is already "committed" to other trades_

Trades are listed as clickable buttons, and if clicked, a trade task describing the trade will be added to the **Tasks List**

**Other Trades**

Trades listed in this drop down are filtered out of the recommended trades because they do not meet both of the criteria for being "recommended". Trades in this list are not clickable, however if you DO want to track a trade task for one of these trades, they can be selected manually from the **Procurement Task Selector**

![Items Needed](https://github.com/controllerface/EDEPS/blob/gh-pages/proc_5.PNG)

## Trade Tasks

Trade tasks affect the task and items needed lists in a slightly different way than other tasks, and to indicate their "special case" status, **the text describing a trade is a dark orange**. This helps to make it easy to see which tasks are trades, compared to all other tasks (note: trade task types in the procurement selector tree are also displayed in this color).

Another special effect of trades is that they are taken into account in the task and items needed lists' when calculating and displaying the **progress indicators** of both tasks and items needed. Normally, these indicators only consider the materials in the player's inventory when determining progress. However, when there are pending trades, the outcomes of performing those trade tasks is included in the calculation. To indicate that pending trades are affecting the progress, the color changes slightly. If trades are being considered, but even with the trades the requirement is not met, the normally red indicator will be **faded red**. If trades are being considered, AND when including them, the item requirement would be met, the indicator will be a **faded purple** (a mix of red and blue) essentially indicating you CAN meet the requirement provided you perform the trades.

Note that trade tasks themselves have a progress indicator, just as all other tasks, which indicates whether or not you have enough materials to complete the trade. Used together with the recommended trades, these tools should help to ensure you can plan appropriately for your engineering endeavors! :-)

Note that the next screens show the effect of deselecting the Procurements check box near the top of the tab, hiding the Procurement Selector. You can hide up to 2 of the 3 sections of this tab which causes the remaining sections to expand into the free space. This is especially useful once you have selected a large number of tasks and trades, and only need to focus on the Items Needed list to get a quick "at a glance" view of what you still need to acquire.

Here's a few more screens showing how trades affect the UI:

![Recommended Trades](https://github.com/controllerface/EDEPS/blob/gh-pages/proc_6.PNG) 

![Trade Task](https://github.com/controllerface/EDEPS/blob/gh-pages/proc_7.PNG) 

COMING SOON :: Inventory Panel