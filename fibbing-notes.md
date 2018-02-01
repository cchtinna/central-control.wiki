1. Use fibbing high-level language to describe the desired forwarding DAG.

`( (E ,C ,D1 ) and (E ,G ,D1 ) ;
( (A ,*,B ,* ,D2 ) or (A ,* ,C ,* ,D2 ) ) ;
(F ,G ,* ,D3 ) as backupof ( (F ,H) ) ) ; )`

> Possible load-balancing strategy for the following example
>[example](https://github.com/cchtinna/central-control/blob/master/wiki-fig/loadbalancing.png)

2. Compile the language into concrete forwarding DAGs.