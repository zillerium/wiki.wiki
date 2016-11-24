# Transition Document (Zillerium)

Author: Trevor Oakley, November 2016.

# Introduction

This document describes how to take Zillerium from a white paper to a production system. This document outlines how to -

1. Load Data
2. Find Buyers and Seller
3. Settle Disputes
4. Website 
5. Implement the Final System

# Loading Data

Zillerium has as a design that all products are loaded onto a product blockchain. This is done by members (sellers). This data can be kickstarted by Zillerium loading data obtained from web scraping.

## Web Scraping

We have already the systems to web scrap using jSoup, MongoDB, and elasticsearch. There are also systems in Nutch, HBase to collect and load data. These systems were written for another project related to price aggregation. They can be used to load data into Zillerium. 


## Big Data

Elasticsearch exists on the blockchain and also BigChainDB claims to handle Big Data. Web Scraping reaches high volumes quickly (millions of records). We can build a database of millions of products very quickly.

# Currency

The final design is to trade in cryptocurrency but a transition system will give a range of currencies. This can done using eWallets (eg paypal). There is a fee for processing which will make Zillerium more costly but as a transition period it will allow everyone to quickly use it.

## eWallets

The transaction will complete as normal between the buyer and seller, but an eWallet will be used to process the payment. This will be the seller's normal payment provider.

# Sellers

In the reseller market, one company can sell hundreds of thousands of products. We need a sales operation recruit sellers but we do not need hundreds. If we had just a handful of sellers, we would have a operational system selling millions of products.

# Buyers

Buyers can be trade (as in Alibaba) or individuals.

## Trade

We need a sales operation recruit companies (cold calling, emails, phone, txt messaging).

## Individuals

Individuals will buy via word of mouth, and we need to use social media and other forms of media to circulate the message. By reducing fees we can undercut existing platforms by a long way and hence we should be able to get prices down for consumers and this is our selling point. 

# Competition

1. Alibaba
2. Amazon
3. eBay
4. Google Shopping

We need only take some of the trade from these companies and we have a viable system.

# Disputes

If we limit early sales to our catalogues then we do need to worry about illegal sales. For disputes we can handle them via the normal eWallet processes (eg at paypal).

# Website

We can have a website as a starter to avoid any downloads or browser plugins.

# Final System

This document outlines a transition period only. The final system will look as described in the white paper. But we need to get users into the millions first and the offer more options such as -

1. Loading our seller items
2. Using cryptocurrencies
3. Using community dispute procedures


 
