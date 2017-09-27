We generally want to follow the Gentzkow and Shapiro [code structure](https://github.com/gslab-econ/ra-manual/wiki/Code-Style) and [data storage protocols](https://github.com/gslab-econ/ra-manual/wiki/Data-Storage-and-Data-Structures). Also see chapters 6 and 7 of the [old Gentzkow and Shapiro guide](https://web.stanford.edu/~gentzkow/research/CodeAndData.pdf) that cover abstraction and self-documentation. Several basic things to re-emphasize:

### Keep it short 

No line of code should be more than 100 characters long. All languages we work in allow you to break a logical line across multiple lines on the page (e.g, using /// in Stata or ... in Matlab). You may want to set your editor to show a “margin” at 100 characters. Functions should not typically be longer than 200 lines.

### Code Management
* Do not manually pre-process data, e.g. manipulate Excel sheets, before importing into R or Stata unless it is specifically a manual entry task. 
* Each dataset has a valid (unique, non-missing) key. For example, you might have dataset of US county characteristics, e.g. square miles and 1969 population, with one row for each county, and the key being the stateFIPS+countyFIPS.
* Code should be system agnostic, in that once user-specific directories are identified at the top of the code, along with a query for the identity of the user, the code can be run from any team member's machine without having to manually change the program's working directory.
  - File paths should always use forward slashes (`/`) rather than backslashes (`\`) to avoid problems on non-Windows OS's.
  - Best practice is to include a short piece of code in the /Code directory that can other routines can call to obtain directory paths. In Stata, this can be accomplished through the use of the [include](http://www.stata.com/help.cgi?include) command. Thus, each routine need only point to each user's /Code directory rather than the full set of sub-directories. This approach avoids the need to modify every routine should we decide to re-organize the directory structure at a later date.
* Code should also be version agnostic, so that team members (and future reproducers) get the same results no matter what version of software they are using. In Stata, this can be accomplished by using the [version command](http://www.stata.com/manuals13/pversion.pdf) to set the Stata version to the lowest version in use by the team.
* Whenever using an algorithm that requires random number generation (e.g., Monte Carlo simulation or bootstrapping), set the seed so that the results do not change every time the code is run.

### Coding Style

Carriage returns should separate blocks of related commands. Major sections of code can be separated with two carriage returns.

Use spaces rather than tab characters to indent. Many editors automatically insert spaces when you press tab. Others allow this as an option.

Commands inside functions or loops should be indented four spaces.

The first row of every function definition should start at zero indent. Do not use indents to indicate levels of the functional hierarchy (functions, sub-functions, sub-sub-functions, etc.)

Logical lines broken across multiple rows (e.g, using `///` in Stata or `...` in Matlab) should be indented two spaces and aligned vertically for clarity. E.g.,

```{.R}
var inset = {  
  top:    10,   
  right:  20,   
  bottom: 15,   
  left:   12 
};
```

or

```{.R}
function [data, options] = format_raw_data(
  str dataset_name,
  int population,
  double density,
  struct options,
)
```

Equals signs, arithmetic operators, etc. should be padded with spaces where it improves clarity. Function arguments should be separated with a space after the comma:

```{.R}
my_function(x, y, z)
```

rather than

```{.R}
my_function(x,y,z)
```

By default, use this form for braces defining blocks of code

```{.R}
for i = 1:5 {
    ...
}
```

rather than this form

```{.R}
for i = 1:5 {
    ...
    }
```

A large number of related commands that suggests a tabular format should be aligned vertically for easy scanning. E.g.,

```{.R}
cats                  = 10;
dogs                  = 4;
tyrannosaurus_rexes   = 1;
pigeons               = 2;
pigs                  = 8
dragons               = 25;
other_animals         = 5;
```

### Order functions for linear reading

Remember to order functions for linear reading. E.g.,

```{.R}
function main
    [code that calls func_I and func_II]
function func_I
    [code that calls func_1]
function func_1
    [...]
function func_II
    [code that calls func_2]
function func_2
    [...]
```

The alternative ordering would be by function hierarchy: `main`, `func_I`, `func_II`, `func_1`, `func_2`. This arrangement makes that levels at which the different functions live clearer, but is harder to read linearly. It is possible that a script is so long, and has so many levels of functional hierarchy, that nobody would ever read it linearly. In this case, one could argue that arranging by level makes more sense. But the correct response in this case is usually to break the script into multiple files and preserver the property that each individual file can be read beginning-to-end.


