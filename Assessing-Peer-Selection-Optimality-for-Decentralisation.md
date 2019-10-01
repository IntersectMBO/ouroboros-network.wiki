# Scope and Goal

Need an approach to measure the optimality of the peer selection algorithm. This is not just about _averages_ (though they are important) but also about distribution. 

Literature discusses path length - and that is our starting point that of the _Characteristic Path Length_ [Watts99], but there is a need to understand whether the _topography_ of the final connectivity represents a good enough solution to meet the _data diffusion liveness_ goals needed to ensure that data diffusion does not becomes a significant factor in the chain growth quality.

The goal is to create an assessment tool/regime that:
1. permits us to quantify the liveliness for blocks of a given size in network topographies taken from a realistic network topographies (topographies are topologies which include measures - on their edges - that capture causality/performance issues of interest).
2. can be used for investigating the peer selection algorithm as a standalone problem. With the aim of using the executable specification directly in the deployed system.
3. take data gathered as part of the deployment to both hone the underlying topographical data and to assess / home the effectiveness of the peer selection algorithm.

# Simulation method

The parameters of the system: 
 1. the set of all nodes under consideration along with their permitted connectivity (model firewall based deployments).
 2.  the one-way ∆Q of all pairs
 3. the ability to change (as a function of time) the topography
    - simulate major network events (eg cable failure)
    - simulate nodes failing
    - simulate effect of bearer level DDoS against a particular peers.
 4. the effect of network capacity (bandwidth) for given peers
 5. promotion / demotion algorithm (selection of warm / hot peers from the cold / warm sets)
 6. parameters of the gossip algorithm (e.g no of peers, random / non-random responses, etc)

The measures of interest:
 - [x] Time to store and forward blocks of different sizes between directly connected peers.
 - [ ] Time to distribute a maximum size block (2Mb) through a fully connected (every peer is a hot peer). This represents a practically unachievable best case (to give upper bounds).
 - [ ] Time to distribute various block sizes through randomly selected graphs - looking for any effective correlation between graph theoretic measures (e.g. characteristic path length) and data diffusion measures (CDF of time to diffuse). This gives an estimate of likely starting conditions for any optimisation algorithm.
 - [ ] Centrality/Isolation of a node - can a node determine (from purely local measures) that its "well connected" to other nodes (i.e highly unlikely to receive a block too late to build on it).

## Outline steps
 - [x] Basic PoC of approach - covering points 1, 2 and 4 in method above.
 - [ ] Take PoC and build appropriate harness to support remaining item in method above.
 - [ ] Implement the measures
    - [ ] Design visualisation
 - [ ] Implement (in model gossip), promotion / demotion 
 - [ ] Evaluate for initial guess of parameters
 - [ ] Design optimisation criteria
 - [ ] Run optimisations to confirm



## Resources
[Watts99](https://www.amazon.co.uk/Small-Worlds-Randomness-Princeton-Complexity/dp/0691117047)

[Characteristic Path Length](./Characteristic-Path-Length)

[Inter-region latencies for AWS](https://www.cloudping.co/) - to be taken with pinch of salt, asymmetry is telling, method is probably measuring an upper bound.

[Resources on broadband deployments etc](https://github.com/stevesong/awesome-connectivity-info)