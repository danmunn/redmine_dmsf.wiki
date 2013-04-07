h1. Entity permissions

Specification for Entity permissions

h2. List of permissions

The permissions identified within DMSF 1.5 will be as follows
* View
  * **Dmsf::File**: Gives the ability to view the file (and download)
  * **Dmsf::Folder**: Allows a user to list the folder contents.
* Write
  * **Dmsf::File**: Allows a user to write to an existing file - creating revisions.
  * **Dmsf::Folder**: Allows a user to create new files within a directory.
* Modify
  * **Dmsf::File**: Allows for modification of the file itself, change workflows, rename etc.
  * **Dmsf::Folder**: Allows a user to rename the folder entity.
* Delete
  * **Dmsf::File**: Allows for the file to be deleted (and/or revisions).
  * **Dmsf::Folder**: Allows for deletion of a folder (providing it is empty and/or the user has rights to delete the contents of).
* Permission Assignment
  * Allows for modification of an entities permission.

h2. Management

Here we define how to create, edit, delete (and perceive) permissions on Dmsf Entities.
* A permission can be 