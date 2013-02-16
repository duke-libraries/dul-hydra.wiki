Our basic practice should follow the [versioning patterns of RubyGems](http://guides.rubygems.org/patterns/):

* Major: x.0.0
* Minor: 0.x.0
* Patch: 0.0.x

Version 1.0.0 shall be considered the initial release for production use.

## Tagging

* Major and minor releases - always
* Patch releases - optional

## Dependencies

* Upgrade to existing dependencies: Patch-level release
* Addition of new dependencies: Minor release

## Pre-releases

A pre-release version should have a suffix of the form `.pre.x`, where x is a non-zero integer.