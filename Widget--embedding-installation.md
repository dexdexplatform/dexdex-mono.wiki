## Overview

Easytrade trading widget can be embedded in any website interested in offering their users the possibility to instantly purchase tokens in a secure and trust-less way. 

Check our how it works at [https://easytrade.io](https://easytrade.io)


## Installation

To embed the widget into your site, request a WIDGET ID by completing [this form](https://docs.google.com/forms/d/e/1FAIpQLSe8sJ3_8TGh1DlaMrDdxFXmu94zlODhaoEUp2fohRFYkaLzwA/viewform) and insert the following line:

```html
<script 
  src="https://trade-widget.dexdex.io/widget.js"
  data-dexdex-id="[WIDGET ID]"
  operation="[BUY/SELL/BOTH]"
  token="[TOKEN ADDRESS]"
  account="[AFFILIATE ACCOUNT]"
  target="[TARGET ID]"
/>
```

### Options

* **WIDGET ID** (required): 
* **WIDGET ID** (required): 
* **WIDGET ID** (required): 

	
It has to be one of this options: "buy", "sell", "buy_and_sell"

Required

token	
If it is desired to trade a specific token, set here the address of the token

Optional

account	
Ethereum account for affiliate program

Optional

target	
If you want to install install the widget in an element different from the lt;script> tag, then you can use the target attribute:

<script 
  operation=[buy/sell/both]
  target=[element_id]
/>
<div id=[element_id]>
  <!-- Easytrade widget will be inserted here. -->
</div>
Optional



Installation
The simple integration uses a <script> tag to render the widget. The widget will be rendered where the tag is inserted.


Example 1
Widget that allows users to buy or sell any token

<script 
  operation="both"
/>
Example 2
Widget that allows users only to buy a specific token.

<script 
  operation="buy"
  token="0x89d24a6b4ccb1b6faa2625fe562bdd9a23260359"
/>
Example 2
Widget inserted in a specific element, it allows to buy or sell any token and has an affiliate account.

<script 
  operation="both"
  token="0x89d24a6b4ccb1b6faa2625fe562bdd9a23260359"
  target="myelement"
  account="0xa21d7d39aff3bf46e3777eeabd9b88b506d9254b"
/>
<div id="myelement"></div>




