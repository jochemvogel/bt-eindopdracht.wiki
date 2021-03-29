Feature Detection is part of Progressive Enhancement. In Progressive Enhancement you focus on making your website accessible for everyone, while with Feature Detection you focus on the browser/user agent part of it. You want to make your website/app accessible for everyone despite the browser they have/use.

## How did I use it?

I used it for the Notifications API. When the API is not supported (i.e. in iOS) you'll get an alert that the browser does not support notifications.

```javascript
if (!("Notification" in window)) {
   alert("This browser does not support notification");
}
```

In the ideal scenario you want to disable the whole button, because you don't want your users to know that they can't do something. I wasn't able to do this properly, because of server side JS. I can't select my button with a query selector, because I use (rendered) EJS. 

With static HTML and client side JS I could do something like this:

```javascript
const ua = navigator.userAgent.toLowerCase();
const notificationBtn = document.getQuerySelector(‘.notification-btn’);

if (ua.includes("safari")) {
	if (ua.includes("mobile")) {
		notificationBtn.hidden = true (or notificationBtn.style.display = “none”)
	}
}
```

With that you could exclude safari users. It's not possible to add this in the function mentioned before, because that function is fired on a button click, while you want to disable that same button before that click.