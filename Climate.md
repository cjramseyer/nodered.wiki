Our climate control has been almost entirely automated in NodeRed/HomeAssistant.
The current thermostat (Google Nest), isn't truly as "smart" as it should be compared to when the Nest originally came out on the market.  As an example, the thermostat doesn't seem to learn the same way or create the auto-learn schedule quite accurately, and the home/away functionality doesn't really work at all.  All of the "smart" features of the Nest itself have been disabled, and HA/NodeRed handle all of that.  The Nest merely functions as a basic thermostat (if all else fails, it will still work as a thermostat on its own), and NodeRed handles all the automation.

![Climate1](https://github.com/cjramseyer/nodered/blob/master/images/climate1.jpg)

The first part of this flow checks the housemode, and based on that, sets a climate mode (Comfort, Sleep, Away).
This correlates to the temp to maintain during the day. when we are sleeping, and when the house in unoccupied.
Next, the target temp (for the given climate mode) is monitored for changes, and will be updated if the temp on the thermostat is manually changed, if someone indicates they are too cold or too warm, and which mode the system is in (heat or cool)

![Climate2](https://github.com/cjramseyer/nodered/blob/master/images/climate2.jpg)

Next is the reset target temp parts of the flow.  At two points in the day, the comfort or sleep temps are reset to default base values.  This is so the temp to main doesn't get wildly out of sync with the occupants in our house.  Also, when the mode of the HVAC system changes, the base values should also change.

![Climate2](https://github.com/cjramseyer/nodered/blob/master/images/climate3.jpg)Then the target temps and too warm or too cold buttons are monitored to adjust the HVAC temp if someone desires.  This is also done with reference to with climate mode should be observed.

The Nest has multiple modes, heat, cool, heat/cool, and off.  In the Winter and Summer the modes seem straight-forward.  The challenge is the in-between, when auto (both heating and A/C would be used depending on the current temp.  The way I built this, is in the Winter, switch to heat.  In the summer switch to cool.  In the Spring and Fall, using the average outside temp over the last 5 days, switch to the heat/cool (auto) mode when that temp is between 60 and 70 degrees (F).  the average is calculated every hour on the hour for the average daily temp and updated every night at midnight.  Then that average is monitored of the last 5 days.  When the temperature is consistently between 60 and 70 degrees, the system will auto switch to the heat/cool mode, and should be minimal heating and cooling.

![Climate3](https://github.com/cjramseyer/nodered/blob/master/images/climate3.jpg)

Lastly is the automated filter monitoring.  This keeps track of the amount of time the heating or AC has been run today, the last day, and the last 7 days.  This is tracked to record the amount of time in hours that filter has been used, and remind us to replace it when it's has gotten near it useful lifetime.  I have an NFC tag attached to the furnace, that I scan when I replace the filter, which zeros this out and we start again.

![Climate4](https://github.com/cjramseyer/nodered/blob/master/images/climate4.jpg)

Our HVAC system is due to be replaced soon, so this will need some updates depending on the system we get installed.  I also plan to install a heated floor system, which will help keep the house more comfortable, and be able to be more targeted to certain rooms.

This is the frontend of the filter tracking:

![Filter](https://github.com/cjramseyer/nodered/blob/master/images/filter.jpg)