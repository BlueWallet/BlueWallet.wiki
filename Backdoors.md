# Developer backdoors to help test & debug functionality

* wallet -> details -> tap 10 times on 'transactions': exports walet internal state in json (without secret) - only BIP84
* wallet -> details -> tap 10 times on 'transactions count': purges transactions from the wallet to help test fetch strategies - only BIP84 and HD-watchonly

* settings -> notifications -> tap 15 times on 'major tom to ground control': displays and allows to copypaste current token and list of unprocessed push notification payloads 
* ~add wallet -> tap 15 times on 'bitcoin': UI for multisig creation~
* any scanQR camera screen -> tap 5 times on top left corner: display text input area to fake camera callback

* Settings > General > Privacy. Tap "General" 10 times to disable Blur protection from screens such as Import and Export.

* wallet -> details -> tap 10 times on 'Display on wallets list': shows BIP47 options (BIP84 wallets only)

* add wallet -> import -> tap 5 times on explanation text at the top: shows direct wallet import screen (bypasses discovery process for faster import)
