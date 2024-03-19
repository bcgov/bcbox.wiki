# Files

Files (or Objects) are the elementary entities stored in S3.  You can upload any object type.

## Table of Contents

- [Navigation](#navigation)
- [Upload](#upload)
- [Download](#download)
- [Delete](#delete)
- [Sort](#sort)
- [Search](#search)
- [Share and Public toggling](#Share-and-Public-toggling)
- [Permissions](#permissions)
- [Details pane](#details-pane)
- [Synchronize](#synchronize)
- [Full details Versioning and Metadata and Tags](#Full-details-Versioning-and-Metadata-and-Tags)

## Navigation

To get to the files in a bucket, click the name of your bucket from My Buckets.  To navigate the page, use the dropdown at the bottom of the list of files to select how many files you want to see on the screen, or the left and right arrows to navigate between pages of files. This is only applicable if many files are being displayed.  You can also expanded nested buckets that may exist if you see a ">" to the left of the bucket name to drill down to and work with a nested bucket.

## Upload

To add a new object click on "Upload". A file upload dialog will show up. You can either drag & drop a file from your local system or click on "Choose" to select and upload one or more files. At this point, you have the option of using the pencil icon beside the file in "Pending" status to add metadata and tags to your file before it is uploaded.  Once ready, click on "Start upload". The green status bar will change from "Pending" to "Complete" to confirm the file was successfully saved and now added file should be displayed in the files table.

You can click "Close" to close the file upload dialog. Until you do this, the rest of the Files page is deactivated and greyed-out.  If you are wanting to upload a new version of the same file, see the Versioning section of this Guide.

![HTML Tag: div, CSS Class: alert alert-primary](images/files.png)

## Download

To download an individual file, click the down-arrow icon to the right of a file. This icon also appears on the [full details page](#full-details-page).

The "Download" button at the top of the Files page will download any files selected by checkboxes on the left. Select any checkboxes along the left of the screen to indicate which files you want to download, or the top checkbox to select all files. Click "Download".

For multiple file downloads, try updating your browser settings to allow popups - as a browser will (per user settings) block multiple popup opening due to the redirect unless you allow for the site.

## Delete

To delete an individual file, click the garbage can icon to the right of a file. A dialog box will appear asking you to confirm the action. This icon also appears on the [full details page](#full-details-page).

The "Delete" button at the top of the Files page will delete any files selected by checkboxes on the left. Select any checkboxes along the left of the screen to indicate which files you want to download, or the top checkbox to select all files. Click "Delete". A dialog box will appear asking you to confirm the action. 

## Sort

To sort any column alphabetically, click the up/down icon next to the column name. By default, files are listed alphabetically by name. An up arrow indicates sorting alphabetically. If you click again, a down arrow indicates sorting in reverse alphabetical order. If sorting by date, an up arrow indicates oldest-to-newest, and a down arrow indicates newest-to-oldest.

## Search

Enter a search term in the top right search field. The list will be filtered according to the terms of the search.  You can also search by specific metadata or tag that you have applied to your files by choosing from the dropdown lists in the search bar.  The action icon on the far right of the search bar is a refresh button to ensure you have the most recent set of files visible.

## Share and Public toggling

A public toggle is shown on the file list that indicates a file is capable of being shared with the public. Be aware that this exposes the file to anyone, use this feature at your own risk and according to the terms of BCBox.  You will require the MANAGE permission on the bucket or the object to be able to set this toggle.

Click the "Share" icon to access a share file dialog. The "Share" icon appears as three dots connected by lines. 

To share to another BCBox user, make sure they have logged into BCBox in advance so they recognized as a valid user. Apply [permissions](#permissions) so they are capable of accessing the file. Then click the "Share" icon and copy the BCBox share link or send the QR code.   Alternatively, choose the Invite tab and generate an invite link that you can send to the user you wish to share with which will take them directly to the File Details page for the object so that they can get right to downloading.  They will then be granted READ access to the object permanently.  Be aware that each invite link generated can only be used once by one person.  Generate another link if you wish to invite more than one person.

To share to the public, first toggle the file as public as described, then click the "Share" icon and copy the direct public file link or send the QR code.

![HTML Tag: div, CSS Class: alert alert-primary](images/file_sharing.png)

## Permissions

To grant access rights to the file/object click on the object permissions button (which looks like the outlines of three people). The object permissions dialog will appear and display two features, "Add user" and a permissions table. You can only add permissions to users that have already logged into BCBox in advance.

| PermCode | Permission | Description |
| --- | --- | --- |
| `READ` | Read | Grants resource read permission. Ignored when in public mode for only objects. |
| `UPDATE` | Update | Grants resource update permission. Allows user to upload a new version and/or edit metadata/tags for the object. |
| `DELETE` | Delete | Grants resource deletion permission. Allows user to delete objects and versions. |
| `MANAGE` | Manage | Grants resource permission management. Allows the user to add/remove these permissions to other users.  Allows you to set the public toggle. |

To add an user, click on the "Add user" button, search for an IDIR/BCeID user by typing in the user's email address. Select one from dropbox and click "Add".

Once the user is added, check/uncheck the "Read", "Update", "Delete", and/or "Manage" permissions checkboxes to add or remove bucket permissions to the added user.

To delete the users' permissions, click on the "Remove" icon which appears as a person and X. Only user-added permissions can be deleted. When deleting user-defined permissions, each of the permission will be deleted but not the user itself.

![HTML Tag: div, CSS Class: alert alert-primary](images/object_permissions.png)

## Details pane

To access file details, click the file details action, which looks like the letter "i" within a circle. This opens a file details pane on the right side of the screen.

The file details pane displays some basic properties and metadata. If you want to see more information, click the "View all details" button at the bottom-left of the file details pane.

You can close the file details pane by clicking the "X" at the top right. 

## Synchronize

Similar to [syncing a bucket](my-buckets#sync-bucket), individual files can also be synced to BCBox whenever changes are made to them.

To do so, click on the sync action button ("circular double arrows" icon), and click "submit sync request". 

![HTML Tag: div, CSS Class: alert alert-primary](images/sync-file.png)

At this time, syncing is not automatic, so you'll have to manually do so (either by [syncing the bucket](my-buckets#sync-bucket) it's in, or the file itself as described here) whenever a file is updated outside BCBox. This includes changes to its metadata or tags.

Syncing does not happen right away; how long it takes will depend on various factors such as server load. Once a sync request is processed, all changes will be visible in BCBox.

## Full details Versioning and Metadata and Tags

To access the file details page, first access the file details pane and click the "View all details" button at the bottom-left. 

The file details page includes file properties:

- **Name** - The filename, including file extension
- **Bucket** - The bucket the file is contained within (hyperlink)
- **Bucket ID** - The unique identifier of the bucket.
- **Object ID** - The unique identifier of the object.
- **Created by** - The person who created the file in BCBox.
- **Creation date** - The date and time of creation in BCBox.
- **Updated date** - The date and time the file was last updated in BCBox.

The file details page also includes all permissions information and metadata and tags associated with the file.

Five actions can be accessed from the file details page:
* [Share](#share)
* [Download](#download)
* [Permissions](#permissions)
* [Delete](#delete)
* You can also upload a new version of an existing object and manage those versions through this screen.   Use the "Upload new version" button or click on the link of a specific version to act on that version.

Use the "Edit metadata" or "Edit tags" buttons to add or update metadata or tag key/value pairs to categorize your object or one of its versions.  Additions or changes to metadata will automatically create a new version of your object after you accept a warning.  Tags do not generate a new version.

![HTML Tag: div, CSS Class: alert alert-primary](images/file_details.png)


