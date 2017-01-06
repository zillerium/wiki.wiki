#Design Options

## Basic Problem

1. Cost of running Ethereum.
2. Cost of running Bluemix.
3. How access to reviews is financed?
4. How the user accesses the system?

## Basic Options for Access

1. User can download a browser plugin - not a good option as this creates a burden on the user.
2. User can download an app - for a large application this can work when the user gets numerous benefits. This cannot be an immediate option but could be a long term one.
3. MIST can be used - also not a good option since many users will not use MIST.
4. Create a normal website interface using Node.js, Jquery/Javascript, .NET/MVC and connect to a blockchain solution in the backend. This is how Hyperledger is setup (Node.js). This may work. But there is a cost for Bluemix. This could work for Ethereum too but the technical aspect needs to be confirmed.

## Review Access

The system allows read access to reviews and also to various functions such as catalogues, reputations, special offers. There is no means of collecting a payment for these actions and hence we have an inherent overhead in the design.

This is clearly very dangerous. If we attempt to collect a subscription type of payment from businesses on the system to cover these costs, then we have to test the market to see if that is viable. We could charge some kind of payment to sellers when reviews relating to their products are viewed but this also strikes me as being difficult to sell. 

It seems we need some kind of means to collect a revenue based on someone using the system but not actually buying anything. One option is to implement some kind of ad words on the review pages based on what users might be interested to see. This is the same model used by Google.

Ebay and Amazon solve this problem by charging very high fees (eg 10%) and using the money from fees to pay for people who do not buy. But shopping cart abandonment is very high (probably 70%) and hence there is a significant cost to simply listing products, reviews, reputations, and other information. 

Another option is to design the system so that a third party pays for the costs. The storage should be free of cost if we use IPFS. Therefore the issue is the smart contract cost. 

# Hyperledger

The cost in HL is in the Bluemix fees which is liable to be high based on AWS, Azure costs. Cloud costs are significant. 

A design therefore using HL has to be focused on minimal costs and the design needs to address the issue of scaling the product. If costs scale proportionally with usage of the system and shopping cart abandonment is high there is a serious risk the project will face high overheads and no means to recover the costs.

The simplest solution is clearly to create a subscription based system. The assign people allocations. One option could be to build a table of allowances:

1. Seller lists 1000 products, they are entitled to 1000 reviews per day on their products. Over that they need to pay a fee or via testing we find profits from sales cover it. We need whatever happens a plan to handle this.
2. An allowance does not handle the issue of non-seller reviews, ie products reviewed (not a seller but the actual item for sale). There is no way to charge for this access unless the actual manufacturer agrees to pay (unlikely). So we have another issue.

# Ethereum

The gas cost is the issue. The same reasoning as with HL applies.

# Summary

We need to build a design which handles easy access and also costs. Costs for a sale are covered by a txn fee. So we have no issue. The issue is the cost for usage which has no sale. 

I think the only solution which seems obvious is an adwords type of account service on reviews or a subscription service for sellers. Sellers could be given the option of adwords or a subscription. The only way to handle non-seller reviews is via adwords or a service independent to the review itself but related to user might want.

Whatever happens there has to be a cost model to handle this. 

 

