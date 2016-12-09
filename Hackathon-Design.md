# Hackathon Design

# Introduction

B2B system:
1. Buyer
2. Seller
3. Professional (mediate)

# Priorities

1. Buyer/Seller only at first.
2. Add mediation if time allows.

# use cases

## buyer - seller dispute resolution

### pre-condition

a sale contract exists between one buyer and one seller. 

### steps

1. 

# Accounts

No sign up - three accounts manually added - one for buyer, seller, and professional. The blockchain for usernames has a name, pwd, flag (for buyer, seller, professional status).

# Signin Screen

User signs in with a username and pwd. No reminder, no additional functions, just sign in. 

![sign in](http://zillerium.com/img/loginscreen.jpg)
 [Signin](http://zillerium.com/hackathon/userlogin.html)
 
![Login](http://zillerium.com/img/zilleriumsignin.jpg)

# Dashboard

The user sees one of three screens according to status (buyer, seller, pro).

## Pro Screen

The screen has a button for showing all disputes. No filtering, no date selection.

 

### Show Disputes

![pro](http://zillerium.com/img/prodashboard.jpg)

 [Prodash](http://zillerium.com/hackathon/prodash.html)

![proscreenshot](http://zillerium.com/img/proscreenshot.jpg)

### Dispute Screen

- List of disputes (all). There is no filtering. No scrolling. The professional can award dispute to buyer or seller. 

![prodispute](http://zillerium.com/img/professionalscreen.jpg)

[Pro Disputes](http://zillerium.com/hackathon/disputescreen.html)

![proscreenshot](http://zillerium.com/img/prodisputescreenshot.jpg)

## Buyer Screen

Buyer can see orders or make an order.

### See Orders

 ![buyingscreen](http://zillerium.com/img/buyinglist.jpg)

[List Orders](http://zillerium.com/hackathon/buyerscreen.html)

![zilleriumbuyerlistshot](http://zillerium.com/img/zilleriumbuyerlistshot.jpg)

### Buying Screen

![buyingscreen](http://zillerium.com/img/buyingscreen.jpg)

[Purchase Screen](http://zillerium.com/hackathon/purchasescreen.html)

![zilleriumbuyerscreenshot2](http://zillerium.com/img/zilleriumbuyerscreenshot2.jpg)

## Seller Screen

Seller has button to show all orders. No filtering.
### seller dash Screen
![seller](http://zillerium.com/img/sellerdashboard.jpg)

[Seller List Screen](http://zillerium.com/hackathon/sellerorders.html)

![zilleriumsellerlistshot](http://zillerium.com/img/zilleriumsellerlistshot.jpg)


### Seller List Screen
![sellerscreen](http://zillerium.com/img/sellingscreen.jpg)

[Seller List Screen](http://zillerium.com/hackathon/sellerscreenlist.html)

![zilleriumsellerlistshot2](http://zillerium.com/img/zilleriumsellerlistshot2.jpg)


# System Date

- screen to change system date for testing.

![sysdate](http://zillerium.com/img/sysdate.jpg)

[System Date Screen](http://zillerium.com/hackathon/sysdate.html)

# Use Cases

## Normal Txn

1. Order Today
2. Change date for 30 days 
3. Payment due
4. Buyer Makes Payment


## Disputed Txn

1. Order Today
2. Dispute
3. Pro settles.
4. Buyer Pays

## Late Txn

1. Order Today
2. Change Date to 60 days
3. Buyer is Late

# Hackathon Notes

## Scope

All screens to be as simple as possible. No scrolling functions, no searches, no dropdown boxes.

The buyer order screen - all data hardcoded except qty.

Dispute screen - just two options - buyer or seller award.


# Processing

## Signin

User enters correct details and is direct to one of three dashboards (buyer, seller, pro). Wrong entry displays a message there is an error - no reminder. 

## Dashboards

The screens should be as simple as possible. Just showing one or two buttons and a system date.

## Buyer Screen

All data is hardcoded except qty. Only one product on system. No chance to change it. All purchases on 30 day credit. No negotiation on price.

## Seller Screen

- a list only - no user functions. No scrolling.

## Pro Screen

- a list with an award button. If this is difficult use a list, and one button at the top of the screen stating:

Case Number: _______  Decision: Buyer/Seller


# Blockchain Processing

1. Identity BC - username, pwd
2. PurchaseLedger - buyer username, purchaseid, qty, partNumber, Price
3. PartLedger - partNumber, description, image location on web (http)
4. SalesLeder - seller username, salesid, qty, partNumber, Price
5. DisputeLedger - Case, purchaseid, salesid, decision
6. AccountLedger - partNumber, buyer username, seller username, price

AccountLedger has agreed pricing for products. B2B sales have agreed pricing by account - they depend on volume etc for the buyer account. 

# System 

This is a cut down system to show the following basic functions - 

1. Order
2. Settlement

A real system would be much more complex with buying terms negotiation screens, volume targets, rebates, search options, and many more options. 

For the hackathon we just want to show the blockchain can handle a buying transaction and handle a dispute process. The invoicing is shown in real time. 

 
