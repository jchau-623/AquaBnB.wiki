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
| rating      |  integer|     Not null |
| description    |  text| FK, Not null |
| spotId     | integer | unique, not null|
| userId     | integer | FK, not null



## Images
| Column Name | Data Type |  Constraints |
| :---------- | :-------: | -----------: |
| id          |  integer  | PK, Not null |
| spotId      |  integer|    FK ref spotsId, Not null |
| url         | varchar  | Not null|

## Spots
| Column | Data Type |  Constraints |
| :---------- | :-------: | -----------: |
| id          |   integer  | PK, Not null|
| type        | varchar    | Not null    |
| address     | varchar    | Not null    |
|pets         | boolean    | Not null    |
|bedrooms     | integer    | Not null    |
|bathrooms    | integer    | Not null    |
|occupancy    | integer    | Not null    |
|description  | text       | Not null    | 
|hasWifi      | boolean    | Not null    |
|price        | integer    | Not null    |
|hostId       | integer    | FK ref UsersId, Not null|