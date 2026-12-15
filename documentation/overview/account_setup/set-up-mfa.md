---
ospool:
  path: overview/account_setup/set-up-mfa
---

# Set up Multi-Factor Authentication (MFA) for OSPool Access Points

This guide is for users who want to log into OSPool Access Points **with 
SSH keys**, rather than web login. To see the difference between these two options
see our [login guide](../comanage-access).

> Right now, multi-factor authentication with SSH keys is only required on specific 
> OSPool Access Points. All users logging in with SSH keys will be required to enroll in 
> MFA by January 2027. 

## Context

Multi-factor authentication is an important standard for securing logins to shared 
systems. All OSPool users should be using MFA secured accounts to log in to Access 
Points. This is accomplished in two ways: 

* If using "web login" to log in to the Access Point, you are using an existing web 
identity, and its associated MFA to meet this requirement. 
* If using an SSH key to log in to the Access Point, you are required to add a MFA 
step. This guide describes how to set that up. 

## Prerequisites

1. Ability to log in to an OSPool Access Point. 
1. An authenticator app on your smartphone, such as Duo, Google Authenticator, or Authy. 

If you don't have a smartphone or the ability to use an authenticator app, please 
contact us at [support@osg-htc.org](support@osg-htc.org). 

## Setup Steps

1. Log into the Access Point *without* your SSH key (bypasses need for additional MFA). 
Replace the `USERNAME` and `ACCESSPOINT` in the command with your own username and access point. 
	```
	$ ssh -o PubkeyAuthentication=no -o \
	ControlMaster=no -o ControlPath=none \
	USERNAME@ACCESSPOINT
	```

1. Run this command to generate a MFA registration QR code. 
	```
	$ <COMMAND>
	```

1. You have two options for viewing the code: 
	1. At the end of the command output, there is a link you can click to open it in a browser. 
	1. Alternatively, the QR code will print in the terminal. It is usually very large, so 
	you may need to adjust your terminal's font size to view the whole thing in one screen. 
	
1. Open the authenticator app on your phone and scan the QR code. 

<!-- add screenshots of different apps + what to click --> 

1. Wait N minutes before trying to log in again with your SSH key. 

## Get Help

For questions regarding setting up MFA, contact us at [support@osg-htc.org](mailto:support@osg-htc.org).
