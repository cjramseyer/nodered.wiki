The scheduled lighting automation controls three categories of lighting on a schedule.

The first of these is our exterior lights.  We have lights for the front and side doors, plus flood lights on the back of the house.  These should be one from dusk to dawn.  The twist, is that throughout the year, when the sun goes down or comes up changes.  I use the Big Timer node to automatically follow these changes

![Exterior lights](https://github.com/cjramseyer/nodered/blob/master/images/exteriorlighting.jpg)

Then there is general nightlights such as in the hallway, or kitchen, some of which might be motion triggered so they aren't on unless someone is there.
This also controls room-based nightlights.  For my daughter's room, but only turn it on if she is home.

![General Nightlights](https://github.com/cjramseyer/nodered/blob/master/images/generalnightlights.jpg)

All of these have a dropdown in the front-end that enables them to be overridden by a user.  Turn them on off schedule, turn them off when they should be on.  Disable the automation entirely, or control them manually and bypass the automation.  In case we forget to switch them back to the automatic mode (we did that before I implementa "return-to-auto" feature that will return the lights back to their automated function the next time it cycles.

![Room Nightlights](https://github.com/cjramseyer/nodered/blob/master/images/roomnightlights.jpg)