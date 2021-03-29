## 1. Fancy Menu

The menu will go to the bottom of the page (with ID) if JS is not supported. If it is, create some nice menu that will improve the UX. With CSS disabled the whole button will disappear and the menu will be accessible on the bottom of the page.

## 2. Notification API

When a match got updated I want to give the users (that enabled notifications for that match) to get a notification (with the Notification API). However, this is not supported in Safari on iOS. It's also not possible with JS disabled. Because of that the **Enable Notifications** button is disabled when JS is disabled. Although, I was not be able to show the button based on the browser support. I decided to check this JS. When notifications are not supported, the user will see an alert with the message that it is not supported. In the ideal situation you want to disable the whole button when it's not supported, but I do not know (yet) how to handle this (client side => i.e. with a query selector) in a server side application.

## 3. Icons

I use a few icons (menu & view match), but they do not improve the UX of users that have CSS disabled. Because of that I used the pseudo `::after` element for those images. With CSS enabled you get some nice icons, but CSS disabled you won't see those.

## 4. Local fonts

I downloaded some Google Fonts and put them to a local folder `/public/fonts`. A link the the Google Fonts will be an extra request. When the user has slow internet, this could cause a problem. To fix this I added local fonts AND used fallback fonts.

## 5. Accessibility


