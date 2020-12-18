This flow was originally based on a YouTube video from [The HookUp](https://www.youtube.com/watch?v=SuoSXVqjyfc&t=692s).
Rob does videos on different topics, and give good explanations of the why or how he did something.  This is a great place to start.

My flow for presence still uses Rob's concept, but I have four people instead of his two, and I am not using the Wifi, but Google Location Sharing.

So the basic flow for one person is: Person --> detection method --> Status

Example: CJ (me) --> Google Location Sharing (=home), change Home/Away (input_boolean on or off)

I replicate this for each user.  Then this affects another input boolean (occupied) to indicate when the house is occupied by anyone.
I also added a guest "person" too, just like Rob talks about in his video (House Guests).
I modified this recently because it was very sensitive, and marking my away, when I was still sitting in my office.  I haven't figure out why, but my flow now includes a delay if I leave, to make sure that I stayed away for more than 5 minutes, before marking me away in the house.

![Basic Presence Detection](https://github.com/cjramseyer/nodered/blob/master/images/Presence1.JPG)

This is a little more complex than what Rob described, but still the same basic premise.

Next I added a vacation input_boolean to mark when we are out on vacation.  I included this in presence, because it is whether anyone is home or not for a longer period.  This triggers things like randomly turning lights on and off to appear like the house is occupied.

![Vacation Mode](https://github.com/cjramseyer/nodered/blob/master/images/Presence2.JPG)

Lastly there is "pre-staging" our heating & cooling.  But since this year has us working from home, it accounts for a work-from-home (WFH) mode, as well as whether or not we are here.

![HVAC Prestage](https://github.com/cjramseyer/nodered/blob/master/images/Presence3.jpg)

These are what is currently setup, and can likely be done better than this.  Add your comments to the automation discussion [here](https://github.com/cjramseyer/General/discussions/4).  That is a Q&A discussion board where everyone can ask questions to get answers, or simply share how they have done something.