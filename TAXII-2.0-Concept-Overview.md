This page contains the conceptual overview of the Channel-based TAXII 2.0 proposal. Please note that the information on this page is a work in progress and may change over time.

### Channels
Channels are the core design concept of this proposal. A "Channel" is a communication mechanism (e.g., many-to-many, point-to-point) that transmits messages from producers to consumers. Channels have the following properties:

* Channels are many-to-many broadcasts
* Channels have a name and a set of messages that are allowed on them.
 * For instance, an "Indicator" channel might permit only "Indicator" messages and "Sighting" messages.
* Clients publish messages to a channel. These clients are producers.
* Clients consume messages from a channel. These clients are consumers.
 * Consumers can, when connecting to the server, specify a "filter" to downselect the messages that are received from the server.
* Clients can be producers and/or consumers, depending on implementation.
* Servers maintain channels and delivery
 * All TAXII Servers always have a pre-defined set of Channels
 * Custom channels serve as an extension point
* Servers maintain authentication and subscription
* Channels have zero to many "Message Handlers" that can perform validation, rewrite, policy, and other capabilities before a message is accepted to a channel.
* TAXII Servers are "dumb plumbing"

### Channel Drawing

Here is a rough drawing illustrating the channel concept. Note that Message Handlers can reject/rewrite messages.

<img src="https://raw.githubusercontent.com/TAXIIProject/TAXII-Specifications/master/images/channel-concept.png" alt="Channel Concept" width="800"/>

### Notional Workflow
This is an example workflow meant to illustrate the channel concept. This does not necessarily describe any proposed feature set for a Channel-based TAXII 2.0.

<img src="https://raw.githubusercontent.com/TAXIIProject/TAXII-Specifications/master/images/notional-workflow.png" alt="Channel Concept" width="800"/>

### Protocol/Format Agnostic (For now)
For now, the Channel-based TAXII 2.0 concept is ignoring Protocol and Format discussions. The capabilities and features of any TAXII 2.0 should be designed independently of any features and/or limitations within a potential underlying protocol and/or format. There will be trade-offs and compromises made no matter what protocol and format are chosen, but these should be decided "near the end". That is, when the design of TAXII 2.0 is complete and all that remains is to pick a protocol/format and implement the TAXII 2.0 design in a particular protocol/format.

### What parts of this discussion can evolve separately?
The idea is that the channel concept and the ways to access channels (i.e., the protocol) would be defined in TAXII 2.0. What channels exist and what messages are permitted on them would evolve separately. The idea would be to nail down a small set of channels for TAXII 2.0, and then add channels as necessary in TAXII 2.x releases. The idea would be to not touch the channel concept or underlying protocol after TAXII 2.0.

### Asynchronous Communications
In the Channel-based proposal, message delivery is asynchronous at the application level. An application that sends a message does not wait for an application-level response (however, there may be underlying protocol-level responses). This enables certain interesting features:

* "consumer only" TAXII Clients. These are consumers that might listen on a particular channel and never publish messages. Using the notional indicator workflow from above, it's possible to envision a dashboarding application that provides a view of the indicators with the most sightings. The dashboarding application would get it's information by listening on the indicator channel.
