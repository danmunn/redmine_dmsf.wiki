Here is a list of all DMSF permisions available in Redmine's **Administration** under **Roles and Permissions**. They are grouped under _DMS_.

### View downloads in Activity stream 										
It allows users to see each document download in the activity stream. There is a new option _Document accesses_ which is on as default in the _**Activity**_ tab's sidebar if enabled.
### View revisions in Activity stream 					
It allows users to see each document's revision in the activity stream. There is a new option _Document revisions_ which is on as default in the **_Activity_** tab's sidebar if enabled.
### Browse documents 				
Without this permission, the user won't see _**DMS**_ tab and therefore won't be able to browse documents.
### User preferences 	
With this permission is the user allowed change their own settings of DMS in projects. There is an extra tab **_DMS_** in project's settings.									
### View documents 										
Without this permission, the user will see a list of documents in _**DMS**_ tab but won't be able to view, download or send them by email. They won't see neither document's thumbnails not approval workflow log.

\* Requires **Browse documents** permission.		
### Email documents 						
It allows to send documents by email. The item _Email_ is enabled in the context menu of DMS items if it's on. 		

\* Requires **View documents** and **Browse documents** permission.		
### Folder manipulation 	
Without this permission, the user won't be allowed to do any active operations with folders such as create, edit, lock, unlock, delete, restore, notifications on/off, copy and move. DMS will be read only for such a user. Corresponding context menu items will be disabled if it's off. 		

\* Requires **Browse documents** permission.									
### File manipulation 		
Without this permission, the user won't be allowed to do any active operations with documents such as upload, create new revision, lock, unlock, delete, restore, notifications on/off, copy and move. DMS will be read only for such a user. Corresponding context menu items will be disabled if it's off. 		

\* Requires **Browse documents** permission.																
### Delete documents 		
It allows deleting of documents.	

\* Requires **Browse documents** and **File Manipulation** permission. 					permission.																
### Force file unlock 		
With this permission, is the user allowed to unlock a document even if it's locked be another user.		
	
\* Requires **Browse documents** and **File Manipulation** permission. 					
### File approval 	
It enables users to use approval workflow for documents. It means to assign and start an approval workflow and then to approve, delegate, reject or mark the document or obsolete.	

\* Requires **Browse documents** and **File Manipulation** permission. 												 
### Manage workflows 
It enables users to manage project's approval workflows. So, the users are allowed to create and edit approval workflows for the given project.										
### Display system folders
System folders are invisible folders which contain documents attached to objects, e.g. issues. With this permissions are these folders and documents visible in the main DMS view. 	

\* Requires **Browse documents**