# Spec Escrow

# Purpose 

To process escrow payments

# Input

1. Paying party
2. Receiving Party
3. Action
4. Amount
5. Payment details.

# Output

1. send payment via payment module
2. update escrow ledger

# processing

# Creation

The txn is entered into the escrow ledger when the action is created. The payment itself is sent to an escrow third party system.

# Release

The module sends a request to release when it has a decision to release. The escrow ledger is updated.