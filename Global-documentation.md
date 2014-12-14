

Job control
-----------

The *job control* is handled in the library by two "families" of methods:

-   `execute` to run a sub-job, and its derivatives `interactive_execute` and
    `debug_execute`
-   `evaluate` to run a sub-job with a full management of its outputs and final status,
    and its derivatives `interactive_evaluate` and `debug_evaluate`.

Please see the [[Job control level|Scripts-common-options-flags#script-job-control-level]]
section of the documentation for information about the *interactive*, *forcing* and *dry-run*
management.

