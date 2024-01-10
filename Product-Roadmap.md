# Product Roadmap

## v0.1.0 - Pilot - Basic Bucket and Object Management

* [x] OIDC Authentication support
  * [x] IDIR and (nominal) Basic BCeID authentication support
* [x] Basic Bucket lifecycle support
  * [x] Permission and user management
  * [x] List buckets
  * [x] Add any S3 compatible bucket
  * [x] Edit/configure buckets
* [x] Basic Object lifecycle support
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

## v0.2.1 - COMS Metadata Alignment

* [x] Align with coms-* metadata key change
* [x] Implements COMS v0.4.2 level functionality

## v0.3.0 - Version Management

* [x] Clean up notification pop-up success/failure messages (toast notifications)
* [x] Basic object versioning support
  * [x] Update existing objects with new versions
  * [x] Download specific object version
* [x] Update an existing object and version management
* [x] Handle navigation away from long uploads
* [x] Clean up experience when adding multiple users in permission management at once
* [x] Implements COMS v0.5.0 level functionality

## v0.4.0 - Metadata and Tagging

* [x] Basic Metadata and Tagging support
  * [x] Add metadata/tags to objects and versions
  * [x] Ad-hoc metadata/tag editing
  * [x] Privacy-masked reverse-search discoverability support
  * [x] Metadata and tag filtering in object list
* [x] Allow bucket managers to delete buckets from database
* [x] Implements COMS v0.6.0 level functionality

## v0.5.0 - Synchronization and Usability Improvements

* [x] Buttons to initiate synchronization
* [x] Simplify bucket configuration process
* [x] Additional accessibility requirements and minor UI improvements
* [x] Implements COMS v0.7.0 level functionality

From usability research results: prepare options for "hierarchy" of files (for next release)

## v0.6.0 - Nested Buckets

* [x] Bucket tree view to mirror a folder hierarchy
* [x] Easier workflow to create nested buckets
* [x] Various Usability improvements
  * [x] Improved warning messages
  * [x] Add multiple users' permissions with fewer clicks
  * [x] CSS inheritance fixes and a better layout on smaller screens

## v0.7.0 - Pagination, Last Sync Date and Magic Invite

* [ ] Complete COMS Pagination on BCBox
* [ ] Provide visibility into last synchronization date
* [ ] Investigate Magic Invite

## TBD - Feature ideas only - subject to further feedback

* [ ] TBD Investigate process for requesting and granting access to BCBox
* [ ] Set specific object version as latest
* [ ] Manage files as a bundle:
* [ ] Apply permissions to many files at once - multi-file permissions
* [ ] Work with objects in a group - multi-file tagging
* [ ] Provide custom metadata template (BCGov standards)
* [ ] Temporary timed storage
* [ ] Guarantee categorization of an object on upload
* [ ] Upload visual indicator to show that upload is in progress for each file
* [ ] Log any sharing that is happening on an object
* [ ] Usage/Download statistics on objects
* [ ] Hard delete
* [ ] Access to private objects without a BCeID
* [ ] Apply record management tags on objects
* [ ] Add users to a bucket in bulk
* [ ] Further access control capabilities -  Role-based_Group Permissions
* [ ] Object lock on files
* [ ] Get metadata on objects into the BC Data Catalogue
* [ ] Auditing capabilities on files for bucket admins
* [ ] Find deleted documents
* [ ] Highlight recent uploads to the object list of BCBox
* [ ] Use spell check or soundex on tags to avoid duplication
* [ ] Provide statistics on tags that are in play
* [ ] Records management connect to ERDMS
