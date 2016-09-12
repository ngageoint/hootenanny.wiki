# Using the Prototype

A POI to polygon conflation prototype was initially created in 2014 but has not had any additional work done on it until recently (Summer 2016).  Its still officially in the prototype phase and may need further improvements, so for now it can only be accessed from a github feature branch.  It may be merged into the production code relatively soon, but until that time, the instructions below will allow you to use POI to polygon conflation from the Hootenanny **command line only** off of the prototype branch.  Enabling this type of conflation in iD Editor will require additional work (see tasks in #205 epic).  Documentation on this conflation can be found in the Algorithms Guide, section 12, after you build the documentation as specified in the steps below.

If you already have a running vagrant instance, you can skip the first two time consuming steps:

* get the code: `git clone https://github.com/ngageoint/hootenanny.git hoot`
* launch your hoot instance (takes awhile): `cd hoot && git submodule init && git submodule update && vagrant up`
* log into the vagrant instance: `vagrant ssh`
* checkout the branch the prototype is on: `cd hoot && touch Vagrant.marker && source ./SetupEnv.sh && git fetch origin 205 && git checkout 205`
* reconfigure the prototype branch: `aclocal && autoconf && autoheader && automake && ./configure -q`
* compile the prototype branch code: `make -sj4`
* build the documentation (optional): `make docs`
* An example conflation command (finally): 
`hoot conflate -D match.creators="hoot::BuildingMatchCreator;hoot::ScriptMatchCreator,PoiGeneric.js;hoot::PoiPolygonMatchCreator" -D merger.creators="hoot::BuildingMergerCreator;hoot::ScriptMergerCreator;hoot::PoiPolygonMergerCreator" input1.osm input2.osm output.osm`

Note: The extra creator configuration is required b/c PLACES is still the default POI to POI algorithm, however POI to polygon conflation performs much better with Unifying POI to POI, which is what it is configured with in these instructions.

# Manual Conflation

[Hootenanny-Manual-Conflation-9-13-16.pptx](https://github.com/ngageoint/hootenanny/files/467785/Hootenanny-Manual-Conflation-9-13-16.pptx)