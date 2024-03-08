# My Buckets

This page outlines the features of My Buckets. Buckets are S3 object storage containers. 

## Table of Contents

- [Navigation](#navigation)
- [Configure bucket](#configure-bucket)
- [Configure a folder](#configure-a-folder)
- [Bucket permissions](#bucket-permissions)
- [Synchronize bucket](#synchronize-bucket)
- [Bucket details](#bucket-details)

## Navigation

Once logged in, the initial screen will be displayed, which shows the button “My Buckets” on the top navigation bar.

Clicking on "My Buckets" will bring up a page displaying existing buckets and the option to configure a new bucket.  (Should you encounter an error on this screen, it is a browser issue...simply click the Home tab and then the My Buckets tab to fix it OR use your browser's refresh button)

To navigate the page, use the dropdown at the bottom of the list of buckets to select how many buckets you want to see on the screen, or the left and right arrows to navigate between pages of buckets. This is only applicable if many buckets are being displayed.

![HTML Tag: div, CSS Class: alert alert-primary](images/my_buckets.png)

## Configure bucket

To add a new bucket, click on "Connect bucket to BCBox". Once the button has been clicked, the dialog will be displayed, requiring you to fill in the bucket configuration information. Need a bucket? Contact [NRIDS Optimization](mailto:NRIDS.Optimize@gov.bc.ca) (Natural Resource ministries) or your ministry's service desk.

- **Bucket Name (mandatory)** - your custom display name for the bucket.
- **Bucket (mandatory)** - your storage provider's bucket identifier.
- **Endpoint (mandatory)** - the URL of the object storage server.
- **Access key identifier / User account (mandatory)** - user/account identifier or username.
- **Secret access key (mandatory)** - a password used to access the bucket.
- **Bucket sub-path (optional)** - an optional path prefix within a bucket (the path will be created if it doesn't already exist).

You can also re-configure an existing bucket by clicking the gear-shaped action button next to an existing bucket, which will open the same dialog.

![HTML Tag: div, CSS Class: alert alert-primary](images/configure_bucket.png)

## Configure a folder

Folders are really just another configuration within your existing bucket pointing to a specific sub-folder within your bucket. To add a folder, click on the folder-with-plus-sign icon.  Enter the folder sub-path.  This is the exact name it will be known of in the folder structure in S3.  Enter the same or a different Folder display name.  This name is how you would like it to be displayed within BCBox.
You can add files to these "folders" in the same way you would add them to a "bucket".  Permissions must be managed at this level in the same way you would manage them at the higher bucket level (separately...they do not inherit permissions).  This allows you to customize who has access to which section of your bucket.

## Bucket permissions

The permission model contains 5 discrete permission codes. Each of the codes represents a different set of permissions and actions that are allowed to be performed on the resource. For the most part, the permissions follow general CRUD principles and should be relatively self-explanatory.

| PermCode | Permission | Description |
| --- | --- | --- |
| `UPLOAD` | Create | Grants resource creation permission. Normally only the owner will have this permission assigned. |
| `READ` | Read | Grants resource read permission. Ignored when in public mode for only objects. |
| `UPDATE` | Update | Grants resource update permission. Allows user to upload a new version and/or edit metadata/tags for the object, or to edit bucket details. |
| `DELETE` | Delete | Grants resource deletion permission. Allows user to delete objects and versions. |
| `MANAGE` | Manage | Grants resource permission management. Allows the user to add/remove these permissions to other users. |

The Bucket Permissions dialog (found by clicking the "people" action icon) allows the bucket administrator to manage bucket permissions - add or remove additional users/viewers to the bucket. To add an user click on the "Add user" button, search for an IDIR/BCeID user by typing in the user's email address. Select one from dropbox and click "Add".

Once the user added check/uncheck the "Read", "Update", "Delete", and/or "Manage" permissions checkboxes to add or remove bucket permissions to the added user.

To delete the users' permissions, click on the x-person icon. Only user-added permissions can be deleted. When deleting user-defined permissions, each of the permission will be deleted but not the user itself.

![HTML Tag: div, CSS Class: alert alert-primary](images/bucket_permissions.png)

## Synchronize bucket

If changes were made to the bucket externally (such as with external tools like [GeoDrive](https://apps.nrs.gov.bc.ca/int/confluence/display/GEODRIVE/Manuals+and+Diagrams) , S3 Browser, Cyberduck, etc.), syncing will be required in order to bring those changes over to BCBox.

To do so, click on the sync action button ("circular double arrows" icon), and click "submit sync request". 

![HTML Tag: div, CSS Class: alert alert-primary](images/sync-bucket.png)

When new files and versions in your bucket are synced into BCBox, they will show the date that they were synced as their creation date rather than the actual date they were created in object storage.

At this time, syncing is not automatic, so you'll have to manually do so every time files are added, updated, or deleted from the bucket outside BCBox.

Syncing does not happen right away; how long it takes will depend on various factors such as server load and the number of files updated. Once a sync request is processed, all changes will be visible in BCBox.

## Bucket details

To view bucket details, click on the "i"-shaped action button next to an existing bucket. The bucket details view provides you with a general properties of the bucket – bucket name, bucket id and managed by.

![HTML Tag: div, CSS Class: alert alert-primary](images/bucket_details.png)


