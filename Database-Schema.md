![DB Schema Diagram](https://github.com/TheGuilbotine/TableTalk/blob/main/TableTalk-DataBase.png)

# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| email           | string     | not null     |
| first_name      | string     | not null     |
| last_name       | string     | not null     |
| birth_date      | integer    | not null     |
| img_url         | text       | nullable     |
| gender          | string     | not null     |
| hashed_password | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* email : Unique : true 

# Businesses (Restaurant Owners / Managers)
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| email           | string     | not null     |
| business_name   | string     | nullable     |
| first_name      | string     | nullable     |
| last_name       | string     | nullable     |
| hashed_password | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* business_name : Unique : true
* phone_number : Unique : true
* email : Unique : true 

# Rewards
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id     | integer    | not null     |
| restaurant_id   | integer    | not null     |
| reward_amount   | integer    | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* user_id references Users
* restaurant_id references Restaurants

# Restaurants
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|     name     |            string             |   not null   |
| phone_number |            string             | not null     |
|  address_id  |            integer            |  not null,FK |
| business_id  |            integer            |  not null,FK |
|  description |            text               |   nullable   |
|  price_range |            integer            |   not null   |
|  cuisine_id  |            integer            |  not null,FK |
| created_at   |            timestamp          | not null     |
| updated_at   |            timestamp          | not null     |
* address_id references Addresses
* business_id references Businesses
* cuisine_id references Cuisines

# Addresses
| Column Name    |           Data Type           |    Details   |
|:--------------:|:-----------------------------:|:------------:|
|       id       |            integer            |  not null,PK |
|address_line_one|            string             |   not null   |
|address_line_two|            string             |   nullable   |
|      city      |            string             |   not null   |
|      state     |            string             |   not null   |
|   postal_code  |            integer            |   not null   | // TODO String? Canada, and I'm sure other countries use letters as well.
|     country    |            string             |   not null   |
| created_at     |            timestamp          | not null     |
| updated_at     |            timestamp          | not null     |

# Reservations
| Column Name       |           Data Type           |    Details   |
|:-----------------:|:-----------------------------:|:------------:|
|      id           |            integer            |  not null,PK |
| user_id       |            integer            |  not null,FK |
| restaurant_id     |            integer            |  not null,FK |
| number_of_guests  |            integer            |  not null    |
|  date_start       |            date               |  not null    |
|  time_start       |            time               |  not null    |
|  share_table      |            boolean            |  not null    |
| created_at        |            timestamp          | not null     |
| updated_at        |            timestamp          | not null     |
* user_id references Users
* restaurant_id references Restaurants

# Cuisines
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|     type     |            string             |  not null    |
| created_at   |            timestamp          | not null     |
| updated_at   |            timestamp          | not null     |

# Images
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|    img_url   |             text              |  not null    |
|restaurant_id |            integer            |  not null,FK |
|  userId      |            integer            | not null, FK |
| created_at   |            timestamp          | not null     |
| updated_at   |            timestamp          | not null     |
* restaurant_id references Restaurants

# Restaurant Reviews
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
| customer_id  |            integer            |  not null.FK |
| user_id      |            integer            |  not null.FK |
|    rating    |            integer            |  not null    |
|   comment    |            string             |  not null    |
|   photo      |            text               |  not null    |
| created_at   |            timestamp          |  not null    |
| updated_at   |            timestamp          |  not null    |
* customer_id references Customers
* restaurant_id references Restaurants

# User Experience Reviews
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|   user_id    |            integer            |  not null.FK |
|   comment    |            string             |  not null    |
|    photo     |            text               | nullable     |
| created_at   |            timestamp          | not null     |
| updated_at   |            timestamp          | not null     |
* user_id references Users

# Business Experience Reviews
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
| business_id  |            integer            |  not null.FK |
|   comment    |            string             |  not null    |
|    photo     |            text               | nullable     |
| created_at   |            timestamp          | not null     |
| updated_at   |            timestamp          | not null     |
* business_id references Businesses