# Database Scheme

## Users

| Column Name     | Data Type     | Details               |
| --------------  | ------------- | --------------------- |
| id              | integer       | not null, primary key |
| username        | string        | not null, unique      |
| email           | string        | not null, unique      |
| hashedPassword  | string        | not null              |
| businessAccount | boolean       | not null              |
| createdAt       | datetime      | not null              |
| updatedAt       | datetime      | not null              |

## Businesses

| Column Name    | Data Type   | Details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| name           | string      | not null,             |
| typeId         | integer     | not null              |
| ownerId        | integer     | not null              |
| stateId        | integer     | not null              |
| cityId         | integer     | not null              |
| street         | string      | not null              |
| info           | text        | not null              |
| hoursId        | integer     | not null              |
| createdAt      | datetime    | not null              |
| updatedAt      | datetime    | not null              |

* typeId references BusinesTypes 
* ownerId references Users
* stateId references States
* cityId references Cities
* hoursId references Hours

## Hours

| Column Name    | Data Type   | Details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| businessId     | integer     | not null              |
| monday         | string      | not null              |
| tuesday        | string      | not null              |
| wednesday      | string      | not null              |
| thursday       | string      | not null              |
| friday         | string      | not null              |
| saturday       | string      | not null              |
| sunday         | string      | not null              |
| createdAt      | datetime    | not null              |
| updatedAt      | datetime    | not null              |

* businessId references Businesses



## Reviews

| Column Name    | Data Type   | Details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| userId         | integer     | not null              |
| businessId     | integer     | not null              |
| rating         | integer     | not null              |
| text           | text        | not null              |
| createdAt      | datetime    | not null              |
| updatedAt      | datetime    | not null              |

* userId references Users
* businessId references Businesses

## Cities

| Column Name    | Data Type   | Details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| city           | string      | not null              |
| createdAt      | datetime    | not null              |
| updatedAt      | datetime    | not null              |

## States

| Column Name    | Data Type   | Details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| state          | string      | not null              |
| createdAt      | datetime    | not null              |
| updatedAt      | datetime    | not null              |