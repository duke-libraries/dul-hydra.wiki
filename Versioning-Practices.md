Our basic practice should follow the [versioning patterns of RubyGems](http://guides.rubygems.org/patterns/):

* Major: x.0.0
* Minor: 0.x.0
* Patch: 0.0.x

Version 1.0.0 shall be considered the initial release for production use.

## Pre-release versions

Subsequent to a numbered x.x.x release, the version number in the master branch should be changed to the next patch-level version number followed by `.pre`.  For example, after the release of version `1.2.0`, the version in master should be changed to `1.2.1.pre`.  The `.pre` suffix should be removed prior to releasing the next version.

## Release candidate versions

In certain circumstances it may be useful to create a "release candidate" release.  These releases should have a version suffix `.rcX`, where `X` is an integer starting with 1 for the first release candidate version.

## Tagging

Releases intended for production deployment must be tagged. It may be advisable to always tag x.x.x releases.  Pre-releases should not normally be tagged.  Release candidates may be tagged.

## Dependencies

In this context, "dependencies" means gems explicitly required in the project Gemfile.

* Upgrade to existing dependencies: Patch-level release
* Addition of new dependencies: Minor release
