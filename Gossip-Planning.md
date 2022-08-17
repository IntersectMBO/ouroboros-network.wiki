_**DISCLAIMER: This document is a work in progress, discussion on the document takes place in the issue [#3940](https://github.com/input-output-hk/ouroboros-network/issues/3940)**_

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
  * [Context](#context)
  * [Current Situation](#current-situation)
  * [Goal and Caveats](#goal-and-caveats)
- [Plan](#plan)
  * [Things to consider](#things-to-consider)
  * [Discussion](#discussion)
  * [Things that are somewhat decided](#things-that-are-somewhat-decided)
  * [Technicalities](#technicalities)
  * [Notes](#notes)

# Introduction

Cardano nodes and the interactions between them are combined together within a networking
layer, which distributes information about transactions and block creation among all
active nodes. This is how the system carries out the Ouroboros protocol, specifically via
diffusing, validating, adding new blocks to the chain, and verifying transactions. A
distributed network of nodes must be resilient enough to cope with failures or capacity
restrictions while minimizing communication delays.  In the [Shelly network design](https://hydra.iohk.io/job/Cardano/ouroboros-network/native.network-docs.x8664-linux/latest/download/2), two separate sets of connections may be identified:

- Upstream nodes provide blocks minted elsewhere in the network; Downstream nodes receive
- blocks that are relayed from upstream nodes and those that are minted locally.

One reason for this distinction is the need to validate received blocks before forwarding
them, which is a resource-intensive operation. The other reason is the large asymmetry
between the number of block-producing and block-consuming nodes in the system.

The overlay network is established iteratively by some node A requesting to become a
downstream node for some other node B. This raises the question of how node A knows the
address of node B in order to initiate the connection. There are three possible ways:

1. By manual configuration (local, public roots);
2. By extracting relay addresses recorded on the blockchain (ledger peers);
3. By obtaining addresses from other nodes at runtime (gossip).

These three approaches are already in use, but because the design of gossip was focused on
achieving the desired number of gossip peers, it was ultimately simplified on the
justification that the node would already receive a good representation of gossip peers
from, say, asking ledger peers. As a result, gossip is now only utilized as a placeholder
and is not used. Given this, this document aims to outline a strategy for improving and
refining gossip in a way that enables lowering the stress on SPOs and allowing non-ledger
nodes to participate in the network, further enhancing its capacity and scalability.

## Context

Nodes in the Byron federated system were connected by a static configuration provided in a
topology file. Since Shelley was introduced, the system has been operating in a hybrid
state. In other words, SPO nodes can communicate with both federated relay nodes and
SPO-run relay nodes. Although this connectivity is not automated, it allows for the
exchange of block and transaction information without the need of federated nodes.

If only major stakeholder nodes (whose numbers are limited by economic incentives) can be
upstream peers, the network's scalability is limited. There is still a limit to how many
downstream peers any relay can handle, even though serving blocks to downstream peers is
less expensive than confirming blocks obtained from upstream peers. We can boost network
capacity and lighten the pressure on the SPOs by permitting automated connections between
SPO relays and allowing non-stake-holding nodes to take part in block forwarding.

Gossip will help improve information flow between nodes, lowering (and eventually
eliminating) the network's dependency on the federated nodes and allowing the Cardano
network to become completely decentralized.

## Current Situation

Currently, the high-level architecture of P2P is made up of four major components: the
Connection Manager, the Peer Selection Governor, the Inbound Governor, and the Server.
These components collaborate to control each node's outbound and inbound connections,
ensuring optimal network and safety properties, resource utilization, and efficiency.

The Peer Selection Governor (P2P Governor), which is also connected with the Connection
Manager, handles the automatic establishment of connections between peers, as well as
monitoring and running mini-protocols as needed. It is in charge of peer connection
management; it determines which peers are useful for connecting and which should be
promoted or demoted. The primary goal of the P2P governor is to ensure the target number
of cold, warm, and hot peers, building and maintaining a connectivity map of the entire
network.

Cold peers are known but have no established connection; Warm peers have a bearer
connection but are solely used for network measurements and not for any application level
consensus protocol; and Hot peers are actively used for application level consensus
protocols. These sets of peers also satisfy some other implicit purposes, such as warm
peers serving as a churn set for hot peers, allowing potentially better warm peers to take
over from existing hot ones, or maintaining a diversity in hop distances to aid recovery
from network events that may disrupt normal network operation. Sources for these Cold,
Warm and Hot peer sets come from promoting/demoting the so called Root Peers, which can be
separated into 2: Local Peers and Public Peers. Public Peers consist of both manually
configured addresses and/or ledger peers. Promoting/Demoting Root Peers establishes the
Known, Established and Active peer sets. More details in the image below:

![Peer Discovery on Cardano](https://docs.cardano.org/static/aca7c9d1550e032484f4e65cd9c433f8/0f98f/peer-discovery.jpg)

All these sets ought to have targets and/or policies that the P2P Governor needs to try to
ensure. Targets and policies serve multiple purposes such as resource management and
making sure the node can make progress towards an optimum configuration as well as
safeguard the node against adversarial behavior.

As mentioned in the first section, currently, there are two ways a node can learn about
other peers. When a node starts, it will look into its topology file for what it is called
_root peers_, i.e. either public peers, coming from honest sources like IOHK relays or
local peers, coming from private ip/domain addresses that one might happen to know about.
The node will use only these manually configured source of peers unless it is also
specified it should get peers from the ledger as well. Then the P2P Governor will try to
make progress to reach the targets for each given set, which means it will try to fetch
more Known peers or promote a given Cold peer to Warm, if it can't it will try again after
some delay. There also exists a rate limiter on the Server side that limits the number of
inbound connections a node can receive, this hard limit allow us to control the number of
file descriptors being used, hence bounding the resource usage on the inbound side
protecting from denial of service attacks.

More details can be found in the [Shelley Network
Design](https://hydra.iohk.io/build/16953244/download/2/network-spec.pdf) document,
however more relevant details will be added in this section as needed.

## Goal and Caveats

The ultimate goal is to create a Gossip protocol that nodes can use to learn about more
peers in the network. These peers, ideally should not be ledger peers, since we want the
network to benefit from this. This protocol should also not attempt to tackle the more
general gossip problem that one might be familiar with in distributed systems literature
because we it will not need to broadcast crucial information or make any specific
resilience or consistency arguments. It would be more accurate to refer to it as a
_Topology Finder_ protocol because its goal is to share or receive the address of any
downstream peer that declares its willingness to relay blocks, enabling other nodes to
learn about any further nodes in the network topology that may not have been manually
configured (or ledger registered) nodes. Saying this, gossip won't really about
disseminating information in a broadcast fashion, but more in a point-to-point manner,
picking carefully which set of peers to gossip from/to.

One disadvantage of gossip is that it is relatively easy for an attacker to eclipse a node
by feeding it addresses of only other nodes in the attacker’s clique. Creating a Gossip
protocol that prevents this is a currently unsolved problem, and in any case would seem to
require participating nodes to have unforgeable identities, which Cardano lacks. The plan
regarding Eclipse Evasion is going to be detailed in a different document.

# Plan

## Things to consider

- How to Gossip?
  - Design MiniProtocol state machine
  - Design MiniProtocol implementation
  - More ?

- [Who do we make gossip request to](https://github.com/input-output-hk/ouroboros-network/issues/3957)
  - Is Gossiping only with upstream peers sufficient?
  - Should we gossip with Cold peers?
  - Should we gossip what Established peers?
  - More ?

- [How is the reply to a request calculated](https://github.com/input-output-hk/ouroboros-network/issues/3958)
  - How to identity peers to gossip about?
    - Should we verify they are/were contactable/online?
    - Should we know about the peer's server hard limit?
  - Should they be picked at random?
  - Should we let others know about adversarial nodes too?
  - More ?

- [Node handling of gossiped information](https://github.com/input-output-hk/ouroboros-network/issues/3959)
  - Should we have targets for Gossip Peers
  - In what context does it make sense to gossip (i.e. while bootstrapping, syncing, caught up, all the time)?
  - Should any type of node not Gossip (BP, Relay, Wallet, etc..)?
  - Should we churn gossip peers?
  - Should we have a target for hot Gossip peers?
  - More ?

## Discussion

Having a separate GitHub issue for each question, where people can discuss it and further refine the plan in a transparent, open-source manner seems the best approach. This Wiki page should get updated accordingly with a concise summary of what's been discussed/decided in each issue. With this being said here are in somewhat chronological order the issues the networking team needs to figure out in order to implement Gossip:

- [Set out the arguments that support the thesis that the appropriate preconditions are understood and in place so that Gossip can work](https://github.com/input-output-hk/ouroboros-network/issues/3956)
- [Who do we make gossip request to](https://github.com/input-output-hk/ouroboros-network/issues/3957)
- [How is the reply to a request calculated](https://github.com/input-output-hk/ouroboros-network/issues/3958)
- [Node handling of gossiped information](https://github.com/input-output-hk/ouroboros-network/issues/3959)

## Things that are somewhat decided

- How to Gossip
  - Have a Gossip MiniProtocol state machine
  - Have a Gossip MiniProtocol implementation

- [Who do we make gossip request to](https://github.com/input-output-hk/ouroboros-network/issues/3957)
  - The gossiping process will have to start from the peers to which we are (initially)
    connected - that will be either the bootstrap peers (which can be seen as a
    pre-loading of the ledger peer cache) or the off-chain ledger peers themselves
  - Ledger peers with more stake, will know more gossip peers, the choice of which
    established ledger peers to gossip with should be random, this will preserve the stake
    distribution. We ought to also gossip with non-ledger peers.
  - It might be worth to split this topic into a separate issue "Outline of Gossip
    Bootstrap"

- [How is the reply to a request calculated](https://github.com/input-output-hk/ouroboros-network/issues/3958)
  - They can be picked at random
  - There's no way one can really know for sure if a node is adversarial. The
    only information one might have are recent failures with the given node, but
    that does automatically makes on adversarial.
  - Only gossip about peers that let us know they want to relay blocks
    - Should this handshake information be voluntary?
  - Try to only gossip about non-ledger peers
    - How to know a local/public configured peer is a ledger one? Does it matter?
      - Is the tradeoff of querying the peer in the ledger worth it?
  - It does not really make sense to know the peer's server hard limit: there's
    no way to verify this information and an adversarial entity could use this
    information.

- [Node handling of gossiped information](https://github.com/input-output-hk/ouroboros-network/issues/3959)
  - Have a target for Gossip Peers (does not need to be explicit: we already have ledger
    peer target)
  - Probably in bulk sync we won't be wanting to perform gossiping
  - Have a way to turn Gossip on/off
  - Have a way to churn gossip peers (
  - Gossip should be turned off for BPs. There is no reason to gossip about a peer which
    runs in the InitiatorOnlyDiffusionMode. However, this option should be controlled by a
    Daedalus user.
  - Should we have a target for hot Gossip peers?
  - We might want to make the outbound-governor more aggressive on replacing ledger peers
    with non-ledger peers if they are available (and the ledger peer target is met)

## Technicalities

- How to Gossip
  - Implement the Gossip MiniProtocol using typed-protocols

- [Who do we make gossip request to](https://github.com/input-output-hk/ouroboros-network/issues/3957)
  - We should decouple policy from the mechanism. The policy would decide from the available peers
    which ones we should choose for gossip. The policy should know which peers are
    ledger peers: this would allow us to have a policy in which at least 20%
    to-gossip peers are ledger peers or at least 1 to-gossip peer is a ledger peer, etc.

- [How is the reply to a request calculated](https://github.com/input-output-hk/ouroboros-network/issues/3958)
  - Sample from a uniform distribution or according to some other metric
    - Could a metric be server hard limit of the peer?
  - Extend handshake so we can have information about which peers want to relay blocks
    - Possibly do that in a different thread and push the peers to a queue, and have a
      validator which pulls them on the other side, runs the handshake (with a reasonable
      timeout), and makes it available to the outbound-governor. We could also consider
      validating peers in bulk (5 at a time) - but one should think if this is necessary.
  - Have distinct ledger peers set so we can distinguish them; non-ledger peers will be
  all non-members of it
    - Maybe perform one query to ledger so we can put all local/public configured peers
    into the ledger peer set

- [Node handling of gossiped information](https://github.com/input-output-hk/ouroboros-network/issues/3959)
  - Add a new target for Gossip Peers in the P2P Governor
    - Implement its logic
  - Add a new topology configuration option to enable/disable gossip as a feature
    - It can be enabled/disabled on the file by reloading the configuration
  - Add documentation explicitly saying Gossip should be disabled for BPs

## Notes

- Network Design PDF should be updated (page 26), it mentions our design is to augment
  random gossip with two layers of control loop to address eclipse attacks and too many long
  hops;
  - Describes random gossip as after bootstrapping phase, randomly selecting peers from
  the root set to contact to request more known peers. It is governed by a target number
  of cold peers.
