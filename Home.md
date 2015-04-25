The aim of this project is to develope an application to automate the creation of a secure communication system for a group using Tails Live Distribution.

## USE CASE:

* A  group needs to create a secure communication system.
* The mail/xmpp accounts they're a going to use are not not intended to be reused in other aspects of their life.
* They are going to meet in person at least once.
* Users have some knowledge about what encryption, signing, gpg keys are but may not have configured related services and tools before.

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
* A rogue member ot the group which is the owner of the computer or supplies the Tails Live-USB which are going to be used.
* User breaking of identity isolation.

## Goals and Non Goals
### Goals
1. Keep all features currently available in Tails Distribution regarding security and anonymity
2. Autoconfig syncrhonous comunications between two members: XMPP + OTR using Pidgin
3. Autoconfig syncrhonous communication between 2 or more members: mail + GPG using Icedove + Enigmail

### Non goals
3. Syncrhonous group communication: Group OTR (not available by now). It could be implemented by IRC + Trusted provider but for the moment we don't want to trust trusted providers.
4. Synchronous document edition: 
5. Asyncrhornous document edition:




