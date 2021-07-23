* electrum1.bluewallet.io:50001 TCP ElectrumX
* electrum1.bluewallet.io:443 SSL ElectrumX

* electrum2.bluewallet.io:50001 TCP ElectrumX
* electrum2.bluewallet.io:443 SSL ElectrumX

* electrum3.bluewallet.io:50001 TCP ElectrumX
* electrum3.bluewallet.io:443 SSL ElectrumX

* electrum2.bluewallet.io:50666 SSL ElectrumPersonalServer tracks `zpub6rMZPEizpqygwVwUYfrzdwT7eh2pARddF1Ef8gN1mTKxQ64HLm8N8VRk6EZHPepbo9iqFDx5mgvTcM651eYH4DBkTmgfZfNTDU3PB8RyfJV`
(address `bc1q8tdygm2pjmm8uj5r4ytgm463l8rfctu5d50yyu`, scripthash `a7a621f275a688c1da1517e0eaf066412675a8480d73d0caf33e04fb0ba21693`, rescan from `624000`)

![image](https://user-images.githubusercontent.com/1913337/78460163-76f34000-76b6-11ea-8be8-13500e39e2ee.png)


* electrum2.bluewallet.io:50777  TCP Electrs



this is how you test electrum server from cli:
----------------------------------------------

tcp:

`echo '{"id": 1, "method": "blockchain.scripthash.get_balance", "params": ["716decbe1660861c3d93906cb1d98ee68b154fd4d23aed9783859c1271b52a9c"]}' | timeout 2 nc electrum1.bluewallet.io  50001 -i 1`

or check tip height:

`echo '{"id": 1, "method": "blockchain.headers.subscribe", "params": []}' | timeout 2 nc electrum1.bluewallet.io  50001 -i 1`

tls:

`echo '{"id": 1, "method": "blockchain.scripthash.get_balance", "params": ["716decbe1660861c3d93906cb1d98ee68b154fd4d23aed9783859c1271b52a9c"]}' | timeout 2 openssl s_client -quiet  -connect electrum1.bluewallet.io:443 2>/dev/null`

tor:

`echo  -e -n '{"id": 1, "method": "blockchain.scripthash.get_balance", "params": ["716decbe1660861c3d93906cb1d98ee68b154fd4d23aed9783859c1271b52a9c"]}\n' | nc uqygrb7d5hi6dvs2cg4pg6gm2cnx6zxz6zn2q6xwet2ilb4c76wtwwad.onion 50001 -i 1 -x 127.0.0.1:9050`