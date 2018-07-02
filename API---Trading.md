# Trading API Specification v1
There are two ways to obtain the exchange orders of a specific token. One is to make a HTTP request and the other is to connect via websocket. 

## HTTP API

### Path
* https://api.dexdex.io/api/v1/  (Mainnet)
* https://beta-api.dexdex.io/api/v1/  (Kovan)


### Get list of tokens
Returns the list of tokens that are available to trade with Dexdex platform

```HTTP
GET /tokens/
```
**Response**: A JSON array of token objects with this format:

| Field        | Type       | Description                       |
| -------------| ---------- | --------------------------------- |
| address      | string     | Ethereum address of ERC20 token   |
| symbol       | string     | Symbol  of ERC20 token            |
| name         | string     | Name of ERC20 token               |
| website      | string     | Website of ERC20 token            |
| decimals     | integer    | Number of decimals of ERC20 token |


**Example**: https://api.dexdex.io/api/v1/tokens

```Javascript
[
  {
    "address": [Ethereum address of the ERC20 token],
    "symbol":"TKA",
    "name":"TokenA",
    "website":"tokenA.com",
    "decimals":18
  },
  ...
]
```

### Get buy and sell orders of a token
Returns the current list of exchange orders to trade the token.

```HTTP
GET /orderbooks/[TOKEN ADDRESS]
```

**Response**: A JSON object that contains that contains two attributes named `sells` and `buys` and they both contain an array of orders with this format:

| Field        | Type       | Description                                        |
| -------------| ---------- | -------------------------------------------------- |
| volume       | string     | Available volume of tokens to trade                |
| volumeEth    | string     | Available volume of ethers to trade                |
| fee          | string     | Exchange fee of the order                          |
| price        | string     | Sell or buy price                                  |
| id           | string     | Unique identifier of the exchange order            |
| token        | string     | Ethereum address of ERC20 token                    |
| isSell       | boolean    | True when the order is a sell, false when is a buy |
| decimals     | integer    | Numer of decimals of ERC20 token                   |
| remaining    | integer    | Remaining % of volume of the original order        |
| ordersData   | string     | Bytes of data of the order                         |

**Example**: https://api.dexdex.io/api/v1/orderbooks/0x05c7065d644096a4e4c3fe24af86e36de021074b

```Javascript
{
  "sells": [
    {  
      "fee":"2a405279fd800",
      "volume":"1043561a8829300000",
      "volumeEth":"3703c0b98214000",
      "price":"2ef222c06f000",
      "id":"e6eca77dfe458539f436466473bb68ff095de3c5ec22f7ff0679efc7a288eb80",
      "token":"0x05c7065d644096a4e4c3fe24af86e36de021074b",
      "isSell":true,
      "decimals":18,
      "remaining":1,
      "ordersData":"0x1acbbd9a53ead2cb8e84ee...000000000000000000000000001"
    },
    ...
  ],
  "buys": [
    {
      "fee":"218ad7386200",
      "volume":"4f68ca6d8cd91c6000000",
      "volumeEth":"2bacc83c14f000",
      "price":"7a1fbba0",
      "id":"7626b04c82497ce6ed5ca6789f850d6b24e654757abdc27ad14d52a5863e1a29",
      "token":"0x05c7065d644096a4e4c3fe24af86e36de021074b",
      "isSell":false,
      "decimals":18,
      "remaining":1,  
      "ordersData":"0x1aa7fd45e8cc6ceb3285b...3fe24af86e36de021074b01"
    },
    ...
  ]
}
```

### Get the trade plan
Returns the needed orders to buy or sell a specific amount of token.

```HTTP
GET /tradeplans/[TOKEN ADDRESS]/[OPERATION]?volume=[AMOUNT]
```

**Response**: A JSON object that contains the trade plan with this format:

| Field        | Type            | Description                                       |
| -------------| --------------- | ------------------------------------------------- |
| volume       | string          | Volume of tokens to trade                         |
| volumeEth    | string          | Volume of ethers to trade                         |
| orderQty     | string          | Number of orders to trade                         |
| orderIds     | array of string | List of unique identifiers of the orders to trade |
| ordersData   | string          | Bytes of data of the orders to trade              |

**Example**: https://api.dexdex.io/api/v1/tradeplans/0x05c7065d644096a4e4c3fe24af86e36de021074b/buys?volume=22

```Javascript
{   
  "volume":"22",
  "volumeEth":"5.7",
  "orderQty":2,
  "orderIds":[
    "7626b04c82497ce6ed5ca6789f850d6b24e654757abdc27ad14d52a5863e1a29",
    "e6eca77dfe458539f436466473bb68ff095de3c5ec22f7ff0679efc7a288eb80"
  ],
  "ordersData":"0x1aa7fd45e8cc6c...6a4e4c3fe24af86e36de021074b01",
}
```

### Get trade 
Returns the information of a Dexdex trade.

```HTTP
GET /trades/[TRANSACTION HASH]
```

**Response**: A JSON object that contains the trade information with this format:

| Field              | Type       | Description                                                   |
| -------------------| ---------- | ------------------------------------------------------------- |
| id                 | string     | Unique identifier of the exchange order                       |
| txhash             | string     | Hash of the Ethereum transaction where the trade was executed |
| state              | string     | Current state of the trade                                    |
| isSell             | string     | True when the order is a sell, false when is a buy            |
| tradeableAddress   | string     | Ethereum address of ERC20 token                               |
| senderAddress      | string     | Ethereum account of the user who executed the trade           |
| depositAddress     | boolean    | Ethereum account where the trade result was deposited         |
| affiliateAddress   | integer    | Ethereum account of the affiliate                             |
| ordersData         | integer    | Bytes of data of the orders executed                          |
| gasPrice           | string     | Price of gas paid on the trade transaction                    |
| gasUsed            | string     | Amount of gas used on the trade transaction                   |
| volume             | string     | Desired amount of tokens to trade                             |
| volumeEth          | boolean    | Desired amount of ethers to trade                             |
| volumeEffective    | integer    | Amount of tokens traded                                       |
| volumeEthEffective | integer    | Amount of ethers traded                                       |
| executionDate      | string     | Date and time when the trade transaction was executed         |
| updatedDate        | string     | Last date and time when the trade was updated                 |
| createdDate        | string     | Date and time when the trade was created                      |

Eg.
https://beta-api.dexdex.io/api/v1/trades/0x2fcb05654ff2a6a688c9c5f41b301943aaccb6e113e4f9be505d743fd1f9825e

```Javascript
{
  "id":"0fd904b0-82de-4e3b-a9b1-9b5179bbcfe7",
  "txhash":"0x2fcb05654ff2a6a688c9c5f41b301943aaccb6e113e4f9be505d743fd1f9825e",
  "state":"Completed",
  "isSell":false,
  "tradeableAddress":"0x0e6009c506aa9660e8b675d5f3c4096d1b233c63",
  "senderAddress":"0x3c3eb590f4c823bfc72db7f51a4842bac349f687",
  "depositAddress":"0x3c3eb590f4c823bfc72db7f51a4842bac349f687",
  "affiliateAddress":"0x0000000000000000000000000000000000000000",
  "ordersData":"0x0615e309d0f120f6c...00000000001",
  "gasPrice":"20000000000",
  "volume":"10000000000000000",
  "volumeEth":"1015050000000000",
  "volumeEffective":"10000000000000000",
  "volumeEthEffective":"1008015000000000",
  "gasUsed":"247431",
  "executionDate":"2018-06-29T13:44:36.000Z",
  "updatedDate":"2018-06-29T13:44:36.808Z",
  "createdDate":"2018-06-29T13:44:35.023Z"
}
```


## WebSocket API

### Path
* wss://api.dexdex.io/socket/  (Mainnet)
* wss://beta-api.dexdex.io/socket/  (Kovan)

### Subscribe

```Javascript
[ "subscribe",
  {
    "tradeable":"0x8f3470a7388c05ee4e7af3d01d8c722b0ff52374",
    "withSnapshot":true
  }
]
```

### Snapshot

A JSON object that contains that contains two attributes named `sells` and `buys` and they both contain an array of orders with this format:

### Update
Add/Update/Delete

```Javascript
[
  "ob::update",
  {
    "kind":"Delete",
    "tradeableAddress":"0x8f3470a7388c05ee4e7af3d01d8c722b0ff52374",
    "order": {  
    "fee":"7479ff6f232f9",
    "volume":"57c478885e90b1ae",
    "volumeEth":"97a98498b5d09c7",
    "price":"17fb16dbf58c9fe",
    "id":"a606c5b8a9c08f99bcdee785d3921b1143d74d26e06fce92260d3121db1e4eac",
    "token":"0x8f3470a7388c05ee4e7af3d01d8c722b0ff52374",
    "isSell":false,
    "decimals":18,
    "remaining":1,
    "ordersData":"0x2cd88b528fa7dfd57f...01d8c722b0ff5237401"
    }
  }
]
```

### Unsubscribe

```Javascript
[
  "unsubscribe",
  {
    "tradeable":"0x8e10f6bb9c973d61321c25a2b8d865825f4aa57b"
  }
]
```

### Smart Contract
Please refer to this page.

### HTTP
Under development. Coming soon.

