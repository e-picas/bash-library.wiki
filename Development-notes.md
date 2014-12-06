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
