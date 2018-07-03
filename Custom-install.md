Instead of using our widget, you can create your own UI & application using our API, client libraries & smart contract.

With our API, you can do things like:

  * Get tradeable token list
  * Get buy/sell orders for a specific tokens
  * Obtain a TradePlan for a speficic (token, operation, amount) triplet.
  * Query the status & the result of a trade execution
  * Obtain realtime updates on a token's orderbook

To check how to do this, go to [API Documentation](https://github.com/dexdexplatform/dexdex-mono/wiki/API---Trading)

With out Client Libraries, you can:

  * Compute a TradePlan given a list of orders & an amount.
  * Call ERC20 smart contracts to query it's balance
  * Given a TradePlan, call DexDex smart contract to execute it.

-----

For a custom install, you will need to execute the following steps:

1) Get the list of tokens available
2) Get the exchange orders for a specific token
3) Calculate the orders to execute
4) Execute the orders
5) Get the trade result

For further information on how to implement this steps, check out our trading widget open source code: [https://github.com/dexdexplatform/dexdex-mono](https://github.com/dexdexplatform/dexdex-mono)

## 1- Get the list of tokens available

Obtain the list of tokens that you can trade with Dexdex platform. To do that you will have to call the HTTP API. [Check it out here.](https://github.com/dexdexplatform/dexdex-mono/wiki/API---Trading#get-list-of-tokens)

You will obtain different information from the token: name, symbol, address, website and decimals.

To display the token image you can refer to this URL:

```HTTP
https://firebasestorage.googleapis.com/v0/b/easytrade-00001.appspot.com/o/[PATH]?alt=media
```
where:
- **[PATH]** is the URL encoding of 
```HTTP 
tokens/[SIZE]/[TOKEN SYMBOL].png
```
and:
- **[SIZE]** is 32 for 32x32 images and 23 for 23x23 images
- **[TOKEN SYMBOL]** is the symbol of the token in lowercase

For example you want to get the 32x32 image of the 10M Token that has the symbol "10mt", the path is ```tokens/32/10mt.png```, encoded is ```tokens%2F32%2F10mt.png``` and the url is [https://firebasestorage.googleapis.com/v0/b/easytrade-00001.appspot.com/o/tokens%2F32%2F10mt.png?alt=media](https://firebasestorage.googleapis.com/v0/b/easytrade-00001.appspot.com/o/tokens%2F32%2F10mt.png?alt=media)

_Note: Some token images are still being upload._

## 2- Get the exchange orders for a specific token

In order to trade the token, you will need the list of the available exchange orders that you can fill. Dexdex platform keep an up to date list by constantly monitoring providers, events, smart contracts, accounts, etc. 
There are two ways to obtain the list:
- Polling the HTTP API 
- Instant updates via Websocket

## 3- Calculate the orders to execute


## 4- Execute the orders

To execute the orders, you have to call directly one of our smart contracts functions **buy** or **sell**.

### Buy

```Javascript
  function buy(
    ITradeable tradeable,
    uint volume,
    bytes ordersData,
    address destinationAddr,
    address affiliate
  ) external payable
  {}
```

The 

### Sell

```Javascript
  /// @dev sell a token.
  function sell(
    ITradeable tradeable,
    uint volume,
    uint volumeEth,
    bytes ordersData,
    address destinationAddr,
    address affiliate
  ) external
  {}
```



_Note: we will create an HTTP API endpoint for those who do not have access to an Ethereum node_

## 5- Get the trade result

To obtain the trade result, you can monitor the smart contract events or call our [HTTP API to get the trade information](https://github.com/dexdexplatform/dexdex-mono/wiki/API---Trading#get-trade).

