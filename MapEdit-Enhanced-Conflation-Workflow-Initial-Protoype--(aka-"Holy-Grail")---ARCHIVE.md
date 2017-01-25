**ARCHIVED**

**The current focus for holy grail related with is integration between Hootenanny, MapEdit, and the Tasking Manager: https://github.com/ngageoint/hootenanny/issues/1011**

**As of 6/13/16, the initial prototype for the effort described on this page has been merged into the develop GitHub branch.  Therefore, certain documentation on this page has been superceded by the official documentation in the "Conflating OSM API Database Data" section of the Hootenanny User Interface Guide.  This page will remain as a location to suggest future improvements to the conflation workflow as well as share technical details of its implementation.**

**Summary**

While Hootenanny and MapEdit both store OSM data, they use different database schemas to accomplish this due to the fact the two systems are used for different primary purposes (editing vs conflation).  Therefore, no conflation workflow currently exists within iD Editor which allows for data to flow directly between the two MapEdit and Hootenanny.  What is needed is a mechanism to read data from MapEdit, conflate it with other data in Hootenanny, and then write the changeset difference between the original MapEdit input and the conflated output back into MapEdit. This needs to be done without creating any duplicated data or having element ID conflicts during the process.  This effort focuses on achieving these goals.  It strives to keep the implementation as simple as possible for the initial prototype to elicit feedback and prevent a lengthy initial development time.  After the initial prototype is complete, then the application can be further refined as needed. 

slides: https://github.com/ngageoint/hootenanny/files/328280/MapEdit-Enhanced-Conflation-Workflow-6-13-14-v2.pptx

prototype progress: [Holy Grail Prototype Epic.](https://github.com/ngageoint/hootenanny/issues/554) 

suggested future enhancements: [Holy Grail Enhancements Epic.](https://github.com/ngageoint/hootenanny/issues/721) 

**Challenges**

* differing database schemas used by the two databases
* potential element ID conflicts between the two databases
* write performance for large changesets back into the MapEdit database
* data consistency
* authentication

**User Authentication**

For the initial prototype, Hootenanny will simply contain a single, configurable set of MapEdit credentials in its configuration file.  The disadvantage to storing a single set of credentials is that all MapEdit changesets made from within Hootenanny will be tied to a single user account (see To Be Improved Upong section).  

**High Level Workflow**

**1)** From the Hootenanny iD conflation UI, select the specified MapEdit dataset as the reference dataset.

**2)** Select some other dataset that was previously imported into Hootenanny as the secondary dataset.

![conflate-1b](https://cloud.githubusercontent.com/assets/303724/14965018/f86fc8e0-1078-11e6-9284-88c604850145.png)

**3)** Conflate the data.  For both the MapEdit and Hootenanny sourced data, conflation only occurs within the defined AOI.

**4)** After conflation is complete, users have a chance to resolve any features marked for review as a result of the conflation (if there were any marked) and view the final output in iD Editor (normal hoot operation).

![review-1b](https://cloud.githubusercontent.com/assets/303724/14965019/f8704d60-1078-11e6-95f9-caa036db4f83.png)

**5)** After all conflation reviews are resolved, users can click the "Export Data" button to have Hootenanny derive an OSM changeset that is the difference between the original input MapEdit reference dataset and the conflated output data.  Hootenanny will automatically write that changeset back into MapEdit (see caveat below).

![export-1b](https://cloud.githubusercontent.com/assets/303724/14965017/f86c7ac8-1078-11e6-9dd3-ae4f4c2f195c.png)

**CAVEAT**: If any data within the MapEdit database changes within the same AOI being conflated in Hootenanny, the derived changeset will not be allowed to be written back to MapEdit.  This is due to the insurmountable complexity of such a conflict resolution.  If this situation occurs, Hootenanny will display an error message with an explanation, and the entire conflation process involving the MapEdit input dataset will need to be repeated.  Obviously, a sweet spot will need to be discovered between the amount of concurrent MapEdit editing activity per AOI and conflating data from that same AOI externally in Hootenanny.

**Progress**

To view progress on individual subtasks for the prototype, view the [Holy Grail Prototype Epic.](https://github.com/ngageoint/hootenanny/issues/554) 

To view progress on individual subtasks for enhancements beyond the initial prototype, view the [Holy Grail Enhancements Epic.](https://github.com/ngageoint/hootenanny/issues/721) 

You must have [ZenHub](http://www.zenhub.io/) installed in your browser in order to view the issue as an epic in GitHub and see the subtasks underneath the epic (in the past ZenHub was a pain to install in Firefox, so you may want to use Chrome...not sure if that is still the case, though).  In ZenHub, it is easiest to view the subtasks by clicking the "Boards" tab within GitHub, ensuring both the hootenanny and hootenanny-ui repositories are activated from the dropdown on the left hand side of the screen, locating the #554 issue, and then clicking the "Filter by epic" button.  This lays out all the related "holy grail" issues by progress and functional type (core/services/ui).  

If you do not have ZenHub installed, you can see a list of the related tasks by searching for the term "holy grail" in both the hootenanny and hootenanny-ui repositories in GitHub.

**Implementation Details**

**Design Decisions**

* A SQL changeset will be generated, instead of an XML .osc file that could be written via the Rails Port web services back into MapEdit.  Using a SQL changeset will result in much better performance when the data is written back into MapEdit in larger changesets.

* In the initial design, element versions are being incremented during the changeset sql generation.  However, consider not them during this operation.  Doing it that way presents challenges, but may be a better way to update the MapEdit database.  Also, not incrementing the versions should get rid of the race condition described in the "Concerns" section below.

**Detailed Workflow**

**1)** After a user has selected a MapEdit layer and a hoot layer, then the user interface passes a conflate job request to the web services containing the MapEdit database as reference layer, a Hoot API database as secondary layer, and the AOI to conflate within.

**2)** The web services do some input validation and execute the core conflate command aynchronously (error thrown if the MapEdit layer is not the reference layer).

**3)** The conflate command streams data from the MapEdit database for the AOI of the secondary dataset and conflates it with secondary Hoot API database dataset that has been previously cropped to a desired AOI.

**4)**  The conflated data is stored in a new Hoot API database dataset.  One additional tag is added to the output: **osm_api_db_source_export_time**.  This records the instant the MapEdit data was queried out of the source system.

**5)** The user interface continually polls the web services for the results of the conflation job, and when that job completes, the user is then able to view the conflated data.  The user interface uses the review based web services to interactively show reviews to the user (normal hoot operation).

**6)** At which time the user has finished making reviews and is ready to export the results back into the same MapEdit database that the referenced data was sourced from, they can initiate this with the export operation in the user interface.  Upon export, the user interface sends to the web services the requested layer to be exported (the conflated data in the Hoot API database) and a target location to write the data to (the MapEdit database).

**7)** The web services do some input validation and execute a series of hoot changeset related commands asynchronously that have been added to a new script.

**8)** The first hoot command executed is the derive-changeset command.  The command gets the target AOI by looking at the bounds of the referenced conflated layer to be exported from the Hoot API database.  It then streams in data from both the MapEdit database and the conflated Hoot API database for the given AOI and writes a temporary SQL changeset file that is the difference between the two sets of data.

**9)** Next, the apply-changeset command is executed.  It is passed the path of the temporary SQL changeset file and the target MapEdit database.  It will first execute a query that checks to see if any changesets exist in the MapEdit database that were created time after the time recorded in the **osm_api_db_source_export_time** tag in the conflated data and also intersect with the AOI of the conflated data.  If so, conflicts exist, and an error is immediately thrown from the command back to the web service.  If no conflicts exist, then the command will write the changeset back into the MapEdit database within a database transaction.

**10)** The user interface continually polls the web services for the status of the export job.  If the job fails, an error message is prominently shown to the user.  If not, a successful export message is shown. 

**To Be Improved Upon**

**Authentication**

The disadvantage to using a single set of MapEdit credentials within Hootenanny is that there will be no way to know what user wrote the changeset for the conflated data from Hooteannny into MapEdit.

A future workflow could involve using MapEdit's OAuth to authenticate a MapEdit user inside Hootenanny.  Only after authentication into MapEdit, then, would a Hootenanny user be allowed to read or write MapEdit data.  This workflow could take significant time to implement, so is not being used for the initial prototype.

**Data Conflicts**

Even with the changeset bounds check in the final workflow step, there is a potential race condition in that data within the AOI can be modified in MapEdit just before the changeset write begins.  This would cause the conflated data changeset write to overwrite those later MapEdit changes, since changesets are written as direct SQL statements and don't have the benefit of the Rails Port database transaction that occurs with an XML changeset write via the OSM web service.  There is a very small window in which this overwrite can occur, and it should be a pretty rare occurrence.  Regardless, it needs to be eliminated.

Additionally, obviously the conflict detection is predicated on changeset bounds being properly written for all changesets in the MapEdit database.  For any changesets written through the Rails Port this will always correctly happen.  For changesets written via SQL, this can't be guaranteed when SQL changesets are written outside of Hootenanny code (if that actually ever occurs).

So, to eliminate the race condition and the need to query against changeset bounds another solution is needed (also eliminates the osm_api_db_source_export_time tag).  It will likely involve not updating element version when the changeset is written back to MapEdit.  This solution will be investigated once the initial prototype is complete.

**Items Brought Up During 5/12/16 Discussion**

* Making it clear that changesets written back into MapEdit come from Hootenanny in the prototype - will make this change by adding a changeset tag that indicates hoot wrote the changeset - **DONE**

* **JOSM validation** - This is done in the current MapEdit conflation workflow.  Two ideas proposed were to do it inside Hootenanny or do it manually as cleanup after a changeset is written from Hootenanny to MapEdit.  The latter is the simpler path forward and is what will be done unless there is a pressing need to do JOSM validation within Hootenanny (assuming its possible).

* **data types being conflated** - Questions were raised about how to conflate only certain types of data coming from MapEdit.  This should be able to be accomplished by properly configuring the Hootenanny advanced options prior to conflation.  If the advanced options currently available don't meet the needs of MapEdit conflation for some reason, then they may have to be enhanced.
