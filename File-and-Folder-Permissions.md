## Table of Contents

* [Permission types](#permission-types)
  * [User-specific permissions](#user-specific-permissions)
  * [Public permission](#public-permission)
  * [IDIR user permission](#idir-user-permission)
* [Adding and removing permissions](#adding-and-removing-permissions)
  * [Adding and removing user permissions](#adding-and-removing-user-permissions)
    * [Bulk add and remove](#bulk-add-and-remove)
  * [Toggling public permissions](#toggling-public-permissions)
  * [Toggling IDIR permissions](#toggling-idir-permissions)

## Permission types

There are 3 types of permissions that apply to files and folders in BCBox:
* [User-specific permissions](#user-specific-permissions)
* [Public permission](#public-permission)
* [IDIR user permission](#idir-user-permission)

These can be managed in the "File Permissions" or "Folder Permissions" dialog (found by clicking the "people" action icon for the corresponding file or folder).

### User-specific permissions

A user can be assigned the following permissions on files and folders:

| Permission | Description                                                                                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Upload     | Allows user to upload files into this folder                                                                                                                    |
| Read       | Allows user to read the file, or see all files in the folder                                                                                                    |
| Update     | Allows user to upload a new version of a file, or edit its metadata and tags. If this is a folder permission, then this is allowed for all files in the folder. |
| Delete     | Allows user to delete the file or any of its versions. If this is a folder permission, then this is allowed for all files in the folder.                        |
| Manage     | Allows the user to add or remove any permissions for other users. It also allows the user to change public and IDIR permissions.                                |

The **upload** permission only applies to folders and not files.

### Public permission

Files and folders can be made public, which allows anyone on the internet to access it without logging in.

Uploading a file to a public folder will also make it public.

> [!IMPORTANT]
> If a folder is public, then none of its subfolders or files can be private.

> [!WARNING]
> [Please consider the following](Sharing-to-the-Public) before sharing files with the public.


### IDIR user permission

Files and folders can be viewed by anyone with an IDIR account, as long as they have a link to the file or folder.

> [!IMPORTANT]
> Just like public folders, if a folder has the "IDIR Users" permission, then all of its subfolders and files are accessible to all IDIR users.

## Adding and removing permissions

Permissions can be managed in the "File Permissions" or "Folder Permissions" dialog (found by clicking the "people" action icon for the corresponding file or folder).

![](images/folder_permissions.png)

Files inherit permissions from the folder they are in, so you do not need to assign the same folder permissions to the file. For instance, if a user has update permissions on the folder, then they also have update permissions on the file.

For files, if the permission is inherited from a parent folder, it will appear as a greyed-out checkbox.

### Adding and removing user permissions

> [!IMPORTANT]
> Before users can be added, they must have previously logged in to BCBox at least once.
>
> If the user has not logged in to BCBox before, [you can also send an invite](Sharing-Files-and-Folders#invite).

To add a user, click on the "Add user" button, select their account type, and type in the user's full email address. Select the corresponding user from the dropdown that appears and click "Add".

![](images/user_search.png)

> [!NOTE]
> BCeID and BC Services Card users can only be searched using a full email address.

Once the user is added, you can add or remove permissions by checking or unchecking the corresponding permission checkbox. This will automatically update the permissions.

> [!IMPORTANT]
> Changes are also applied to all subfolders (and any of their subfolders) and any files in them.
>
> If you want a subfolder with different user permissions, open the folder permissions dialog for that folder and change the permissions there.
>
> You cannot override public and IDIR user permissions on subfolders.

To remove all permissions for a user, click on the "Remove" icon, which appears as a person and X. Only user-added permissions can be deleted.

> [!NOTE]
> This only deletes the user's permissions on the file or folder. It does not delete or remove the user from BCBox.

#### Bulk add and remove

You can also use the "bulk add/remove" feature to add or remove the same set of permissions on multiple users all at once.

To use this feature, click on the "Bulk add/remove" tab, next to the "Manage permissions" tab.

![](images/bulk_add_remove.png)

You can change the following settings:
* **Add or remove permissions**
  * Whether to add or remove the permissions for the specified users
* **Access options**
  * What [permissions](#user-specific-permissions) to add or remove
* **If users with specified email(s) are not found?**
  * **Ignore:** do nothing if the user has not previously logged into BCBox
  * **Send email invite(s):** send an invite to users that have not previously logged into BCBox
* **Make invite available for**
  * If an email invite is sent, it will expire after the chosen length of time
* **Enter email(s) separated by commas or semicolons**
  * Enter the email(s) of the users that you want to apply the permissions to
  * Emails must be separated by commas (`,`), semicolons (`;`), or line breaks

Once you have configured the settings and list of users, click "Submit" to apply  changes.

### Toggling public permissions

To make a folder public, click on the "public" switch for the file and confirm that you're making it publicly accessible.

![](images/confirm-public.png)


### Toggling IDIR permissions

To make a folder accessible to IDIR users, click on the "IDIR users" switch, then "confirm".

![](images/confirm-idir.png)
