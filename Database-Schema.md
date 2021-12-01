# Database Schema

## Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ID             | integer   | primary key, not null |
| username       | varchar   | not null, unique      |
| firstName      | varchar   | not null              |
| lastName       | varchar   | not null              |
| emailAddress   | varchar   | not null, unique      |
| hashedPassword | varchar   | not null, unique      |

## Cuisine Type
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ID             | integer   | primary key, not null |
| type           | varchar   | not null              |

## Restaurants 
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ID             | integer   | primary key, not null |
| name           | varchar   | not null, unique      |
| location       | varchar   | not null              |
| price_point    | varchar   | not null              |
| phone_number   | varchar   | not null              |
| open_time      | varchar   | not null              |
| close_time     | varchar   | not null              |
| contact_email  | varchar   | not null              |
| description    | varchar   | not null              |
| cuisine_type   | varchar   | not null, foreign key |
| userId         | integer   | not null, foreign key |

* userId references Users table 
* cuisine_type references Cuisine Type table 

## Reservations 
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ID             | integer   | primary key, not null |
| restaurantId   | integer   | not null              |
| time_slot      | dateTime  | not null              |
| party_size     | integer   |                       |
| available_size | integer   | not null              |
| userId         | integer   |                       |
| booked         | boolean   | not null              |

* userId references Users table 
* restaurantId references Restaurants table 

## Reviews 
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ID             | integer   | primary key, not null |
| rating         | integer   | not null              |
| comment        | varchar   | not null              |
| restaurantId   | integer   | not null              |
| userId         | integer   | not null              |

* userId references Users table 
* restaurantId references Restaurants table 

## Favorites 
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| ID             | integer   | primary key, not null |
| restaurantId   | integer   | not null              |
| userId         | integer   | not null              |

* userId references Users table 
* restaurantId references Restaurants table 

