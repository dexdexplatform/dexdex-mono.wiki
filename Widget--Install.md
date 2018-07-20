## Overview

Easytrade trading widget can be embedded in any website interested in offering their users the possibility to instantly purchase tokens in a secure and trust-less way. 

Check our how it works at [https://easytrade.io](https://easytrade.io)


## Installation

To embed the widget into your site, request a WIDGET ID by completing [this form](https://docs.google.com/forms/d/e/1FAIpQLSe8sJ3_8TGh1DlaMrDdxFXmu94zlODhaoEUp2fohRFYkaLzwA/viewform) and insert the following line:


```html
<script 
  src="https://trade-widget.dexdex.io/widget.js"
  data-dexdex-id="[WIDGET ID]"
/>
```

The widget will be rendered where the tag is inserted.

### Configurable options

It is possible to configure the widget by adding the following attributes to the script element:

* **data-operations**: To configure the widget to only buy, sell or both operations, set the attribute with the value "buy", "sell" or "buy_sell" respectively. By default both operations are enabled. 
* **data-tokens**: To limit the widget to trade only one token, set the attribute with the token address. To limit it to a set of tokens, set the attribute with the tokens' addresses separated by comma. By default all tokens are enabled.
* **target**: It is possible to render the widget in a specific element by configuring this attribute with the element id.

### Examples

Widget that allows users to only buy tokens.

```html
<script 
  src="https://trade-widget.dexdex.io/widget.js"
  data-dexdex-id="[WIDGET ID]"
  data-operations="buy"
/>
```

Widget that allows users to buy or sell a specific token.

```html
<script 
  src="https://trade-widget.dexdex.io/widget.js"
  data-dexdex-id="[WIDGET ID]"
  data-tokens="0x89d24a6b4ccb1b6faa2625fe562bdd9a23260359"
/>
```

Widget that will render in a specific element and allows to buy or sell two tokens.

```html
<script 
  src="https://trade-widget.dexdex.io/widget.js"
  data-dexdex-id="[WIDGET ID]"
  data-operations="buy_sell"
  data-tokens="0x89d24a6b4ccb1b6faa2625fe562bdd9a23260359,0x7e9e431a0b8c4d532c745b1043c7fa29a48d4fba"
  target="myelement"
/>
<div id="myelement"></div>
```


