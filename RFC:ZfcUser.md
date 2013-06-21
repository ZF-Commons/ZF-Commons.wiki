### RFC Status: Work-in-Progress

<!--
RFC Statuses:
* Work-in-Progress - RFC is still being worked on by the RFC Author
* Open for Comments
* Voting
* Accepted
* Declined
-->

RFC Author(s): [Gary Hockin](https://github.com/Spabby), [Kyle Spraggs](https://github.com/SpiffyJr), [Antoine Hedgecock](https://github.com/macnibblet)

## Overview

Since [ZfcUser](https://github.com/ZF-Commons/ZfcUser) has been published, it has been used by many people with many different requirements than originally scoped. As a result PRs have been received that extend the functionality of module in a variety of ways and there's no clear route to getting these features accepted.

This RFC outlines the idea to develop version 2.0 of ZfcUser which takes into account the required features and flexibility of installing them as discussed in various issues and PRs. It is suggested that it would be easier to do this if B/C breaks are introduced which is why the major version number change is required.

ZfcUser 1.0 would continue to exist and be supported.

## ZfcUser 1

It's proposed that the current ZfcUser (and it's dependencies) are branched to 1.0 and a new tag release is made. Existing users of ZfcUser will be encouraged to restrict their version to 1.*.* using Composer (or similar dependency managers). The PR queue will be handled as per the [PR Queue Handling](https://github.com/ZF-Commons/ZF-Commons/wiki/ZfcUser-1.0-to-2.0-PR-queue-handling) document.

## ZfcUser 2

The new module would be split into many more modules to allow any user to only install and maintain the code the actually need to re-use. The base module (ZfcUser) should consist only of interfaces, services, and any required assets (chain adapter, hashing strategies, controller, etc).

The base module should also only contain a *bare minimum* set of features and those features should be implemented with sane defaults. Any additional functionality will be provided by "extension modules". Once an extension module is added there is no option to "disable" the feature the module provides; installing/removing the extension module is synonymous to enabling/disabling a feature.

The base module will also have no data backend; data backends themselves will be supplied by extension modules; eg. ZfcUserZendDb, ZfcUserDoctrine, ZfcUserMyOrm.

An example of the extension modules we imagine being supplied at launch are:
* ZfcUserRememberMe: Provides persistence over multiple sessions via a cookie or similar.
* ZfcUserSocial: Provides the ability to register and login via 3rd party websites (Facebook, Twitter etc).
* ZfcUserForgotPassword: Allows a user to send a link to their email to reset a forgotten password.

## Votes

* Kyle Spraggs: +1
* Gary Hockin: +1
* Rob Allen: +1
* Ryan Mauger: +1
* Evan Coury: +1

## Comments

[Click here](https://github.com/ZF-Commons/ZF-Commons/issues/1) to view comments and discussion for this RFC.