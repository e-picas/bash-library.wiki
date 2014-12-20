A set of common script options is defined by the library to allow you to build helpful
informational strings about your script.

**-h** | **--help**
:   get a help string about current script ;

**--usage**
:   get a usage string about current script ;

**--man**
:   will try to open a man page of the current script if it exists, or show the usage string
    about current script if not ;

**-V** | **--version**
:   get the script version if available ; you can use the `quiet` option to only have
    the version number ; by default, this will write the version number, the last commit hash
    and the last commit date ;

See the specific [[Man-pages|Scripts-informational-strings]] and [[Versioning & Licensing|Scripts-versioning-&-licensing]] 
documentations for more information about strings construction.

Common strings
--------------

Like for any other command (especially GNU ones) it is important to inform user about how
a command using the library works: the available options and their meanings, the various
actions featured by the script and other information as a presentation, the concerned
files etc.

The library builds four types of strings:

-   a *synopsis* to see script's usage in one sight
-   an *help* string with explanations about all options and arguments
-   a *manpage*-like string with complete script's usage information
-   a special *version* string with current version number and copyright information.

Synopsis & usage
----------------

The synopsis is a simple reminder of all available options and arguments, without description,
the script can accept. It can be displayed with the `--usage` option and is also displayed with
most of error messages.

For example, below is the "synopsis" string of the library itself:

    ./bin/piwi-bash-library.bash  [-h|f|i|q|v|x|V] ... 
        [-t | --target=path]  [--local]  ...
        [-b | --branch=branch]  [-r | --release=version]  ...
        [-p | --preset= (default dev user full) ]  ...
        [-e | --exec= 'string to eval' ]  ...
        help | usage
        version
        check
        install
        update
        uninstall
        documentation
        clean 

Using the `--usage` option of the library, the result is:

    usage:  ./bin/piwi-bash-library.bash  [-h|f|i|q|v|x|V] ... 
        [-t | --target=path]  [--local]  ...
        [-b | --branch=branch]  [-r | --release=version]  ...
        [-p | --preset= (default dev user full) ]  ...
        [-e | --exec= 'string to eval' ]  ...
        help | usage
        version
        check
        install
        update
        uninstall
        documentation
        clean 
    Run option '--help' for help.

Help
----

The help string is a complete review of allowed options, with a short explanations about their
usage and arguments, and script's actions. It is displayed using the `--help` option or its 
shortcut `-h`.

For example, using the `--help` option of the library, the result is:

    Piwi Bash library 2.1.0-alpha [master@acb6a3a239749ca46a715ae0840514a0de8bb673]
    An open source day-to-day bash library
    
    To use the library, just include its source file using: `source path/to/piwi-bash-library.bash` and call its methods.
    Try option '--man' for the library full manpage.
    
    usage:  ./bin/piwi-bash-library.bash  [-h|f|i|q|v|x|V] ... 
        [-t | --target=path]  [--local]  ...
        [-b | --branch=branch]  [-r | --release=version]  ...
        [-p | --preset= (default dev user full) ]  ...
        [-e | --exec= 'string to eval' ]  ...
        [--] <action>
    
    <action> in:
        install         install a copy locally or in your system
        check           check if a copy is up-to-date
        update          update a copy with newer version if so
        uninstall       uninstall a copy from a system path
        version         get a copy version infos ; use option '-q' to get only the version number
        documentation   see the library documentation ; use option '-v' to increase verbosity
        clean           clean library cache
    
    available options:
        -e, --exec='string'     a bash string to evaluate in the library's environment
        -t, --target=PATH       define the target directory ('PATH' must exist - default is '$HOME/bin/')
        -p, --preset=TYPE       define a preset for an installation ; can be  'default' 'dev' 'user' 'full'
        -b, --branch=NAME       define the GIT branch to use from the library remote repository (default is 'master')
        -r, --release=VERSION   define the GIT release tag to use from the library remote repository (default is empty)
        --local                 local installation in current directory (alias of '-t $(pwd)')
        -v, --verbose           increase script verbosity 
        -q, --quiet             decrease script verbosity, nothing will be written unless errors 
        -f, --force             force some commands to not prompt confirmation 
        -i, --interactive       ask for confirmation before any action 
        -x, --debug             enable debug mode 
        --working-dir=PATH      redefine the working directory (default is 'pwd' - 'PATH' must exist)
        --log=FILENAME          define the log filename to use (default is 'piwibashlib.log')
        --dry-run               see commands to run but not run them actually 
    
        -V, --version           see the script version when available
                                use option '-q' to get the version number only
        -h, --help              show this information message 
        --usage                 show quick usage information 
        --man                   see the current script manpage if available 
                                a 'manpage-like' output will be guessed otherwise
        --libvers               see the library version

Manual
------

The *manpage* string is the complete information and documentation of a script. It is built following
the "classic" rules of UNIX commands' *manpages* and displayed using the `--man` or `--manpage` options.

If a real *manpage* is found for concerned script (a `script-name.man` file), it will be opened rather
than constructing a string.

For example, using the `--manpage` option of the `samples/manpage-test.sh` script, the result is:

    NAME
        Bash-Lib script manpage test - v. [0.1.0]
    
    DESCRIPTION
        A script to test library automatic manpages ...
        To test it, run:
            ~$ path/to/manpage-test.sh
        Result is the default script manpage using in-script variables
            NAME VERSION DATE DESCRIPTION_MANPAGE SYNOPSIS_MANPAGE OPTIONS_MANPAGE EXAMPLES_MANPAGE
            EXIT_STATUS_MANPAGE FILES_MANPAGE ENVIRONMENT_MANPAGE COPYRIGHT_MANPAGE HOMEPAGE_MANPAGE
            BUGS_MANPAGE AUTHOR_MANPAGE SEE_ALSO_MANPAGE
        Then run:
            ~$ path/to/manpage-test.sh --testusage
        Result is a simple custom manpage using in-script variable USAGE.
        Then run:
            ~$ path/to/manpage-test.sh --library
        Result is the default library manpage.
    
        You can use option '-v' to add the DEPENDENCIES section of the default manpage.
        You can use special program name long option like '--less' or '--more'.
    
    SYNOPSIS
        ./samples/manpage-test.sh  -[common options]  -[script options [=value]]  [--]  [arguments]
    
    OPTIONS
        --testusage         get a sample USAGE manpage
        --default           the default script manpage (this is the default action)
        --library           the library manpage
        -h | --help         show this information message 
        -v | --verbose      increase script verbosity 
        -q | --quiet        decrease script verbosity, nothing will be written unless errors 
        -f | --force        force some commands to not prompt confirmation 
        -i | --interactive  ask for confirmation before any action 
        -x | --debug        enable debug mode 
        -V | --version      see the script version when available ; use option '-q' to get the version number only
        --working-dir=PATH  redefine the working directory (default is 'pwd' - 'PATH' must exist)
        --log=FILENAME      define the log filename to use (default is 'piwibashlib.log')
        --usage             show quick usage information 
        --man               see the current script manpage if available 
        --dry-run           see commands to run but not run them actually 
        --libvers           see the library version
    
    DEPENDENCIES
        This script is based on the Piwi Bash library, "An open source day-to-day bash library". 
        Copyright (c) 2013-2014, Pierre Cassat <http://e-piwi.fr/> - Some rights reserved. 
        Package [piwi/bash-library] version [2.1.0-alpha].
        License GPL-3.0: <http://www.gnu.org/licenses/gpl-3.0.html>.
        Sources & updates: <https://github.com/piwi/bash-library>.
        Bug reports: <http://github.com/piwi/bash-library/issues>.
        This is free software: you are free to change and redistribute it ; there is NO WARRANTY, to the extent permitted by law.

Version
-------

The version string must inform user about its current local version of the script. The library
tries to follow the [GNU version string](http://www.gnu.org/prep/standards/html_node/_002d_002dversion.html#g_t_002d_002dversion)
rules. This string is displayed using the `--version` or its shortcut `-V`.

For example, using the `--version` option of the library, the result is:

    Piwi Bash library 2.1.0-alpha master@acb6a3a239749ca46a715ae0840514a0de8bb673
    An open source day-to-day bash library
    Copyright (c) 2013-2014, Pierre Cassat <http://e-piwi.fr/>
    License GPL-3.0: <http://www.gnu.org/licenses/gpl-3.0.html>
    Sources & updates: <https://github.com/piwi/bash-library>
    This is free software: you are free to change and redistribute it ; there is NO WARRANTY, to the extent permitted by law.

When the "quiet" mode is enabled, the version string only outputs the real version number like:

    2.1.0-alpha
