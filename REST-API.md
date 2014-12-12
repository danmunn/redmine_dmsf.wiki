# Specification of REST API

DMSF REST API is an interface to access DMSF data from other aplications.

## Supported operations

1. List of documents in a given folder or the root folder
2. Get a document's details
3. Download a document
4. Create a folder
5. Upload a document into a given folder or the root folder

## Description

### List of documents in a given folder or the root folder

**iputs**: folder id

**outputs**: list of documents titles

### Get a document details

The method return all document details.

**iputs**: document id

**outputs**: title, description, version, workflow, mime type, size, comment

### Download a document

**iputs**: document id

**outputs**: document content

### Create a folder

**iputs**: parent folder id, title

**outputs**: -

### Upload a document into a given folder or the root folder

**iputs**: parent folder id, document

**outputs**: -

