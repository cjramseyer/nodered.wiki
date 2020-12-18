There are tons of ways to automate lights.  But the most basic is by a schedule.  This is also usually the very first thing that most people think of when they think smarthome and this is usually the first automated things in the house.  It is pretty easy.
Get a "smart" light, plug it in, set it up, set the schedule and walk away.  This is perfectly fine if that is what you need.

I, however, had a different idea, and different methods of automating them in Node-Red.

We have lights that turn on and off on a schedule (sort of).  We have holiday lights that are on/off on a schedule (sort of).  We have motion activated lights.  Lights triggered by other automations.

1. [Scheduled lighting](https://github.com/cjramseyer/nodered/wiki/Scheduled-Lighting)
2. [Motion lighting](https://github.com/cjramseyer/nodered/wiki/Motion-Lighting)
3. [Lighting Displays](https://github.com/cjramseyer/nodered/wiki/Lighting-Displays)
4. WLED (Not built yet, but working on this one

- Scheduled lighting is just what it says, lights that are turned on or off on a schedule, with a twist.
- Motion lighting is self-explanatory.
- Lighting Displays is to have lights that are only setup during certain times of the year, be turned on and off on a schedule and some that affect or lighting schedules.  Halloween enables the halloween light display which is both inside and outside, an turns off some of the regular exterior lighting for a little bit to have that spooky effect.  But we don't leave this on all night, and want the regular lights to come back on