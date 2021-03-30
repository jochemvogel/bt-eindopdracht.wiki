# Safari iPhone 12 mini (iOS 14.4.1)

## Screenshot iOS

![Screenshot iOS](https://raw.githubusercontent.com/jochemvogel/bt-eindopdracht/master/docs/screenshots/ios/Screenshot%202021-03-28%20at%2017.58.10.png)

## Alert when notification requested

![Alert when notification requested](https://raw.githubusercontent.com/jochemvogel/bt-eindopdracht/master/docs/screenshots/ios/Screenshot%202021-03-28%20at%2018.01.38.png)


***


## Conclusion
_I also put the text below in the [overall test report](https://github.com/jochemvogel/bt-eindopdracht/wiki/Test-Report)_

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
