It is possible to clear out part of the Management Engine's firmware to disable it after system bringup.
This can be done with [ME Cleaner](https://github.com/corna/me_cleaner) (not to be confused with the process of "cleaning" the Management Engine firmware). This will have the added benefit of reducing the required size of the firmware image.

_It should be noted that disabling the Management Engine can result in several issues, such as an unstable LPC bus._