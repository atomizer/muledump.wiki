**Note:** Windows only!

# Enabling One-click login

* Install [AutoIt](http://www.autoitscript.com/site/autoit/downloads/)
* Change `mulelogin` in `accounts.js` to `1`
* Run `lib/mulelogin.au3` using AutoIt and follow the given instructions
* Refresh Muledump, click arrows next to reload buttons
* ***Never share your `muledump:` links!***

## How to remove One-click login

If it has not been run and installed, just delete `mulelogin.au3`. No harm done.

If already installed:

* Change `mulelogin` to `0`
* Run `lib/mulelogin.au3`, select "uninstall"

## If problems arise in the form of "admin privileges" 

* If you are an admin to start with, find autoit3.exe 
* Right click it, then run as admin.
* You can then find your muledump.au3 and install it.
