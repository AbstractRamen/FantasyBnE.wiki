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
|address|string|not null, unique, indexed|
|name|string|not null, indexed|
|availability|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## Reviews/Comments

|Column name|Data Type|Details|
|:-:|:-:|:-:|
|id | integer |not null, primary key |
|body|text|not null|
|author_id|integer|not null|
|listing_id|integer|not null|

## Pictures

|Column name|Data Type|Details|
|:-:|:-:|:-:|
|id | integer |not null, primary key |
|user_id|integer||
|listing_id|integer||
|asset_id|integer||
|url|string|not null||

## Bookings

|Column name|Data Type|Details|
|:-:|:-:|:-:|
|id | integer |not null, primary key |
|booker_id|integer|not null|
|listing_id|integer|not null|
|date_start|datetime|not null|
|date_end|datetime|not null|## User