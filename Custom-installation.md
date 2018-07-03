For a custom installation of the widget, please refer to this code: https://github.com/dexdexplatform/dexdex-mono

1) Get the list of tokens available
2) Get the exchange orders for a specific token
3) Calculate the orders to execute
4) Execute the orders
5) Get the trade result


## 1- Get the list of tokens available

Obtain the list of tokens that you can trade with Dexdex platform. To do that you will have to call the HTTP API. [Check it out here.](https://github.com/dexdexplatform/dexdex-mono/wiki/API---Trading#get-list-of-tokens)

You will obtain different information from the token: name, symbol, address, website and decimals.

To display the token image you can refer to this URL:

```HTTP
https://firebasestorage.googleapis.com/v0/b/easytrade-00001.appspot.com/o/[PATH]?alt=media
```
where:
- **[PATH]** is the URL encoding of tokens/[SIZE]/[TOKEN SYMBOL].png
- **[SIZE]** is 32 for 32x32 images and 23 for 23x23 images
- **[TOKEN SYMBOL]** is the symbol of the token in lowercase

For example you want to get the 32x32 image of the 10M Token that has the symbol "10mt", the path is ```tokens/32/10mt.png```, encoded is ```tokens%2F32%2F10mt.png``` and the url is [https://firebasestorage.googleapis.com/v0/b/easytrade-00001.appspot.com/o/tokens%2F32%2F10mt.png?alt=media](https://firebasestorage.googleapis.com/v0/b/easytrade-00001.appspot.com/o/tokens%2F32%2F10mt.png?alt=media)

Note: Some token images are still being upload.

## 2- Get the exchange orders for a specific token

In order to trade the token, you will need the list of the available exchange orders that you can fill. Dexdex platform keep an up to date list by constantly monitoring providers, events, smart contracts, accounts, etc. 
There are two ways to obtain the list:
- Polling the HTTP API 
- Instant updates via Websocket

## 3- Calculate the orders to execute


## 4- Execute the orders


## 5- Get the trade result



