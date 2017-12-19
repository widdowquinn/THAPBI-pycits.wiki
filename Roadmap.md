# Introduction

Plans and guidelines for the project will be provided on this page

## Versioning

### A single version number for the complete classifier

We are designing a single tool for classification that comprises a reference database and the software to assign species identities to sequenced reads, on the basis of that database. The classification task is dependent on (and is affected by changes to) both the database and the software, so versioning will be applied collectively to both the database and the software.

### Semantic versioning

We will use Semantic Versioning 2.0.0, as defined at <https://semver.org/> for versioning this package/database.

We will follow semantic versioning guidelines for when to bump/update version numbers and text. Key points are reproduced below:

* Once a versioned package has been released, the contents of that version MUST NOT be modified. Any modifications MUST be released as a new version.
* Major version zero (0.y.z) is for initial development. Anything may change at any time. The public API should not be considered stable.
* Version 1.0.0 defines the public API. The way in which the version number is incremented after this release is dependent on this public API and how it changes.
* Patch version Z (x.y.Z | x > 0) MUST be incremented if only backwards compatible bug fixes are introduced. A bug fix is defined as an internal change that fixes incorrect behavior.
* Minor version Y (x.Y.z | x > 0) MUST be incremented if new, backwards compatible functionality is introduced to the public API. It MUST be incremented if any public API functionality is marked as deprecated. It MAY be incremented if substantial new functionality or improvements are introduced within the private code. It MAY include patch level changes. Patch version MUST be reset to 0 when minor version is incremented.
* Major version X (X.y.z | X > 0) MUST be incremented if any backwards incompatible changes are introduced to the public API. It MAY include minor and patch level changes. Patch and minor version MUST be reset to 0 when major version is incremented.

### Version definition

The version number will be maintained in the Python package's `__init__.py` file. This single version number will apply to both the database and the package.
