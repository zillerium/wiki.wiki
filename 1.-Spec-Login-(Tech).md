Module 1 - Log in/Signup

Author: Anton

There are many options:
Not using any authentication
Using ETH address as an authentication only
Using custom authentication (token in DB)
Invites-only
Using OAuth (Twitter/Facebook login)
Using keybase.io authentication
Using custom authentication + keybase.io verification

Description
Zillerium MVP v.1 uses custom authentication + keybase.io verification. 
Browser should have cookies enabled. JWT access token is stored in browser’s localstorage, but better to require users to enable cookies (for tracking).

Users
Authentication is for: 
Petr (ordinary user)
Admin (admin user)
Travis Perkins (large company/our partner)


UseCases

As a Petr/Admin/Travis Perkins i would like to sign up to Zillerium system in order to log into it and operate it.
As a Petr/Admin/Travis Perkins i would like to restore my password if i forgot it in order to continue working with Zillerium.
As a Petr/Admin/Travis Perkins i would like to access/read basic public information on the Zillerium web site without explicit sign up/log in.
As a Petr/Admin/Travis Perkins i would like to sign out of Zillerium in order to log in as another user or just to end my session with Zillerium.
As a Petr/Admin/Travis Perkins i would like to edit my login information in order to keep it updated.
As a Petr i would like to set my keybase.io information in order to verify my account to start working with Zillerium.
As a Petr i would like to update my keybase.io information if it is changed in order to provide latest and current information. 


As an Admin i would like to log into Zillerium in order to have access to special admin panel.
As an Admin i would like to change other users password and information in order to control it.
As an Admin i would like to remove other users accounts from Zillerium to deny access.


As a Travis Perkins i would like to get invitation to Zillerium system in order to try and use it.

Data
Basic User fields in DB: 
{
	login, 
	passwordHash, 
userName,
locationCountry,
	locationCity,
	email,
telNumber,
	monetaryRange,
	userType,
	keybaseUserName, 
	dateOfRegistration, 
	dateOfLastUpdate
 } 

Screens
Sign up screen: controls + Google Captcha protection 
Log in screen: input data fields with Google Captcha protection
Restore password screen: controls + Google Captcha protection
User Account screen: user can edit data
