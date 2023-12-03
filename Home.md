# d-sensum (informal) protocol specification

Historically **sensum** was a project that explored the idea of anonymous users that communicate between themselves in a single thread or channel. Where they could only write messages (aka sensations) if an oracle choose them. And where those sensations were always broadcasted as push notifications to all the users that were part of the application (in other words, to all users that had the mobile app installed).
 
In order to achieved that, previous implementation required a middleman (a 3rd party server) that handle the app flow by:

- Act as random oracle that allow users to send message from time to time.
- Store the messages sent and serve them in to frontend mobile application.
- Send push notifications about new messages or elections.
- Store a (non disclosured) mobile id required to support push notification.

## Mission
`d-sensum` is the open and decentralized version of `sensum`, that aims to allow broadcasting anonymous sensations through a decentralized network. This also means that no censorship should exist in terms of whom or what is been broadcasted.

### Key ideas

- Broadcast messages (aka sensations) through the network.
- Anonymous users (aka souls).
- Decentralized network.
- No censorship.
- Open source project, open for collaborations.
