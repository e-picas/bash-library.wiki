Check script's syntax
---------------------

For a first syntax validation, you may run: `bash -n script.sh` or use `set -u` at the top of it.

A very useful tool is available online at <http://www.shellcheck.net/>.

About booleans
--------------

Using booleans in scripts is always very useful. The problem is that the *bash* shell 
(and any other shell) does not "type" variables to let user test a boolean the same way 
he would in other languages.

The script below is a simple test that shows that the best way to use booleans seems 
to be `[ "$bool" = 'true' ] && echo 'is true' || echo 'is false';`:

```
#!/bin/bash

echo "##"
mytest=true
$mytest && echo 'is true' || echo 'is false';
[ "$mytest" = 'true' ] && echo 'is true' || echo 'is false';
! $mytest && echo 'is false' || echo 'is true';
[ "$mytest" != 'true' ] && echo 'is false' || echo 'is true';

echo "##"
mytest='true'
$mytest && echo 'is true' || echo 'is false';
[ "$mytest" = 'true' ] && echo 'is true' || echo 'is false';
! $mytest && echo 'is false' || echo 'is true';
[ "$mytest" != 'true' ] && echo 'is false' || echo 'is true';

echo "##"
mytest=false
$mytest && echo 'is true' || echo 'is false';
[ "$mytest" = 'true' ] && echo 'is true' || echo 'is false';
! $mytest && echo 'is false' || echo 'is true';
[ "$mytest" != 'true' ] && echo 'is false' || echo 'is true';

echo "##"
mytest='false'
$mytest && echo 'is true' || echo 'is false';
[ "$mytest" = 'true' ] && echo 'is true' || echo 'is false';
! $mytest && echo 'is false' || echo 'is true';
[ "$mytest" != 'true' ] && echo 'is false' || echo 'is true';
```

As wa can see, the `[ "$bool" = 'true' ]` notation is always right and naturally 
protected against variable expansion.

Build a stack trace
-------------------

When developing in *bash*, an interesting feature is to be able to print 
a stack trace of each calls (like some other languages often do). 
The piece of script below constructs a string like:

```
Stack trace:
#0 'dev_error ()' : called in 'binstaller.sh' at line 338
#1 'find_binstaller_file ()' : called in 'tests/devtools-install.sh' at line 42
#2 'test ()' : called in 'tests/devtools-install.sh' at line 46
#3 tests/devtools-install.sh : main
```

Please note that this has NOT been tested a lot (but it seems to work well for quite simple cases):

```
echo "Stack trace:"
local i=0
for t in "${BASH_SOURCE[@]}"; do
    [ $i -lt $((${#BASH_SOURCE[@]} - 1)) ] \
        && echo "#${i} '${FUNCNAME[$i]} ()' : called in '${BASH_SOURCE[$i+1]}' at line ${BASH_LINENO[$i]}" \
        || echo "#${i} ${BASH_SOURCE[$i]} : ${FUNCNAME[$i]}" ;
    i=$((i + 1))
done
```

Search about library's installation
-----------------------------------

Basic files to install are:

    piwi-bash-library.bash          (bin/piwi-bash-library.bash)
    piwi-bash-library.man           (man/piwi-bash-library.man)
    piwi-bash-library.url           (man/piwi-bash-library.url)

and optionally:

    piwi-bash-library-DOC.md        (DOCUMENTATION.md)
    piwi-bash-library-README.md     (README.md)
    samples/                        (samples/)

### Global installation

-   see <http://en.wikipedia.org/wiki/Unix_filesystem>
-   see <http://en.wikipedia.org/wiki/Man_page>


    /usr/lib/piwi-bash-library/ ...
    /usr/bin/piwi-bash-library -> /usr/lib/piwi-bash-library/piwi-bash-library.bash
    /usr/share/man/man3/piwi-bash-library.3 -> /usr/lib/piwi-bash-library/piwi-bash-library.man

An install script could be:

    PBL_ROOT=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
    PREFIX=/usr/
    mkdir -p "$PREFIX/"{lib/piwi-bash-library,bin,share/man/{man3,web}}
    cp "$PBL_ROOT/bin/piwi-bash-library.bash" "$PREFIX/lib/piwi-bash-library/"
    cp "$PBL_ROOT/man/piwi-bash-library.man" "$PREFIX/lib/piwi-bash-library/"
    cp "$PBL_ROOT/man/piwi-bash-library.url" "$PREFIX/lib/piwi-bash-library/"
    ln -s "$PREFIX/lib/piwi-bash-library/piwi-bash-library.bash" "$PREFIX/bin/piwi-bash-library"
    chmod a+x "$PREFIX/lib/piwi-bash-library/piwi-bash-library.bash" "$PREFIX/bin/piwi-bash-library"
    ln -s "$PREFIX/lib/piwi-bash-library/piwi-bash-library.man" "$PREFIX/share/man/man3/piwi-bash-library.3"
    ln -s "$PREFIX/lib/piwi-bash-library/piwi-bash-library.url" "$PREFIX/share/man/web/"

and optionally:

    cp -r "$PBL_ROOT/demo" "$PREFIX/lib/piwi-bash-library/samples"
    cp "$PBL_ROOT/README.md" "$PREFIX/lib/piwi-bash-library/piwi-bash-library-README.md"
    cp "$PBL_ROOT/DOCUMENTATION.md" "$PREFIX/lib/piwi-bash-library/piwi-bash-library-DOC.md"


### Local installation

    root-dir/piwi-bash-library/ ...

If the project has a `bin` directory:

    root-dir/bin/piwi-bash-library -> root-dir/piwi-bash-library/piwi-bash-library.bash

An install script could be:

    PBL_ROOT=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
    PREFIX=[>> PROJECT ROOT DIR <<]
    mkdir -p "$PREFIX/piwi-bash-library"
    cp "$PBL_ROOT/bin/piwi-bash-library.bash" "$PREFIX/piwi-bash-library/"
    cp "$PBL_ROOT/man/piwi-bash-library.man" "$PREFIX/piwi-bash-library/"
    cp "$PBL_ROOT/man/piwi-bash-library.url" "$PREFIX/piwi-bash-library/"
    chmod a+x "$PREFIX/piwi-bash-library/piwi-bash-library.bash"
    [ -d "$PREFIX/bin" ] && ln -s "$PREFIX/piwi-bash-library/piwi-bash-library.bash" "$PREFIX/bin/piwi-bash-library"

and optionally:

    cp -r "$PBL_ROOT/demo" "$PREFIX/piwi-bash-library/samples"
    cp "$PBL_ROOT/README.md" "$PREFIX/piwi-bash-library/piwi-bash-library-README.md"
    cp "$PBL_ROOT/DOCUMENTATION.md" "$PREFIX/piwi-bash-library/piwi-bash-library-DOC.md"


Search about script options, arguments and piped input
------------------------------------------------------

The goal is to be able to:

-   mix short and long options
-   mix arguments and options
-   redirect a previous command result by a pipe
-   use required and optional options' arguments

If the `getopt` command is available and is the "new" version, the best seems
to let it re-arrange options as it works quite fine in most of cases:

    getopt --test > /dev/null
    if [ -n $? ] && [ $? -ne 4 ]; then
        echo "your version og 'getopt' is not enough!" >2
        exit 1
    fi

The rules for options' arguments must be:

-   for short and long options:
    -   if an argument contains special characters or a space, it must be surrounded
        between quotes (simples or doubles)
-   for short options:
    -   if the argument is required, it can be written just after the option, separated
        by an equal sign eventually, or as the next argument, separated by a space
    -   if the argument is optional, it must be written just after the option, separated
        by an equal sign eventually (no space is allowed as the argument is optional)
-   for long options:
    -   if the argument is required, it can be written separated from the option by an
        equal sign or a space
    -   if the argument is optional, it must be written separated from the option by an
        equal sign (no space is allowed as the argument is optional)


    # command line "as is"
    echo "> original script's arguments are: $*"
    
    # read any piped content via '/dev/stdin'
    read_from_pipe '/dev/stdin'
    echo "> piped content is: $SCRIPT_INPUT"
    
    # definitions of short and long options
    OPTIONS_ALLOWED="t:u::a${COMMON_OPTIONS_ALLOWED}"
    LONG_OPTIONS_ALLOWED="test1:,test2::,${COMMON_LONG_OPTIONS_ALLOWED}"
    
    # check
    echo "> short options are: ${OPTIONS_ALLOWED}"
    shortopts_table=( $(get_short_options_array) )
    echo "> short options table is: ${shortopts_table[@]}"
    echo "> long options are: ${LONG_OPTIONS_ALLOWED}"
    longopts_table=( $(get_long_options_array) )
    echo "> long options table is: ${longopts_table[@]}"
    
    # rearrangement of options & arguments using 'getopt'
    rearrange_script_options_new "$0" "$@"
    echo "> SCRIPT_PARAMS are: $SCRIPT_PARAMS"
    eval set -- "$SCRIPT_PARAMS"
    
    # check of new script arguments
    echo "> script's arguments are now:"
    echo "  $*"
    
    # loop over options
    OPTIND=1
    while getopts ":${OPTIONS_ALLOWED}" OPTION; do
    
        # OPTIND is the current option index
    
        # OPTNAME should be the one letter name of short option
        OPTNAME="$OPTION"
    
        # OPTARG should be the optional argument of the option
        OPTARG="$(get_option_arg "${OPTARG:-}")"

        #echo "> for option index '${OPTIND}' option is '${OPTNAME}' with argument '${OPTARG}'"
        case "$OPTNAME" in
    
            # case of long options
            -)
    
                # LONGOPTIND should be the same as OPTIND
    
                # LONGOPTNAME should be the name of the long option
                LONGOPTNAME="$(get_long_option "$OPTARG")"
    
                # LONGOPTARG should be the required or optional argument of the option
                LONGOPTARG="$(get_long_option_arg "$OPTARG")"
                # special load of arg if it is required (no mandatory equal sign)
                optiondef_ind=$(array_search "$LONGOPTNAME" "${longopts_table[@]}")
                [ -z "$optiondef_ind" ] && optiondef_ind=$(array_search "${LONGOPTNAME}:" "${longopts_table[@]}");
                [ -z "$optiondef_ind" ] && optiondef_ind=$(array_search "${LONGOPTNAME}::" "${longopts_table[@]}");
                optiondef="${longopts_table[${optiondef_ind}]}"
                if [ -n "$LONGOPTARG" ]||[ "${optiondef: -1}" = ':' ]; then
                    LONGOPTARG="${!OPTIND}"
                    OPTIND=$((OPTIND + 1))
                fi
    
                case "$LONGOPTION" in
                    *) echo " - [${OPTIND}] long option '${LONGOPTNAME}' with arg '${LONGOPTARG}'";;
                    \?) echo " - [${OPTIND}] unknown long option '${LONGOPTNAME}'";;
                esac
                ;;
    
            # case of short options
            *) echo " - [${OPTIND}] option '$OPTION' with arg '$OPTARG'";;
            \?) echo " - [${OPTIND}] unknown option '$OPTION'";;
    
        esac
    done
