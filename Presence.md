This flow was originally based on a YouTube video from [The HookUp](https://www.youtube.com/watch?v=SuoSXVqjyfc&t=692s).
Rob does videos on different topics, and gives good explanations of the why or how he did something.  This is a great place to start.

My flow for presence still uses Rob's concept, but I have four people instead of his two, and I am not using the Wifi, but Google Location Sharing.

So the basic flow for one person is: Person --> detection method --> Status

Example: CJ (me) --> Google Location Sharing (=home), change Home/Away (input_boolean on or off)

I replicate this for each user.  Then this affects another input boolean (occupied) to indicate when the house is occupied by anyone.
I also added a guest "person" too, just like Rob talks about in his video (House Guests).
I modified this recently because it was very sensitive, and marking me away, when I was still sitting in my office.  I haven't figure out why, but my flow now includes a delay if I leave, to make sure that each person has been away for at least 5 minutes, before marking them away in the house.

![Individual Presence Detection](https://github.com/cjramseyer/nodered/blob/master/images/presence1.jpg)

Originally, since I had more than two people compared to the example in Rob's video, I had a lot of current state nodes flowing into one another.
I recently change that to an HA group and just use the current state on the HA group instead of individuals.  If anyone is "home" then the group is on blocking the flow so the Home Occupied input boolean remains 'on' until everyone has left.
This takes care of my 4 people, but this also allows me to have as many people as I want now and add/remove any given individual should anything change.

I moved the vacation flow to be separate since I plan to update it and I expect it to be more complex.
Lastly there is "pre-staging" our heating & cooling.  But since this year has us working from home, it accounts for a work-from-home (WFH) mode, as well as whether or not we are here.  This pre-stage only runs during the work week, since we would be home at different time and more often on the weekends.

![End-of-Day Prestage](https://github.com/cjramseyer/nodered/blob/master/images/Presence2.jpg)

These are what is currently setup, and can likely be done better than this.  Add your comments to the automation discussion [here](https://github.com/cjramseyer/General/discussions/4).  That is a Q&A discussion board where everyone can ask questions to get answers, or simply share how they have done something.