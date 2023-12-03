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

### Protocol Glossary

- Sensation: A text message that is stored in a given smart contract (aka channel).
- Channel: Smart contract deployed by an Oracle that stored multiple sensations in a given network.
- Network: A Blockchain instance in self.
- Conjurer: Devops user that deployed channel contracts, or other kind of protocol related smart contracts.
- Soul: User that publish or request to transmit sensations.
- Ghost: User that reads sensations via a web client (a Graveyard), telegram group, a push notification, etc.
- Sanctuary: UI that souls use to interact with the protocol
- Avatar: The Oracle’s mood tiny picture a Soul could choose as “reincarnation” to express their sensation.
- Messenger node: Server that aims to request mana to a given faucet and carry souls request to a given network channel.
- Herald node: Server in charge of notify/display sensations to ghosts that request to be notified about them.
- Graveyard: UI that ghosts use to feel sensations.
- Faucet: Blockchain faucet, provided by a 3rd party service. 

### High level architecture

![sensum-protocol-architecture drawio](https://github.com/emeks-studio/sensum/assets/7025445/905106b8-f99d-4b0b-bdc2-211654e91052)


