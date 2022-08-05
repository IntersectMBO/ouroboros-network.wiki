_**DISCLAIMER: This document is a work in progress, discussion on the document takes place in the issue [#3940](https://github.com/input-output-hk/ouroboros-network/issues/3940)**_

# Introduction

Cardano nodes and the interactions between them are combined together within a networking layer, which distributes information about transactions and block creation among all active nodes. This is how the system carries out the Ouroboros protocol, specifically via diffusing, validating, adding new blocks to the chain, and verifying transactions. A distributed network of nodes must be resilient enough to cope with failures or capacity restrictions while minimizing communication delays.
In the [Shelley network design](https://hydra.iohk.io/job/Cardano/ouroboros-network/native.network-docs.x86 64-linux/latest/download/2), two separate sets of connections may be identified:

- Upstream nodes provide blocks minted elsewhere in the network;
- Downstream nodes receive blocks that are relayed from upstream nodes and those that are minted locally.

One reason for this distinction is the need to validate received blocks before forwarding them, which is a resource-intensive operation. The other reason is the large asymmetry between the number of block-producing and block-consuming nodes in the system.

The overlay network is established iteratively by some node A requesting to become a downstream node for some other node B. This raises the question of how node A knows the address of node B in order to initiate the connection. There are three possible ways:

1. By manual configuration (local, public roots);
2. By extracting relay addresses recorded on the blockchain (ledger peers);
3. By obtaining addresses from other nodes at runtime (gossip).

These three approaches are already in use, but because the design of gossip was focused on achieving the desired number of gossip peers, it was ultimately simplified on the justification that the node would already receive a good representation of gossip peers from, say, asking ledger peers. As a result, gossip is now only utilized as a placeholder and is not used. Given this, this document aims to outline a strategy for improving and refining gossip in a way that enables lowering the stress on SPOs and allowing non-ledger nodes to participate in the network, further enhancing its capacity and scalability.

## Context

Nodes in the Byron federated system were connected by a static configuration provided in a topology file. Since Shelley was introduced, the system has been operating in a hybrid state. In other words, SPO nodes can communicate with both federated relay nodes and SPO-run relay nodes. Although this connectivity is not automated, it allows for the exchange of block and transaction information without the need of federated nodes.

If only major stakeholder nodes (whose numbers are limited by economic incentives) can be upstream peers, the network's scalability is limited. There is still a limit to how many downstream peers any relay can handle, even though serving blocks to downstream peers is less expensive than confirming blocks obtained from upstream peers. We can boost network capacity and lighten the pressure on the SPOs by permitting automated connections between SPO relays and allowing non-stake-holding nodes to take part in block forwarding.

Gossip will help improve information flow between nodes, lowering (and eventually eliminating) the network's dependency on the federated nodes and allowing the Cardano network to become completely decentralized.

## Current Situation

Currently, the high-level architecture of P2P is made up of four major components: the _Connection Manager_, the _Peer Selection Governor_, the _Inbound Governor_, and the _Server_. These components collaborate to control each node's outbound and inbound connections, ensuring optimal network and safety properties, resource utilization, and efficiency.

The _Peer Selection Governor_ (P2P Governor), which is also connected with the _Connection Manager_, handles the automatic establishment of connections between peers, as well as monitoring and running mini-protocols as needed. It is in charge of peer connection management; it determines which peers are useful for connecting and which should be promoted or demoted. The primary goal of the _P2P governor_ is to ensure the target number of `Cold`, `Warm`, and `Hot` peers, building and maintaining a connectivity map of the entire network.

`Cold` peers are known but have no established connection; `Warm` peers have a bearer connection but are solely used for network measurements and not for any application level consensus protocol; and `Hot` peers are actively used for application level consensus protocols. These sets of peers also satisfy some other implicit purposes, such as `Warm` peers serving as a churn set for `Hot` peers, allowing potentially better `Warm` peers to take over from existing hot ones, or maintaining a diversity in hop distances to aid recovery from network events that may disrupt normal network operation. Sources for these `Cold`, `Warm` and `Hot` peer sets come from promoting/demoting the so called _Root Peers_, which can be separated into 2: _Local Peers_ and _Public Peers_. _Public Peers_ consist of both manually configured addresses and/or ledger peers. Promoting/Demoting _Root Peers_ establishes the `Known`, `Established` and `Active` peer sets. More details in the image below:

![Peer Discovery on Cardano](https://docs.cardano.org/static/aca7c9d1550e032484f4e65cd9c433f8/0f98f/peer-discovery.jpg)

All these sets ought to have targets and/or policies that the _P2P Governor_ needs to try to ensure. Targets and policies serve multiple purposes such as resource management and making sure the node can make progress towards an optimum configuration as well as safeguard the node against adversarial behavior.

As mentioned in the first section, currently, there are two ways a node can learn about other peers. When a node starts, it will look into its topology file for what it is called _Root Peers_, i.e. either _Public Peers_, coming from honest sources like IOHK relays or _Local Peers_, coming from private ip/domain addresses that one might happen to know about. The node will use only these manually configured source of peers unless it is also specified it should get peers from the ledger as well. Then the _P2P Governor_ will try to make progress to reach the targets for each given set, which means it will try to fetch more Known peers or promote a given `Cold` peer to `Warm`, if it can't it will try again after some delay. There also exists a rate limiter on the _Server_ side that limits the number of inbound connections a node can receive, this hard limit allow us to control the number of file descriptors being used, hence bounding the resource usage on the inbound side protecting from denial of service attacks.

More details can be found in the [Shelley Network Design](https://hydra.iohk.io/build/16953244/download/2/network-spec.pdf) document, however more relevant details will be added in this section as needed.

## Goal and Caveats

The ultimate goal is to create a Gossip protocol that nodes can use to learn about more peers in the network. These peers, ideally should not be ledger peers, since we want the network to benefit from this. This protocol should also not attempt to tackle the more general gossip problem that one might be familiar with in distributed systems literature because we it will not need to broadcast crucial information or make any specific resilience or consistency arguments. It would be more accurate to refer to it as a Topology Finder protocol because its goal is to share or receive the address of any downstream peer that declares its willingness to relay blocks, enabling other nodes to learn about any further nodes in the network topology that may not have been manually configured (or ledger registered) nodes. Saying this, gossip won't really about disseminating information in a broadcast fashion, but more in a point-to-point manner, picking carefully which set of peers to gossip from/to.

One disadvantage of gossip is that it is relatively easy for an attacker to eclipse a node by feeding it addresses of only other nodes in the attacker’s clique. Creating a Gossip protocol that prevents this is a currently unsolved problem, and in any case would seem to require participating nodes to have unforgeable identities, which Cardano lacks. The plan regarding Eclipse Evasion is going to be detailed in a different document.

# Plan

## Things to consider

- How to Gossip?
  - Design MiniProtocol state machine
  - Design MiniProtocol implementation

- How to select peers to gossip from?
  - Is Gossiping only with upstream peers sufficient?
  - Should we gossip with Cold peers?
  - Should we gossip what Established peers?

- How to identity peers to gossip about?
  - Should we verify they are/were contactable/online?
  - Should we know about the peer Server's hard limit?

- How to decide which peers to gossip about?
  - Should they be picked at random?
  - Should we let others know about adversarial nodes too?

- When to or not to gossip?
  - Should we have targets for Gossip Peers
  - In what context does it make sense to gossip (i.e. while bootstrapping, syncing, caught up, all the time)?
  - Should any type of node not Gossip (BP, Relay, Wallet, etc..)?
  - Should we churn gossip peers?

- Should we have a target for hot Gossip peers?

- More ?

## Things that are somewhat decided

- How to Gossip
  - Have a Gossip MiniProtocol state machine
  - Have a Gossip MiniProtocol implementation

- How to identity peers to gossip about?
  - Only gossip about peers that let us know they want to relay blocks
  - Only gossip about non-ledger peers
    - How to know a local/public configured peer is a ledger one? Does it matter?

- How to decide which peers to gossip about?
  - They can be picked at random

- When to or not to gossip?
  - Have a target for Gossip Peers
  - Have a way to turn Gossip on/off
  - Have a way to churn gossip peers
  - Gossip should be turned off for BPs

- More ?

## Technicalities

- How to Gossip
  - Implement the Gossip MiniProtocol using typed-protocols

- How to identity peers to gossip about?
  - Extend handshake so we can have information about which peers want to relay blocks
  - Have distinct ledger peers set so we can distinguish them; non-ledger peers will be
  all non-members of it
    - Maybe perform one query to ledger so we can put all local/public configured peers
    into the ledger peer set

- How to decide which peers to gossip about?
  - Sample from a uniform distribution or according to some other metric
    - Could a metric be server hard limit of the peer?

- When to or not to gossip?
  - Add a new target for Gossip Peers in the P2P Governor
    - Implement its logic

  - Add a new topology configuration option to enable/disable gossip as a feature
    - It can be enabled/disabled on the file by reloading the configuration
  - Add documentation explicitly saying Gossip should be disabled for BPs

- More ?

### Notes

- Network Design PDF should be updated (page 26), it mentions our design is to augment
  random gossip with two layers of control loop to address eclipse attacks and too many long
  hops;
  - Describes random gossip as after bootstrapping phase, randomly selecting peers from
  the root set to contact to request more known peers. It is governed by a target number
  of cold peers.
