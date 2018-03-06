### Feel free to post your question as an [issue](https://github.com/2WAY/Design/issues).


> **Q1:** What is 2WAY?

2WAY is a design for a peer-to-peer identity & reputation system allowing users to issue their own identity, make their reputation portable to other platforms, and allows users to selectively share private data with their trusted connections.

> **Q2:** What is an "identity" in 2WAY?

To understand what an identity looks like in 2WAY we first need to explain what an "attribute" is. An attribute can be any kind of key-value pair. For example: type="name" and value="John Doe". Or, type="URL" and value="https://twitter.com/johndoe". A contact list requires several attributes, which can then be grouped. For example, the name "John Doe" could now be set as the identity's primary identifier, which displays the contact as "John Doe". The attribute that points to his Twitter account becomes one of his contact details, once they're 'grouped' together as an identity. However, a single attribute by itself could be considered an 'identity' as well. So, an attribute is an identity, but an identity is not always an attribute, since it could be a group of 2 or more attributes.

> **Q3:** What is "reputation" in 2WAY?

Reputation, or a "rating", in 2WAY is defined as a comment with a score on a rating scale. The rating scale is 0-10 by default, but can be defined as desired. For example, a rating could look like:

* "Is a good barber" with a "9/10" score;
* "Is a bad driver" with a "2/10" score;
* "REPAID LOAN ON TIME" with a "10/10" score;
* etc.

> **Q4:** How does key-management work in 2WAY?

Explain key-management by the node; root, and by the user.

> **Q5:** What are the use cases for 2WAY?

Explain a few simple use cases.

> **Q6:** How does the networking work in 2WAY?

Explain the P2P networking.

> **Q7:** What do the signed messages do in 2WAY?

Explain how signed messages suffice in most cases among (to some degree) trusted parties.

> **Q8:** How does end-to-end encryption work in 2WAY?

Explain how pubkeys are linked to trusted identities and how all comms can therefore be encrypted end-to-end; specifically for the intended receiver.

Some other questions we might use for this FAQ:

* What do my connections say about this identity?
* What do the connections of my connections (2nd to ∞ degree) say about this identity?
* How can I manage multiple identities with a single login?
* How can I easily use public-key cryptography and one-way authentication?
* How do I send encrypted data to a friend of a friend’s friend (3rd degree connection) and ensure only the recipient is able to decrypt it, via the shortest (trusted) path possible?
* Some random person is saying things on the Internet. How do I verify their assertions?
* Have any connections signalled about any compromised accounts or devices?
* How do I retrieve my data if specific devices are unreachable, or don’t respond as expected?
* Did this encrypted message originate from a trusted connection, and from one of their trusted devices?
* Can any of my connections, or theirs, recommend  a specific product or service (movie/barber/driver/restaurant/webshop/festival/computer/etc.)?
* How can I transfer my established reputation on Uber to eBay, or AirBnB, so I don’t have to rebuild it from scratch?
* How do I circumnavigate censorship and protect my free speech?
* How do we (realistically) reduce the amount of sent and processed PII?
