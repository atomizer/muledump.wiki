1. Open your browser console while on [the game's page on Kongregate](https://www.kabam.com/games/realm-of-the-mad-god/play)
  * Chrome: <kbd>F12</kbd>
  * Firefox: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd>
2. Paste this code in the command line and hit Enter:

  `document.location.href = 'http://' + 'realmofthemadgodhrd.appspot.com/kabam/getcredentials?signedRequest=' + document.getElementsByName("signed_request").item(0).value`

3. A page will open with the credentials; put them in your `accounts.js`, using `GUID` as your email and `Secret` as your password.
