# Customers
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| email           | string     | not null     |
| customer_name   | string     | not null     |
| hashed_password | string     | not null     |
* customer_name : Unique : true
* email : Unique : true 

# Users (Restaurant Owners / Managers)
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| email           | string     | not null     |
| username        | string     | not null     |
| hashed_password | string     | not null     |
* username : Unique : true
* email : Unique : true 

# Rewards
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| customer_id     | string     | not null     |
| restaurant_id   | string     | not null     |
| reward_amount   | integer    | not null     |
* customer_id references Customers
* restaurant_id references Restaurants

# Restaurants
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|     name     |            string             |   not null   |
|   addressId  |            integer            |  not null,FK |
|    userId    |            integer            |  not null,FK |
|  description |             text              |   not null   |
|  price_range |            integer            |   not null   |
|  cuisine_id  |            integer            |  not null,FK |
* addressId references Addresses
* userId references Users
* categoryId references Categories

# Addresses
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|addressLineOne|            string             |   not null   |
|addressLineTwo|            string             |              |
|    city      |            string             |   not null   |
|    state     |            string             |   not null   |
|  postalCode  |            integer            |   not null   |
|    country   |            string             |   not null   |

# Reservations
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
| customer_id  |            integer            |  not null,FK |
| restaurant_id|            integer            |  not null,FK |
|  date_start  |            integer            |  not null    |
|  time_start  |            integer            |  not null    |
|  share_table |            boolean            |  not null    |
* userId references Users
* lodgingId references Lodgings

# Cuisines
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|     type     |            string             |  not null    |

# Images
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|    imgUrl    |             text              |  not null    |
|restaurant_id |            integer            |  not null,FK |
* restaurant_id references Restaurants

# Restaurant Reviews
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
| customer_id  |            integer            |  not null.FK |
|restaurant_id |            integer            |  not null.FK |
|    rating    |            integer            |  not null    |
|   comment    |            string             |  not null    |
* customer_id references Customers
* restaurant_id references Restaurants

# Experience Reviews
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
| customer_id  |            integer            |  not null.FK |
|   comment    |            string             |  not null    |
* customer_id references Customers