The library handles, if you say so, a set of commonly used arguments that enables/disables
a set of flags or actions commonly used. See the [[Scripts Usage|Scripts-Usage]] document
for a coding usage review.

For a full example with custom options, see 
[the `demo/getopts-test.sh` script](http://github.com/piwi/bash-library/blob/master/demo/getopts-test.sh).

The following "common" options are proposed for scripts using the library (and allowing their usage):

-   [[Verbosity, interactivity, forcing & debug|Scripts-common-options-flags]]
    -   [[Verbosity|Scripts-common-options-flags#verbosity]]
    -   [[Quietness|Scripts-common-options-flags#quietness]]
    -   [[Debugging|Scripts-common-options-flags#debugging]]
    -   [[Interactivity|Scripts-common-options-flags#interactivity]]
    -   [[Forcing|Scripts-common-options-flags#forcing]]
    -   [[Dry-run|Scripts-common-options-flags#dry-run]]
-   [[Manpage & script info|Scripts-common-options-infos]]
    -   [[Usage|Scripts-common-options-infos#usage]]
    -   [[Help|Scripts-common-options-infos#help]]
    -   [[Manpage|Scripts-common-options-infos#manpage]]
    -   [[Version|Scripts-common-options-infos#version]]

Other useful options
--------------------

**-l** | **--log**
:   set a log filename to replace default

**-d** | **--working-dir**
:   set the working directory path which will replace current working directory
