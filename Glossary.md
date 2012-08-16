### Actor

Actors are a concurrency primitive which combine computation, state, and messages. In Celluloid, actors are also synonymous with concurrent objects, and are perhaps more aptly described as **cells**.

### Cell

Cell refers to a concurrent object within Celluloid. For all intents and purposes within Celluloid, cells are synonymous with **actors**.

### [[Linking]]

A system Celluloid uses to propagate errors between actors. Linking can either be unidirectional (using **monitor**) or bidirectional (using **link**)