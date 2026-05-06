There are different ways to share files and folders in BCBox:
* Using a [**Public File Download Link**](#public-file-download-link)
* [**Making a folder public**](#make-a-folder-public)
* Making a folder [**viewable for all IDIR users**](#make-a-folder-viewable-for-all-idir-users)
* Creating an expiring, single-use [**Invite**](#invite-link)
* Assigning user permissions, then using a [**Share link**](#share-link)

## Public File Download link

> [!NOTE]
> For more details on how to make a file public, [please see this page](file-and-folder-permissions#toggling-public-permissions).

Public files in BCBox can be shared using a direct URL, which will stay the same as long as the file is not deleted. This makes it a good option for links published on a website. 

To get a **public file download link**, click on the corresponding "share" icon to the right. This opens a popup where you can copy a link for sharing, or a QR code that can be scanned.

![](images/public_link.png)

> [!TIP]
> By default, a direct public link will download the latest version of the file.
> 
> If you are using COMS, and have versioning enabled on the object storage bucket, you can also specify a specific version by appending `?versionId=<COMS version ID>` to the URL.

## Make a folder public

> [!NOTE]
> For more details on how to make a folder public, [please see this page](file-and-folder-permissions#toggling-public-permissions).

Public folders have a **public folder link** that will show a simplified list of all its files without logging in.

Making a folder public also makes all of its subfolders and files publicly available to anyone on the internet. 

![](images/public-folder.png)

To get a public folder link, click on the "share" icon. This opens a popup where you can copy a link for sharing, or a QR code that can be scanned.

> [!WARNING]
> [Please consider the following](Sharing-to-the-Public) before sharing files with the public.

## Make a folder viewable for all IDIR users

> [!NOTE]
> For more details on how to make a folder accessible to all IDIR users, [please see this page](file-and-folder-permissions#toggling-idir-permissions).

If an entire folder is set to "IDIR Users", it can be viewed by any IDIR user with a link to that folder.

(Making a folder public also makes all of its subfolders and files publicly available to anyone on the internet. )

If a folder is accessible to all IDIR users, then all of its subfolders and files are also accessible to all IDIR users.

![](images/idir-folder.png)

To get a **folder link**, click on the "share" icon. This opens a popup where you can copy a link for sharing, or a QR code that can be scanned.

## Invite link

Instead of adding user permissions after they have logged in to BCBox at least once, you can also send an email **invite**.

An invite link is restricted to the email address you specify, and can be configured with the permissions you want to assign to the user. They can also be set to expire within a specific length of time.

Invite links can only be used once.

Once the user clicks on the invite link, they'll be redirected to BCBox. The permissions are assigned once they login to BCBox.

To setup an invite link, click on the "share" icon for the file or folder, then "file invite" or "folder invite" in the popup.

![](images/invite_link.png)

You can change the following settings:
* **Make invite available for**
	* How long the email invite is valid for, before it expires
* **Access options**
	* What [permissions](File-and-Folder-Permissions#user-specific-permissions) to add or remove
* **Send to**
	* **Single:** if you are sending an invite to a single user
	* **Multiple:** if you are sending an invite to 2 or more users
* **Email:**
	* Email address of the user(s) you are inviting
	* If inviting multiple users, emails must be separated by commas (`,`), semicolons (`;`), or line breaks
* **If a person you are inviting is already using BCBox**
	* If the user has previously logged into BCBox, they will receive an email with a link to the folder or file
	* If this option is not selected, they will not receive a notification email, but they can still access the folder or file from the "My Files" page on BCBox

Once you have configured the settings, click "Send invite link" to send the email invite.

## Share link

A **share link** takes users to the folder's BCBox page, or to the [File Details page](Files#view-all-details) if it's a file.

> [!NOTE]
> Only users with permissions on the file or folder will be able to use a share link.
> 
> [Adding and removing user permissions](file-and-folder-permissions#adding-and-removing-user-permissions)

To get a share link, click on the "share" icon for the corresponding file or folder. This opens a popup that displays a link for sharing and a QR code that can be scanned.

![](images/share_link.png)
