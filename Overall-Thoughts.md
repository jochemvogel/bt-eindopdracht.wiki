## Things I learned
The thing I learned the most was the progressive enhancement mindset/way of working. It's really tempting to create a stunning app with nice features, animations, transition etc. But it's not really nice for some users. Because of that you need to start with the HTML. Make it semantic and make sure screenreaders etc. understand it. You don't really have to optimise for it or spend a lot of time testing it. You could do that, but with creating semantic HTML and adding aria-labels where needed, you're doing a lot of users a great favour.

When you've done that, you can go further with the rest of the app. First add some styling. Then think about the things you implemented. Do browsers support this? Just checking it on caniuse.com is enough. After that. TEST. I just typed some things in caniuse.com and I thought I was good to go. Until I tested it and `<input type="datetime-local">` was not supported in Firefox. Not only old versions, but in whole Firefox. You only know these things if you test it.

Last, but not least you can add some nice whoop whoop styling animations things. Try to make the app more pleasurable for the users that are able to get this experience. Won't have to be sick animations. Can be some nice (small) transitions that will improve the UX. It's not only JavaScript in this last part, btw. CSS is also part of it.

Some other thing I learned was that you don't want to give users the thought that they miss something. _"Please enable JavaScript in order to use this button"_ is not that nice. Some users (like us, webdevelopers) understand this, but a lot of users don't. Instead just don't show that button. They'll see the button if they enable JavaScript, but if they have disabled it (for some reason) just don't show it. They don't have to know that they miss something. But, be sure that the thing you hide is not a core functionality of the app. In my app I have a notification button. It's a nice to have for users, but the app works without notifications.

## Struggles
I struggled too much with things that are not meant for this course. For example a working database and web socket server. In the ideal scenario you want to save those matches to a database instead of a json file, but that's not what this course is all about. The same story with the websockets. I'm using the Notifications API and I wanted to make those notifications appear based on an edited match. So I tried to create a websocket server, but I didn't go well. Maybe something with the port (:4000 was the server of the app and :8001 the wss), maybe something with HTTPS? I don't know. I'll figure it out in the next course.

Long story short: I spend too much time on things that didn't matter. Because of that I had less time for making my app progressive enhanced.

Besides that the Notification API is not really working I guess. It's working on Firefox, but when I use Browserstack and test in on a phone (that supports the api) I don't get a notification. Chrome on Samsung gave some error with the service worker, so could be that I've to add that. Enabled the notifications on the (virtual) phone as well and that didn't fix it.

