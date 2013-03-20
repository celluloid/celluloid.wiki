We're considering applying for Google Summer of Code 2013! The deadline is 29 March at 19:00 UTC.

## Project Ideas

### Leader Election/Services for DCell

The zk gem implements a (semi-)robust leader election protocol that works on top of Zookeeper. This can be leveraged to allow you to run the same DCell service on multiple nodes and have those services elect a leader that can be used for any behavior that requires coordination

### Gossip/Paxos for DCell

We tried this before, but it didn't work out. I would love for someone to pick it up again! This would be an in-process replacement for Zookeeper in the above context like we had before, that could be used as an alternative in environments where Zookeeper is seen as an onerous dependency

### Typesafe Console Clone

A dashboard of your entire Celluloid system, ala http://typesafe.com/products/console

