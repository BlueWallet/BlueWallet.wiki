# Deeplinking schemes supported in BLueWwallet


## scheme: `bluewallet`

### action: `openlappbrowser`

Opens first available Lightning wallet,  opens its Lapp browser and redirects it to specified URL. If not LN wallet exists - wallet is first created (this allows to onboard users to LN and send them some satoshi upon visit, for example) 

Params: 

* `url` - urlencoded link to a webpage

Example: `bluewallet://openlappbrowser?url=https%3A%2F%2Fsat2.io%2F`
