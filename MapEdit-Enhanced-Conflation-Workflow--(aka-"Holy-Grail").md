**Summary**

While Hootenanny and MapEdit both store OSM data, they use different OSM schemas to accomplish this.  Therefore, no conflation workflow currently exists within iD Editor which allows for data to flow directly between the two systems.  What is needed is a mechanism to read data from MapEdit, conflate it with other data in Hootenanny, and then write the changeset difference between original MapEdit input and the conflated output back into MapEdit.  This needs to be done without creating any duplicated data or having element ID conflicts during the process.

**Challenges**

* differing OSM schemas used by the two databases
* potential element ID conflicts between the two databases
* write performance for large changesets back into the MapEdit database

**High Level Workflow**

**1)** From the Hootenanny iD "Dataset" view, data is identified for conflation in MapEdit by defining a MapEdit database connection URL.  Once that MapEdit data connection is added as a dataset to Hootenanny, that connection can be reused repeatedly until removed.  This operation doesn't actually ingest any data.

![add-dataset-1b](https://cloud.githubusercontent.com/assets/303724/14965021/f87524a2-1078-11e6-8167-a1d24e4f21de.png)

**2)** From the Hootenanny iD conflation UI, select the specified MapEdit dataset as the reference dataset.

**3)** Select some other dataset that was previously imported into Hootenanny as the secondary dataset.

![conflate-1b](https://cloud.githubusercontent.com/assets/303724/14965018/f86fc8e0-1078-11e6-9284-88c604850145.png)

**4)** Draw a box on the map to represent the AOI you want to conflate within.

![draw-bounds-1b](https://cloud.githubusercontent.com/assets/303724/14965020/f871dc7a-1078-11e6-8ad4-e2d373f52d00.png)

**5)** Conflate the data.

**6)** After conflation is complete, users have a chance to resolve any features marked for review as a result of the conflation (if there were any marked) and view the final output in iD Editor (normal hoot operation).

![review-1b](https://cloud.githubusercontent.com/assets/303724/14965019/f8704d60-1078-11e6-95f9-caa036db4f83.png)

**7)** After all conflation reviews are resolved, users can click the "Export Data" button to have Hootenanny derive an OSM changeset that is the difference between the original input MapEdit reference dataset and the conflated output data and then write that changeset to MapEdit (see caveat below).

![export-1b](https://cloud.githubusercontent.com/assets/303724/14965017/f86c7ac8-1078-11e6-9dd3-ae4f4c2f195c.png)

**CAVEAT**: If any data within the MapEdit database changes within the same AOI being conflated in Hootenanny, the derived changeset will not be allowed to be written back to MapEdit.  This is due to the insurmountable complexity of such a conflict resolution.  If this situation occurs, Hootenanny will display an error message with an explanation, and the entire conflation process involving the MapEdit input dataset will need to be repeated.  Obviously, a sweet spot will need to be discovered between the amount of concurrent MapEdit editing activity per AOI and conflating data from that same AOI externally in Hootenanny.

**Design Decisions**

* A SQL changeset will be generated, instead of an XML .osc file that could be written via the Rails Port web services.  Using a SQL changeset will result in much better performance when the data is written back into MapEdit in larger changesets.  Since the Rails Port has various data consistency checks in place to keep the MapEdit database in a proper state, using a SQL changeset will require additional work by the Hootenanny SQL changeset writer in order to keep the data consistent when written back into MapEdit.  e.g. support if-unused parameter, etc.

**Progress**

To view progress on individual subtasks, view the [Holy Grail Epic.](https://github.com/ngageoint/hootenanny/issues/554) 

You must have [ZenHub](http://www.zenhub.io/) installed in your browser in order to view the issue as an epic in GitHub and see the subtasks underneath the epic (in the past ZenHub was a pain to install in Firefox, so you may want to use Chrome...not sure if that is still the case, though).  In ZenHub, it is easiest to view the subtasks by clicking the "Boards" tab within GitHub, ensuring both the hootenanny and hootenanny-ui repositories are activated from the dropdown on the left hand side of the screen, locating the #554 issue, and then clicking the "Filter by epic" button.  This lays out all the related "holy grail" issues by progress and functional type (core/services/ui).  

If you do not have ZenHub installed, you can see a list of the related tasks by searching for the term "holy grail" in both the hootenanny and hootenanny-ui repositories in GitHub.

**Implementation Details**

**Detailed Workflow**

1) The user interface passes a conflate job request to the web services containing a MapEdit database reference layer, a Hoot API database secondary layer, and an MapEdit database AOI.

2) The web services do some input validation and execute the conflate command.

3) The command streams data from the MapEdit database for the given AOI and conflates it with data from the Hoot  API database that has been cropped in a pre-op.

4)  The conflated data is stored in a new Hoot API database dataset.  One additional tag is added to the output: 

**osm_api_db_source_export_time** - This records the first instant the MapEdit data was queried out.

5) 