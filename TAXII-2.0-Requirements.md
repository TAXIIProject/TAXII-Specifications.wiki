This page contains requirements for a TAXII 2.0 release. Please note that these requirements represent a snapshot of the OASIS CTI TAXII SC's current thoughts and are subject to change.

### Core Requirements 
1. Simplicity
 1. Easy to implement and understand (Client simplicity is preferred over server simplicity)
 2. One Way of doing things
2. Feature parity with TAXII 1.x
3. Efficient
 1. Efficient on wire and in storage
 2. Fast serialization
 3. Minimal resource usage
 4. Minimal message size
 5. Only transmit what is necessary
4. Wildly available client libraries
5. Work on a variety of platforms, including handhelds
 1. Must support Android and iOS 
6. End to end encryption
7. Work across firewall boundaries
8. Network discoverable (e.g., DNS SRV Record)
9. Scalable performance (These are "line in the sand" numbers and may change in the future)
 1. 50,000+ TAXII Clients
 2. 100 Million Messages per day

### Authentication and Authorization Requirements
1. Defined authentication
2. Extension point for multi-factor authentication
3. Support subscriptions
 1. User requested filters
 2. Server enforced filters

### Sharing Model Requirements
1. Org to Org sharing 
2. Multi Org to an Exchange
3. User to Org sharing
4. Device to Device sharing 
5. Public Sharing 

### Sharing Use Cases
1. Weather Map 
2. Malware Samples 
3. Threat Sharing 
4. Threat Repository Storage and Query
5. Share and store

### QoS Requirements
1. Share and forget (emit)
2. Exactly once delivery (Needs investigation based on particular use cases)
3. At least once delivery (Needs investigation based on particular use cases)

### Message Handlers
In TAXII 2.0, a Message Handler is envisioned as a process that performs logic on a message before it is added to a channel. A message handler might perform message validation, rewrite rules, business logic, policy logic, or some other function.

1. Rewrite rules
2. Filter rules
3. Policy rules

### Channels
1. Defined standard channels
2. Short lived channels (Which use cases need this?)
3. Custom private channels
 1.  Support invites to private channels
4. Custom public channels
5. Directory of available channels (Application Level Discovery)
6. Channel Groups
 1.  Delegated authority of multi-user authority for the group
 2.  Allow setup and tear down by admin(s)

### Other Requirements (TODO: Try and categorize these further)
1. Specification should allow compliance as only a Producer or only as a Consumer
2. Negotiation mechanism, (ex. HTTP, SMTP)
3. Information Source Integrity
 1. "Blame shifting" on stuff inside the network, why the firewall blocked something

### Ideas for consideration
1. Defined message per use case
2. Send only the part of the object that has changed
3. Message acknowledgments 
4. Content Versioning
5. Data Marking at the TAXII level in addition to the STIX level
6. Meta data extension point
