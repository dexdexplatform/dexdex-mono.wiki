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

* **operation**: To configure the widget to only buy or to only sell, set the attribute with the value "buy" or "sell" respectively. By default both operations are enabled. 
* **token**: To limit the widget to trade only one token, set the attribute with the token address. By default all tokens are enabled.
* **account**: If you want to participate in [Dexdex's decentralized affiliate program](https://dexdex.io/affiliates/), configure this attribute with the Ethereum account where you want to receive the affiliate fees. 
* **target**: It is possible to render the widget in a specific element by configuring this attribute with the element id.

### Examples

Widget that allows users to only buy tokens.

```html
<script 
  src="https://trade-widget.dexdex.io/widget.js"
  data-dexdex-id="[WIDGET ID]"
  operation="both"
/>
```

Widget that allows users to buy or sell a specific token.

```html
<script 
  src="https://trade-widget.dexdex.io/widget.js"
  data-dexdex-id="[WIDGET ID]"
  token="0x89d24a6b4ccb1b6faa2625fe562bdd9a23260359"
/>
```

Widget that will render in a specific element that allows to buy only one token and has an affiliate account associated.

```html
<script 
  src="https://trade-widget.dexdex.io/widget.js"
  data-dexdex-id="[WIDGET ID]"
  operation="buy"
  token="0x89d24a6b4ccb1b6faa2625fe562bdd9a23260359"
  target="myelement"
  account="0xa21d7d39aff3bf46e3777eeabd9b88b506d9254b"
/>
<div id="myelement"></div>
```


