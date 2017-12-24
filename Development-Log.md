_This is a rough draft_

The architecture for refract consists of three components:

* The Web Frontend
* The API Server
* The Collection Application (slack)

The communication between the first two is trivial; they use http API to communicate, and there's no need for auth (for now). The communication between the last two is where the big problem lies; how do the two communicate? How does will auth work?

For starters, I could use an RSA keypair to send in a secret keyword, which could be verified by the API server. This will probably go in as an auth method. However, I'd rather that there be some sort of negotiation, and auto updates to keys, in interest of security.
