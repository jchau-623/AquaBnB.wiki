## Users

---

|   Column Name  | Data Type |      Constraints |
| :------------- | :-------: | ---------------: |
| id             |  integer  |     PK, Not null |
| firstName      |  varchar  |         Not null |
| lastName       |  varchar  |         Not null |
| username       |  varchar  |         Not null |
| email          |  varchar  | unique, Not null |
| hashedPassword |  varchar  |         Not null |
| isHost      | boolean   | default false, not null|


## Reviews

---

| Column Name | Data Type |  Constraints |
| :---------- | :-------: | -----------: |
| id          |  integer  | PK, Not null |
| description    |  text| FK, Not null |
| spotId     | integer | unique, not null|
| userId     | integer | FK, not null

 
## Spots
| Column | Data Type |  Constraints |
| :---------- | :-------: | -----------: |
| id          |   integer  | PK, Not null|
| type        | varchar    | Not null    |
| address     | varchar    | Not null    |
| imageurl    | link       | Not null
|hostId       | integer    | FK ref UsersId, Not null|