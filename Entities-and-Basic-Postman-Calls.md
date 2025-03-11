# Entities

| Entity                   | Description                                                 |
|--------------------------|-------------------------------------------------------------|
| **Organization**         | Represents an Organization                                  |
| **User**                 | Represents a User                                          |
| **Organization - User**  | Represents the logical relationship between an Organization and Users |

# Postman Calls

## Organization
* **POST** Create an Organization  
* **GET** Get an Organization  
* **GET** Get all Organizations  
* **PUT** Update an Organization  
* **DELETE** Delete an Organization  

## User
* **POST** Create a User  
* **GET** Get a User  
* **GET** Get all Users  
* **PUT** Update a User  
* **DELETE** Delete a User  

## Artifact
* **POST** Create an Artifact  
  1. The title of a new artifact can't be empty and needs to have at least 3 characters. It can only contain alphanumeric characters and hyphens.  
  2. The description of an artifact needs to have at least 200 characters.  
  3. The ID of an artifact needs to be a UUID.  
  4. The body of an artifact needs to be a JSON object.  
  5. The keywords array can have at most 200 characters in total.  
  6. The links array can have at most 1000 characters in total. Every link in the array needs to be validated as an actual link.  

* **GET** Get an Artifact  
* **GET** Get all Artifacts  
* **PUT** Update an Artifact  
  1. Only the description, body, keywords, and links of an artifact can be updated.  
  2. The new values must comply with the validation rules established for artifact creation.  

* **DELETE** Delete an Artifact  

## Workflow
* **POST** Create a Workflow  
* **GET** Get a Workflow  
* **GET** Get all Workflows  
* **PUT** Update a Workflow  
* **DELETE** Delete a Workflow  

## Organization-User Relationship
* **POST** Add a User to an Organization  
* **GET** Get a User in an Organization  
* **GET** Get all Users in an Organization  
* **DELETE** Remove a User from an Organization  

## Organization-Artifact Relationship
* **POST** Add an Artifact to an Organization  
* **GET** Get an Artifact in an Organization  
* **GET** Get all Artifacts from a single Organization  
* **DELETE** Remove an Artifact from an Organization  

## Organization-Workflow Relationship
* **POST** Add a Workflow to an Organization  
* **GET** Get a Workflow in an Organization  
* **GET** Get all Workflows from a single Organization  
* **DELETE** Remove a Workflow from an Organization  
