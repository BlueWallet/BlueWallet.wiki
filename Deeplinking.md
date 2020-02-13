# Deeplinking schemes supported in BlueWallet


## scheme: `bluewallet`

### action: `openlappbrowser`

Opens first available Lightning wallet,  opens its Lapp browser and redirects it to specified URL. If not LN wallet exists - wallet is first created (this allows to onboard users to LN and send them some satoshi upon visit, for example) 

Params: 

* `url` - urlencoded link to a webpage

Example: `bluewallet://openlappbrowser?url=https%3A%2F%2Fsat2.io%2F`


### safello flow

we redirect user to `https://app.safello.com/sdk/quickbuy.html?appId=TOKEN&theme=bluewallet&layout=app&address=ADDRESS`

where `address` is BW onchain address

when user is done in the app they deeplink back to `bluewallet:?safello-state-token=TOKEN` which opens webview and finalizes transaction. and its done. bitcoins are sent
