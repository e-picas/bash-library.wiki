This document describes various rules to be followed by the library developers. If you made
a fork of the repository to modify a thing or add a feature, please read the rules below
and try to follow them as possible.

Quick tests
-----------

When you search a variable value or want to test a method, you can use the special `exec`
option of the library to ask it to do nothing but load its environment and execute the
argument:

    ./bin/piwi-bash-library.bash --exec 'echo "${SCRIPT_VARS[*]}"'
    # and
    ./bin/piwi-bash-library.bash -e 'string_to_lower "MLKJ"' ;

You can also write the evaluated string and load it through a pipe (you MUST use the long
option `--exec`, its shortcut `-e` is forbidden in this case):

    cat test.sh | ./bin/piwi-bash-library.bash --exec


Coding rules
------------

-   all errors must be written to `STDERR`
-   always return a status and test last job status
-   indent is 4 spaces, no tab
-   method names are all lower-case, with words separated by underscores
-   global variable names are all upper-case, with words separated by underscores
-   always quote variable values except for integers
-   always use double-quotes using variable names to allow safe shell expansion
-   always use simple-quotes using strings to strip shell expansion
-   for sub-commands, use notation `$(sub command)` (no backticks)

For a first syntax validation, you may run: `bash -n script.sh` or use `set -u` at the top of it.

A very useful validator tool is available online at <http://www.shellcheck.net/>.

### Methods

By convention, all methods names are written in **lower case**, with underscores to separate
words if necessary. When a method may construct a string, this string is `echo`ed. All methods
must return an integer status; the classic method's return is `return 0`.

Methods declaration must not begin by the `function` keyword (except when necessary):

    mymethod () { ... }           // => YES
    function mymethod () { ... }  // => NO

All methods should validate its arguments and throw an error if one is missing.

### Variables, Constants

All global variables or constants must be declared as:

    declare -(r)x(a) MYVAR=...

Constants may use option `-r`, "read-only", and arrays may be declared with option `-a`, "array".

All local variables must be declared as:

    local i=...

### Multi-line commands or strings

To avoid any error reading the file, any command or string that is written multi-lines may
escape each line by a trailing `\` and finish with a `;`.

### *vim* modeline

By convention, you can use the default library [*vim modeline*](http://vimdoc.sourceforge.net/htmldoc/options.html#modeline) settings:

    # vim: autoindent tabstop=4 shiftwidth=4 expandtab softtabstop=4 filetype=sh


Comments for documentation
--------------------------

A documentation can be generated parsing the library script using method `libdoc` (called
by option `--libdoc`). By default, this documentation only contains sections titles and 
methods names but some more information like arguments and comments can be shown in
*verbose* mode (with option `-v`).

As the automatic documentation is constructed parsing the library file content, this content
must follow some simple rules of construction:

-   the *documentable* part of your script must be surrounded between special marks:

        ##@!@##

-   each section of methods or variables has a title:

        #### TITLE #########################################

-   each method is preceded by a DocBlock:

        #### method_name ( argument1 , argument2=default )
        ## information about process ...
        ## with, eventually, some *markdown* **tags** ...
        ##@param argument1: explanation about argument 1
        method_name () {

-   when an important variable is defined, use the same DocBlock construction:

        ##@ MYVAR=...
        ## information about the variable ...
        ## with, eventually, some *markdown* **tags** ...
        declare -rx MYVAR=...

### DocBlocks overview

-   Section titles are constructed like `#### TITLE (#+)`: four sharps followed by the title
    itself surrounded by spaces then one or more sharp(s).

-   A variable name comment is constructed like `##@ NAME ...`: two sharps followed by an at sign 
    and the variable name with a comment surrounded by spaces.

-   A function name comment is constructed like `#### name ( arg1 , arg2=default )`:
    four sharps followed by a space, the method name followed by a space, the list of possible
    arguments with their default values if so, between brackets, separated by comas.
    
-   An alias of method name comment is constructed like `#### / name ( arg1 , arg2=default )`:
    just add a leading slash from the global rule above.

-   Variables and function names can be followed by comments and parameters (without blank line separator),
    that will be added to the documentation in *verbose* mode, following below rules:

    -   Parameters, errors and return status can be specified using a tag like `##@param|return|error|env`
        followed by your comment.
    
    -   Other information can be specified using a classic comment form with two sharps: `## my info`.
    
    -   To write a comment that will not be shown in the documentation, use: `##! dev comment`.

A special note for the `markdown` output: a comment written multi-lines will be constructed passing
a blank line between each comment's line. To avoid this behavior and construct a single "paragraph",
use notation `##+ ...` for all "non-first" line of your comment.
