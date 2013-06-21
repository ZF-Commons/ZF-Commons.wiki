# ZfcUser Migration from 1.0 to 2.0

The following assumes you have read the [ZfcUser 2.0 RFC](https://github.com/ZF-Commons/ZF-Commons/wiki/RFC:ZfcUser).

ZfcUser is undergoing a rewrite for version 2.0 to address several architectural issues present in version 1.0. As part of this process, all pull requests are going to be reviewed on a case by case basis and merged or closed depending on the scope of the pull request. Version 1.0 will be branched and maintained via security/big fixes for the lifetime of the project and our development resources will be concentrated on the 2.0 branch

##Handling the current pull request queue:

Pull requests will be reviewed based on the following criteria:

* Pull requests which are outside the scope of ZfcUser 1.0 and could be implemented as a separate extension module will be closed. 
* Pull requests which are feature candidates for ZfcUser 2.0 will be merged to 1.0 and added to 2.0.
* Bug and security pull requests will continue to be accepted for the lifetime of 1.0.

### Note
The current ZfcUser issue queue is rather large so after responding to an issue it will be closed. This is done so in order to clean up the queue and determine which issues are still active. If you still have comments or questions please reopen the issue!