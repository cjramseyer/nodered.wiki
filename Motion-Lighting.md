This is just a simple flow since I haven't yet added many motion sensors.  Just one so far out in the Kitchen.
Rather than leaving a light on all night, if one of us gets up to go to the kitchen in the middle off the night, turn on the kitchen pendants.

![Motion](https://github.com/cjramseyer/nodered/blob/master/images/motionlights.jpg)

Triggering the lights to turn on when there is motion detected was very easy.  I use a NodeMCU with a ir motion sensor (I use the [BruhAutomation Multisensor](https://www.youtube.com/watch?v=jpjfVc-9IrQ&t=699s) design) and turn on the Kitchen pendant lights.  I had originally setup both a shelly switch, AND Philips Hue bulbs, to have both manually operated switch, and be able to dim the lights.  That did not work well.  I have regular LED builbs in the pendants now and just turn the shelly on/off.

The timer to keep the lights on was a challenge.  I could just set a 10 minute timer and leave it that way.  10 minutes is probably usually long enough (it's not) before turning the lights off again.  What if someone uses the switch on the wall?  What if they turn on the pendants but it isn't very late, so they should not just time out?

So I account for these things.  The timer is setup for 10 minutes but gets reset every time it detects motion.  If the switch for the lights is used, but it isn't time for the motion sensor to be active, just leave them alone and don't use the timer.  The link in this flow is so when the house switches to sleep mode, the lights are turned off if they are on, so they can be triggered with the motion sensor