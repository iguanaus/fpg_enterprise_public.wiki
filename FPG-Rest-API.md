# New Folder RestAPI

For this update we need to make a new folder, put a flask app in it for these 4 methods. For the first pass this should just print out the statements, then as the second pass we should integrate it. 

On the backend, we will run the python file (simple_client_reader.py online.txt) that will store the values to memcache, then most of the server here will just be returning it. The exception to this is order execution, where I will save the trade data into memsql then call it a day. The more advanced version will keep a thread posted and keep sending signals until it decays. 


## Goals:

- Give endpoint for data collection (take in currency pair, exchange, give back L2 bid/ask data)
- Give endpoint for data collection (take in currency pair, exchange, give back just midpoint price)
- Give endpoint for data collection (take in currency pair, exchange, amount, give back estimated price and set of orders to complete)
- Give endpoint for trade execution (take in currency, and set of orders), 

Each one of these should also have an authentication token. For this I will have both a public key and a secret key. 

## Methods:

### fetch_l2_order_book
#### Parameters
- currency pair (Currency to be used)
- public key (Public Key)
- secret key (Secret Key)
- exchange [optional] (Exchange to transact on, default is kraken. This can be a list.)
#### Returns:
- dictionary of asks/bids. The structure of this will be a {'asks':[[],[],[],...],'bids':[[],[],...]}, with the value on these being a two dimensional list of (price,volume) in the second. 
#### Function:
- Just sends back the orderbook on a given exchange. For the default it will send back kraken.
#### Example:
Call: ` {"currency":"BTC/USD","public_key":"test_pub_key","secret_key":"test_sec_key"} `
Returns:  ` {'asks':[[40,50],[30,60],[29,402]],'bids':[[28,1],[24,302],[20,103]]} `
### fetch_price

#### Parameters:
- currency pair (Currency to be used)
- public key (Public Key)
- secret key (Secret Key)
- exchange [optional] (Exchange to transact on, default is kraken. This can be a list for multiexchange execution).

#### Returns:
- returns dictionary of {'ask':___,'bid':___,'last':___}, with the ask, bid, and last value}

#### Function:
- Just sends back the ask, bid, and last price of a given currency. The default exchange is kraken

#### Example:

Call:
-` {"currency":"BTC/USD","public_key":"test_pub_key","secret_key":"test_sec_key"} `
Returns: 
-` {'ask':6500,'bid':6490,'last':6495} `

### fetch_orders_and_price
#### Parameters:
- currency pair (Currency to be used)
- order size (Order size, in quote currency)
- order side (Either 'buy' or 'sell')
- public key (Public Key)
- secret key (Secret key)
- exchange [optional] (Exchange to transact on, default is kraken. This can be a list.)
#### Returns
- dictionary of {'price':__,'trade_info':___} (This is a list of both the price that you are estimated to get it at, as well as the structure of all trades to make to pull it off). 
#### Function
This method takes in all parameters around constructing an order, and sends back the list of trades to execute. This list of trades should be saved and later passed into the executor, it also gives an accurate price estimate for what you will get it at.
#### Example
Call: ` {"currency":"BTC/USD","order_size":0.5,"order_side":"buy","public_key":"test_pub_key","secret_key":"test_sec_key"} `
Returns: ` {'price':404,'trade_info':____} `
### execute_trade
#### Parameters:
- trade_info (Trade info, this is the same as from fetch_orders_and_price). 
- public key (Public key)
- secret key (Secret key)
#### Returns:
- dictionary of {'status':___,'timestamp':____} (Returns the status, either 'confirmed' or 'unconfirmed' and the timestamp as the current datetime. Timestamp here is given in unix timestamp)
#### Function
This method takes in the trade data from the fetch_orders_and_price method above and executes the transactions based on it. 
#### Example
Call: `{'trade_info':____} `
Returns: ` {'status':'confirmed','timestamp':'15203900493}`


 

















