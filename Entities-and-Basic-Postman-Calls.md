# Entities

| Entity           | Description                                        
|-------------------|-------------------------------------------|
| **Organization**  | Represents an Organization | 
| **User** | Represents a User | 
| **Organization - User**        | Represents the logic relationship between an Organization and Users |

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
** The title of a new artifact can't be empty, and needs to have at least 3 characters.
** The description of an artifact needs to have at least 200 characters.
** The id of an artifact needs to be a uuid.
** The body of an artifact needs to be a JSON body.
** The keywords array can be at most 200 characters in total.
** The links array can be at most 1000 characters in total. Every link in the array needs to be validated to be an actual link.
* **GET** Get an Artifact
* **GET** Get all Artifacts
* **PUT** Update an Artifact
* **DELETE** Update an Artifact


## Workflow
* **POST** Create an Workflow
* **GET** Get an Workflow
* **GET** Get all Workflow
* **PUT** Update an Workflow
* **DELETE** Update an Workflow


## Organization-User Relationship
* **POST** Add User to Organization
* **GET** Get a User in an Organization
* **GET** Get All Users in an Organization
* **DELETE** Remove User from Organization

## Organization-Artifact Relationship
* **POST** Add an Artifact to an Organization
* **GET** Get an Artifact in an Organization
* **GET** Get All Artifacts from one single Organization
* **DELETE** Remove Artifact from Organization

## Organization-Workflow Relationship
* **POST** Add an Workflow to an Organization
* **GET** Get an Workflow in an Organization
* **GET** Get All Workflow from one single Organization
* **DELETE** Remove Workflow from Organization


