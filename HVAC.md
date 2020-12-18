This is our climate control.  Currently we have a central AC/Heat system.
Eventually this will also control a heated floor system tied into the other flows (Presence, WFH), plus a constant hot water setup which will make sure every tap has nearly instant hot water.  I hate washing my hands in cold water, especially in the winter.

![HVAC](https://github.com/cjramseyer/nodered/blob/master/images/hvac.jpg)

This controls a panel in the front end that stores stats for our furnace filter and lets us know when it's time to replace it based in usage instead of just a arbitrary amount of time (typically 3 months).  This shows what the HVAC system is doing now (heat, cool, auto), how much time the system has been actively running on the current filter, average amount of time last 7 days and an estimated amount of time until the filter should be replaced.

![Furnace Filter](https://github.com/cjramseyer/nodered/blob/master/images/furnacefilter.jpg)

There is also a subflow, to set the comfort temp for us so it won't be too cold or hot in the house when we are home or get home from being away

![Comfort Temp](https://github.com/cjramseyer/nodered/blob/master/images/comforttemp.jpg)

If in heat mode, set the proper heating temperature, similar for cool, if the thermostat is set to Auto, this will set the upper and lower range.