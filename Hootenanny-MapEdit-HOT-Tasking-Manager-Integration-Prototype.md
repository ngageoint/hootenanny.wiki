This is an initial idea about how the integration between the HOT Tasking Manager, MapEdit, and Hootenanny might occur.

**NOTE:** Not a lot is known yet about the internals of the HOT Tasking Manager code, so some of the ideas presented here may not end up being feasible.  We may have to try some of them out before we actually know.

High Level Goals: https://github.com/ngageoint/hootenanny/issues/721

Tasking: https://github.com/ngageoint/hootenanny/issues/1011

#Description

###1) Upload your custom data into Hootenanny that you wish to conflate with MapEdit data.

![hoot_add_dataset](https://cloud.githubusercontent.com/assets/303724/17823462/a3d9279c-662a-11e6-80cb-ec288c34296b.png)

###2) Log into MapEdit, launch the Tasking Manager, and pick a task.  After launching, the Tasking Manager will show the task area with MapEdit data overlayed within.

**ACTION ITEM:** [1013](https://github.com/ngageoint/hootenanny/issues/1013)

![me-osm-login-2](https://cloud.githubusercontent.com/assets/303724/17820348/5dcfddbe-661a-11e6-9d26-fd5692e82c46.png)
![hot-initial-2](https://cloud.githubusercontent.com/assets/303724/17820345/5dc6e59c-661a-11e6-9fc7-32941118f632.png)
![hot-task-selected-2](https://cloud.githubusercontent.com/assets/303724/17820349/5dd1edac-661a-11e6-92c0-aa35a2c2b893.png)

###3) Begin editing in the task area by launching Hootenanny's iD Editor.  
* We'll have a dropdown option available for "Hootenanny iD Editor". (**ACTION ITEM:** [679](https://github.com/ngageoint/hootenanny/issues-ui/679))
* Hoot will auto-ingest the MapEdit data from the task area and show it overlayed within the task area (use your imagination, I didn't draw the task area on the hoot iD image). (**ACTION ITEM:** [680](https://github.com/ngageoint/hootenanny/issues-ui/680))  
* The MapEdit layer will be set and locked as the primary conflation layer.  
* Select your previously uploaded custom data layer as the secondary layer.
* UI will show overlap (or lack thereof) between input datasets and warn if there is none. (**ACTION ITEM:** [672](https://github.com/ngageoint/hootenanny-ui/issues/672))  
* Hoot's display remains fixed on the task area, regardless of the data loaded, so you can see what overlap your custom data has with the task area (use your imagination...not shown in pic). 

Other Action Items:
* [678](https://github.com/ngageoint/hootenanny-ui/issues/678)
* [683](https://github.com/ngageoint/hootenanny-ui/issues/683)
* [1016](https://github.com/ngageoint/hootenanny/issues/1016)

![hot-start-mapping-2](https://cloud.githubusercontent.com/assets/303724/17820347/5dc96a60-661a-11e6-9513-b8b33d9459d9.png)
![hoot-conflate](https://cloud.githubusercontent.com/assets/303724/17820342/5dc0bf8c-661a-11e6-9fcd-f45cebc6ec37.png)

###4) Conflate the data layers.
**ACTION ITEMS:** 
* [671](https://github.com/ngageoint/hootenanny/issues/671)
* [769](https://github.com/ngageoint/hootenanny/issues/769)
* [869](https://github.com/ngageoint/hootenanny/issues/869)

###5) Review any matches Hootenanny has flagged, make manual edits to resolve the conflicts, and finish the conflation job.

![hoot-review](https://cloud.githubusercontent.com/assets/303724/17820344/5dc6d03e-661a-11e6-9ab8-661259822a0e.png)
![hoot-save](https://cloud.githubusercontent.com/assets/303724/17820343/5dc41218-661a-11e6-9b25-75c28c945ea1.png)

###6) Save the conflated data back into MapEdit. 
* This generates a changeset which is the difference between the conflated layer and the original MapEdit data within the task area and saves that changeset to MapEdit.  
* If the conflated data ends up being very large, despite picking a smaller task area, we'll have to write multiple changesets through the MapEdit web service.  If that is too slow, then it can be done directly with SQL, which is how MapEdit conflation currently works within Hoot (it might end up being an either/or type of thing).
* If you encounter any conflicts with MapEdit when saving the data, resolve those conflicts inside Hoot's iD Editor and resubmit the conflated data changeset to MapEdit. (**ACTION ITEM:** [682](https://github.com/ngageoint/hootenanny/issues/682))
**ACTION ITEMS:** 
* [684](https://github.com/ngageoint/hootenanny-ui/issues/684)
* [716](https://github.com/ngageoint/hootenanny/issues/716)

![hoot-save-alt-2](https://cloud.githubusercontent.com/assets/303724/17820346/5dc916e6-661a-11e6-8e71-8545166e5115.png)

###7) Finally, update your mapping task status in the Tasking Manager.

![hot-update-task](https://cloud.githubusercontent.com/assets/303724/17823822/959d24ba-662c-11e6-8af1-cd69df8c503d.png)

#Updated Data Flow and Context Diagrams



![step1](https://cloud.githubusercontent.com/assets/6191659/18487620/f3fd346e-79c3-11e6-960c-2eb90053bcf0.png)
![step2](https://cloud.githubusercontent.com/assets/6191659/18487621/f41418f0-79c3-11e6-8d51-b3a6c085b4fd.png)
![step3](https://cloud.githubusercontent.com/assets/6191659/18487625/f41cb816-79c3-11e6-8ee2-fcebfaf5a84a.png)
![step4](https://cloud.githubusercontent.com/assets/6191659/18487622/f41a1778-79c3-11e6-827c-e522ce8734dc.png)
![step5](https://cloud.githubusercontent.com/assets/6191659/18487623/f41a2dd0-79c3-11e6-8e7a-4d94d751a6cf.png)
![step6a](https://cloud.githubusercontent.com/assets/6191659/18487624/f41a74fc-79c3-11e6-858a-1da4d85647b5.png)
![step6b](https://cloud.githubusercontent.com/assets/6191659/18487627/f429d096-79c3-11e6-8ce6-460a41cef421.png)
![step7](https://cloud.githubusercontent.com/assets/6191659/18487626/f4244aa4-79c3-11e6-8483-b6886ba35cc7.png)

##TODO:

The tasking for these will fall under https://github.com/ngageoint/hootenanny/issues/1011.

**Step #1**

* done; capability already exists in hoot

**Step #2**

* capability already exists in NOME with OOB HOT configured with ME
* **mapedit devops task todo:**  need a test ME instance (might not need the full database); I don't think we'll need to make ME changes for this, so won't actually need the code deployed to the development environment.
* **hoot devops task todo:**  HOT dev test env integrated with hoot build as an option; I believe we'll have to customize our own version of HOT for this, so likely will need to deploy the code in our development environment.

**Step #3**

* **hoot ui task todo:** need to show the credentials of the logged in me user in the hoot ui
* **hoot ui task todo:** need to investigate how to change the hooks in hot that send the poly overlay, etc. to ME over to sending them to hoot
* **hoot services task todo:** need to trigger the import of ME data in the task area into hoot core when the overlay comes in (could require some core changes too)
* **hoot core task todo:** the current OSM API db reader is inefficient; improve it

**Step #4**

* **hoot ui task todo:** solve customer data display complaints
* **hoot ui task todo:** explicitly show any overlap or lack of overlap between the two datasets; warn if there's no overlap at all or a very small one

**Step #5**

* done; capability already exists in hoot

**Step #6 (both)**

* **hoot ui task todo:** need to pass the user id on the save to the web service
* **hoot services task todo:** need to pass the user id correctly to the core
* **hoot ui task todo:** good error handling when there are changeset conflicts (may be difficult, since we don't have a direct link to ME to display its data in real time)

**Step #6a**

* **hoot core task todo:** need to add capability to write an xml changeset(s) via ME web service (only sql changeset writing to the ME db exists right now)

**Step #6b**

* **hoot core task todo:** need to remove save race condition with customized sql transaction

**Step #7**

* done; capability already exists in NOME with OOB HOT configured with ME
* see tasks from step 1

##Data Flow Notes

* Its a little counterintuitive that in step #3 we pull the data from MapEdit into hoot and then have iD display it from the hoot database, rather than pulling it from the ME database.  However, the ME data must go into the hoot database in order to be conflated, so if the data is in the hoot database already and we display it from the ME database then we could have two conflicting data sources being prevented to the user.  A downside is that if there is a changeset write conflict when writing data back into MapEdit, to show the conflict data to the user we'd have to pull the entire conflate AOI from ME back into hoot and redisplay...instead of having iD just pull down the conflicting data incrementally based on the current pan location (normal iD operation).

* Step 6a and 6b are separated b/c the writing XML changesets back into ME approach is a simpler workflow, but may have performance implications for larger conflated datasets.  If we use HOT to keep our conflate AOI's small, then this may not end up being an issue.  Hoot already has implemented, however, the capability to write changesets directly with SQL.  This approach is faster than writing XML changesets, but forfeits the optimistic locking of the XML changeset writing approach.  There are conflict checks in place in hoot with this approach, but there are not completely robust.  ngageoint/hootenanny#716 attempts to alleviate this problem.  So, the final solution may end up involving only using step 6a OR 6b and not both of them...not sure yet.