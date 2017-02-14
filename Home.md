The Autominer->TradebotPool->Publisher cycle

####AutominerRegister
*OIP Daemon hosted/localhost HTTP endpoint*  

**description:**  
Message format for registering an autominer in the Universal Index. Used for tracking the follow-thru rate of autominers.  

**variables:**

* *string* **floAddress** (selected by end user)  
* *string* **btcAddress** (provided by end user)
* *string* **autominerRegisterSignature** (signature formula: `floAddress:btcAddress`)

**pseudocode:**  
sendtoaddress "**floAddress**" 0.1 ("","","oip041_autominerRegister:**floAddress**:**btcAddress**:**autominerRegisterSignature**")

---

####IndexAutominerRegistrations  
*OIP Daemon parsing function*

**description:**  
as OIP Daemon indexes transactions in blockchain, parse out all **autominerRegister** messages. for each properly signed message, index a new entry in the database using **floAddress** as the key

---

####Autominer-API
*JS application which runs constantly in the background of end user's computers. Its purpose is to automatically rent mining hashpower when market conditions are right, according to preferences and inputs from end users (a truly "set it and forget it" mining solution)*  
[Github Sourcecode](https://github.com/oipwg/autominer-api)  

**Inputs:**

* weekly budget (in btc)
* quality threshold (follow-thru rate of miner)
* minimum margin
* API key for users miningrigrentals.com account

*The daemon periodically checks the current conditions (market price for token, how much influence the given pool has over the blockchain) and if the conditions are appropriate, it rents hardware for the user.
Eventually we will add a function to have the BTC it receives get sent to its miningrigrentals.com rental wallet so that it can directly re-invest in itself.*

---

####OIP-compliant Autominer/Tradebot Pool  

This step is where the TradebotPool's historian function enters the picture by competing to win Florincoin blocks using the hashes provided by Autominer nodes. This function runs on OIP-compliant mining pools. Whenever the pool wins a block, it writes current market data to the block-reward transaction.  
[Github Sourcecode](https://github.com/oipwg/oip-historian-pool)  
  

**Example data:**
<code><pre>
"alexandria-historian-v001:pool.alexandria.io:0.000050731550:1006632.96:1555391217:0.00000332:0.00303:IBKjfJg4oVTdkchMGVHXH4oDygvEUQR5yxItQjAErAUxXT4KyWvrxDUGLJNjdk53s+jjiogCjI6xp/5tNhfmzmM="
</pre></code>

the historian summary endpoint formats this data into JSON and runs some calculations to turn the above into this:
<code><pre>
{
    "**block**": 2034996,
    "**urlOfNodeOrPool**": "pool.alexandria.io",
    "**mrrLast10**": 0.00005073155,
    "**poolHashrate**": 1006632.96,
    "**fbdNetworkhashps**": 1555391217,
    "**fmdWeighted**": 0.00000332,
    "**fmdUsd**": 0.00303,
    "**floSpotcostBtc**": 0.0000014612482832369695,
    "**floSpotcostUsd**": 0.0013336091259662705,
    "**offerBtc**": 0.0000017534979398843634,
    "**offerUsd**": 0.0016003309511595247,
    "**poolMargin**": 20
}
</pre></code>

The takeaway here is that for the above **block**, all miners who contributed work to it will be able to autosell their portion of the block-reward at a 20% margin on top of their rental costs, or a price of ~$0.0016 per token.  

*(Note: If the market price for Florincoin's rises significantly faster than the autominer function's pricing does, autominer users have the option to withdraw their tokens and trade them on the open market)*  

---

####TradebotPoolPayouts  
*Runs in the pool software*

**description:**

**variables:**  

* *int* **Q** = quantity of workers who contributed toward a winning block
* *int* **L** = 1							// loop counter
* *string* **workerAddress(L)** = florincoin address for worker number L
* *float* **workerPayout(L)** = florincoin quanty owed to worker number L
* *integer* **block** = block number which was won

when a tradebot pool is sending out payments to the miners who contributed to a winning block, do this:  

**psuedocode:**  

loop  
sendtoaddress "**workerAddress(L)**" **workerPayout(L)** ("","","oip041_tradebotPoolPayout:**block**")  
	**L** += 1  
end loop if **L** > **Q**  

---

####IndexAutominerOffers  
*OIP Daemon parsing function*

**description:**  
as OIP Daemon indexes transactions in blockchain, parse out all TradebotPoolPayout messages. for each valid message, store values for the following fields in the database* 

**variables:**  

* *integer* **block** = get from the contents of the txComment
* *string* **workerAddress** = get from `Output Address`
* *float* **blockWinnings** = get from `Total Coins Output`
* *boolean* **isOpenOffer** = do those coins still live in that output address?
* *public float* **offerUSDrunningTotal**

do not store the following values in the db, just use them for calculations:

* *float* **offerUSD(block)** = the offer price for the tokens in this block   
* *float* **USDtotal** = total usd value in block  

using the OIP Historian Summary function, get the value for **offerUSD** for the provided **block** and store it in the database. using these two values, calculate **USDtotal**:  

**USDtotal** = **offerUSD(block)** * **blockWinnings**  

also update the field in the database called **offerUSDrunningTotal**:

**offerUSDrunningTotal** += **USDtotal**

---

####CalculatePubFeeUSD  
*OIP Daemon hosted/localhost HTTP endpoint*

**Variables:**  

* *integer* **Q** = quantity of pieces of media listed in this artifact
* *integer* **L** = 1 					// loop counter
* *integer* **totMinPlay** = 0
* *integer* **totSugBuy** = 0
* *float* **artCost**
* *float* **avgArtCost** = lookup via to-be-written endpoint @ localhost (for now use hard-coded value of 1)
* *float* **USDperFLO** = lookup "USD" @ http://localhost:____/flo-market-data/v1/getAll
* *integer* **artSize** = artifacts total size in blockchain (in bytes)
* *float* **floPerKb** = lookup via to-be-written endpoint @ localhost (for now use hard-coded value of 0.01)
* *float* **pubFeeComUSD**
* *float* **pubFeeComFlo**
* *float* **pubFeeFreeFlo**
* *float* **pubFeeFreeUSD**
* *float* **pubFeeUSD**
* *float* **pubFeeFlo**

**psuedocode:**

loop  
	**minPlay_media(L)** = minPlay of L piece of media in this artifact  
	**sugBuy_media(L)** = sugBuy of L piece of media in this artifact  
	**totMinPlay** += **minPlay_media(L)**  
	**totSugBuy** += **sugBuy_media(L)**  
	**L** += 1  
end loop if **L** > **Q**	*get totals for minPlay and sugBuy*  

**artCost** = (**totMinPlay** + **totSugBuy**) / 2 *average those values*  

if **artCost** < **avgArtCost** then *calculate the fee for commercial artifacts*    
	**pubFeeComUSD** = **artCost**  
else  
	**pubFeeComUSD** = (log (**artCost**) - log (**avgArtCost**)) * ( **avgArtCost** / **artCost** ) * ( **artCost** - **avgArtCost**)  
end if 

**pubFeeComFlo** = **pubFeeComUSD** / **USDperFLO** *convert the result to FLO*  

**pubFeeFreeFlo** = (**artSize** / 1024) * **floPerKb** *calculate the fee for free artifacts*  
**pubFeeFreeUSD** = **pubFeeFreeFlo** * **USDperFLO** *convert the result to USD*  

**pubFeeUSD** = max (**pubFeeFreeUSD**, **pubFeeComUSD**) *determine which is appropriate to use as the publish fee*  

---

####DoesPublisherHavePubFeeAlready  
*FloVault? (a process that runs alongside the users florincoin wallet with full access to it)*

**description:**  
scan users florincoin wallet for any transactions with "tradebotPoolPayout" in their tx_comments, for any applicable transactions, calculate the value of those tokens and determine if user already has enough for the publish fee.  

**variables:**  

* *integer* **block** = get from the contents of the txComment
* *string* **workerAddress** = get from "Output Address"
* *float* **blockWinnings** = get from "Total Coins Output"
* *boolean* **isOpenOffer** = do those coins still live in that output address?
* *float* **offerUSD(block)**
* *float* **USDtotal**
* *boolean* **publisherHasFee** = false
* *float* **publisherNeededFee** *USD still needed by publisher*  

**psuedocode:**  

if **isOpenOffer** = true then  
*using the OIP Historian Summary function, get the value for **offerUSD** for the provided **block** and store it in the database*  
**USDtotal** = **offerUSD(block)** * **blockWinnings**  
end if  

if **USDtotal** >= **pubFeeUSD** then  
	**publisherHasFee** = true  
else  
	**publisherNeededFee** = **pubFeeUSD** - **USDtotal**  
end if  

---

####CheckBlockchainForNextOffer  
*OIP Daemon hosted/localhost HTTP endpoint*  

**description:**  
scan from beginning of database until  
**offerUSDrunningTotal** >= **publisherNeededFee**  

at this point, we have all blocks for which **isOpenOffer**=true which add up to the required publishing fee. using p2p chat magic, send a handshake "are you online and ready to trade?" message to each of the autominer nodes in the found set. if they all return that they're online, send out bitcoin to them and wait until florincoin is received. if some are not online, remove their total **offerUSD** and scan later in the blockchain for more **OpenOffer**, send another handshake, and so on.  

in many cases, a publisher may add up winnings by autominers from multiple blocks. in those cases, the autominers will send their florincoin to publishers as a single transaction, like so:  
sendtoaddress "**autominerFloAddress**" **publisherFloAddress** ("","","oip041_autotrader:**block(1)**:**block(2)**:**&block(n)**")  
this allows the **isOpenOffer** field to be set to false now that those blocks have been sold.  

---

####TradeBot
*Tradebot Python application*  
[Github Sourcecode](https://github.com/oipwg/oip-tradebot)  
should be run on end-users computers alongside the Autominer-API application. It should have access to the user's florincoin wallet (which holds their share of won blockrewards)

---

####IndexClosedTrades  
*OIP Daemon parsing function*

**description:**  
as OIP Daemon indexes transactions in blockchain, parse out all messages with **autotrader** in them. for each found message, parse out the **block** info.  
for the corresponding columns in the database, change the value of **isOpenOffer** to *false* and then recalculate **offerUSDrunningTotal** from that block forward  