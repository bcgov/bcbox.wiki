## Table of Contents

- [Navigation](#navigation)
- [Add a Storage Location](#add-a-storage-location)
- [Add a subfolder](#add-a-subfolder)
- [Folder permissions](#folder-permissions)
- [Synchronize storage location](#synchronize-storage-location)
- [Folder details](#folder-details)

## Navigation

Once logged in, the initial screen will be displayed, which shows the button “My Files” on the top navigation bar.

Clicking on "My Files" will bring up a page displaying existing folders and the option to 'Connect Storage' (for elevated users).

To navigate the page, use the dropdown at the bottom of the list of folders to select how many folders you want to see in the list, or the left and right arrows to navigate between pages of the list. This is only applicable if many folders are being displayed.

![](images/my_folders.png)

## Add a Storage Location

To setup a new storage location source (also known as a "bucket" in S3), click on "Connect Storage". Once the button has been clicked, the dialog will be displayed, requiring you to fill in the bucket configuration information.

Need a bucket? Contact [NRIDS Optimization](mailto:NRIDS.Optimize@gov.bc.ca) (Natural Resource ministries) or your ministry's service desk.

- **Folder Name (mandatory)** - your custom display name for the folder.
- **Bucket (mandatory)** - your storage provider's bucket identifier.
- **Endpoint (mandatory)** - the URL of the object storage server.
- **Access key identifier / User account (mandatory)** - user/account identifier or username.
- **Secret access key (mandatory)** - a password used to access the bucket.
- **Path (optional)** - an optional path prefix within a bucket (the path will be created if it doesn't already exist).

You can also re-configure an existing folder by clicking the gear-shaped action button next to an existing bucket, which will open the same dialog.

After connecting the bucket, a sync process is triggered after which, and existing sub-folders and files should be visible. > [Learn more about storage syncronisation.](#synchronize-storage-location)

![](images/configure_folder.png)

## Add a subfolder

If you want to work with a folder structure, additional subfolders can be manually added in BCBox.

To add a subfolder, click on the folder-with-plus-sign icon and fill in the fields:
* **Path** - the relative path to the folder you want to create (or 'map' if already existing in your object storage bucket)
* **Folder display name** - the name to display in BCBox (it does not need to match the actual folder name)

![](images/add-subfolder.png)

If you are mapping a folder that already contains files in your object storage, they may not appear until they are [synced](#synchronize-storage-location).

## Folder permissions

The permission model contains 5 discrete permission codes. Each of the codes represents a different set of permissions and actions that are allowed to be performed on the folder. For the most part, the permissions follow general CRUD principles and should be relatively self-explanatory.

| Permission | Description                                                                                                                               |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Upload     | Allows user to upload files into this folder                                         |
| Read       | Allows user to read all files contained in this folder.                                                                   |
| Update     | Allows user to upload a new version and/or edit metadata/tags for all files in this folder. |
| Delete     | Allows user to delete all files and versions in this folder.                                                            |
| Manage     | Allows the user to add/remove these permissions for other users.                                    |

The Folder Permissions dialog (found by clicking the "people" action icon) allows a user to manage permissions for other users - add or remove additional users/viewers to the folder. To add an user, click on the "Add user" button. Non-elevated users (for example: users who authenticate using BCeID or BC Services Card) must be searched using a full email address. Select a matching result from dropbox and click "Add".

Once the user added check/uncheck the "Read", "Update", "Delete", and/or "Manage" permissions checkboxes to add or remove bucket permissions to the added user.

To delete the users' permissions, click on the x-person icon. Only user-added permissions can be deleted. When deleting user-defined permissions, each of the permission will be deleted but not the user itself.

> [!NOTE]
> ### Permission Inheritance
>
> Changes to folder permission (by un/checking the checkboxes) will 'cascade' and be applied to all files and sub-folders. However, You can go into the permissions settings for sub-folders and uncheck a sub-folder to create an exception to that line of inheritance.
> Individual files will always inherit any permissions granted on their parent folder.
>
> In contrast to the behaviour described above, changes to the **Public** status of a folder will *always* cascade and cannot be overridden for sub-folders or files.

![](images/folder_permissions.png)

## Sharing

Folders (and individual files) can also be 'shared'.

[Sharing files and folders](Sharing-Files-and-Folders)

## Synchronize storage location

If changes were made to the storage location externally (for example, with external tools like [GeoDrive](https://apps.nrs.gov.bc.ca/int/confluence/display/GEODRIVE/Manuals+and+Diagrams), S3 Browser, Cyberduck, etc.), syncing will be required in order to report those changes in the BCBox interface.

* Syncing is processed as a background 'queued' process. Completion time will depend on the number of files and server load.
* **Auto-Sync**: Navigating into a folder in BCBox will **automatically** trigger a sync of files directly inside that folder and not sub-folders. This will only be triggered if the folder was last synced more than **24 hours** ago.
* **Full Manual Sync**: The user can also manually start a *full sync* of **all subfolders and files** below that folder, by clicking the 'Sync' button in the folder view or settings dialog. A full manual sync is avaliable after **30 minutes** the since last sync was requested. 
* When the user first configures their storage location in BCBox a *full sync* will be autmatically triggered.
* Syncing a large number of subfolders and files will slow down the shared sync queue and should be done sparingly.
* Currently, When new files and versions in your storage location are synced into BCBox, they will show the date that they were synced as their creation date rather than the actual date they were created in object storage.


![](images/sync-storage-location.png)

## Folder details

To view folder details, click on the "i"-shaped action button next to an existing folder. The bucket details view provides you with a general properties of the folder – folder name, source storage location id and who manages its access.

![](images/folder_details.png)


