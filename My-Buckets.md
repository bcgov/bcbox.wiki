# My Buckets

This page outlines the features of My Buckets.

## Table of Contents

- [See buckets](#see-buckets)
- [Configure new bucket](#configure-new-bucket)
- [Bucket details](#bucket-details)
- [Bucket permissions](#bucket-permissions)

## See buckets

Once logged in, the initial screen will be displayed, which shows the button “My Buckets”.

Clicking on the "My Buckets" will bring up a page displaying existing buckets and the option to configure a new bucket.

![HTML Tag: div, CSS Class: alert alert-primary](images/my_buckets.png)

## Configure new bucket

To add a new bucket click on "Configure new bucket". Once the button has been clicked, the dialog will be displayed, requiring you to fill in the bucket configuration information.

- **Bucket Name (mandatory)** - your custom display name for the bucket.
- **Bucket (mandatory)** - your storage provider's bucket identifier.
- **Endpoint (mandatory)** - the URL of the object storage server.
- **Access key identifier / Username (mandatory)** - user/account identifier or username.
- **Secret access key (mandatory)** - a password used to access the bucket.
- **Key (optional)** - an optional path prefix within a bucket (the path will be created if it doesn't already exist).

![HTML Tag: div, CSS Class: alert alert-primary](images/configure_bucket.png)

## Bucket details

Bucket details view provides you with a general properties of the bucket – bucket name, bucket id and managed by.

![HTML Tag: div, CSS Class: alert alert-primary](images/bucket_details.png)

## Bucket permissions

Permission model contains 5 discrete permission codes. Each of the codes represents a different set of permissions and actions that are allowed to be performed on the resource. For the most part, the permissions follow general CRUD principles and should be relatively self-explanatory.

| PermCode | Permission | Description |
| --- | --- | --- |
| `UPLOAD` | Create | Grants resource creation permission. Normally only the owner will have this permission assigned. |
| `READ` | Read | Grants resource read permission. Ignored when in public mode for only objects. |
| `UPDATE` | Update | Grants resource update permission. Allows user to upload a new version and/or edit metadata/tags for the object, or to edit bucket details. |
| `DELETE` | Delete | Grants resource deletion permission. Allows user to delete objects and versions. |
| `MANAGE` | Manage | Grants resource permission management. Allows the user to add/remove these permissions to other users. |

The Bucket Permissions dialog allows the bucket administrator to manage bucket permissions - add or remove additional users/viewers to the bucket. To add an user click on the "Add user" button, search for an IDIR/BCeID user by typing in the user's email address. Select one from dropbox and click "Add".

Once the user added check/uncheck the "Read", "Update", "Delete", and/or "Manage" permissions checkboxes to add or remove bucket permissions to the added user.

To delete the users' permissions, click on the x-person icon. Only user-added permissions can be deleted. When deleting user-defined permissions, each of the permission will be deleted but not and the user itself.

![HTML Tag: div, CSS Class: alert alert-primary](images/bucket_permissions.png)
