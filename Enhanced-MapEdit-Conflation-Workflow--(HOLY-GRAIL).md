**Summary**

While Hootenanny and MapEdit both store OSM data, they use different OSM schemas to accomplish this.  Therefore, no conflation workflow currently exists within iD Editor which allows for data to flow directly between the two systems.  Additionally, no mechanism currently exists to write the changeset difference between pre-conflated input and post-conflated output back into MapEdit in order to avoid writing duplicated OSM data back into it.  This task focuses on allowing for data sourced from MapEdit to be conflated within Hootenanny and then sent directly back into MapEdit.

**Workflow**

* First, from the Hootenanny iD dataset view, ingest data from MapEdit by defining a MapEdit database connection and custom AOI to allow for querying data out of MapEdit by bounding box and into Hootenanny as a dataset.
* Next, from the Hootenanny conflation UI select the ingested MapEdit dataset as the primary dataset and conflate with any other secondary dataset inside of Hootenanny's iD editor.
* After conflation, Hootenanny will store the conflated data output within the Hootenanny OSM database (as it does for all conflated output currently).
* In addition, Hootenanny will also automatically derive an OSM changeset that is the difference between the input datasets and the conflated output data.
* Finally, after conflation the OSM changeset diff data will be automatically written back to the MapEdit database by Hootenanny.

**CAVEAT**: If any data in the MapEdit database changes within the AOI for the data being conflated by Hootenanny, the conflated changeset diff data will not be allowed to be written back to MapEdit due to the insurmountable complexity of such a conflict resolution.  In this situation, the entire conflation process would have to be repeated, beginning at the first step.  Obviously, a sweet spot will need to be found between the amount of concurrent MapEdit editing activity per AOI and conflating data from that same AOI externally in Hootenanny.

**Tasking**

View the related github epic [here.](https://github.com/ngageoint/hootenanny/issues/554) 

You must have [ZenHub](http://www.zenhub.io/) installed in your browser in order to view the issue as an epic in github and see the subtasks underneath the epic.  If you do not have it installed, you can see a list of the related tasks by searching for the term "(holy grail)" in both the hootenanny and hootenanny-ui repositories in github.  If you do have ZenHub, it is easiest to view the subtasks by clicking the "Boards" tab within ZenHub, ensuring both the hootenanny and hootenanny-ui repositories are activated, finding the #554 issue, and then clicking the "Filter by epic" button.  This lays out all the related issue by progress and functional type (core/services/ui).