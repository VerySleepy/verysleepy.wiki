Welcome to the Very Sleepy wiki!

This wiki is the official Very Sleepy documentation, which anyone can edit.

For general information about Very Sleepy, see below. For other topics, see the page list in the side bar to the right.

## Description

Very Sleepy is a polling CPU profiler. To clarify:

1. Very Sleepy profiles CPU usage, i.e. it tries to find which parts of a program spend the most CPU time executing.

2. CPU profilers can be roughly divided in two categories, according to their modus operandi:

   a. Instrumenting profilers work by modifying the program before it is executed. This can be done at the source level, or after compilation (e.g. Valgrind). The advantages of instrumenting profilers is that they can gather exact information on how many times any function was called, or which functions call which functions exactly.

   b. Polling profilers work by periodically inspecting the profiled program's state. This is usually done by attaching to the program as a debugger would, and periodically recording each thread's stack traces. The advantages of polling profilers is that they do not require modifying the program code before it is executed, and the results better statistically reflect which portions the program spends time in (due to not adding inconsistent overhead to small functions). Very Sleepy is a polling profiler.

## Basic usage

After starting Very Sleepy, you can choose to whether profile an existing process by selecting it from the list, or by starting and profiling a new process, by opening the **File** &rarr; **Launch...** menu entry.

Once profiling is finished (whether due to the process exiting, the indicated time limit being exceeded, or the user clicking the **Stop** button), Very Sleepy will display the results. The results view is arranged as follows:

- The **Functions** view displays a table of all functions and collected profiling data.

  The table columns are:
  - **Name** - the name of the function. If debugging symbols are not available, the instruction address will be displayed instead.
  - **Exclusive** - displays the time spent during the execution of that function, but not of any of its callees.
  - **Inclusive** - displays the time spent during the execution of that function, including any other functions called from it (and their callees, and so on).
  - **% Exclusive**, **% Inclusive** - as above, but as a percentage of the program's total execution time.
  - **Module** - the module (`.exe` or `.dll` file) this function belongs to.
  - **Source File** - the path to the source code file containing the function. If debugging symbols are not available, this column will display **[unknown]**).
  - **Source Line** - the line number corresponding to the beginning of the function's definition. If debugging symbols are not available, this column will display **0**).
  - **Address** - the address in memory of the function's compiled code.

  Rows displayed in green indicate functions which have their callees collapsed (see below). Functions in common Windows DLLs will be automatically collapsed by default.

  You can click on a table column header to sort the functions by that column. Click twice to sort in the opposite direction.

  Right-clicking on a table row allows you to perform the following actions:
  - **Copy** - copies the selected row data as tab-delimited text.
  - **Collapse all child calls** - hide all callees of the selected function, and group their time into the selected function's time. This option is a toggle, and can be undone by unchecking it.
  - **Collapse all *module* calls** - as above, but applies to all functions from that function's module.
  - **Set root to *function*** - hide all functions which are not callees of the selected function. This option can be undone using the **View** &rarr; **Reset Profile Root** menu entry.
  - **Filter functions/modules/source files to ...** - hide all functions except for the ones matching the indicated parameter. Can be undone using the **View** &rarr; **Reset Filters** menu entry, and adjusted in the **Filters** view.
  - **Highlight *function*** - display the selected function's table row with a yellow background.

  You can also select multiple rows by clicking while holding down **Shift** or **Ctrl**.

- The **Source** view displays the program's source code, and automatically tracks the functions selected in other views. It also indicates total time spent for each source code line.

- The **Log** view displays messages from the debugging engine used for debug symbol resolution, and other messages.

- The **Averages** view displays the callers and callees of the selected function.

- The **Call Stacks** view displays all unique call stacks that have been observed by Very Sleepy, sorted by frequency of occurrence. You can use the arrow buttons to cycle through them.

- The **Filters** view allows editing which functions are filtered (as via the filtering right-click menu entries).

The collected profiling information can be saved to a `.sleepy` file using the **File** &rarr; **Save As...** menu entry, loaded from a `.sleepy` file using the **File** &rarr; **Open...** menu entry, or exported to a [CSV file](https://en.wikipedia.org/wiki/Comma-separated_values) using the **File** &rarr; **Export as CSV...** menu entry.

## Further information

For information on more advanced subjects, see the full listing of pages on this wiki (at the top right of this page).

## Support

Very Sleepy questions or problem reports can be submitted by filing a [GitHub issue](https://github.com/VerySleepy/verysleepy/issues).