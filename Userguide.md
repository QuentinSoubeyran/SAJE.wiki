This is the User Guide of SAJE

# Starting SAJE as a User
Once SAJE has been installed (see [the instructions](https://github.com/QuentinSoubeyran/SAJE)), you can double-click the file `main.py` to start it.

You are greeted with a mostly-empy window, such as the one below:

![Saje wtartup window](images/saje-startup.png)

> NOTE:
> The exact look and feel of SAJE depends on your plateform. The elements are nonetheless the same, and at the same place

The first thing you need to do is to open a SAJE file. Click on the "Open File" button (the only thing on the window, really), navigate to the file you want to open and open it.

If the file could not be opened, an error message appears, with some information. Contact the person who created the file, and provide the detailed stacktrace that is printed in the terminal.

> Be sure to check the error message yourself ! Sometimes, you are just opening an older file that is no longer compatible with SAJE



# GUI
For demonstration purposes, I will open the `examples/example.json` file provided with SAJE. This is the window you get:

![example.json window](images/example_main.png)

## Files and Tabs
The first thing to pay attention too are the tabs, just below the menu (see above). Each time you open a file, a new tab is created for that file. You can open a file multiple times, in which case the tabs are *independent*.

However, to save memory on huge file, the database is shared if you open the same file multiple times. If you change the file after opening it, you will have to restart SAJE for the changes to take effect.


## Main window
Each tab is splitted into two part (see below). On the **left** is the search area, were you enter your criteria. On the **right**, the results found in the file's database are displayed. No search is displayed by default, so the result area start empy.

### Result Area
This is the simple part: this area just displays the results. How results are displayed depends on the files, which can use HTML to format elements.

You cannot write in the result area, but you can copy the text in it.

### Search Area
The strenght of SAJE, and its very purpose, is that the search area is entirely specified by the file ou loaded. The search fields can vary, and their layout is chosen by the file maker.

However, the components are always the same, so we will go through them. The `example.json` file is perfect for that, for it demonstrate each element.

#### Search function
When you want to actually perform a search, click on the "search" button. It will always be at the top of the search area. The dropdown next to it lets you select how your criteria should be fullfilled:
+ "all" means that all criteria that are below must be fullfilled for a result to be displayed
+ "any" means that results that fulfill at least one of your criteria will be displayed

#### Search Fields
Everything below the search button are search fields. They are handily delimited by a sqaure, and their name is displayed. Again, exactly which search fields you see and how they are organized in the search area entirely depend on the file you loaded.

Fields share some common principles.