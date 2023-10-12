
Perform the following user operations to test for regression:

## File uploads

* Upload small files (~5 MB)
* Upload medium files (~500 MB)
* Upload large files (5GB+)

## File search

Search for objects within the bucket using the following criteria:
* Metadata
* Tags
* File name

## List of files in bucket

Test pagination:
* Show 10/20/50 files per page
* Scroll between pages

## File operations

Attempt the following operations on **files** with and without the required permissions:

READ
* Open BCBox share link

UPDATE
* Add/remove tags and metadata

DELETE
* Delete an object

MANAGE
* Add/remove user permissions

UPDATE
* Toggle public links

### Share links

* Open direct public file link (for public files)
* Open BCBox share link (for non-public files)


## Bucket operations

Attempt the following operations on **buckets**, with and without the required permissions:

READ
* Open bucket link

UPDATE
* Change bucket, bucket name, endpoint

DELETE
* Delete bucket

UPLOAD
* Upload files to bucket

MANAGE
* Add/remove users
* Add/remove permissions on existing users

## Sync

Attempt the following operations, with and without READ permissions on the bucket/object:

* Submit bucket sync request
* Submit object sync request

## File versioning

Attempt the following operations on a versioned S3 bucket:

* View and download all versions
* Edit tags/metadata for a specific version
* Delete a specific version

## Sharing

* Access public file without login
* Access non-public file without login
