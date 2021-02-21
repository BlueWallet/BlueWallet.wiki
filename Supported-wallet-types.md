By default, BlueWallet creates `BIP84` (account zero).
If you enable `advanced mode` in settings you will also have an option to create `BIP49` and a single-address wrapped segwit address (which exports `WIF`).

Wallet types supported (via import procedure) are:

* `BIP84`/`BIP49`/`BIP44` (via mnemonic seed) - only 0 account, no BIP39 passphrase yet
* Single-address legacy/wrapped segwit/native segwit (via `WIF`, BIP38 password supported)
* Breadwallet format (both legacy  & segwit) `m/0'` (via mnemonic seed)
* `AEZEED` - only `BIP84` chain out of 10 internal chains (via mnemonic seed) - password supported
* ElectrumDesktop `BIP32 P2PKH` (legacy) & `BIP32 P2WPKH` (native segwit) `m/` (via mnemonic seed)
* Multisig `m/48'/0'/0'/2'` (native segwit), `m/48'/0'/0'/1'` (wrapped segwit), `m/45'` (legacy) - via coldcard txt file, or in-app creation wizard, either seed or xpub for any cosigner(s)
* Watch-only - any type of single address (legacy, wrapped segwit, native segwit)
* Watch-only - via account-level xpub/ypub/zpub (generally referred to as simply "xpub")
* Watch-only - multisig (see above). It's watch-only if BlueWallet has _no_ seeds for any cosigner


## Import procedure

TODO