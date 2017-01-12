# Insurance

# Purpose

Losses experienced by users may be covered by insurance.

# Input

1. Claiming identity
2. Insurance identity
3. Claim

# output

1. Notification of payment

# Processing

The decision module makes the decision and if that requires an insurance payment, the insurance module is called. 

This module will not decide the matter. The module processes a payment by confirming the insurance company details and then making the payment via the payment module. 
