## v1.0.0 - Public Folders; Storage Synchronization; BCSC authentication

* [x] Public Folders feature
* [x] BC Services Card login
* [x] Folder permission inheritance
* [x] Recursive permission management and sync actions
* [x] Auto-syncing behaviour to populate existing files and folders
* [x] Updated user-interface components
* [x] Security scanning CI/CD integration
* [x] Share folders/files with all IDIR users
* [x] IDIR MFA support

## v0.8.0 - Invite Links improvements; Recycle Bin, bulk operations

* [x] Additional accessibility improvements (tabbing)
* [x] Add users to a bucket in bulk
* [x] Add additional permissions to Magic Invite
* [x] Bucket/folder terminology improvements
* [ ] ~~Improve transition behaviour~~
* [x] Emails from Magic Invite
* [ ] ~~Apply permissions to many files at once - multi-file permissions~~
* [ ] ~~Manage/Share files as a bundle better (public) (Public user access to File Details?)~~
* [x] Global recycle bin (where object-storage versioning is supported)
* [x] Ability to restore previous versions using new `copyVersion` COMS endpoint
* [x] Ability to hard-delete files
* [x] Reuse filenames that were previously deleted
* [x] Modal style improvements

## v0.7.0 - Invite Links, Pagination and Synchronization Dates

* [x] Add support for paginated object listing
* [x] Provide visibility into last synchronization date and last version modified date
* [x] Implement Magic Invite flow for deferred resource access granting

## v0.6.0 - Nested Buckets

* [x] Bucket tree view to mirror a folder hierarchy
* [x] Easier workflow to create nested buckets
* [x] Various Usability improvements
  * [x] Improved warning messages
  * [x] Add multiple users' permissions with fewer clicks
  * [x] CSS inheritance fixes and a better layout on smaller screens

## v0.5.0 - Synchronization and Usability Improvements

* [x] Buttons to initiate synchronization
* [x] Simplify bucket configuration process
* [x] Additional accessibility requirements and minor UI improvements
* [x] Implements COMS v0.7.0 level functionality

From usability research results: prepare options for "hierarchy" of files (for next release)

## v0.4.0 - Metadata and Tagging

* [x] Basic Metadata and Tagging support
  * [x] Add metadata/tags to objects and versions
  * [x] Ad-hoc metadata/tag editing
  * [x] Privacy-masked reverse-search discoverability support
  * [x] Metadata and tag filtering in object list
* [x] Allow bucket managers to delete buckets from database
* [x] Implements COMS v0.6.0 level functionality

## v0.3.0 - Version Management

* [x] Clean up notification pop-up success/failure messages (toast notifications)
* [x] Basic object versioning support
  * [x] Update existing objects with new versions
  * [x] Download specific object version
* [x] Update an existing object and version management
* [x] Handle navigation away from long uploads
* [x] Clean up experience when adding multiple users in permission management at once
* [x] Implements COMS v0.5.0 level functionality

## v0.2.1 - COMS Metadata Alignment

* [x] Align with coms-* metadata key change
* [x] Implements COMS v0.4.2 level functionality

## v0.2.0 - MVP - Core Basic Object Management and Sharing

* [x] Validate incoming bucket credentials
* [x] Basic object filename search support
* [x] Improve BCBox documentation
  * [x] Implement landing home page
  * [x] BCeID communications and materials reviewed by IDIM
  * [x] Workable user manual and installation documentation
* [x] UI Design/Accessibility guideline alignment
* [x] Thorough QA and tech debt cleanup
  * [x] Enforce Read permission bindings in permission modal
  * [x] 50% code coverage on Store unit tests
  * [x] Performance review
* [x] Implements COMS v0.4.1 level functionality

## v0.1.0 - Pilot - Basic Bucket and Object Management

* [x] OIDC Authentication support
  * [x] IDIR and (nominal) Basic BCeID authentication support
* [x] Basic Bucket life cycle support
  * [x] Permission and user management
  * [x] List buckets
  * [x] Add any S3 compatible bucket
  * [x] Edit/configure buckets
* [x] Basic Object life cycle support
  * [x] Permission and user management
  * [x] List objects
  * [x] Multi-object upload support
  * [x] Object details support
  * [x] Download single object
  * [x] Soft delete object support
* [x] Object sharing support
  * [x] Public toggle
  * [x] QR code and static URL support (both COMS and BCBox targets)
* [x] Thorough QA and tech debt review
* [x] Implements COMS v0.4.0 level functionality
