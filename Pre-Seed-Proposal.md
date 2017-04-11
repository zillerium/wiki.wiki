# Pre-Seed Proposal for Zillerium

Author - Trevor Oakley, 12 April 2017

# Abstract

This is a summary document outlining the business case to fund Zillerium. Zillerium is a design for reviews to be stored on the blockchain, the reviews would then be used to form a _TrustScore_ of a merchant or other party. Consumers and business partners would use _TrustScores_ to assess risk in having contractual relations with a party. In particular this risk assessment could be used to insure retail transactions, approve finance, or accept an application for new business terms.

In simple terms the _TrustScore_ is akin to a credit score, and the equivalent of payment protection with eWallets such as paypal would be transaction insurance for blockchain transactions. 

# Introduction

During the 1950s, and 1960s, merchants and others widely accepted credit cards in the emerging cashless markets of the time. The cards themselves were a form of worthiness for the consumer and merchant; they also were a symbol of trust. Payment protection systems gave consumers confidence. 

Growth in the developing world, and in the developed world, has been limited by standards set by established financial service providers. The graph below shows that in the developing world, cashless payments are still small in volume but there is some adoption [1]. The developed world has seen that not everyone has a bank account, for example in the UK 1.5 million have no bank account [5]. 
 
![Cashless](https://s13.postimg.org/oe41aprlj/cashless.jpg)

The developing world has extensive smart phone adoption and 720 million smart phone users are predicted by 2020. However the developing world has extensive corruption and a limited financial structure. 

We propose an integrated system between a merchant, a payment provider and Zillerium which records the success of a transaction. This record acts as a form of review. There would be additionally options to add text reviews and to upvote other reviews.

# Current Methods

Today, payments are guaranteed by credit card companies, eWallets, or by banks. This creates a high level of trust. However this level of guarantee makes the systems more difficult to expand into high risk market sectors and developing nations. This has resulted in sharp divisions between how payments are made, and many billions of people today still depend on cash. 

# Proposed Method

The emergence of blockchains has produced a means for payments to be made globally with cryptocurrencies. However, these payments are not guaranteed. Therefore, if someone commits fraud or simply fails to meet contractual conditions, the payment cannot be reversed. This leaves the consumer or merchant to find redress via a legal system. 

Our proposal is that payments are insured by insurance companies and they base the level of risk on a _TrustScore_ which we provide. This score is calculated from transaction history of the parties involved in the contract. Social media reputation is already being used to secure loans [3]. We are extending this concept to a much broader reputation rating.

Current attempts to introduce confidence have involved escrow. Escrow is not an effective means for commerce. It creates serious cashflow problems for merchants, causes money to be held in escrow (with associated risks), and causes long delays. Also escrow does not address the long term contractual conditions evident in sales of goods contracts (which can extend for months after a purchase). Escrow further reduces liquidity, which is vital, and escrow systems as proposed by blockchain ventures are very easily circumnavigated by just using fake escrow companies. 

# Design Implementation 

Our design is that when a purchase is made, the merchant creates a blockchain transaction in Zillerium stating a sale was made. This transaction is labelled and then matched to a corresponding consumer transaction for a purchase (eg via a payment provider). The consumer is then given an option to create a review. The review is in the first instance just Up or Down. That will be the main system. 

![Design](https://s1.postimg.org/nxywinn8v/zilleriumcoredesign.jpg)

If a merchant scores a lot of Down reviews, that is factored into the _TrustScore_.

We further propose a series of community panels (detailed in the main white paper, [4]) to ensure criminals and people selling undesirable goods are labelled as such and consumers are warned. 

# Business Model

The merchants would pay a "gas" cost for the right to create a review. The review would be public. 

Party|Benefit|Cost
-------------:| -------------:| -------------:| 
Merchant|Market credibility|Percentage
Consumer|Payment Protection|No direct cost
Insurer|Market Share Growth|None (profit)
 
Retail is fiercely competitive, some merchants with high insurance costs will still take the retail sale but they will suffer a lower profit. Merchant psychology is to take a sale and make a small profit which is better than no profit. So unless the insurance cost is so high it is prohibitive, we think merchants will take the sales for high risk transactions.

# Payment Protection

Today, many providers offer Alternative Dispute Resolutions (ADR) and these are now recognised in law. For example, ebay may decide how to settle a dispute. Our proposal is that insurance companies take the risk and the level of risk is assessed using the Zillerium _TrustScore_. 

Name|Guarantee|Resolution Outcome
-------------:| -------------:| -------------:| 
Paypal|Payment Protection|ADR and reversal
VISA|Payment Protection|ADR and chargeback
Blockchain|Escrow|No transfer
CASH|None|No protection
Blockchain (Proposed)|Insurance|Losses Covered

# Current Review Systems

Today, many systems exist for reviews such as airbnb, booking.com, Tripadvisor, Trustpilot and many more. These systems are well established and very valued. 

The additional value which Zillerium adds, is that we are building a transaction history for a merchant and using that to calculate a _TrustScore_. Previously that was not needed because the current review systems had merchants using established cashless systems such as VISA which have already the equivalent of reputation systems internally. 

But as the developing world grows so rapidly and with two billion people without bank accounts, the entire question of trust in the cashless market should be re-considered.  


# Summary

Zillerium is a blockchain architecture which accepts reviews and calculates a _TrustScore_. Zillerium would be independent and it would not own the review data. 
  

# References


[1] [World Bank](http://siteresources.worldbank.org/FINANCIALSECTOR/Resources/282044-1323805522895/121534_text_corrections_3-15.pdf)
[2] [Smart Phones & Africa](https://www.theguardian.com/world/2016/jul/25/can-the-internet-reboot-africa)
[3] [Reputation & Loans](http://www.bbc.co.uk/news/business-37224847)
[4] [White Paper](https://github.com/zillerium/wiki/wiki/white-paper)
[5] [No Bank Accounts](http://www.moneymagpie.com/manage-your-money/the-shocking-number-of-people-without-bank-accounts)
 
