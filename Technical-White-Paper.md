# Technical White Paper

# Abstract

Retail is in the throes of a digital revolution with considerable uncertainty about the future of incumbents and large new markets now coming online. We propose the implementation of a new global infrastructure which is built on ecosystem principles and using the blockchain. This infrastructure will provide safe and trusted transactions allowing e-commerce trade and retail to be conducted in any country by any person.

# The Retail Revolutions

In the 19th century there was a revolution in retail which saw retailers grow from small enterprises to corporations. Today they are still living on the concepts from the 19th century[1]. But there is a digital revolution sweeping across retail which is set to upset the stability of many companies, and it is predicted that 75% of the S&P 500 will be bankrupt within 13 years[2].
 
# The Decentralisation Revolutions

The revolution in the 1990s was predicated on decentralisation: the old corporate mainframe models were replaced by new client/server models run by small startups. The term "level playing field" was widely used.

But the great promise soon was replaced by huge corporations controlling large sections of the market in social media, search, online buying. 

This dramatic change in culture has lead to widespread condemnation, and Berner-Lees has pitched into the argument saying the adoption of web technologies is a "social problem"[4].

The issues of centralisation goes far beyond web technologies, and Forbes reported that just 737 companies control 80% of all commercial wealth - from a possible 37 million companies[5].

The blockchain revolution is really a promise to again revive ideas of a level playing field - to take power from corporations and pass it to individuals and small companies.
 
# The Market Opportunity

## Overall Market

Since the Web revolution started in the 1990s there has been a migration to online sales. Although there has been rapid adoption in certain countries and certain market sectors, adoption globally has been limited and in some sectors online sales are very small. 

Some of the issues related to global sales [14] are local languages not represented (over 7000 languages are spoken[17]), technical infrastructure problems in emerging nations[18], regulatory controls in local markets, payment methods. Many people do not have bank accounts, eg in Myanmar (formerly known as Burma) only 5 percent of people have bank accounts[15]; globally 2 billion are reported as not having bank accounts[16].

General issues related to e-commerce growth stem from customer experiences, shipping costs, and mobile access[19].

The market sizes in retail and trade are very large (533 billion pounds in the UK for e-commerce[3]), globally 22 Trillion USD[6], with growth estimated at 27%.

Therefore, the size of the market is clearly no issue. The obstacles relate to infrastructure, shipping, and building trust. 
 
## Current Solutions

### Marketplaces

A large number of marketplaces exist today to sell goods. These charge only when goods are sold and hence are more attractive to retailers. Retailers do face however large costs in loading data, and marketplace fees. Many retailers work on small profit margins and the costs in marketplaces are often over 10% (ebay is 10%, Amazon is 7 to 15%)[7][8].

The branding of the retailer is also altered in these marketplaces as control is passed to the marketplace which control how the listings look and how the goods are sold.

Many marketplaces work on high profit margins (eg ebay has a 79% gross profit)[10] unlike retailers who often work on lower profit margins (eg Travis Perkins had a 6.95 operating profit[9]).

 
## Advertising Platforms

Conversion rates for retailers are typically under 4%[11]. This costs are very high for retailers. Retailers are paying for hundreds of visitors who never buy anything. Shopping abandonment rates are over 70% in many cases [12]. The business model of paying for visitors clearly is a good one for the advertising platform but a terrible one for retailers who face huge non-buying visitor costs, intense competition, and small profit margins. 

## Content Management Systems

Various content management systems exist such as shopify, Magento, Wooscommerce which offer extensive systems to load data, manage data, and they provide shopping carts[13]. These systems require extensive data collection and management for retailers which is very costly and they do not work well for large catalogues. 



# Zillerium Design

Zillerium is designed to have certain key characteristics mandating it to be:

1. Global.
2. Adaptive and flexible.
3. Respectful of local cultures, customs, and laws.
4. Free to use when reading information only.
5. Self-governing.
6. Accessible to everyone with an Internet connection.
7. Ecosystem based.
8. Able to incorporate third party systems.

# Zillerium Implementation

The size and complexity of the ecosystem mandate that an Object Orientated approach is used[20] which will allow parts of the ecosystem to be encapsulated. Hence by design Zillerium is a collection of subsystems (which are technically objects) and these subsystems have a high degree of adaptability. This design allows Zillerium is grow and scale quickly at low-cost. Many of the identified problems related to languages and culture may be easily overcome with an Object Orientated Approach. 

Specifically, the design has the following subsystems:

1. Login and Identity.
2. User Reviews.
3. Dispute Resolution.
4. Catalog Management.
5. Buying/Selling Platform.
6. Contract Completion.
7. Escrow.
8. Insurance.
9. Payment Processing.
10. Reputation. 

# Login and Identity

We have classes of users as follows:

1. Unconfirmed User
2. Confirmed User

## Unconfirmed User

Some users do not wish to be identified. To meet KYC regulations for money laundering, these users will have activities restricted. The level of restriction will be defined by methods in a Restriction Class based on the locality of the user, i.e. cashLimit = (new Restriction).getRestriction(userLocality).

## Confirmed User

A confirmed user is able to engage in the platform subject to KYC too. Confirmation is made by a recognised service:

1. keybase.io
2. Twitter via the API
3. Facebook via the API
4. Uport
5. Shocard
6. Other accepted systems.

## Tracking

Cookies will be used to track the user to monitor behaviour. 
 
# Reviews

In 2015, 23 billion GBP of buying decisions were influenced by reviews [21]. Reviews are now a significant in retail decisions. The review sector has been beset with problems, including suppression of negative reviews by the websites, fake reviews, and authors writing non-genuine reviews for money [22].

To avoid these issues, the Zillerium ecosystem will allow reviews to be rewarded with a token payment provided the following conditions are met:

1. Proof of Purchase (the user has a confirmed purchase)
2. Proof of Value (the user has his review upvoted by someone who also has a proof of purchase)

The upvoter gains reputation value for contributing to Zillerium.  

Spam and misuse of the review system may be identified by an alert button which causes an assessment of the review by the Zillerium Dispute Resolution system. 

# Catalogs

Catalogs are data sources used in the listing of products at Zillerium. They are costly to produce and to reward users for uploading data there is a reward system when other users list products using the uploaded data which then results in a sale. If this happens, then the author of the data is rewarded with a token payment.

# Buying and Selling Goods

A contract is formed when the buyer and seller agree terms and then the contract completes when a predetermined action happens (eg delivery). 

Legally speaking in a retail system, a buyer makes an offer to buy, and the seller accepts the offer. The sales listings are invitations to treat [23].

The buyer will see products listed and then make an offer to buy, that will consist of the buying terms:

1. Should escrow be used.
2. Should insurance be used.
3. What condition is met to complete the contract.
4. What dispute resolution method should be used.

If seller via the Zillerium will already had stated what escrow, insurance, and contract completion contracts are acceptable and hence the system itself will only present acceptable conditions which are then accepted automatically when the buyer makes the offer.

# Contract Completion

The contract is completion when a pre-agreed condition is met. It is likely this is an automated action such as a notification from a delivery company that the goods were delivered.   

# Escrow

Escrow creates serious, regulatory, and cash flow issues (for sellers) and hence it is foreseen as being used only for newcomers and sellers who had a bad reputation. Zillerium will not actively promote escrow unless these special circumstances apply. 

Escrow will work by the buyer paying funds into an escrow account which are then released when a trusted third party agrees the contract condition was met. This could be done by an automated system confirming delivery was done via an API call to a delivery company. 

# Insurance

Insurance would be offered to buyers and it is likely this would be the normal way to provide safety on the Zillerium system. Buyers will be given choices of no insurance or insurance from different providers. 

Zillerium will offer a marketplace for insurers for e-commerce trade. 

The insurance company will accept risk for the following:

1. Breach of contract (eg goods not delivered)
2. Goods failed under warranty (eg after delivery)
3. Goods are returned (they work but the buyer changes his mind)

The insurance company will abide by decisions made by the dispute resolution process at Zillerium. Premiums will be charged based on the level of risk the insurer takes. This risk will be assessed according to several factors such as:

1. Reputations of the buyer and seller.
2. The type of goods.
3. The price range of the goods.
4. The locations of the buyer and seller.

# Payment Processing

# Reputation

# Dispute Resolution



## Payment Processing

We propose using Waves or a similar platform for processing payments.This allows fees to be reduced dramatically and also global commerce is possible. This also allows commerce in any currency. 

![Payment](https://s30.postimg.org/fmunfsz75/cryptotransmit_1.png)

# Reviews

We propose a Proof of Value method to value reviews. A review may only be created as follows:

1. Proof of Purchase is obtained (ie the buyer is a confirmed buyer).
2. Proof of Value (upvote) is obtained. 
3. An upvoter may only upvote when they also have a Proof of Purchase confirmation. 

Upvotes convert into token payments for the reviewer. Reviewer identities will be a pseudonym to stop people writing fake reviews for reward (ie upvoters will not actually know who left the review). 

We propose usually the blockchain under Ethereum to manage Hash codes for reviews on IPFS, this will reduce gas costs.

![Reviews & IPFS](https://s29.postimg.org/3s2bqug5j/reviewipfs.png)


# Disputes

Today banking transactions are insured normally and also card transactions. This is designed to build customer confidence. 

We propose in Zillerium for an insurance company to cover the value of the buying transaction, this will include cover for sellers or buyers defaulting on their contractual duties. In B2B trade, insurance is very common. We are extending that practice onto the blockchain, via a third party, so that all transactions are insured. 

Buyers and Sellers may elect to drop insurance from the contract but they then lose protection. 

Escrow will be used for traders who have a bad reputation or no reputation. 

Reputation is affected when buyers complain that the seller has defaulted and this is confirmed as being valid.

# Arbitration Process

Rarely in ecommerce will disputes arise because most sellers want to maintain their good names. In the rare cases when disputes arise, then the buyer and seller would have agreed at the start of the contract the preferred resolution method. 

We propose allowing options such as Online Dispute Resolution (ODR), Arbitration Companies, and a nominated third party on the blockchain. The buyer and seller mutually agree to which process should be used. The insurer would agree to abide by the decisions made under these processes.

# Regulation

Some goods are illegal to sell. We propose "policing" this by using a community "alert" button followed by a community driven process based on panels to judge whether or not a product should be sold in the ecosystem. 

The panel will consist of buyers and sellers of a certain standing in the community (trading record) and drawn from a diverse background but from the geographical location of the trader (ie people in London will judge want can be sold in London). 

In most cases it will be obvious that something is illegal (eg drugs, guns) but in complex cases (approved products) the panel would have someone who was legally qualified. This would be confirmed by an agreed third party (eg Solicitors Regulation Authority in the UK). 

# Catalogues

Many products are sold via catalogues (eg branded products). We propose loading catalogues with user data and then Proof of Value will apply when sellers access and use the data. This will result in the uploader earning tokens.

# Tokens

Token holders are entitled to a share of the profits made by Zillerium.

# Profits

Zillerium will charge a transaction fee in the same way paypal, VISA etc charge fees. The fee structure will be comparable to existing banking services. 

# References

1. [The Retailer as a Technology Company](http://www.mckinsey.com/industries/retail/our-insights/the-retailer-as-technology-company)
2. [Meeting the innovation imperative: How large defenders can go on the attack](http://www.mckinseyonmarketingandsales.com/meeting-the-innovation-imperative-how-large-defenders-can-go-on-the-attack)
3. [E-commerce and ICT activity: 2015](https://www.ons.gov.uk/businessindustryandtrade/itandinternetindustry/bulletins/ecommerceandictactivity/2015)
4. [Tim Berners-Lee’s vision for the internet revealed: Web founder says he wants 'no censorship or centralised control'](http://www.dailymail.co.uk/sciencetech/article-3631018/Tim-Berners-Lee-s-vision-internet-future-revealed-Pioneers-says-wants-no-censorship-centralised-control.html)
5. [The 147 Companies That Control Everything](http://www.forbes.com/sites/bruceupbin/2011/10/22/the-147-companies-that-control-everything/)
6. [Worldwide Retail Ecommerce Sales Will Reach $1.915 Trillion This Year](https://www.emarketer.com/Article/Worldwide-Retail-Ecommerce-Sales-Will-Reach-1915-Trillion-This-Year/1014369)
7. [ebay fees](http://pages.ebay.com/help/sell/fees.html), http://pages.ebay.com/help/sell/fees.html
8. [Amazon fees](https://services.amazon.co.uk/services/sell-online/pricing.html)
9. [Travis Perkins Financial Statements](http://www.travisperkinsplc.co.uk/~/media/Files/T/Travis-Perkins/reports-and-presentations/annual-report-2015.pdf)
10. [Ebay Financial Statements](https://investors.ebayinc.com/secfiling.cfm?filingID=1065088-16-265&CIK=1065088)
11. [Conversion Rates](https://searchenginewatch.com/2016/03/15/google-adwords-average-conversion-rates-by-industry-study/)
12. [Shopping Cart Abandonment](http://baymard.com/lists/cart-abandonment-rate)
13. [Shopping Carts](https://en.wikipedia.org/wiki/Comparison_of_shopping_cart_software)
14. [The 4 Biggest Challenges Facing International E-Commerce Growth](https://en.motionpoint.com/blog/the-4-biggest-challenges-facing-international-e-commerce-growth/)
15. [For Unbanked Populations, the Future of Banking Is Pocket-Size](https://howwegettonext.com/for-unbanked-populations-the-future-of-banking-is-pocket-size-c18fcf1a4acb#.2yywg6bmv)
16. [The Shocking Number of People without Bank Accounts](http://www.moneymagpie.com/manage-your-money/the-shocking-number-of-people-without-bank-accounts)
17. [Ethnologue - Languages of the World](https://www.ethnologue.com/)
18. [UN Conference on Trade and Development](http://unctad.org/meetings/en/Presentation/c1mem4_2016_p112_S3_C%20Barayre_en.pdf)
19. [E-commerce Obstacles in 2016](https://sessioncam.com/biggest-ecommerce-obstacles-2016/)
20. [Object Orientation](https://en.wikipedia.org/wiki/Object-oriented_programming)
21. [CMA Report](https://www.gov.uk/government/uploads/system/uploads/attachment_data/file/436238/Online_reviews_and_endorsements.pdf)
22. [Online review sites commit to improve practices](https://www.gov.uk/government/news/online-review-sites-commit-to-improve-practices)
23. [Invitation to Treat](https://en.wikipedia.org/wiki/Invitation_to_treat)


 