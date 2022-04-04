# Database Schema

![Journium DB Diagram](https://user-images.githubusercontent.com/95706331/161498119-2be306cf-563f-47b5-98d5-4c2434c5ccc6.png)

[DBDiagram.io Link](https://dbdiagram.io/d/6229424b61d06e6eadd43eb0)

## `Roles`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
name | string (30) | not null
imageUrl | string | 

## `Users`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
username | string (30) | not null
email | string (50) | not null, unique
hashedPassword | binary string | not null
displayName | string (30) | not null
avatarUrl | string | 
roleId | integer | not null

* index on `email, unique: true`
* `roleId` references `Roles` table

## `Stories`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
title | string (255) | not null
content | text | not null
userId | integer | not null
imageUrl | string | 
videoUrl | string | 

* `userId` references `Users` table

## `Lists`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
name | string (30) | not null
userId | integer | not null

* `userId` references `Users` table

## `StoriesLists`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
listId | integer | not null
storyId | integer | not null

* `listId` references `Lists` table
* `storyId` references `Stories` table

## `Tags`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
name | string (20) | not null, unique

* index on `name, unique: true`

## `StoriesTags`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
tagId | integer | not null
storyId | integer | not null

* `tagId` references `Tags` table
* `storyId` references `Stories` table

## `Comments`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
userId | integer | not null
storyId | integer | not null
content | text | not null

* `userId` references `Users` table
* `storyId` references `Stories` table

## `Likes`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
userId | integer | not null
storyId | integer | not null

* `userId` references `Users` table
* `storyId` references `Stories` table

## `Follows`

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
followerId | integer | not null
followedId | integer | not null

* `followerId` references `Users` table
* `followedId` references `Users` table
