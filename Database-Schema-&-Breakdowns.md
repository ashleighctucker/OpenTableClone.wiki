# Database Schema


## Users
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| username       | varchar(30)  | not null, unique      |
| firstName      | varchar(100) | not null              |
| lastName       | varchar(100) | not null              |
| email          | varchar(256) | not null, unique      |
| hashedPassword | bytea        | not null              |


## Cuisine Type
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| type           | varchar(100) | not null, unique      |

## Restaurants 
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| name           | varchar(256) | not null              |
| location       | text         | not null              |
| price_point    | integer      | not null              |
| phone_number   | varchar(20)  | not null unique       |
| open_time      | varchar(20)  | not null              |
| close_time     | varchar(20)  | not null              |
| contact_email  | varchar(100) | not null              |
| description    | text         | not null              |
| cover_photo    | archer(256)  |                       |
| cuisine_type   | integer      | not null, foreign key |
| userId         | integer      | not null, foreign key |
| created_at     | timestamp    | not null              |
| updated_at     | timestamp    | not null              |

* userId references Users table 
* cuisine_type references Cuisine Type table 

## Reservations 
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| restaurantId   | integer      | not null, foreign key |
| time_slot      | varchar(20)  | not null              |
| date           | date     | not null              |
| party_size     | integer      |                       |
| available_size | integer      | not null              |
| userId         | integer      | foreign key           |
| booked         | boolean      | default False         |
| notes          | text         |                       |
| created_at     | timestamp    | not null              |
| updated_at     | timestamp    | not null              |

* userId references Users table 
* restaurantId references Restaurants table 

## Reviews 
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| rating         | integer      | not null              |
| comment        | text         |                       |
| restaurantId   | integer      | not null              |
| userId         | integer      | not null              |
| created_at     | timestamp    | not null              |
| updated_at     | timestamp    | not null              |

* userId references Users table 
* restaurantId references Restaurants table 

## Favorites (join table)
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| restaurantId   | integer      | not null              |
| userId         | integer      | not null              |

* userId references Users table 
* restaurantId references Restaurants table 

![db_schema](https://github.com/ashleighctucker/OpenTableClone/blob/main/db_schemas/db_schema.png)

![db_schem_w_highlights](https://github.com/ashleighctucker/OpenTableClone/blob/main/db_schemas/schema_w_highlights.png)

