Using events to drive an application forward is often how a lot of applications run. Many websites have minor events, like somebody updating a status and tagging people. That new status may appear as a notification as "you were tagged in this thing". Or there can be events on somebody logging into a website, or a game server. Or many video games that people die or reset in, it often shows up in the chat how they died.
To implement the event listener, there's a simple EventEmitter that does most of what one would need. There are different versions (v2 or v3) that are supposedly less processor heavy and run time is a little faster, but the EventEmitter is all we really need to get the job done. To implement, it's quite simple.

    const EventEmitter = require('events').EventEmitter;

That EventEmitter is now an object you can use.

    const playerEvents = new EventEmitter;

Now there's a specific object for when a player event happens that can be announced. Along with that, a function that can announce the death, like:

    function playerHasDied(username) {
    // Assuming we already have a function to alert all users.
      alertAllUsers(`${username} has died.`);
    }

OR

    function playerHasBeenKilledBy(playerKilled, playerKilledBy, weapon) {
    // Again assuming we already have a function to alert all users.
      alertAllUsers(`${playerKilledBy} has slain ${playerKilled} using ${weapon}.`
    }

There's many many uses for the event listeners, and a lot more complication when you get a lot of events waiting to happen, but in a broad sense, they're very useful in making sure your app can help itself move forward without the user specifically asking the website what is happening all the time. Automatic updates, alerts, notifications, etc. Many, many things can be attached to an event, and activated by users or by a certain piece of the application, or even by another event. Chained events can end up very useful as well. Events take a user experience from being what could be quite simple to something that can have plenty of complexity to it and really bring the user to better enjoy a website that they don't have to be so proactive about. 