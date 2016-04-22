**Summary**

While Hootenanny and MapEdit both store OSM data, they use different OSM schemas to accomplish this.  Therefore, no conflation workflow currently exists within iD Editor which allows for data to flow directly between the two systems.  What is needed is a mechanism to write the changeset difference between unconflated MapEdit input and post-conflated output back into MapEdit without creating any duplicated data during the process.  This task focuses on allowing for data sourced from MapEdit to be conflated within Hootenanny and the difference be sent directly back into MapEdit.

**Workflow**

* First, from the Hootenanny iD dataset view, data is ingested from MapEdit by defining a MapEdit database connection and an AOI.  Data from that AOI is queried out of MapEdit and into Hootenanny as a dataset.

* Next, from the Hootenanny iD conflation UI, select the ingested MapEdit dataset as the primary dataset and conflate with any other secondary dataset previously imported into Hootenanny from a non-MapEdit data source.

* After conflation, Hootenanny will automatically derive an OSM changeset that is the difference between the original input MapEdit dataset and the conflated output data.

* Finally, after conflation, the derived OSM changeset will be automatically written back to the MapEdit database by Hootenanny if no data in the same AOI within the MapEdit database has changed since the MapEdit data was originally ingested out of MapEdit and into Hootenanny (see more details in caveat below).

**CAVEAT**: If any data in the MapEdit database changes within the same AOI as the changeset derived for the conflated output data created Hootenanny, that changeset will not be allowed to be written back to MapEdit.  This is due to the insurmountable complexity of such a conflict resolution.  If this situation occurs, the entire conflation process involving the MapEdit input dataset will need to be repeated.  Obviously, a sweet spot will need to be discovered between the amount of concurrent MapEdit editing activity per AOI and conflating data from that same AOI externally in Hootenanny.

**Design Decisions**

* A SQL changeset will be generated, instead of an XML .osc file that could be written via the Rails Port web services.  Using a SQL changeset will result in much better performance when the data is written back into MapEdit.  However, since the Rails Port has various data consistency checks in place to keep the MapEdit database in a proper state, using a SQL changeset will require additional work to keep the data consistent when written back into MapEdit.  e.g. if-unused parameter, etc.

**Progress**

To progress on individual subtasks, view the [Holy Grail Epic.](https://github.com/ngageoint/hootenanny/issues/554) 

You must have [ZenHub](http://www.zenhub.io/) installed in your browser in order to view the issue as an epic in GitHub and see the subtasks underneath the epic (in the past ZenHub was a pain to install in Firefox, so you may want to use Chrome...not sure if that is still the case, though).  In ZenHub, it is easiest to view the subtasks by clicking the "Boards" tab within GitHub, ensuring both the hootenanny and hootenanny-ui repositories are activated from the dropdown on the left hand side of the screen, locating the #554 issue, and then clicking the "Filter by epic" button.  This lays out all the related "holy grail" issues by progress and functional type (core/services/ui).  

If you do not have ZenHub installed, you can see a list of the related tasks by searching for the term "holy grail" in both the hootenanny and hootenanny-ui repositories in GitHub.