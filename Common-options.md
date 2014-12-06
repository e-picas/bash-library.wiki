The library handles, if you say so, a set of commonly used arguments that enables/disables
a set of flags or actions commonly used. See the 
[Scripts Usage](https://github.com/atelierspierrot/piwi-bash-library/wiki/Scripts-Usage) document
for a coding usage review.

For a full example with custom options, see 
[the `demo/getopts-test.sh` script](http://github.com/atelierspierrot/piwi-bash-library/blob/master/demo/getopts-test.sh).


## Verbosity, Interactivity, Forcing & Debug

A set of common script options is defined by the library to allow you to let user
enabled some environment constants or not at each script usage.

**-v** | **--verbose**
:   increase verbosity of the script ;

**-x** | **--debug**
:   drastically increase verbosity of the script ;

**-q** | **--quiet**
:   drastically decrease verbosity of the script ; only errors are shown ;

**-i** | **--interactive**
:   the script will ask confirmation before some actions ;

**-f** | **--force**
:   force actions to execute, no confirmation is asked when possible ;

**-d** | **--working-dir** *=path*
:   redefine the working directory (default is the current directory) ;

**-l** | **--log** *=filename*
:   redefine a log filename to use ;

**--dry-run**
:   some commands will be shown but not really executed ;

These options just enables or disables a constant flag in the environment; to make
them really "works", you will need to use some of the related functions of the library.
See the [Global documentation](https://github.com/atelierspierrot/piwi-bash-library/wiki) to learn more. Keep in mind that **there
is no automation of these flags effects, you have to us the internal methods to make
them work**.

### Common behavior

Verbosity, interactivity, forcing and debug are some common bash script options any user may
already know ... We tried to keep these classic options in the library to let user evolve in
a known environment.

In the library, these features are handled using simple boolean variables that are all `false`
by default and can be turned on `true` by a script option (or manually in your script).

The environment variables used by the library are:

    VERBOSE QUIET DEBUG FORCED INTERACTIVE

To enable one of these constants by default in your script, just redefine it after the
library inclusion. For example:

    #!/bin/bash
    source path/to/piwi-bash-library.sh
    VERBOSE=true

### Verbosity

The verbosity is managed through the `VERBOSE` constant flag that can be enabled using
option `--verbose` or its alias `-v`. When it is enabled, it automatically turns OFF the 
`QUIET` mode ([see below](#quiet)).

To write a string if this mode is enabled, you may use the `verbose_echo` method (or its 
shortcut alias `verecho`):

    echo 'this will be seen whatever happens ...'
    verbose_echo 'this will only be seen if the VERBOSE mode is enabled'

Verbosity is automatically disabled in `QUIET` mode ([see below](#quiet)).

### Interactivity

The interactivity is managed through the `INTERACTIVE` constant flag that can be turned
ON with option `--interactive` or its alias `-i`. When it is enabled, it automatically 
turns OFF the `FORCED` mode ([see below](#forcing)).

To write a command using the interactive feature, you may use the `interactive_exec` method 
(or its shortcut alias `iexec`):

    cd my/path
    interactive_exec "rm -f a-file.txt"

When interactivity is enabled, the user will be questioned about the command to run and this
command will only be executed if he answered `yes` to this question (note that the default
user response is `yes` to keep a normal script usage). If the user respond `n` or `no`, the
execution will not be done.

Interactivity is automatically disabled in `FORCED` mode ([see below](#forcing)).

### Quiet

The quiet mode is handled by variable `QUIET` and can be turned ON with the option `--quiet` or its
alias `-q`. When it is enabled, it automatically turns OFF the `VERBOSE` mode.

To write a string if `QUIET` is DISABLED, you may use the `quiet_echo` method 
(or its shortcut alias `quietecho`):

    echo 'this will be seen whatever happens ...'
    quiet_echo 'this will only be seen if the QUIET mode is disabled'

A good practice is to write only errors in this mode.
This mode is automatically disabled in `VERBOSE` mode ([see above](#verbose)).

### Forcing

The *force* feature is managed through the `FORCED` constant flag that can be turned ON with
option `--force` or its alias `-f`. When it is enabled, it automatically turns OFF the `INTERACTIVE` mode 
([see above](#interactivity)).

As the *forced* feature is the opposite of the *interactive* one, you may use the `interactive_exec` method 
(or its shortcut alias `iexec`):

    cd my/path
    interactive_exec "rm -f a-file.txt"

If the *forced* mode is enabled, the command will be executed right now without questioning the user.

No other method is defined to use it but you can simply test it's value writing:

    if [ "$FORCED" = 'true' ]; then ...; else ...; fi

This mode is automatically disabled in `INTERACTIVE` mode ([see above](#interactivity)).

### Dry-run

The *dry-run* mode is handled by variable `DRYRUN` and can be turned ON with the option `--dry-run`.

This mode allows you to show the commands that should be executed but not actually execute
them. To do so, you must use method `debug_exec`:

    debug_exec "rm my-file.txt"
    // will remove the file in not-dry-run mode
    // will output in dry-run mode:
    dry-run >> rm my-file.txt

### Debugging

The debug mode is handled by variable `DEBUG` and can be turned ON with option `--debug` or its alias `-x`.

To write a string if `DEBUG` is ENABLED, you may use the `debug_echo` method 
(or its shortcut alias `debecho`):

    echo 'this will be seen whatever happens ...'
    debug_echo 'this will only be seen if the DEBUG mode is enabled'


## Man-page & infos for each script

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

See the specific [Man-pages](https://github.com/atelierspierrot/piwi-bash-library/wiki/Help-&-Manpages) 
and [Versioning & Licensing](https://github.com/atelierspierrot/piwi-bash-library/wiki/Versioning-&-Licensing) 
documentation for more information.


## Other useful options

**-l** | **--log**
:   set a log filename to replace default

**-d** | **--working-dir**
:   set the working directory path which will replace current working directory
