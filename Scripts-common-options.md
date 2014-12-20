The library handles, if you say so, a set of commonly used arguments that enables/disables
a set of flags or actions commonly used. See the [[Scripts usage|Scripts-usage]] document
for a coding usage review.

For a full example with custom options, see 
[the `samples/getopts-test.sh` script](http://github.com/piwi/bash-library/blob/master/samples/getopts-test.sh).

The following "common" options are proposed for scripts using the library (and allowing their usage):

-   [[Verbosity, interactivity, forcing & debug|Scripts-common-options-flags]]
    -   [[Common behavior|Scripts-common-options-flags#common-behavior]]
    -   [[Output level|Scripts-common-options-flags#script-output-level]]
        -   [[Verbosity|Scripts-common-options-flags#verbosity]]
        -   [[Quietness|Scripts-common-options-flags#quietness]]
        -   [[Debugging|Scripts-common-options-flags#debugging]]
    -   [[Job control level|Scripts-common-options-flags#script-job-control-level]]
        -   [[Interactivity|Scripts-common-options-flags#interactivity]]
        -   [[Forcing|Scripts-common-options-flags#forcing]]
        -   [[Dry-run|Scripts-common-options-flags#dry-run]]
-   [[Informational strings|Scripts-common-options-infos]]
    -   [[Common strings|Scripts-common-options-infos#common-strings]]
    -   [[Synopsis & usage|Scripts-common-options-infos#synopsis-&-usage]]
    -   [[Help|Scripts-common-options-infos#help]]
    -   [[Manual|Scripts-common-options-infos#manual]]
    -   [[Version|Scripts-common-options-infos#version]]
-   [[Other useful options|Scripts-common-options-internals]]
