1. Open your browser console while on [the game's page on Kongregate](http://www.kongregate.com/games/wild_shadow/realm-of-the-mad-god)
  * Chrome: <kbd>F12</kbd>
  * Firefox: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd>
2. Paste this code in the command line and hit Enter:

  `document.location.href = 'http://' + 'realmofthemadgodhrd.appspot.com/kongregate/getcredentials?' + jQuery.param({ userId: active_user.id(), gameAuthToken: active_user.gameAuthToken()})`

3. A page will open with the credentials; put them in your `accounts.js`, using `GUID` as your email and `Secret` as your password.
