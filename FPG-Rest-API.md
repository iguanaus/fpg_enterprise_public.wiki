REST API endpoints for Floating Point Systems. This contains both data feed plug ins and execution.
### Notes: 

Methods in the documentation do not enforce a type for the parameters and return statements.
All methods expect and return JSON objects

# Summary:

- **Test** - Echo server to check connection.
Public Feeds
- **Fetch Orders and Price** - Fetches both calculated prices (based on side/volume) and what orders should be done.
- **Fetch Price** - Fetches the prices (just top of book) for particular currency pairs.
- **Fetch L2 Order Book** - Fetches the L2 order book for a particular currency pair.
Private Feeds (non-execution)
- **Fetch Balance** - Fetches current outstanding balance
- **Fetch Points** - Fetches current points per user
- **Fetch Open Batches** - Fetches the status of current liquidation batches
- **Fetch Deposit Address** - Fetches address to deposit to
Private Feeds (execution)
- **Register Deposit Address** - Fetches address to deposit to
- **Execute Trade** - Executes the given trade.
- **Cancel All Trades** - Cancels all trades.

Each one of these has an authentication token. Each takes in both a public and private key (to be assigned). 

# Methods:
## .../test 
This is an echo server, just to test the connection.
#### Parameters
- None
#### Returns
- message: hello world
#### Example:
Call: ` {}`

Returns: `{'message':'Hello World!'}`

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

### .../fetch_balance
#### Parameters:
- currency_pairs (Currencies to be used) OPT
- user_id (ID of the user to be fetched) OPT
- public_key (Public Key)
- private_key (Private key)
#### Returns
- dictionary of {'coin':___}. This returns a dictionary of the coin : volume.
#### Function
This method returns the balance across the accounts for a given user. If currency pairs are not given, it returns all of the balances. If user_id is not given, the public key/private key pair is used to identify the account instead. It also checks that the keys have access to the user. 
#### Example
Call: ` {"user_id":A,"currency_pairs":"['BTC','USD']","public_key":"test_pub_key","private_key":"test_pri_key"} `
Returns: ` {
  "BTC": 2e-09, 
  "USD": 30.449
} `

### .../fetch_points (DISCUSS)
#### Parameters:
- user_id (ID of the user to be fetched)
- public_key (Public Key)
- private_key (Private key)
#### Returns
- dictionary of {'userid':points}. This returns a dictionary of the userId to the amount of points they have accrued.
#### Function
This method returns the point balance across users. Note: TODO: 
- How do points allocation work? Discuss
- People want to see points in real time. This number will be called every second? Should value of the points be decided when it hits Mineful wallet? Or when it gets liquidated?
#### Example
Call: ` {"user_id": 3049,"public_key":"test_pub_key","private_key":"test_pri_key"} `
Returns: ` {
  "A":302.3,
  "B":203.2
} `

### .../fetch_open_orders
#### Parameters:
- public_key (Public Key)
- private_key (Private key)
#### Returns
- dictionary of {'user_id':{'coin_1':value,'coin_2':value}...} This returns a dictionary of the user_id to the balance of the pending order.
#### Function
This method returns the current pending transactions.
#### Example
Call: ` {"public_key":"test_pub_key","private_key":"test_pri_key"} `

Returns: ` {
  "A":{"XMR":0.3,
       "USD":50.0},
  "B":{"XMR":0.5,
       "USD":24.3}
} `

### .../fetch_deposit_paths
#### Parameters:
- amount (Amount to be sent)
- currency (Current to be sent)
- public_key (Public Key)
- private_key (Private key)
#### Returns
- dictionary of {'wallet_address':amount...} This returns a dictionary of the various wallet addresses to the amount that should be withdrawn.
#### Function
This method fetches where to send the money to. 
#### Example
Call: ` {"currency":"XMR","amount":40.3,"public_key":"test_pub_key","private_key":"test_pri_key"} `

Returns: ` {
  "afkasdfjlkasdjfkl":30493.23,
  "weriweriwoerowerp":291
} `

### .../register_deposit_paths
#### Parameters:
- amount (Amount to be sent)
- currency (Currency that will be sent)
- user_id (User ID to associate this with)
- wallet (Wallet Address sending it to)
- public_key (Public Key)
- private_key (Private key)
#### Returns
- dictionary of {'status':"Success/Fail"} This returns a dictionary that says success or fail.
#### Function
This method registers the incoming deposit (SHOULD BE CALLED BEFORE DEPOSIT).
#### Example
Call: ` {"amount":30,"currency":"XMR","user_id":"A","wallet":"afkasdfjlkasdjfkl","public_key":"test_pub_key","private_key":"test_pri_key"} `
Returns: ` {'status':"Success"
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
Call: `{'trade_info':____,"public_key":"test_pub_key","private_key":"test_pri_key"} `

Returns: ` {'status':'confirmed','timestamp':'15203900493}`

### .../cancel_all_trades
#### Parameters:
- verification string
- public key (Public key)
- private key (private key)
#### Returns:
- dictionary of {'status':___,'timestamp':____} (Returns the status, either 'success', or 'failed'.) Time in UNIX.
#### Function
This cancels all trades, and stops liquidating on all accounts. This will fix all balances and won't trade anymore. Verification string must equal "GONUCLEAR"
#### Example
Call: `{'verification': 'GONUCLEAR',"public_key":"test_pub_key","private_key":"test_pri_key"}`

Returns: ` {'status':'confirmed','timestamp':'15203900493}`




 

















