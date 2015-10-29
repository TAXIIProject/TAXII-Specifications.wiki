There are many facets to query, and they are all discussed here.

### Use Cases
#### Query by property
**Description:** Request an object based on properties of that object (e.g., "id=1234", "type=ThreatActor", or "title=MyThreatReport"). This should allow multiple properties to be AND/OR'd together.

Note: This unifies the "Query by ID" and "Query by Type" by presuming that the type of an object (e.g., Threat Actor) is just a property of an object.

**Roles/Goals**:

* Role: Threat Analysis Platform
 * Goal: Collect known missing information for threat analyst(s) (e.g., platform gets a reference to Observable_1234 but doesn’t have it). Might be automated or manually initiated.
 * Goal: Collect additional information about existing objects (e.g., “What more can I learn about file w/ hash 0x123”)

**Preconditions:**
* The threat platform, either by a users input or by an automated process, decides to request additional information about an object.
* A Query provider is listening on the query channel of the TAXII Server that the analysis platform is connected to.

**Main Success Scenario:**

1. The Threat Analysis Platform places a query request on the query channel (Note: Channel and message names are subject to change)
2. A query provider that is listening on the query channel receives the query
3. The query provider processes the query and places the response on the query channel
4. The Threat Analysis Platform consumes the query response and adds the information to it's database

**Other Info:**
What happens if multiple query providers respond to the query. Is that good? Bad?

#### Query by relationship
Request an object by it's relationship to another object. 
For instance:

* Give me all CoAs related to this TTP.

**Questions:**

* Can this somehow become a usage "Query by properties"? For instance "... WHERE RELATED_TTP.id=1234 AND TYPE=COA"

#### Query by sub-object
Give me incidents with a particular asset, identified by IP

### Candidate Query Features
* Expression of potentially complex/nested AND/OR constructs

### Query Examples
1) Give me all indicators that contain a name of XYZ, that were seen between 2015-07-01T00:00:00 AND 2015-07-01T00:01:00 but not indicators with a TTP of FOO

2) Give me all TTPs with a name that contains ABC, and have observables in the following net block 4.0.0.0/8 and happened during January or February of 2015

### Candidate Query Languages
* [REST-based Query](https://taxiiproject.github.io/taxii2/notional-query-api/)
* XPath
* Key/Value Pairs
* [Cypher](http://neo4j.com/developer/cypher-query-language/)
* [Gremlin](https://github.com/tinkerpop/gremlin/wiki)
* [SPARQL](http://www.w3.org/TR/sparql11-query)
