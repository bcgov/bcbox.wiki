There are different ways to share files and folders in BCBox:
* Using a [**Public File Download Link**](#public-file-download-link)
* [**Making a folder public**](#make-a-folder-public)
* Making a folder [**viewable for all IDIR users**](#make-a-folder-viewable-for-all-idir-users)
* Creating an expiring, single-use [**Invite**](#invite-link)
* Assigning user permissions, then using a [**Share link**](#share-link)

## Public File Download link

> [!NOTE]
> For more details on how to make a file public, [please see this page](File-and-Folder-Permissions.md#toggling-public-permissions).

Public files in BCBox can be shared using a direct URL, which will stay the same as long as the file is not deleted. This makes it a good option for links published on a website. 

To get a **public file download link**, click on the corresponding "share" icon to the right. This opens a popup where you can copy a link for sharing, or a QR code that can be scanned.

![](images/public_link.png)

> [!TIP]
> By default, a direct public link will download the latest version of the file.
> 
> If you are using COMS, and have versioning enabled on the object storage bucket, you can also specify a specific version by appending `?versionId=<COMS version ID>` to the URL.

## Make a folder public

> [!NOTE]
> For more details on how to make a folder public, [please see this page](File-and-Folder-Permissions.md#toggling-public-permissions).

If an entire folder is set as 'public', the 'Public share link' will allow people to a simplified list of all the files in that folder without needing to log-in to BCBox.

![](images/public-folder.png)

> [!IMPORTANT]
> Making a folder public means all of its subfolders and files are publicly available to anyone on the internet.
> 
> If a folder is public, none of its subfolders or files can be private.

To get a **public folder link**, click on the "share" icon. This opens a popup where you can copy a link for sharing, or a QR code that can be scanned.

> [!WARNING]
> [Please consider the following](Sharing-to-the-Public) before sharing files with the public.

## Make a folder viewable for all IDIR users

> [!NOTE]
> For more details on how to make a folder accessible to all IDIR users, [please see this page](File-and-Folder-Permissions.md#toggling-idir-permissions).

If an entire folder is set to "IDIR Users", it can be viewed by any IDIR user with a link to that folder.

![](images/idir-folder.png)

> [!IMPORTANT]
> Just like public folders, if a folder is marked as "IDIR Users", then all of its subfolders and files are also accessible to all IDIR users.

To get a **folder link**, click on the "share" icon. This opens a popup where you can copy a link for sharing, or a QR code that can be scanned.

## Invite link

An invite link restricts access to specific users, but you do not need to configure user-specific permissions ahead of time. Instead, each link is configured with a set of permissions, which are then auto-assigned to a user that clicks on the invite link.

To setup an invite link, click on the "share" icon for the corresponding file or folder, then "invite link" in the popup dialog:
* **Make invite available for** - how long until the invite link expires.
* **Access options** - permission to assign to the user receiving the link (see [folder permissions](My-Files#folder-permissions) or [file permissions](Files#permissions) for details).
* **Restrict to user's email**
  * If enabled, invite links will only be valid for users signing in to BCBox with an account linked to the specified email address. The invite link will also be emailed to that user.
  * If this option is not enabled, the invite link will be displayed below the form and can be given to any user but they are also required to sign-in to BCBox.

Click on "Generate invite link" to create the invite link.
If "restrict to user's email" is enabled, an email notification containing the link is emailed to the provided email address. Users that do not have the same registered email will not be able to use the link.

The invite link can then be copied, or scanned as a QR code.
Invite links are single-use; they are no longer valid once they have been used by a user. 

> [!NOTE]
> ### Bulk add/remove
> If you want to invite multiple users, you should explore the 'Bulk add/remove' feature in the Permissions settings for a file or folder which includes the option of sending an email invite.

![](images/invite_link.png)

## Share link

A **share link** takes users to the folder's BCBox page, or to the [File Details page](Files#view-all-details) if it's a file.

> [!NOTE]
> Only users with permissions on the file or folder will be able to use a share link.
> 
> [Adding and removing user permissions](file-and-folder-permissions#adding-and-removing-user-permissions)

To get a share link, click on the "share" icon for the corresponding file or folder. This opens a popup that displays a link for sharing and a QR code that can be scanned.

![](images/share_link.png)
