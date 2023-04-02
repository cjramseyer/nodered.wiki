This flow was originally based on a YouTube video from [The HookUp](https://www.youtube.com/watch?v=SuoSXVqjyfc&t=692s).
Rob does videos on different topics, and gives good explanations of the why or how he did something.  This is a great place to start.

My flow for presence still uses Rob's concept, but I have four people instead of his two, and I am not using Wifi for presence, instead using Google Location Sharing.

So the basic flow for one person is: Person (person entity with device trackers attached like mobile phone) --> Home/Away (switch) --> Neighboardhood (switch) --> Status

Example: CJ (me) --> Google Location Sharing (=home), change Home/Away (input_boolean on or off)

I replicate this for each user.  Then this affects another input boolean (occupied) to indicate when the house is occupied by anyone.
I also added a guest "person" too, just like Rob talks about in his video (House Guests).
I modified this flow slightly to have a delay of 3 minutes when someone is both 'away' and NOT in 'neighborhood' before being marked away.
When someone (who is tracked), is in the neighborhood, but not yet home, certain automations will start to fire.  This accounts for any delay that might occur in updates to HA.  Google Location sharing (for me), was the fastest at determining home versus away.  Faster than the HA companion app, and since I tend to disable wifi when not home to save battery, I don't use wifi for presence at home either

![Individual Presence Detection](https://github.com/cjramseyer/nodered/blob/master/images/presence1.jpg)

Originally, since I had more than two people compared to the example in Rob's video, I had a lot of current state nodes flowing into one another.
I recently change that to an HA group and just use the current state on the HA group instead of individuals.  If anyone is "home" then the group is on blocking the flow so the Home Occupied input boolean remains 'on' until everyone has left.
This takes care of my 4 people, but this also allows me to have as many people as I want now and add/remove any given individual should anything change.

![Home/Away and Vacation mode](https://github.com/cjramseyer/nodered/blob/master/images/presence2.jpg)

Work-in-progress
![Room presence 1](https://github.com/cjramseyer/nodered/blob/master/images/presence3.jpg)
![Room presence 2](https://github.com/cjramseyer/nodered/blob/master/images/presence4.jpg)

Consideration while building this:

- Flow works for any number of people (I can add/remove an individual from this at anytime)
- Requires nothing to be installed on a user device in order to function (I didn't want to have to install the HA app on my kids phones)
- Not dependent on wifi being on
- Works for more than just 'home'

These are what is currently setup, and can likely be done better than this.  Add your comments to the automation discussion [here](https://github.com/cjramseyer/General/discussions/4).  I welcome questions, comments, and suggestions on way to improve this.