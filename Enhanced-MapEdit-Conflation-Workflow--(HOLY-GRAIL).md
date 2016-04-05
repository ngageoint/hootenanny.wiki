While Hootenanny and MapEdit both store OSM data, they use different OSM schemas to accomplish this.  Therefore, no conflation workflow currently exists which allows for data to flow directly between the two systems without involving many extra offline manual steps.  This task focuses on allowing for data sourced from MapEdit to be conflated within Hootenanny and then sent directly back into MapEdit.

High level task outline:

* Query data out of a MapEdit database by bounding box from Hootenanny's iD editor
* Conflate that data inside of Hootenanny's iD editor
* Write an OSM changeset that is the difference between the original MapEdit data and the conflated output back into the MapEdit database from within Hootenanny's iD editor
* If data in the MapEdit database changes for the AOI being conflated in Hootenanny, the conflated changeset diff data will not be allowed to be written back to MapEdit due to the complexity of such a conflict resolution.

View the related epic [here.](https://github.com/ngageoint/hootenanny/issues/554) You must have [ZenHub](http://www.zenhub.io/) installed  in your browser in order to view the issue as an epic and see the subtasks underneath the epic.  If you do not have it installed, you can see a list of the related tasks by searching for the term "(holy grail)" in both the hootenanny and hootenanny-ui repositories.