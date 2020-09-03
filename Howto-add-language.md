https://www.transifex.com/bluewallet/bluewallet/languages/

Edit languages, add language

Then edit loc/index.js loc/languages.js like in 
https://github.com/BlueWallet/BlueWallet/pull/1546


Also new language should probably be added to ios/android project settings like here
https://github.com/BlueWallet/BlueWallet/issues/1373



Transifex will create PR when file will reach 100% of translation.

There is a way to force it, unfortinatly in this case Transifex will also create PR for EVERY other languages.

Even there are no changes.

To force Transifex Github sync go to
https://www.transifex.com/bluewallet/bluewallet/settings/integrations/

Press Send to Github. THe only thing you can choose there is
“Threshold percentage” or translation.

It will sync only langusages that reached it.