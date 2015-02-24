# Specification of REST API

DMSF REST API is an interface to access DMSF data from other aplications.

## Supported operations

1. List of documents in a given folder or the root folder
2. Get a document
4. Create a folder
5. Upload a document into a given folder or the root folder

## Description

### List of documents in a given folder or the root folder

**iputs**: folder id

**outputs**: list of documents

Query:

`GET /dmsf_files.xml?folder_id=1`

Response:

```
<?xml version="1.0" encoding="UTF-8"?>
<dmsf_files type="array" count="2">
  <dmsf_file>
    <id>1</id>
    <name>file.odt</name>
    ...
  </dmsf_file>
  <dmsf_file>
    <id>2</id>
    <name>file.ods</name>
    ...
  </dmsf_file>
</dmsf_files>
```

### Get a document

The method return all document details.

**iputs**: document id

**outputs**: document's properties(id, name, version, project_id, dmsf_folder_id) and download URL(content_url)

Query:

`GET /dmsf_files.xml?id=1`

Response:

```
<?xml version="1.0" encoding="UTF-8"?>
<dmsf_file>
  <id>1</id>
  <name>file.odt</name>
  <version>1.0</version>
  <project_id>1</project_id>
  <dmsf_folder_id>1</dmsf_folder_id>
  <content_url>http://localhost:3000/dmsf/files/1?download</content_url>
</dmsf_file>
```

### Create a folder

**iputs**: project id, parent folder id or 0 for the root folder, name

**outputs**: -

Query:

`POST /dmsf_folder.xml`

```
<dmsf_folder>
  <project_id>1</project_id>
  <folder_id>0</folder_id>
  <name>New folder</name>
  ...
</dmsf_folder>
```

### Upload a document into a given folder or the root folder

**iputs**: project id, parent folder id or 0 for the root folder, document

**outputs**: -

Query:

`POST /upload.xml`

```
Content-Type: application/octet-stream
...
(request body is the file content)
```
Response:

201

<upload>
  <token>3167.ef1ccdb093229ca1bd0b143618d88742</token>
</upload>

Query:

`POST /dmsf_file.xml`

```
<dmsf_file>
  <project_id>1</project_id>
  <folder_id>0</folder_id>
  <name>Specification.pdf</name>
  <content_type>application/pdf</content_type>
  <token>3167.ef1ccdb093229ca1bd0b143618d88742</token>
  ...
</dmsf_file>
```

## Sample clients

### Ruby

```ruby
require 'rubygems'
require 'active_resource'

# Dmsf file
class DmsfFile < ActiveResource::Base
  self.site = 'http://localhost:3000/'
  self.user = '***'
  self.password = '***'
end

# Retrieving a file
file = DmsfFile.find 1
if file
  puts file.name
else
  puts 'No file with id = 1 found'
end

```

