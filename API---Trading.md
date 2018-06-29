# Trading API Specification v0

Dexdex's Trading API allows you to perform two main operations:
- Get the current exchange orders to trade
- Execute the trade

Endpoints:
* https://api.dexdex.io/  (Mainnet)
* https://beta-api.dexdex.io/  (Kovan)

https://api.dexdex.io/api/v1/

## Get orders to trade
There are two ways to obtain the exchange orders of a specific token. One is to make a HTTP request and the other is to connect via websocket. 

### HTTP


```HTTP
GET /tokens/
```

Eg.
https://api.dexdex.io/api/v1/tokens


```HTTP
GET /orderbooks/[TOKEN ADDRESS]
```

Eg.
https://api.dexdex.io/api/v1/orderbooks/0x05c7065d644096a4e4c3fe24af86e36de021074b


```HTTP
GET /tradeplans/[TOKEN ADDRESS]/[OPERATION]?volume=[AMOUNT]
```

Eg.
https://api.dexdex.io/api/v1/tradeplans/0x05c7065d644096a4e4c3fe24af86e36de021074b/buys?volume=2222

```HTTP
GET /trades/[TRANSACTION HASH]
```
Eg.
https://beta-api.dexdex.io/api/v1/trades/0x2fcb05654ff2a6a688c9c5f41b301943aaccb6e113e4f9be505d743fd1f9825e


### WebSocket


## Execute a trade
If you have a connection to an Ethereum node, you can directly Dexdex's smart contract and execute the trade. If you do not have a connection to an Ethereum node, you can make a HTTP request to our API. 

### Smart Contract
Please refer to this page.

### HTTP
Under development. Coming soon.

