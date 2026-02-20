Unfortunately Kameo may not be usable on wasm because its remote actor support depends on linkme which is incompatible (supposedly--the issue chain is a bit ambiguous, with the linkme issue closed, so could push on this):

https://github.com/tqwewe/kameo/issues/64

Some thoughts on what is required for a distributed architecture, to get version 1.0 working:

* Need to network both between nodes on an IP network and tunnel through WebSocket or WebTransport connections to reach the browser

* Need an addressing scheme that can contact a node on a user's web browser. [libp2p's circuit relay approach](https://libp2p.io/guides/circuit-relay/) seems to support this.  The circuit relay approach embeds a path in an address, so an address is not location-independent.  But, a "canonical address" that provides a path from the public internet to a node is probably enough, because a relay address can be calculated from it by any other node that has a path to the public internet.  Might have to support something different if there is no concept of "public internet" but that's a weird application scenario that we probably don't need to consider now.