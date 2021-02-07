This flow represents the "mode" or period of the day in which to operate.
This is partially time-based, but for the sleep and morning modes, while time limited, driven by certain actions in the house.

Morning is time limited to prevent accidental trigger in the middle of the night.  This turns on a couple basic lights, will trigger the coffee pot to start, etc.  This is "triggered" if someone in the master bedroom turns on the lights, or if the pendant lights in the kitchen (also used in motion control) are triggered either by automation or the switch. The daytime parts (day, afternoon, evening, night) are time driven, but try to follow sun events, so the time adjusts relatively automatically through out the year

![Housemode](https://github.com/cjramseyer/nodered/blob/master/images/Housemode1.jpg)

The automations for the different times of day are also in the flow.  There are things that will trigger "sleep" mode, such as turning off the master bedroom lights, which come on in the evening so we are not walking into a dark room, but only if it is after 11pm.  The Mode switch just triggers different items depending on which House mode is selected.

![Housemode2](https://github.com/cjramseyer/nodered/blob/master/images/Housemode2.jpg)

February updates: The flow has been improved to observe different times for the morning housemode on weekends versus weekdays.  Additional triggers are still needed including other motion sensors.  So still work in progress.  I left the trigger coffee item in here, just need to find/make a "smart" coffee pot.  Always on the look out.  Another NodeMCU perhaps?