# Firefox 51 (Mac)

## Modal out the view

![Modal out the view](https://raw.githubusercontent.com/jochemvogel/bt-eindopdracht/master/docs/screenshots/firefox/Screenshot%202021-03-28%20at%2017.38.53.png)

## Modal back in view

First I did not specify `left: 0;` and `top: 0;` on the modal, so it was half on the page. This was a quick fix by adding this to the modal.

![Modal back in view](https://raw.githubusercontent.com/jochemvogel/bt-eindopdracht/master/docs/screenshots/firefox/Screenshot%202021-03-28%20at%2017.42.37.png)

## Date time local not supported

It's not supported in Firefox. A choose to separate the date and time (two different fields). More information about my choice can be found in the [Test Report](https://github.com/jochemvogel/bt-eindopdracht/wiki/Test-Report#firefox-51-mac).

![Date time local not supported](https://raw.githubusercontent.com/jochemvogel/bt-eindopdracht/master/docs/screenshots/firefox/Screenshot%202021-03-28%20at%2017.39.19.png)


## Date and time input type 'fix'

_**Edit**: I updated `dd-mm-yy` to the correct `dd-mm-yyyy` after seeing this screenshot, so that's already fixed._

![Screenshot date and time input](https://raw.githubusercontent.com/jochemvogel/bt-eindopdracht/master/docs/screenshots/firefox/Screenshot%202021-03-30%20at%2010.19.34.png)

## Request notifications

![Request notifications](https://raw.githubusercontent.com/jochemvogel/bt-eindopdracht/master/docs/screenshots/firefox/Screenshot%202021-03-28%20at%2017.40.45.png)

***

## Conclusion
_I also put the text below in the [overall test report](https://github.com/jochemvogel/bt-eindopdracht/wiki/Test-Report)_

First I did not specify `left: 0;` and `top: 0;` on the modal, so it was half on the page. This was a quick fix by adding this to the modal.

Besides that `<input type="datetime-local">` is not supported in this browser. On caniuse.com you can see that 'Date and time input types' are supported in Firefox 57 and higher. And even worse: `datetime-local` is not supported in Firefox at all. `<input type="datetime-local">` returns `2021-03-28T19:39`, so let the user fill in it's own date is not really an option.

MDN says: _"Because of the limited browser support for `datetime-local`, and the variations in how the inputs work, it may currently still be best to use a framework or library to present these, or to use a custom input of your own. Another option is to use separate `date` and `time` inputs, each of which is more widely supported than `datetime-local`"_

I could do two things:

1.  As MDN suggesties: Add a separate date and time.
2.  Make a check if the browser supports the input datetimelocal. If it does, do nothing. Otherwise display a text field.

I decided to choose for the first one, because the user can't do anything wrong then. I had to rewrite some stuff, but in the end Firefox users can also edit/add matches.

For a while I thought I fixed it (without testing again of course). Then I decided to test it again. And apparently it didn't work. HOW?! Well.. `<input type="date">` and `<input type="time">` are not supported in the Firefox version.. I had to make a workaround again. I thought: maybe I can make a ⓘ icon. On hover a small text box will appear with some explanation about what to fill in. But... What if CSS is disabled. Yup, another option. How I fixed it now is by adding a placeholder. This placeholder isn't visible on devices that support that input type. I added `dd-mm-yyyy` as placeholder on the date and `10:00` as placeholder on the time.

Maybe I can do it with some other tricks, but for now this is OK (if you ask me)

With this changes I got the expected behaviour on Firefox.