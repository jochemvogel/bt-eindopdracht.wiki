# Samsung Internet (Samsung Galaxy A51)

## Custom font does not work

![Custom font does not work](https://raw.githubusercontent.com/jochemvogel/bt-eindopdracht/master/docs/screenshots/android/Screenshot%202021-03-28%20at%2017.51.34.png)

## Notifications does work 

![Notifications does work](https://raw.githubusercontent.com/jochemvogel/bt-eindopdracht/master/docs/screenshots/android/Screenshot%202021-03-28%20at%2017.53.15.png)


***

## Conclusion
_I also put the text below in the [overall test report](https://github.com/jochemvogel/bt-eindopdracht/wiki/Test-Report)_

Custom fonts do not work. Fortunately I’ve callback fonts, so it will 'fall back' to cursive.

Notifications work (asking for permission), but it’s not sending anything. So that’s weird. Maybe it's a thing with the VM, because I use Browserstack.

On the same device, but on Chrome I got:

```
script.js:41 Uncaught TypeError: Failed to construct 'Notification': Illegal constructor. Use ServiceWorkerRegistration.showNotification() instead.
```

That could be just a Chrome thing. On Samsung Internet I do not get the same error in the console. I even turned the notifications on and off and that didn't work either. Haven't figured it out yet. Seems to be something with the Service Worker, but haven't implemented that in this project.

I even don't get a notification on the latest version of Firefox (on Browserstack). So maybe it's just a Browserstack thing. It says (documentation) that it allows push notifications, but it's not working for me. While it's working when I use Firefox without a VM (own machine).