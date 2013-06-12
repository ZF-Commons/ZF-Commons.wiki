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

ZfcUser it not being maintained despite its wide adoption rate because no core members have stepped up to take over maintenance. The primary reasons for this, it seems, is due to the existing architecture, lack of tests, the tight coupling with ``Zend\Db``, and the inability to make backwards compatible breaks. 

This RFC outlines the idea to release a new version (probably version 2.0) of ZfcUser rewritten entirely, so that the core architecture can be changed, and BC breaks introduced. 

The existing ZfcUser module would continue to exist in an unmaintained state.

## Current ZfcUser

It's proposed that the current ZfcUser (and it's dependencies) are "released" as a 1.0.0 tag with only existing pull requests that fix bugs merged. Existing pull requests that extend functionality are refused with the explanation that the project is being "mothballed", and inviting the contributors to apply the functionality to the new project. Existing users of ZfcUser will be encouraged to restrict their version to 1.0.* using Composer (or similar dependency managers).

## ZfcUser2

The new module would be split into many more modules to allow any user to only install and maintain the code the actually need to re-use. The base module (ZfcUser) should consist only of interfaces, services, and any required assets (chain adapter, hashing strategies, controller, etc).

The base module should also only contain a *bare minimum* set of features and those features should be implemented with sane defaults. Any additional functionality will be provided by "extension modules". Once an extension module is added there is no option to "disable" the feature the module provides; installing/removing the extension module is synonymous to enabling/disabling a feature.

The base module will also have no data backend; data backends themselves will be supplied by extension modules; eg. ZfcUserZendDb, ZfcUserDoctrine, ZfcUserMyOrm.

An example of the extension modules we imagine being supplied at launch are:
* ZfcUserRememberMe: Provides persistence over multiple sessions via a cookie or similar.
* ZfcUserSocial: Provides the ability to register and login via 3rd party websites (Facebook, Twitter etc).
* ZfcUserForgotPassword: Allows a user to send a link to their email to reset a forgotten password.

## Votes

* Kyle Spraggs: +1
* Gary Hockin: + 1

## Comments

[Click here](https://github.com/ZF-Commons/ZF-Commons/issues/1) to view comments and discussion for this RFC.