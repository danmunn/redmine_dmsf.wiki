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

**outputs**: list of documents titles

### Get a document

The method return all document details.

**iputs**: document id, download?

**outputs**: title, description, version, workflow, mime type, size, comment

### Create a folder

**iputs**: parent folder id, title

**outputs**: -

### Upload a document into a given folder or the root folder

**iputs**: parent folder id, document

**outputs**: -

## Sample client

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

