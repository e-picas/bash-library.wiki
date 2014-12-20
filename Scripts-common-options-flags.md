A set of common script options is defined by the library to allow you to let user
enabled some environment constants or not at each script usage.

**-v** | **--verbose**
:   increase verbosity of the script ;

**-q** | **--quiet**
:   drastically decrease verbosity of the script ; only errors are shown ;

**-x** | **--debug**
:   drastically increase verbosity of the script ; some actions are written on screen ;

**-i** | **--interactive**
:   the script will ask confirmation before some actions ;

**-f** | **--force**
:   force actions to execute, no confirmation is asked when possible ;

**--dry-run**
:   some commands will be shown but not really executed ;

These options just enables or disables a constant flag in the environment; to make
them really "works", you will need to use some of the related functions of the library.
See the [[Global documentation|Global-documentation]] to learn more. Keep in mind that **there
is no automation of these flags effects, you have to us the internal methods to make
them work**.

Common behavior
---------------

Verbosity, interactivity, forcing and debug are some common bash script options any user may
already know ... We tried to keep these classic options in the library to let user evolve in
a known environment.

In the library, these features are handled using simple boolean variables that are all `false`
by default and can be turned on (`true`) by a script's option (or manually in your script).
Each of these flags defines a specific "mode" in which you will run concerned script. A special
method is defined for each of these modes to enable or disable it, constructed like `XXX_mode()`
where `XXX` is the name of the flag. Theses methods accept a single boolean or numeric argument:

-   `1` or `true` to turn the mode "on"
-   `0` or `false` to turn it "off".

The environment variables used by the library are:

    VERBOSE QUIET DEBUG FORCED INTERACTIVE DRYRUN

To enable one of these modes by default in your script, just call corresponding method.
For example:

    #!/bin/bash
    
    # inclusion of the library
    source path/to/piwi-bash-library.bash
    
    # turn the "verbose" mode "on"
    verbose_mode 1

To use a flag value you can simply test it's value writing:

    if [ "$FORCED" = 'true' ]; then ...; else ...; fi

Script output level
-------------------

The **output level** of a script defines the type of information that will be written
on the terminal. A classic schema of this behavior could be:

    [-] QUIET <= normal => VERBOSE => DEBUG [+]

This schema means something like:

-   the "normal" mode is the default script's output ;
-   the "verbose" mode must render some additional information to let the user understand
    what is really running ;
-   the "debug" mode must render much more additional information to let the user *see*
    the command running ;
-   the "quiet" mode must not render anything except errors and necessary information.

### Verbosity

The verbosity is managed through the `VERBOSE` constant flag that can be enabled using
option `--verbose` or its alias `-v`. When it is enabled, it automatically turns OFF the 
`QUIET` mode ([see below](#quietness)).

To write a string if this mode is enabled, you may use the `verbose_echo` method (or its 
shortcut alias `verecho`):

    echo 'this will be seen whatever happens ...'
    verbose_echo 'this will only be seen if the VERBOSE mode is enabled'

Verbosity is automatically disabled in `QUIET` mode ([see below](#quietness)) and 
automatically enabled in `DEBUG` mode ([see below](#debug)).

### Quietness

The quiet mode is handled by variable `QUIET` and can be turned ON with the option `--quiet` or its
alias `-q`. When it is enabled, it automatically turns OFF the `VERBOSE` mode.

To write a string if `QUIET` is DISABLED, you may use the `quiet_echo` method 
(or its shortcut alias `quietecho`):

    echo 'this will be seen whatever happens ...'
    quiet_echo 'this will only be seen if the QUIET mode is disabled'

A good practice is to write only errors in this mode.
This mode is automatically disabled in `VERBOSE` mode ([see above](#verbose)).

### Debugging

The debug mode is handled by variable `DEBUG` and can be turned ON with option `--debug` or its alias `-x`.

To write a string if `DEBUG` is ENABLED, you may use the `debug_echo` method 
(or its shortcut alias `debecho`):

    echo 'this will be seen whatever happens ...'
    debug_echo 'this will only be seen if the DEBUG mode is enabled'

A good practice is to write only development usage information in this mode.

A special method called `debug_exec` is designed to write a job before to run it in
debug mode:

    debug_exec "rm my-file.txt"
    # will remove the file and not output anything in not debug mode
    # will output the job and run it in debug mode:
    rm my-file.txt

This mode automatically enables the `VERBOSE` mode ([see above](#verbose))
and disables the `QUIET` mode ([see below](#quietness)).

Script job control level
------------------------

The **job control level** of a script defines the control of the user upon jobs to run.
A classic schema of this behavior could be:

    [-] FORCED <= normal => INTERACTIVE [+]

This schema means something like:

-   the "normal" mode is the default script's behavior ; some confirmations can be asked to
    user for some jobs when necessary ;
-   the "interactive" mode must try to systematize user's confirmation for jobs to run ;
-   the "forced" mode must try to never ask for user confirmation.

The library also embeds a special "dry-run" mode to control the jobs that *should* run
but not run them actually.

As explained in the [[Global documentation|Global-documentation#job-control]], the job
control is handled by the `evaluate` and `execute` library's methods.

The *job control* feature explained here is managed as long as you use one of the 
following derivative methods:

-   `debug_evaluate` and `debug_exec` which will evaluate/execute the job in "normal" mode, 
    first write it on screen then evaluate/execute it in "debug" mode 
    and only write it on screen in "dry-run" mode
-   `interactive_evaluate` and `interactive_execute` which will do the same as above 
    except that it will questioned the user about job execution in "interactive" mode ;
    you can ask to avoid "debug" execution by setting second argument on `false`.

### Interactivity

The interactivity is managed through the `INTERACTIVE` constant flag that can be turned
ON with option `--interactive` or its alias `-i`.

To write a job using the interactive feature, you may use the `interactive_execute` method 
(or its shortcut alias `iexec`):

    cd my/path
    interactive_execute "rm -f a-file.txt"

When interactivity is enabled, the user will be questioned about the command to run and this
command will only be executed if he answered `yes` to this question (note that the default
user response is `yes` to keep a normal script usage). If the user respond `n` or `no`, the
execution will not be done.

Interactivity is automatically disabled in `FORCED` mode ([see below](#forcing)).

### Forcing

The force feature is managed through the `FORCED` constant flag that can be turned ON with
option `--force` or its alias `-f`.

As the *forced* feature is the opposite of the *interactive* one, you may use the `interactive_execute` method 
(or its shortcut alias `iexec`):

    cd my/path
    interactive_execute "rm -f a-file.txt"

If the *forced* mode is enabled, the command will be executed right now without questioning the user.

This mode is automatically disabled in `INTERACTIVE` mode ([see above](#interactivity)).

### Dry-run

The *dry-run* mode is handled by variable `DRYRUN` and can be turned ON with the option `--dry-run`.

This mode allows you to show the commands that should be executed but not actually execute
them. To do so, you must use the `debug_execute` or `debug_evaluate` methods:

    debug_execute "rm my-file.txt"
    # will remove the file in not-dry-run mode
    # will output in dry-run mode:
    dry-run >> rm my-file.txt

    debug_evaluate "rm my-file.txt"
    # will remove the file in not-dry-run mode
    # will output in dry-run mode:
    dry-run >> rm my-file.txt

This mode automatically disables other *job control* mode: a "dry-run" is always the "normal" behavior
of the script.
