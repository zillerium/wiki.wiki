Module 5 - Review System
Description
Zillerium MVP v.1 keeps product reviews in the blockchain. Because Ethereum blockchain can not simply keep large files in the blockchain - IPFS should be used as a file storage. 

Large file with long product description and photos will be uploaded to IPFS.
A smart contract in Ethereum network will have this files connected (track them). 

Key Features
Using Blockchain means “can’t remove the review”
Using Smart Contracts means “user-generated-content is awarded with tokens”


Contraints
Only user that has a verified keybase account can leave a review
Only user that has a verified keybase account can upvote a review 
Only user that has a proof of purchase can leave a review

Users
Petr (ordinary user)
Travis Perkins (large company/our partner)
Alex (ordinary user)
Admin (admin user)

UseCases
As a Petr/Admin i would like to add new product review for product ID#1234 to Zillerium system in order to provide users with feedback and get tokens.
As a Petr/Admin i would like to edit existing product review for product ID#1234 in order to keep it updated.
As an Alex  i would like to report that product #1234 review is a spam.
As a Travis Parkins i would like to get ALL product reviews for product #1234 in order to get information.

Sample contract code
Please see this link - https://gist.github.com/AnthonyAkentiev/6c2ccc0a39476a2039b4f635fae569a1

Comments: 
When adding new review - user should provide it with links to IPFS documents. Please see longTextLinkIpfs and photoLinkIpfs contract members. 
Zillerium can not check and validate these links. All review is done only by other members (p2p). They can flag inapropriate content.
