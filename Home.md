The aim of this project is to develope an application to automate the creation of a secure communication system for a group based in Tails distribution.

## USE CASE:

A  group of users needs to create a secure communication system.
The accounts they're a going to use are not not intended to be reused in other aspects of their life.
They are going to meet in person at least once.
Users have some knowledge about what encryption, signing, gpg keys but may not have configured related services and tools before.
5. Installation and group configuration must be easy to be achieved by standard users without getting in risk.
6. They are going to meet in person at least once.

## THREAT MODEL:
### What we want to protect
* Identity of members.
* Location of members.
* Content of communications.

### From who and what
* Local observer of network
* Forensic analysis of computer
* Recovery of data located on usb.
* Errors in configure properly email/jabber client.
* E-mail / XMPP providers.

### From who and what not
* Global observer of network
* Legal or violent coertion.

## GOALS
### Prioritary:
1. Syncrhonous comunications between two members: XMPP + OTR
2. Asyncrhonous communication between 2 or more members: mail + GPG.

### Desired: 
3. Syncrhonous group communication: IRC + Trusted provider (!) / Group OTR (not available by now)
4. Synchronous document edition: 
5. Asyncrhornous document edition:

# GOALS AND NON-GOALS



