# ZfcUser Migration from 1.0 to 2.0

The following assumes you have read the [ZfcUser 2.0 RFC](https://github.com/ZF-Commons/ZF-Commons/wiki/RFC:ZfcUser).

ZfcUser is undergoing a rewrite for version 2.0 to address several architectural issues present in version 1.0. As part of this process, all pull requests are going to be reviewed on a case by case basis and merged or closed depending on the scope of the pull request. Version 1.0.0 will be branched and maintained via security/big fixes for the lifetime of the project (currently indefinite).

Pull requests will be reviewed based on the following criteria:
* Pull requests which are outside the scope of ZfcUser 1.0 will be closed.
    * ZfcUser's core module is intended to be a very slim and basic user implementation.
    * Examples of PR's which are outside the scope include backend support or large features such as remember me support which are better suited as an extension module.
* Pull requests which are feature candidates for ZfcUser 2.0 will be merged to 1.0 and added to 2.0.
* No new feature pull requests will be accepted for the 1.0.0 branch after 2013-06-14.
* Bug/security pull request will continue to be accepted for the lifetime of 1.0.0.