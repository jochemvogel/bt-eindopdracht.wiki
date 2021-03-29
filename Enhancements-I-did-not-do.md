1.  **Form Validation**

During a lecture I heard about the `onblur` on input fields. I could've added that. I.e. I have a max-length of 8 on the name of teams. But when you hit that 8 characters, you simple can't type anymore. Preferably you get an instant message. I don't know how I could do this, but it will improve the UX.

This is the only use case where I could implement this. Because of that I choose to not spend time on form validation.

2.  **Web Sockets**

It's not really an enhancement, but I did try to implement websockets. When you save a match, a message will be emitted (trigger) and a notification will be fired (action). Didn't work out well. I had my server running, but for some reason the whole server side/client side and different ports resulted in some problems. In a next course we will work with web sockets, so skipped it for now.

3.  **CSS Custom Properties**

I'm a huge fan of custom properties in CSS and use them always. But there are some browser that not support those. It could be an idea to add those custom properties and also add a `@supports` on some places in the CSS. I've not figured out how to do this correctly. Would simple take me too much time to implement this, so skipped it for now.