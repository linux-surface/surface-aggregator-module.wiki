This driver has basic support for clipboard detachment handling (e.g. unmounting of devices attached to the base).
The driver itself does not do anything more than sending an event to user-space and awaiting a reply.
A separate daemon is required to handle these events.
Have a look at [this][dtx-daemon] repository for a basic implementation of such a daemon.


[dtx-daemon]: https://github.com/linux-surface/surface-dtx-daemon