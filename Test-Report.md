# General

I tested:

1.  Custom Fonts
2.  Modal (menu)
3.  Date and time input types
4.  Notifications API


## Chrome 88 (Windows)
The test in Chrome 88 and Edge 88 (both Chromium) were both good. Everything works. With CSS and JS disabled the core functionalities still worked. Screenshots can be found on the [dedicated page](https://github.com/jochemvogel/bt-eindopdracht/wiki/Chromium-Browser-Test) in the Wiki.

## Firefox 51 (Mac)

First I did not specify `left: 0;` and `top: 0;` on the modal, so it was half on the page. This was a quick fix by adding this to the modal.

Besides that `<input type="datetime-local">` is not supported in this browser. On caniuse.com you can see that 'Date and time input types' are supported in Firefox 57 and higher. And even worse: `datetime-local` is not supported in Firefox at all. `<input type="datetime-local">` returns `2021-03-28T19:39`, so let the user fill in it's own date is not really an option.

MDN says: _"Because of the limited browser support for `datetime-local`, and the variations in how the inputs work, it may currently still be best to use a framework or library to present these, or to use a custom input of your own. Another option is to use separate `date` and `time` inputs, each of which is more widely supported than `datetime-local`"_

I could do two things:

1.  As MDN suggesties: Add a separate date and time.
2.  Make a check if the browser supports the input datetimelocal. If it does, do nothing. Otherwise display a text field.

I decided to choose for the first one, because the user can't do anything wrong then. I had to rewrite some stuff, but in the end Firefox users can also edit/add matches.

For a while I thought I fixed it (without testing again of course). Then I decided to test it again. And apparently it didn't work. HOW?! Well.. `<input type="date">` and `<input type="time">` are not supported in the Firefox version.. I had to make a workaround again. I thought: maybe I can make a ⓘ icon. On hover a small text box will appear with some explanation about what to fill in. But... What if CSS is disabled. Yup, another option. How I fixed it now is by adding a placeholder. This placeholder isn't visible on devices that support that input type. I added `dd-mm-yyyy` as placeholder on the date and `10:00` as placeholder on the time.

Maybe I can do it with some other tricks, but for now this is OK (if you ask me)

## Safari (iOS 14.4.1)
Everything works, except the notifications. Those are not allowed/possible in iOS. As written earlier in the README: in the ideal scenario you want to disable this, but because of the server side JS I do not know how to do that.


In client side JS you could do something like this:

```javascript
const ua = navigator.userAgent.toLowerCase();
const notificationBtn = document.getQuerySelector(‘.notification-btn’);

if (ua.includes("safari")) {
	if (ua.includes("mobile")) {
		notificationBtn.hidden = true (or notificationBtn.style.display = “none”)
	}
}
```

## Samsung Internet (Galaxy A51)
Custom fonts do not work. Fortunately I’ve callback fonts, so it will 'fall back' to cursive.

Notifications work (asking for permission), but it’s not sending anything. So that’s weird. Maybe it's a thing with the VM, because I use Browserstack.

On the same device, but on Chrome I got:

```
script.js:41 Uncaught TypeError: Failed to construct 'Notification': Illegal constructor. Use ServiceWorkerRegistration.showNotification() instead.
```

That could be just a Chrome thing. On Samsung Internet I do not get the same error in the console. I even turned the notifications on and off and that didn't work either. Haven't figured it out yet. Seems to be something with the Service Worker, but haven't implemented that in this project.

## UC Browser (Moto G7 Play)
This was (unexpectedly) a pretty good browser. Only the custom fonts did not work, but I've a fallback font (cursive).