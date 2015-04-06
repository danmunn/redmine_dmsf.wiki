# Specification of REST API

DMSF REST API is an interface to access DMSF data from other aplications.

## Supported operations

1. List of documents in a given folder or the root folder
2. Get a document
4. Create a folder
5. Upload a document into a given folder or the root folder

## Description

BOTH _XML_ and _JSON_ formats are supported. Just replace _.xml_ with _.json_.

### List of documents in a given folder or the root folder

**iputs**: project id, [folder id]

**outputs**: list of sub-folders, files and links

Query:

`GET //projects/12/dmsf.xml` (the root folder)

`GET //projects/12/dmsf.xml?folder_id=51` (a sub-folder)

Response:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<dmsf_folders total_count="18" type="array">
  <folder>
    <id>8</id>
    <title>General requests on a bug tracking system</title>
  </folder>
  <folder>
    <id>9</id>
    <title>Kontron Development Platform analysis</title>
   </folder>
</dmsf_folders>
<dmsf_files total_count="5" type="array">
  <file>
    <id>17190</id>
    <name>cech.pdf</name>
  </file>
  <file>
    <id>17206</id>
    <name>my_account.png</name>
  </file>
</dmsf_files>
<dmsf_links total_count="3" type="array">
  <link>
   <id>1</id>
   <name>file_link</name>
   <target_type>DmsfFile</target_type>
   <target_id>123</target_id>
   <target_project_id>12</target_project_id>
  </link>
  <link>
   <id>2</id>
   <name>folder_link</name>
   <target_type>DmsfFolder</target_type>
   <target_id>23</target_id>
   <target_project_id>12</target_project_id>
  </link>
  <link>
   <id>22</id>
   <name></name>
   <target_type>DmsfUrl</target_type>
   <target_id/>
   <target_project_id>12</target_project_id>
   <external_url>https://github.com/danmunn/redmine_dmsf</external_url>
  </link>
</dmsf_links>
```
### Get a document

The method return all document details.

**iputs**: document id

**outputs**: document's properties(id, name, version, project_id, dmsf_folder_id) and download URL(content_url)

Query:

`GET /dmsf/files/17216.xml`

Response:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<file>
  <id>17216</id>
  <name>Rakefile</name>
  <project_id>12</project_id>
  <version>0.1</version>
  <content_url>http://localhost:3000/dmsf/files/17216/download</content_url>
</file>
```

### Create a folder

**iputs**: project id, parent folder id, name

**outputs**: -

Query:

`POST --data "@folder.xml" //projects/12/dmsf/create.xml`

_folder.xml_

```xml
<?xml version="1.0" encoding="utf-8" ?>
<dmsf_folder>
  <title>rest_api</title>
  <description>A folder created via REST API</description>
  <dmsf_folder_id/>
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

# Simple REST API client in Ruby
# usage: ruby api_client.rb [login] [password]

# Dmsf file
class DmsfFile < ActiveResource::Base
  self.site = 'http://localhost:3000/'
  self.user = login
  self.password = password
end

# 2. Get a document
FILE_ID = 17216
file = DmsfFile.find FILE_ID
if file
  puts file.id
  puts file.name
  puts file.version  
  puts file.project_id  
  puts file.content_url
else
  puts "No file with id = #{FILE_ID} found"
end
```

### CURL

```bash
curl -v -H "Content-Type: application/json" -X GET -u login:password http://localhost:3000/dmsf/files/17216.xml
```

