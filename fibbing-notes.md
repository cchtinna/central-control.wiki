## Fibbing Usage
 Quick failure reaction. 
## Fibbing Procedure
1. Use fibbing high-level language to describe the desired forwarding DAG.

`( (E ,C ,D1 ) and (E ,G ,D1 ) ;
( (A ,*,B ,* ,D2 ) or (A ,* ,C ,* ,D2 ) ) ;
(F ,G ,* ,D3 ) as backupof ( (F ,H) ) ) ; )`

> Possible load-balancing strategy for the following example
![example](https://github.com/cchtinna/central-control/blob/master/wiki-fig/loadbalancing.png)
> Goal: Split traffic to D2 over (B,C) and (F,G)\
> Possible solution: re-weighting links (F,G) to 15\
> Problem: it would also force the traffic of S3 to spread over both path.

**Expressiveness**: The goal should be to realize the user's requirements honestly.\
Best effort is not satisfied.

2. Compile the language into concrete forwarding DAGs.
3. The **Topology Augmentation** stage computes an augmented topology that achieves these forwarding DAGs.
4. Topology Optimization
5. Inject fake information into the network & Monitoring(*how and what to monitor?*).
## The Topology Augmentation Problem
- Fake nodes scoping: locally-scoped lies vs. globally-scoped lies
- Fake edges: an arbitrary mapping between fake edges and forwarding next-hops. (*how?*)
***


+ How to guarantee any DAG can be implemented by Fibbing? (i.e., full Fibbing expressivity)
> We say that a topology is **Fibbing compliant** if for every destination d, the cost of the shortest path from every router (including the ones announcing d) to d exceeds 2.

+ Our proposal:
1. 计算拓扑
> 此刻是否考虑链路etx

2. 计算fake信息
> 是否所有拓扑都一定能计算出fake信息
