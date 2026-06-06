# How to test push notifications

## Test on real device

* go to `settings->network->notifications` and tap 10 times on `Ground Control to Major Tom`
* token info should appear. tap it to copy it in clipboard, and save it somewhere
* open swagger editor of groundcontrol's openapi schema, if not moved should be here: https://editor.swagger.io/?url=https://raw.githubusercontent.com/BlueWallet/GroundControl/master/openapi.yaml
* in `Servers` dropdown choose production instance
* scroll to `/enqueue` call and click it. click `Try it out`
* put a valid json in text area and click `Execute` (most importantly, you should put correct `token` and `os` you copied earlier)
* note the `Server response`, should be 200, with no errors thrown
* push should arrive on your device
* if no push arrived check out https://groundcontrol-bluewallet.herokuapp.com, if `send_queue_size` is not zero then groundcontrol haven't yet processed your push



we have 4 pushtypes. an example of valid json for pushtype 1 would be:

```
{
  "type": 1,
  "token": "dXqMjJ_BSWuGLvKdbuSqUh:APA91bFcmvYJk_SF8qFBK8xm1qLx2x7uqt8fPpJesRXynq23DFxLKEL8KTe7ZXtPmnLGHlKmYpqOexJ0aNQXZOTP24LM_DLgeyqpb4hP2vna0I59GEc1RMTTKEzHrCVws1ON4rORby8r",
  "os": "android",
  "badge": 0,
  "level": "transactions",
  "sat": 666,
  "hash":"hash",
  "memo": "ololo"
}
```










## Test on iOS Simulator

Save the following payload with "apns" extension. Example: OnchainNotification.apns

You can drag and drop the file on your iOS Simulator to trigger the same flow you see on a real device. Edit the values according your needs.

`{`
  `"Simulator Target Bundle": "io.bluewallet.bluewallet",`
  `"aps": {`
    `"alert": {`
      `"title": "New Transaction",`
      `"body": "You received 0.01 BTC!",`
      `"action": "View Transaction"`
    `},`
    `"sound": "default",`
    `"badge": 1,`
    `"content-available": 1`
  `},`
  `"data": {`
    `"type": 1,`
    `"txid": "abc1234567890",`
    `"hash": "def0987654321",`
    `"address": "bc1qxyz12345abcde67890",`
    `"userInteraction": true,`
    `"foreground": false,`
    `"walletID": "wallet123",`
    `"chain": "ONCHAIN",`
    `"timestamp": "2024-09-12T08:00:00Z"`
  `}`
`}`
