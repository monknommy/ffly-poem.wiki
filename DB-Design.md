Inspired by [Dynamodb Many to Many Relationships](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-adjacency-graphs.html)

Use abstracted indirection graph representation in Dynamodb.

There are 4 required fields in the table: id1(partition key), id2(sort key), id1_data, id2_data. 

id1 and id2 represent the id of node1 and node2 in graph.

a (id1, id1) key represents node1. for example: (POEM_182282, POEM_182282) contains contents for poem with id 182282.

a (id1, id2) key represents an edge from node1 to node2.  For example, (POEM_182282, AUTHOR_65265) represents an edge from poem to its author. 

id2_data contains the node2 data that will get returned when querying for node1. The reason behind this is, production wise, when loading node1, there are some info from node2 should also get loaded. For example, when loading a poem, we also want to load author's name. Why don't we load node1 then load node2? Because 2 requests costs twice than 1 request.

For example, edge (POEM_182282, AUTHOR_65265) will have id2_data: {"name": "李清照"}. So that by querying with partition key "POEM_182282", it returns poem content from node (POEM_182282, AUTHOR_65265) as well as author's name from edge (POEM_182282, AUTHOR_65265).

id1_data: vise-visa it holds the node1 data that will be returned when querying node2. For reverse edge, it need to be queried through global index. For example, when querying an author node, we also want to know a list of poem names that author write. In this case, query global index with id2.

Populate id1_data and id2_data:

Edge data essentially all comes from node. Use Dynamodb Streams to keep them consistent. Whenever node get updated, extract necessary field to update edge data.

