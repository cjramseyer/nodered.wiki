This flow is more about the system where Node-Red and Home Assistant are running.
This monitors for my shelly devices to display a switch when they have firmware updates available, controls an indicator that shows Node-Red is functioning.
I have just added a touch screen control surface (7" Android tablet) using Fully Kiosk.  I built a charge controller from a Shelly 1, and monitor the battery of the tablet.  The switch is turned on when the tablet hit 15% and turned off when it reaches 100%.  This way, I don't have to monitor when the tablet needs to be plugged in.  Some work is necessary to reduce consumption on the tablet since the battery is exhausted in about a day.

![Update Status](https://github.com/cjramseyer/nodered/blob/master/images/system-battery.jpg)

I am also monitoring our cell phones battery status to make sure they get charged, this will eventually be connected to a notification mechanism replacing the same function that we used to have with Life360.  Why don't I just used Life360?  As stated elsewhere, I am trying to reduce dependance on the cloud for devices and automations.  While I don't think I need to worry about it for cellular service in general, Life360 is a company for which there is no guarantee will continue to operate in it's current model.  They may change there service model and require a paid subscription for all users instead of offering two tiers.  They previously had a property tag and recovery service for premium members to which I subscribed.  Shortly after, that service was discontinued altogether with no alternative.

![Battery monitoring](https://github.com/cjramseyer/nodered/blob/master/images/system-other.jpg)

This flow has a backup trigger that takes a weekly snapshot of HA.  I don't do the everyday backup any longer since I am running HA in proxmox and just take a snapshot of the VM each night.  When there are updates, I just clone the VM before the update, so that I can restore immediately if the update fails.

![Voice Announcement Test](https://github.com/cjramseyer/nodered/blob/master/images/system-backup.jpg)