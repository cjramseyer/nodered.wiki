This year brought about lots of changes.  Along them, we both now work-from-home.  I have been WFH since March 6 and have not returned to my office since.  If given the choice, I will keep it this way.  My other half has also been working from home since Mar, but briefly returned to the office when it seemed like things were getting better locally.  She is now back home full time.

I built this to handle automating working from home versus working from the office.
When we are both out of the house (at work), the heat or AC get turned down, the lights get turned off, etc.
Being at home, we need some lights on in the morning, and the heat turned up so we aren't cold in the winter months.  I need lights in my office (the cave), she needs lights in her office, but if one of us leaves, then those lights can be turned off, etc.)

This is a complex automation.  It can be triggered right inside node-red for troubleshooting or maintenance, the lights are specific to each of us.  If the automatic function is disabled, it is returned to automatic for us in case we forget.

![Work-from-Home](https://github.com/cjramseyer/nodered/blob/master/images/wfh1.jpg)

![Work-from-Home](https://github.com/cjramseyer/nodered/blob/master/images/wfh2.jpg)

Update (12/18/2020): I updated the flow and adjusted the WFH time (7a to 6p) to 7a to 5p.  At 5pm the WFH function itself will be disabled, but the auxiliary light will be left on, but at reduce brightness.  This will be an indicator that its the end of the day and it's important to "work-to-live" not "live-to-work".  It's important to me to have a healthy lifestyle.  I enjoy what I do, and I love to solve challenges, but I don't need to work all the time.

Update 01/02/2021: This flow has been updated further and remains in progress.  The temperature setting components have been moved to a subflow, because the is used elsewhere in my automations in Node-Red on other flows.  I also tried to add some calendar controls using a Google calendar entry call 'Work-Holiday' which will prevent the WFH input_boolean from being enabled.  Which limits the triggers in the flow.  This still needs a great deal of improvement.  Those improvements will come with additional sensors and automated devices (localized heat, radiant floor heating, etc.)

This is due to have more added to it as I enable more of the house with smart devices.  This automation also looks at a google calendar for each person so that the WFH automations (turning lights on, etc.), the things that specifically ahppen because we are working from home (instead of just being home during the day) don't go off.  Like lights that get turned on @ 7am because that is when we normally get in the office.  If we are home and off on a Tuesday, for example, don't turn on the office light @ 7am.  This also accounts for holidays

I plan to tie this in with the alarm function too, so the alarm can trigger WFH actions on the appropriate days.

Update 02/07/2021: Further updates have added a "busy" light which is set to turn red in one office when the other person is in a meeting, on the phone, doing a presentation.  This is manual at the moment, but working on ways to detect the various busy modes to automate it.