## User

|Column name|Data Type|Details|
|:-:|:-:|:-:|
|id | integer |not null, primary key |
|email|string|not null, unique, indexed|
|name|string|not null, indexed|
|password_digest|string|not null|
|session_token|string|not null, unique, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## Listing

|Column name|Data Type|Details|
|:-:|:-:|:-:|
|id | integer |not null, primary key |
|owner_id|integer|not null, foreign key, indexed|
|address|string|not null, unique, indexed|
|name|string|not null|
|description|text||
|created_at|datetime|not null|
|updated_at|datetime|not null|

## Reviews/Comments

|Column name|Data Type|Details|
|:-:|:-:|:-:|
|id | integer |not null, primary key |
|body|text|not null|
|author_id|integer|not null, foreign key, indexed |
|listing_id|integer|not null, foreign key, indexed |

## Pictures

|Column name|Data Type|Details|
|:-:|:-:|:-:|
|id | integer |not null, primary key |
|listing_id|integer|not null, foreign key|
|caption|text||

## Bookings

|Column name|Data Type|Details|
|:-:|:-:|:-:|
|id | integer |not null, primary key |
|booker_id|integer|not null, foreign key|
|listing_id|integer|not null, foreign key|
|date_start|datetime|not null|
|date_end|datetime|not null|