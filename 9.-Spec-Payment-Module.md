# Payment Module

# Purpose

To handle all payments.

# Input

1. Payer
2. Payee
3. Amount
4. Payer currency
5. Payee currency
6. Received Date
7. Payment Date
8. Agreed exchange rate

# Output

1. parties notified about the payment

# Processing

The module will pass data to a third party service for the payment. When the processing is done, the payment ledger is updated and the parties are notified. 