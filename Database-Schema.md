<p align="center">
  <a href="https://dbdiagram.io/d/61b7ad628c901501c0ee8a43" target="_blank"><img src="(https://user-images.githubusercontent.com/16979047/145889022-8075a4e7-9cd2-4c43-9f4c-9ae5a1ae26df.png"
  alt="Database Scheme"/></a>
  <br>
  <em>(Click on image for link to dbdiagram.io) </em>
</p>

***

### Users

| column name     | data type | details          |
|-----------------|-----------|------------------|
| id              | integer   | not null, pk     |
| username        | varchar   | not null         |
| email           | varchar   | not null, unique |
| password        | bytea     | not null         |
| image_url       | varchar   |                  |
| created_at      | timestamp | not null         |
| updated_at      | timestamp | not null         |


### Listings

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | varchar   | not null     |
| video_url   | varchar   |              |
| image_urls  | varchar   | not null     |
| description | varchar   | not null     |
| owner_id    | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `owner_id` references `Users` table


### Favorites

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| owner_id    | integer   | not null     |
| listing_id  | integer   | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `owner_id` references `Users` table
* `listing_id` references `Listings` table



### Carts

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| owner_id    | integer   | not null     |
| listing_id  | integer   | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `owner_id` references `Users` table
* `listing_id` references `Listings` table


### Reviews

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| content     | varchar   | not null     |
| rating      | numeric   | not null     |
| listing_id  | integer   | not null     |
| likes       | integer   |              |
| dislikes    | integer   |              |
| owner_id    | integer   | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `owner_id` references `Users` table
* `listing_id` references `Listings` table

### Tags

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | varchar   | not null     |
| listing_id  | integer   | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `listing_id` references `Listings` table