# Next Targets

**Last update:** 19/12/2026

So, I should be writing my engineering thesis paper, yet, for some reason, the project I've had in mind for the past month has been so much more interesting and challenging that I simply couldn't fully commit myself to one thing. Instead, I had to split my attention.

---

# Next Project

My next project already involves languages such as Java, TypeScript, and (strangely enough) PostgreSQL. Yes, it definitely involves servers and databases. And speaking of databases, it also makes use of S3 buckets. I treat them as blob storage, but also as a way to synchronize blobs between servers.

Aside from these general aspects, here are a few details that caught my interest:

## User Authentication

Well, I wanted my next project to be simple and trustless. That's why I don't want users to have to remember any secrets, such as passwords or email addresses. Instead, I use a combination of a trusted account issuer and HMAC-based authentication, so my servers don't have to deal with the underlying account database logic.

## Payment Processors

Since users are somehow recorded in my database and have very few incentives (or simply no way) to perform Sybil attacks, I can associate them with a potential payment thread. Its role is to keep track of their previous payment threads. Whenever a new one is created, the old one must be revoked and replaced with the new one (atomically, of course).

Stripe is the payment processor I've chosen, and I think I've successfully implemented both the payment integration and its webhook handler (yes, webhooks are being used). However, the payment thread property I'm talking about is just a string, and I'm not limiting myself to using Stripe as the only payment method.

## Servers and Trust Between Them

Well, this is simply a matter of connecting things. For example, I couldn't connect my PostgreSQL database to a remote server because those connections aren't secured by default (unlike S3 connections).

I could have considered creating another HTTP API to interact with the remote database, but instead, I decided to create a tunnel to the PostgreSQL port.

The thing is, this tunnel couldn't be a simple SSH tunnel because... let's just say that my current hosting provider ([MyDevil](https://www.mydevil.net/)) doesn't exactly make things easy. Or, you know what, perhaps it actually could. I'm no SSH expert, but one thing is certain: I can't create additional sub-users with restricted permissions, and I don't want to enter my account password anywhere.

So, I decided to use my good old [wstunnel](https://github.com/Dataram57/wstunnel) (specifically, `server_-_single.js`) to create a relay server that exposes only a specific TCP port. Yes, that's the PostgreSQL `5432` port.

Perhaps I should use a better and more secure alternative, but given my current hosting environment, I don't think I'd be able to achieve better results with anything other than a clean Node.js script.

Other than that, there's Nginx and Certbot for convenient HTTPS support, although I haven't tested that part yet.

> ***PS: I plan to buy a VPS at OVH cloud.***

## Java...

Well... come on. Anyone who can map out my actions and connect the dots should be able to guess what this new project is about.

---

# Anything else???

Yes, my engineering thesis...

Cya, and happy 2027!

> ***PS: It's SPHINCS btw....... god, it does become boring at some point.***