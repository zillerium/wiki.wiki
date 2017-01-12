# Dispute Resolution

# Purpose

To resolve disputes. This is an OO design and hence other parts of the system and not a concern to this module. This module only decides a dispute.

# Input

1. Claiming User Identity
2. Defending User Identity
3. Type of Claim
4. Claim Amount
5. Claimed Action
6. Jurisdiction of Claimant
7. Jurisdiction of Defendant
8. Authority

# Output

1. Decision


# Processing

The module will handle different types of disputes, examples:

1. Claims spam exists
2. Claims for breach of contract
3. Claims of regulatory breaches (eg sale of illegal goods)

# Spam

Disputes for spam consist of a claimant making a claim against a content creator for adding spam to the system. 

# Breach of Contract

This can be goods not delivered, faulty goods, goods not described correctly and other factors.

# Regulatory Breaches

This can be goods for sale which are nor permitted, eg beer in Iran.

# Dispute Handling Process

## Breach of Contract

For contract breaches usually the two parties will chose a resolution process at the time of the contract is formed. This can be:

1. Panel
2. Professional Arbitrator 
3. Judicial System (Online Dispute Resolution)

The dispute module will pass the details to a a new module which will make the decision, eg a panel handling module or a court. The decision is returned and then passed back to the sending module.

## Spam

Spam will be decided by a Panel of the community. Community members will chose to sit on panels. The panel will be a third party module. 

## Regulatory Breaches

This is decided by a panel and the decision passed back to the dispute module.

# Recording Decision

The decision is recorded on the decision ledger. The reputation module is notified.


