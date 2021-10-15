

# P2P-master Initial review

## Statistics

* number of commits:         139
* initial review:            32
* no initial review:         107
* reviewed by consensus:     5
* possibly squashed commits: 28
* possibly squashed commits 
  which require initial review: 7

# Commits

303b31fc4 p2p-governor: Process synchronous hot promotion errors 

* _no initial review_

3b13e5b51 MuxMode module with various 'MuxMode' singletons 

* _initial review_: `Ouroboros.Network.Mux` new api added

f6d8667cd Hot / Warm / Established distinction     

* _initial review_, although only used by p2p

d58c10596 NodeToNodeV_8 version for full duplex connection 

* _initial review_: introduces p2p n2n version
* review team: consensus

6b672552b io-sim-classes: Eq instances for stm's mutable varibles 

* _initial review_: (controversal)

37757ec24 connection-manager: types & implementation 

* _no initial review_: provides types & implementation of connection manager

685eabc6f connection-manager: ConnectionHandler    

* _no initial review_: provides connection hander
                              rethrow policies
                     exports `Ouroboros.Network.Mux.runMuxPeer`

88f57e003 connection-manager: server               

* _no initial review_: provides inbound governor & server implementation

a85e7c417 connection-manager: server IO tests      

* _no initial review_: provides server tests

6fef34dcf connection-manager: simulation test      

* _no initial review_: provides connection manager tests in isolation

f8152796e p2p-governor: implement PeerStateActions 

* _no initial review_: provides `PeerStateActions`

54e538dde connection-manager: updated diffusion    

* _initial review_: although it removes old diffusion and provides the new one,
  it modifies various parts of `Ouroboros.Network.NodeToNode`.
* nice to have: squash this together with the later patch which introduces p2p switch

fa4868c2a ouroboros-consensus: using updated diffusion interface 

* _initial review_
* consensus
* review team: consensus

605faad7a ouroboros-consensus-cardano: node-to-node versions 

* _initial review_
* review team: consensus
* nice to have: squash with the patch which introduced `NodeToNodeV_8`

28dae0b39 connection-manager: demo                 

* _no initial review_
* _todo_: use `script/ip.sh` from this patch to setup a demo

6c84c2fb8 socket: `SO_LINGER` option                 

* _initial review_: important!, enables `SO_LINGER` option

49edbd021 connection-manager: counters             

* _no initial review_

83cc22fad inbound-governor: added hot and warm peer metric 

* _no initial review_

e22b79221 disable subscription dns test            

* _initial review_
* _todo_: can we re-enable the test?

9c74d6943 connection-manager: added readState method 

* _no initial review_

225688173 diffusion: dump connection manager state on SIGUSR1 

* _no initial review_

0e0af25ee peer-state-actions: Set the peer as warm before monitoring 

* _no initial review_
* outbound-governor

59d5caa2a peer-state-actions: fix races related to updating PeerState 

* _no initial review_
* outbound-governor

f8d31005b Add fuzz delay to asynchronous transitions 

* _no initial review_
* outbound-governor

9db821fa8 Add a fuzzy delay to failed hot promotions 

* _no initial review_
* outbound-governor

15b2007c2 Move the pickPeers wrapper function before we extend it. 

* _no initial review_
* outbound-governor

a55e530fe Extend the pick policy with a couple example attributes. 

* _no initial review_
* outbound-governor

d81e66b28 p2p-governor: peer demotion based on upstreamyness 

* _no initial review_
* outbound-governor
* diffusion

c705c247c p2p-governor: peer metrics for bytes downloaded with policy 

* _initial review: modifies block-fetch client_
* outbound-governor
* diffusion

4e19a20f5 p2p-governor: add Tepid flag             

* _no initial review_
* outbound-governor
* diffusion (policies)

d2145e024 diffusion: weigthed random demotion policies 

* _no initial review_
* diffusion (policies)

c24d6cba0 diffusion: test for demotion policies.   

* _no initial review_
* outbound-governor

fd90aa583 p2p-governor: added Cache component      

* _no initial review_
* outbound-governor

d6065ea58 inbound-governor: cached InboundGovernorCounters 

* _no initial review_
* inbound-governor

ae1a9c299 p2p-governor: cached PeerSelectionCounters 

* _no initial review_
* outbound-governor

0f110bb2c sim-net: simulated network environment   

* _no initial review_
* sim-net

32bdd483d sim-net: client-server test              

* _no initial review_
* sim-net

bdb3d2351 server-test: get ShowProxy instance from Orphans module 

* _no initial review_
* _todo_: squash where the commit

c05232332 Add NonFailingBearerInfoScript           

* _no initial review_
* sim-net

7a98cfa2f server-test: fail property if protocol does not complete 

* _no initial review_
* server-test

7c7c7ee6a server-test: shrink ClientAndServerData  

* _no initial review_
* server-test

bed21b8b4 server-test: IOSim versions of existing IO properties 

* _no initial review_
* server-test

5509b80fc connection-manager: use pretty-simple in cm test 

* _no initial review_
* connection-manager-test

cb93db9cf connection-manager: clean connection shutdown 

* _no initial review_
* connection-manager, inbound-governor, peer-state-actions

e474f2301 diffusion: daProtocolIdleTimeout         

* _no initial review_
* connection-manager, inbound-governor, server

296e5b4a2 connection-manager: fix test             

* _no initial review_
* connection-manager

0edb31f9a connection-manager: updated documentation 

* _no initial review_
* connection-manager
* documentation!

9c615d7e1 inbound-governor: added TrRemoteState trace point 

* _no initial review_
* inbound-governor

9b5917664 diffusion: fix typos                     

* _no initial review_
* diffusion
* _todo_: squash

92ff6e4fc inbound-governor: use `evaluate . assert` 

* _no initial review_
* inbound-governor, server

584cc3127 connection-handler: label thread         

* _no initial review_
* _todo_: squash

32027ac2b Wedge data type                          

* _initial review_
* _todo_: move below where `Wedge` was introduced

c8fc9a53d sim-net: connection registry             

* _no initial review_
* sim-net

2e6b12581 sim-net: improve error messages          

* _no initial review_
* sim-net

6615181ee sim-net: withNetworkState                

* _no initial review_
* sim-net
* _todo_ (nice to have): squash with the commit that introduced sim-net

ae37446c2 sim-net: support simultaneous open       

* _no initial review_
* sim-net

5b3087487 server-test: disable lock in bidirectional simulation 

* _no initial review_
* server-tests

b445ab79f server-test: improve trace output        

* _no initial review_
* server-tests

b3ba7a048 handshake: test simultaneous open using simulated network 

* _initial review (nice to have but not strictly required)_
* handshake test / simultaneous open

1fba2a10d Added comment line                       

* _initial review_
* block fetch (added a comment)

4ed8f44be Fixed haddocks                           

* _no initial review_
* _todo_: squash

937a50906 Separated Diffusion into P2P, NonP2P and Common 

* _initial review_
* _todo_: squash with previous diffusion changes, factor out consensus changes to
        a new patch

b16a80c03 Refactored Node.hs to fit new Diffusion interface. 

* _initial review_
* review team: consensus

41e498e07 Remove accumulator function from ClientAndServerData 

* _no initial review_
* server-test
* _todo_: squash

6b6f76688 Generalise request handling in Server2 properties 

* _no initial review_
* server-test

fceaa7037 server-test: property testing of multiple nodes 

* _no initial review_
* server-test

d0f1f9d65 server-test: use a job pool in multinode test 

* _no initial review_
* server-test

54c0c30f8 server-test: link server thread in withBidirectionalConnectionManager 

* _no initial review_
* server-test

68b47c8f6 connection-manager: trace transition trace before canceling threads 

* _no initial review_
* connection-manager
* _todo_: squash

111d0f0c4 server-test: use different timeouts for 'IO' and 'IOSim'. 

* _no initial review_
* server-test

b85fca149 server-test: introduce WithName          

* _no initial review_
* server-test

f0bd55cc8 server-test: simplify runInitiatorProtocols 

* _no initial review_
* server-test

9915f2631 server-test: multinode simulation        

* _no initial review_
* connection-manager (this part can be squashed with an earlier patch)
* server-test

85b28cdfa server-test: log distribution            

* _no initial review_
* server-test

191458bb9 server-test: added MuxRuntimeError rethrow policy 

* _no initial review_
* server-test
* _todo_: squash with an earlier commit

763a81727 server-test: adjust generators           

* _no initial review_
* server-test
* _todo_: squash with an earlier commit

f7610db3e server-test: clean TestAddress usage     

* _no initial review_
* server-test
* _todo_: squash with an earlier commit or remove

def2ed4bf server-test: test unidrectional server   

* _no initial review_
* server-test

b198b34ef server-test: removed connectionManagerTracer 

* _no initial review_
* server-test
* _todo_: squash with an earlier commit

9ac6f933e peer-selection: test json instances      

* _initial review_
* JSON instances
* _todo_: can this be squashed?

7daa7d065 peer-selection: removed duplicate tests  

* _no initial review_
* _todo_: squash

2bc67dc59 verifyAbstracTransition: transitions from TerminatedSt 

* _no initial review_
* conection-manager-test
* server-test

37a4fd8bb diffusion-policies: removed dead code    

* _no initial review_
* diffution policies
* _todo_: squash

6a697d69f ouroboros-network: various stylystic changes 

* _initial review_
* diffusion
* outbound-governor (`Outoboros.Network.PeerSelection.RootPeersDNS`)

c92d04814 netenv: removed nsBoundAddresses         

* _no initial review_
* sim-net
* _todo_: alter commit message

349022d4b netenv: more descriptive error messages  

* _no initial review_
* sim-net
* _todo_: alter commit message
* _todo_ (nice to have): squash with commit where io-errors where introduced

eed7ba7df peer-selection: polymorphic address type 

* _initial review_
* diffusion
* outbound-governor

de43cb8f9 diffusion: generalise to an abstract peer address 

* _initial review_
* diffusion
* `NodeToNode` & `NodeToClient`

ef6cda09b diffusion: run diffusion in an abstract monad 

* _initial review_
* diffusion

c7b5f02a8 diffusion: simplify data diffusion       

* _initial review_
* review team: network & consensus
* diffusion
* consensus
* `NodeToNode` & `NodeToClient`

8565b98e1 node-to-client: export LocalSocket constructor 

* _initial review_
* `NodeToClient`

784e14fe3 handshake: more convenient type of unversionedProtocolDataCodec 

* _initial review_
* handshake: testing protocol versions

8c059ec5b RootPeersDNS test: use io-sim-classes    

* _no initial review_
* `RootPeersDNS`

e17358b2e ouroboros-network: code style            

* _initial review_
* diffusion
* _todo_: squash

71f74b94a chain-sync: controlledClient             

* _initial review_
* chain-sync: testing

39ea264ca ConcreteBlock.Block - use ByteString as a payload 

* _initial review_
* testing

023681a7c simulated P2P diffusion                  

* _no initial review_
* diffusion-sim
* _todo_: net-sim changes should be squashed with an earlier commit

e8d4d2d56 sim-net: provide GlobalAddressScheme type class 

* _initial review_
* sim-net
* _todo_: can this patch avoid the tiny changes in `Handshake.Test`?  If Yes,
  then _no initial review is needed._

606833abd Unregister cold connections, even in case of errors 

* _no initial review_
* peer-state-actions

065bd9532 Check the return value for Hot protocols last. 

* _no initial review_
* peer-state-actions

c557fb5b6 Handle failed demotions directly.        

* _no initial review_
* outbound-governor

4ce437959 ouroboros-network-framework: use io-sim pretty printers 

* _no initial review_
* server-test
* _todo_: squash
* _todo_: needs to be updated after `io-sim` review changes!

b91062373 inbound-governor & server: label various TVar's 
* _no initial review_
* inbound-governor
* server

543f629a5 network-mux: label various TVar's        

* _initial review_
* network-mux
* connection-handler
* _todo_: could be split into two parts, one which needs an interview another
  which does not.

2a54d699a job-pool: label a TVar                   

* _initial review_
* outbound-governor
* peer-state-actions

634b5d5c6 net-sim: label some TVar's               

* _no initial review_
* _todo_: could it be squashed?

4ed7e0066 connection-manager: removed DemotedToColdRemoteTr constructor 

* _no initial review_
* connection-manager
* _todo_: squash

604c67aba connection-manager: pretty print Transition' and TransitionTrace'. 

* _no initial review_
* connection-manager
* _todo_: squash

7bf645029 inbound-governor: test inbound governor state changes 

* _no initial review_
* diffusion (p2p only)
* inbound-governor
* server

4afa57db7 inbound-governor: verify demotedToColdRemote & unregisterInboundConnection 

* _no initial review_
* connection-manager
* connection-manager-test
* server-test

ccea3f5db connection-manager: demotedToColdRemote in OutboundUniState 

* _no initial review_
* _todo_: squash

f098678fe Let more exceptions propagate            

* _no initial review_
* server

244ad9d73 Added BearerInfo Attenuation to tests    

* _no initial review_
* server
* _todo_: add `server-test` prefix to commit message

5e382ae8a Refactor multinode_Sim                   

* _no initial review_
* server
* _todo_: add `server-test` prefix to commit message

9c29c0ac2 connection-manager: un/mask resource handling 

* _no initial review_
* connection-manager

2e8a47432 connection-manager: unexpected reflexive transition 

* _no initial review_
* connection-manager
* connection-manager-test
* sim-net

377a60ead server-test: multinode_Sim had unexpected transitions 

* _no initial review_
* connection-manager
* _todo_: change commit prefix

77726fd5d Better mask/unmask snocket and socket resources 

* _initial review_
* snocket
* server-test
* sim-net
* _todo_: wront commit author

fa12a4408 Fix NotReleasedConnections multinode_Sim bug 

* _no initial review_
* server-test

d2a0f0df7 attenuation-channel: do not throw n exceptions in close 

* _no initial review_
* diffusion-test

22a238ab7 server-test: use DataFlowProtocolData    

* _no initial review_
* handshake: unversioned
* server-test

ff54481ff connection-manager: do not blindly overrite a state 

* _no initial review_
* connection-manager
* server-test

e8f2e5661 server-test: use 'runPeerWithLimits'     

* _no initial review_
* server-test

a6c841a43 server-test: changed rethrow policies    

* _no initial review_
* server-test

2ccaf25d7 server-test: track when to call unregisterOutboundConnection 

* _no initial review_
* connection-manager
* server-test

70cf39557 server-test: more convenient way to get debugging information 

* _no initial review_
* server-test

879391103 inbound-governor: `RemoteHot → RemoteWarm` transition 

* _no initial review_
* inbound-governor

4c4de32f9 berkelyAccept: use uninterruptibleMask_ when closing a socket 

* _initial review_
* snocket

9193933d8 connection-manager & server-test: code style 

* _no initial review_
* connection-manager
* server-test
* sim-net
* _todo_: squash

19daf32c0 server-test: prop_unidirectional_Sim use NonFailingBearerInfoScript 

* _no initial review_
* server-test

b9b3db928 Allowed remote identity transitions      

* _no initial review_
* connection-manager-test
* server-test
* diffusion-test

3c603934f handshake: removed trailing spaces       

* _initial review_
* handshake-test

fb9eca482 Added Pruning multinode_Sim test         

* _no initial review_
* server-test
* _todo_: commit prefix

cb2b72304 Counted OutboundIdleState in counters    

* _no initial review_
* connection-manager
* _todo_: commit prefix

8ac96504e Fixes async exceptions in connectionLoop 

* _no initial review_
* server-test

531f61c35 Fixes async exception handling in Snocket. 

* _no initial review_
* sim-net

4332362c3 Trace counters after transitions         

* _no initial review_
* connection-manager
* _todo_: can it be squashed?

a8b4c5aa5 Added multinode_Sim_Pruning_HardLimit test 

* _no initial review_
* server-test

08f5c0e52 Documented extra pruning transitions

* _no initial review_
* documentation
