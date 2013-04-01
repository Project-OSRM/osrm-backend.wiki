A description of the OSRM processing flow, from importing raw OSM data, to computing routes and serving requests.

The description contains details that are likely to change, including names of data structures, classes, etc. However, they're included as an help to navigate the code.

Updated: 30/3-2013

# Extraction
The osrm-extract binary parses the raw OSM data, and stores it in an intermediate format.

* Settings: .lua and extractor.ini files.
* Input: Raw OSM data. (.xml or .pbf file)
* Output: Intermediate OSRM format. (.osrm and .names files)

### Parsing OSM data   
The first step is to read the raw OSM data (in either PBF or XML format) and let the LUA script parse and filter the data. One thread reads chunks of raw OSM data, while another thread processes the data. The data is first stored in temporary files using STXXL vectors.

Each node is passed to the LUA node_function() as an ImportNode object. LUA inspects the OSM tags, and sets member variables on the ImportNode object, to indicate whether the node is a barrier, has signal penalty, etc.

When node_function() returns, ExtractorCallbacks::nodeFunction() adds the node to externalMemory->allNodes (an STXXL disk vector).

Each way is passed to the LUA way_function() as an ExtractionWay object. LUA inspects the OSM tags, and sets member variables on the ExtractionWay object, to indicate whether the way is oneway, maxspeed, etc.

When way_function() returns, ExtractorCallbacks::wayFunction() receives the ExtractionWay object. It splits the way into segments (from node to node) and stores the resulting edges in externalMemory->allEdges (which is a STXXL disk vector).

If an ExtractionWay has different settings in the forward/backward direciton, two InternalExtractorEdges are stored, each marked as unidirectional. If settings are the same in both directions, a single edge is stored, marked as bidirectional.

At this point the OSM data is stored in temporary STXXL disk vectors. 

### Writing intermediate format
ExtractionContainers::PrepareData() now does various internal sorting and preprocessing, and writes the result to an .osrm file, which contains nodes and edges. A separate .names files is also created, containing all the street names.

### Cleaning up
The various temporary STXXL disk vector files are deleted.


# Preparation
The osrm-prepare binary preprocesses the intermediate data, and stores the result in an internal format that allows fast route calculation.

* Settings: .lua and contractor.ini files.
* Input: Intermediate OSRM format. (.osrm and .names files)
* Output: OSRM server data. (.hgsr, .edges, .nodes, .ramIndex, .ramFiles files)

### Read intermediate format
First readBinaryOSRMGraphFromStream() (defined in GraphLoader.h) reads the .osrm file. First nodes are read, then edges.

For each edge read, an ImportEdge object is created and pushed to edgeList. Then some edges are then removed. (Why?)

### Create edge-expanded graph
EdgeBasedGraphFactory() now transforms the data into an edge-expanded graph. (See [Graph Representation](https://github.com/DennisOSRM/Project-OSRM/wiki/Graph-representation))

The EdgeBasedGraphFactory constructor first converts each unidirectional edge into two bidirectional edges. The edges are passed to a new DynamicGraph, which does some encoding of IDs and stores the edges in a DeallocatingVector.

EdgeBasedGraphFactory::Run() generates an EdgeBasedEdge object for each possible movement/turn in the network, whether it's turning, going straight, doing an u-turn, etc. Each turn is (optionally) passed to the LUA script, which calculates the penalty depending on the angle. Turn restrictions are used filter out some of the possible turns (edge based edges).

The resulting edge based edges (turns) are written to an .edges file.

For each edge, a EdgeBasedEdge is also created and added to an DeallocatingVector, which is later accessed from when running the contraction algorithm. 

### Write Node Map
A vector of NodeInfos are written to to an .nodes file.

### Build Grid
WritableGrid::ConstructGrid() creates a datastructure that enables fast lookup of nearest node from a location.
The result is written to a .ramIndex and a .fileIndex file.

### Contract Edges
First the Contractor constructor converts all the edges to _ContractorEdge objects and does some merging.

Contractor::Run() now performs the core contraction hierachy algorithm.

GetEdges::GetEdges() is then called to get a list of the contracted edges, which is then saved to a .hsgr file.


# Route Server
osrm-routed is the routing server that handles HTTP reuqest, and returns computed parths. It reads the prepared data produced by osrm-prepare.

* Settings: server.ini file.
* Input: OSRM server data (.hgsr, .edges, .nodes, .ramIndex, .ramFiles files), incoming HTTP requests.
* Output: HTTP replies.

### Loading data
A QueryObjectsStorage object is created. The QueryObjectsStorage constructor calls readHSGRFromStream() (defined in GraphLoader.h), whichs reads the .hgsr file containing contracted nodes and edges.

The QueryObjectsStorage constructor then creates a NodeInformationHelpDesk object.

The NodeInformationHelpDesk constructor in turn creates a ReadOnlyGrid, which is a subclass of NNGrid.

NodeInformationHelpDesk::initNNGrid() now reads the .nodes and .edges files, and stores them in std::vector member variables.

NNGrid::OpenIndexFiles() then reads the ram file into RAM.

Finally the .names file is read.

### Starting the server
Various "plugins" are now registered, althought they just internal code. The ViaRoutePlugin constructor creates a SearchEngine, which in turns creates a AlternativeRouting and a ShortestPathRouting (both of which are subclasses of BasicRoutingInterface).

Server::Run() is then called, which will keep running and handle request until the process is stopped.

Connection, RequestHandler and various Plugin subclass objects are involved in handling incoming http requests. 

### Parse incoming request
The typical routing request is handled in ViaRoutePlugin::HandleRequest().

A RawRouteData object is created, which will store both incoming parameters and computed output path.

Incoming locations points are extracted from the request and stored in rawRoute.rawViaNodeCoordinates.

SearchEngine::FindPhantomNodeForCoordinate() is then used to construct a phantom node for each of the locations in rawRoute.rawViaNodeCoordinates. The call is passed on to NNGrid::FindPhantomNodeForCoordinate(). Each phantom node returned is pushed to rawRoute.segmentEndCoordinates.

### Compute Path
If an altarnative path was requested, SearchEngine::alternativePaths() is now called, otherwise, SearchEngine::shortestPath() is called. The actual routing is defined as an "()" operator. The routing algorithm uses a few inherited methods in BasicRoutingInterface, including RoutingStep().

After running the contraction hierachy search algorithm, the computed route is available in a packed format consisting of a vector of NodeID's. BasicRoutingInterface::UnpackPath() is called to convert this to to a vector of _PathData. This includes fetching data for each edge of the route, including the street name, turn instruction, etc.

### Format reply
The final step is to construct a http reply. Depdning on the requested format, either a JSONDescriptor or GPXDescriptor is created.

JSONDescriptor contains two DescriptionFactories: descriptionFactory and alternateDescriptionFactory.

JSONDescriptor::Run() pass data on to DescriptionFactory, then call DescriptionFactory::Run() which filters the instructions steps.

JSONDescriptor then calls DescriptionFactory::BuildRouteSummary() to compute total length and distance.

JSONDescriptor manually formats the results as JSON by concatenating strings.

ViaRoutePlugin formats the HTTP reply, which includes the JSON as well as http headers.