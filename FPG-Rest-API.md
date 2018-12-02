# RestAPI

Rest API endpoints for Floating Point Systems. This contains both data feed plug ins and execution side. 

## Summary:

Public Feeds
- **Fetch Orders and Price** - Fetches both calculated prices (based on side/volume) and what orders should be done.
- **Fetch Price** - Fetches the prices (just top of book) for particular currency pairs.
- **Fetch L2 Order Book** - Fetches the L2 order book for a particular currency pair.
Private Feeds (non-execution)
- **Fetch Balance** - Fetches current outstanding balance
- **Fetch Points** - Fetches current points per user
- **Fetch Active Orders** - Fetches the status of current orders
- **Fetch Deposit Address** - Fetches address to deposit to
Private Feeds (execution)
- **Execute Trade** - Executes the given trade.

Each one of these has an authentication token. Each takes in both a public and private key (to be assigned). 

## Methods:
### .../test 
This is an echo server, just to test the connection.
#### Parameters
- None
#### Returns
- message: hello world
#### Example:
Call: ` {}`

Returns: `{'message':'Hello World!'}`


### .../fetch_l2_order_book
#### Parameters
- currency_pair (Currency to be used)
- public_key (Public Key)
- private_key (Private Key)
- exchange [optional] (Exchange to transact on, default is kraken.)
#### Returns:
- dictionary of asks/bids. The structure of this will be a {'asks':[[],[],[],...],'bids':[[],[],...]}, with the value on these being a two dimensional list of (price,volume) in the second. 
#### Function:
- Just sends back the orderbook on a given exchange. For the default it will send back kraken.
#### Example:
Call: ` {"currency_pair":"BTC/USD","public_key":"test_pub_key","private_key":"test_pri_key"} `

Returns:  ` {'asks':[[40,50],[30,60],[29,402]],'bids':[[28,1],[24,302],[20,103]]} `


### .../fetch_price
#### Parameters:
- currency_pair (Currency to be used)
- public_key (Public Key)
- private_key (Private Key)
#### Returns:
- returns dictionary of {'ask':___,'bid':___,'last':___}, with the ask, bid, and last value}
#### Function:
- Just sends back the ask, bid, and last price of a given currency aggregated across exchanges.
#### Example:
Call:  ` {"currency":"BTC/USD","public_key":"test_pub_key","private_key":"test_pri_key"} `

Returns: ` {'ask':6500,'bid':6490,'last':6495} `


### .../fetch_orders_and_price
#### Parameters:
- currency_pair (Currency to be used)
- order_size (Order size, in quote currency)
- order_side (Either 'buy' or 'sell')
- public_key (Public Key)
- private_key (Private key)
#### Returns
- dictionary of {'price':__,'trade_info':___} (This is a list of both the price that you are estimated to get it at, as well as the structure of all trades to make to pull it off). 
#### Function
This method takes in all parameters around constructing an order, and sends back the list of trades to execute. This list of trades should be saved and later passed into the executor, it also gives an accurate price estimate for what you will get it at.
#### Example
Call: ` {"currency":"BTC/USD","order_size":0.5,"order_side":"buy","public_key":"test_pub_key","private_key":"test_pri_key"} `

Returns: ` {"price": 211.65699999999993, 
  "trade_info": {
    "action": "buy", 
    "amount": "10", 
    "ebq": "ETH/USD", 
    "order_price": 211.65699999999993
  } `


### .../fetch_balance
#### Parameters:
- currency_pairs (Currencies to be used)
- public_key (Public Key)
- private_key (Private key)
#### Returns
- dictionary of {'coin':___}. This returns a dictionary of the coin : volume.
#### Function
This method returns the balance across the accounts for a given user. 
#### Example
Call: ` {"currency_pairs":"['BTC','USD']","public_key":"test_pub_key","private_key":"test_pri_key"} `

Returns: ` {
  "BTC": 2e-09, 
  "USD": 30.449
} `


### .../execute_trade
#### Parameters:
- trade_info (Trade info, this is the same as from fetch_orders_and_price). 
- public key (Public key)
- private key (private key)
#### Returns:
- dictionary of {'status':___,'timestamp':____} (Returns the status, either 'confirmed' or 'unconfirmed' and the timestamp as the current datetime. Timestamp here is given in unix timestamp)
#### Function
This method takes in the trade data from the fetch_orders_and_price method above and executes the transactions based on it. 
#### Example
Call: `{'trade_info':____} `

Returns: ` {'status':'confirmed','timestamp':'15203900493}`




 

















