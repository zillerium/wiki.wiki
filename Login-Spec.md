# Login Spec

# Purpose 

To allow a user to login into the Zillerium system and for the user (buyer/seller) to have their details follow them around as they use the system.

# Scope

This is a design level document. There is not any requirement to enter details of programming methods but the key products should be stated. eg Hyperledger, Ethereum, Solidity, C++ (or whatever). 

# Types of Users

We have several types:

1. Small Cash users
2. Large cash users.
3. Users using cards or banking options (eg bank transfers)

# Data Required

## Small Cash Users

These users have to enter the following:

1. Pseudonym; 
2. real name; 
3. location 

They have limits on usage. This is determined by a allowance file. This is not in this spec. It will be an input into the login module. 

## Large cash Users

They need to enter full details (listed below).

## Banking users (eg Visa)

Full details are needed.


# Full Data List

1. User pseudonym name.
2. User real name.
3. User location (eg new york)
4. User type (buyer, seller, professional)
5. User monetary range (small, medium, large)
6. User contact details (email, txt number, phone, address).

We do not need screen details in the design level document. We only need to state that the user enters the details.

# User Verification

## Small Cash

None.

## Large Cash

Email or txt message.

## Banking (eg VISA)

Uport verification is needed. 

# User Access 

1. App (android or IOS)
2. Non-blockchain Web browser (mobile or desktop)
3. Blockchain enabled browser

# Tracking the User

After Login a means of user tracking is needed for example a cookie. This has to be determined by the designer stating the options and benefits and reaching a decision.


# Scope of Design

The design level document from this spec needs to state the key journey taken by the user.

# User Experience

The user will be directed to a login screen if not logged into the system when the user wants to perform a financial transactions. He can read reviews etc without login but any purchase, data load, etc requires a login. 

The scope of allowed functions which require a login is not within this spec. 

## User Journey

1. User can use non-login functions without any login.
2. User can use some other functions only with a login.

The user when logging into the system will see a screen that had data input fields which have some verification on the screen (eg stopping hacking systems used to crack systems). These details are not within the scope of this spec. But the design needs to allow for screen based checking of the user data. 

Also the login screen will have anti-spam measures again that is not within the scope of this document and not needed for the design but the design needs to allow for a anti spam system to work within it.

## How the User sees the system

1. User Logs into the system when required.
2. User sees various options and on the screen has his login displayed. How this is displayed is outside this spec. But the system needs the ability to access the login details in all screens.
3. User completes txns and the system checks the login details. This is not within the spec design for this spec but the system needs to be able to verify the login and hence the login design should allow this to happen (ie how login data is stored and how is is protected).
4. User buys/sells/post etc and gets messages accordingly. The messaging system is not within this spec. But the system needs to be able to confirm identity for messaging, hence the id needs to be portable and also incorruptible. 
5. User can log out - ie destroy login presence.

# Output for User

User after login gets a cookie or something like that to confirm his identity. It should work too when cookies are not available due to security on the user system.

# Scope of the design

This is a modular design. Hence the design **only** addresses the following - 

1. User Login
2. Ability to track the user

This design does not require:

1. Screen layouts
2. details of programming languages
3. details of specific technology used in interfaces, eg .NET/MVC
4. Details of other parts of the system.

This design should address an OO approach. So the rest of the system is not a concern of the login part. The login system has the **following business level requirement**:

1. Confirm identity.
2. Create a record which may be used to track the user.
 

# Example of what might work

This is just an example and not a suggested design.

User will see a screen which asks for the details. After entering the details we create a cookie. The details are stored in IPFS. We have a hash for his record. We stored this hash on an identity blockchain and send the user a private wallet to access this blockchain. This blockchain is on Ethereum. We access this blockchain from anywhere in the system.

We track the user by a cookie.

This is only an example. 
# Out of Scope

The actual design could be very different. But we **do not need **something like this:

User accesses a screen written under node.js using an Ubuntu operating system - screen below. He enters his name which is verified using Javascript and the modules listed below. We create a cookie using the following methods and then store the data under the following formats into Ethereum.

This is an example of a program level spec.








