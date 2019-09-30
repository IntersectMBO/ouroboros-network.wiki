# Scope and Goal

Need an approach to measure the optimality of the peer selection algorithm. This is not just about _averages_ (though they are important) but also about distribution. 

Literature discusses path length - and that is our starting point that of the _Characteristic Path Length_ [Watts99], but there is a need to understand whether the _topography_ of the final connectivity represents a good enough solution to meet the _data diffusion liveness_ goals needed to ensure that data diffusion does not becomes a significant factor in the chain growth quality.

The goal is to create an assessment tool/regime that:
1. permits us to quantify the liveliness for blocks of a given size in network topographies taken from a realistic network topographies (topographies are topologies which include measures - on their edges - that capture causality/performance issues of interest).
2. can be used for investigating the peer selection algorithm as a standalone problem. With the aim of using the executable specification directly in the deployed system.
3. take data gathered as part of the deployment to both hone the underlying topographical data and to assess how effective the peer selection algorithm has been in practice.