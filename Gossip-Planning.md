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
  * [Things that are somewhat decided & technicalities](#things-that-are-somewhat-decided---technicalities)
    + [Requesting Gossip Peers](#requesting-gossip-peers)
    + [Replying with Gossip Peers](#replying-with-gossip-peers)
    + [Receiving and handling the gossip peer response set](#receiving-and-handling-the-gossip-peer-response-set)
    + [Node Configuration and Topology Changes](#node-configuration-and-topology-changes)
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

In essence there are 3 phases to Gossip:

1. Requesting gossip peers
2. Replying with gossip peers
3. Receiving and handling the gossip peer response set

## Discussion

Having a separate GitHub issue for each question, where people can discuss it and further refine the plan in a transparent, open-source manner seems the best approach. This Wiki page should get updated accordingly with a concise summary of what's been discussed/decided in each issue. With this being said here are in somewhat chronological order the issues the networking team needs to figure out in order to implement Gossip:

- [Set out the arguments that support the thesis that the appropriate preconditions are understood and in place so that Gossip can work](https://github.com/input-output-hk/ouroboros-network/issues/3956)
- [Who do we make gossip request to](https://github.com/input-output-hk/ouroboros-network/issues/3957)
- [How is the reply to a request calculated](https://github.com/input-output-hk/ouroboros-network/issues/3958)
- [Node handling of gossiped information](https://github.com/input-output-hk/ouroboros-network/issues/3959)

## Things that are somewhat decided & technicalities

For now Gossip is being idealized as a Request-Response type of protocol, that will aid the node obtaining more known peers (cold in particular).

### Requesting Gossip Peers

This is the first phase of the gossip protocol. The Peer Selection Governor should be the component to decide when a node should perform Gossip. The legacy gossip mechanism present in the Peer Selection Governor will consider the target number of Known Peers and some rate limit of gossip requests variable to decide when to perform gossip. We can re-use this but there might be other conditions, such as:

- Is Gossip enabled?
- Are we in Bulk-Sync?

After deciding when to perform gossip, the next step is to decide which peers to pick to gossip with, since the Peer Selection Governor already has a mechanism to decide how many to pick (legacy system depends on `policyMaxInProgressGossipReqs` and `policyPickKnownPeersForGossip` variables). We need to know which peers are available to perform gossip requests to, by either getting that information from handshake or from configuration files. This implies changes in the [Handshake and Node Configuration and Topology files](#node-configuration-and-topology-changes).

According to each peer's gossip willingness information, we decide which peers are available to perform gossip with. Only established peers should be picked to gossip to (i.e. start a request-response protocol), as the valency of this set of peers is sufficiently high (if, in future, we decide that we do need to gossip with cold peers, we can make peers 'warm' anyway).

Having this sorted, all it's left is to pick a random set of peers from the established to-gossip set and a Gossip request shall be initialized to all peers that were picked. Note that the current legacy gossip mechanism will use the target number of Known Peers to decide when to perform gossip; ideally will ask for enough to make the node meet this target, so we ought to divide the number of peers that are being requested by the number of to-gossip peers sampled.

Note that the protocol should setup a global maximum number of peers to be requested on the client side, so we can protect ourselves from adversarial nodes trying to OOM nodes by replying them with GB worth of peers. Probably this limit should depend on the target value.

### Replying with Gossip Peers

On the replying side of the Gossip protocol we only have to decide which peers to send to the requesting side. The request comes with an upper-limit about the maximum number of peers the node is asking for. We do not need to know if we already replied to this peer recently since gossip requests should have a decent retry delay for each peer.

The only important constraint is that the gossip-about set should not include known-to-be-ledger peers and peers that have expressed their unwillingness to participate in Gossip, either via configuration file, or via handshake. This implies the node to keep track of which peers are ledger ones and also requires that root peers are correctly setup with private gossip-willingness flags in order to avoid risking exposing vulnerable information about their ledger peers. The gossip-about set should be picked at random. 

Having a TTL both for to-gossip peers and gossip-result peers could be a good idea; to-gossip TTL would serve the purpose to attempt to refresh information about a peer's willingness to participate in gossip and gossip-result peers TTL would serve to either garbage-collect old gossip peers or retry verifying them. However, since we already churn 20% of each targets every hour, this churning mechanism might be sufficient.

Note that there will also be an upper bound for how large a response can be, so the server must not send more data than that. So even if the client request 100000 addresses it will only receive lets say 50 (if only that many addresses will fit into the limit).

### Receiving and handling the gossip peer response set

The last phase of the gossip protocol is when a node finally receives gossip peers from some upstream one. There's few things to do at this stage. After receiving the result set it was considered to perform some form of peer validation, e.g. check if they are contactable - the point of this test is to avoid propagating bad addresses via gossip - however, if we only gossip from our established set, there is no problem because we have already confirmed that these addresses work. So adding the result set to our Known Peers set should be enough.

### Node Configuration and Topology Changes

As mentioned in [this section](#requesting-gossip-peers) a node is going to need a new set of flags both in its configuration file and its topology file. These flags will illustrate a node's willingness to participate in Gossip.

The 2 edge cases of a node type are: Block Producer and Wallet - the normal case being a Relay node, these are each node type view on gossip:

- Relay nodes should have no problem participating gossip and its address being forwarded to other nodes;
- Block Producers should not be known (that's why they should always be behind relays), so they can't participate in gossip;
- Wallet addresses are not very useful for Relays but it is useful for Wallets to participate on the network and know more addresses, hence they should participate on gossip but their address should be private.

With these use cases in mind a new flag in the node configuration file should be added, allowing the user to specify the following options:

- NoGossip - Gossip is disabled globally
- GossipPublic - Gossip is enabled and my address is public (i.e. other nodes will forward its address)
- GossipPrivate - Gossip is enabled but my address is private (i.e. other nodes won't forward its address)

There's also the use case where when a node specifies its topology file it does want to participate in Gossip but doesn't want to gossip about a particular configured peer. For this purpose there's already the `advertise` flag that can indicate whether this address should be gossiped about or not.

## Notes

- Network Design PDF should be updated (page 26), it mentions our design is to augment
  random gossip with two layers of control loop to address eclipse attacks and too many long
  hops;
  - Describes random gossip as after bootstrapping phase, randomly selecting peers from
  the root set to contact to request more known peers. It is governed by a target number
  of cold peers.
