
1. open console while on the game's page on Kongregate (Chrome: F12, Firefox: Ctrl+Shift+K)
2. paste this code in the command line and hit Enter:

  `document.location.href = 'http://' + 'realmofthemadgodhrd.appspot.com/kongregate/getcredentials?' + jQuery.param({ userId: active_user.id(), gameAuthToken: active_user.gameAuthToken()})`

3. a page will open with the credentials; put them in your `accounts.js`, using `GUID` as email and `Secret` as password.
