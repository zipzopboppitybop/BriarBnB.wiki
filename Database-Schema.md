# Database Schema

<img width="742" alt="airbnb_dbdiagram" src="https://github.com/zipzopboppitybop/BriarBnB/assets/76932324/ad3c7a5b-7f2b-4a93-b2d2-81ab826e9368">

```
Table Users {
  id integer [primary key]
  firstName varchar
  lastName varchar
  username varchar
  password varchar
  email varchar
  created_at timestamp
  updated_at timestamp
}

Table Spots {
  id integer [primary key]
  ownerId varchar
  address varchar
  city varchar
  state varchar
  country varchar
  lat decimal
  lng decimal
  name varchar
  description varchar
  price decimal
  created_at timestamp
  updated_at timestamp
}

Table Reviews {
  id integer [primary key]
  spotId integer
  userId integer
  review varchar
  stars varchar
  created_at timestamp
  updated_at timestamp
}

Table Bookings {
  id integer [primary key]
  spotId integer
  userId integer
  startDate date 
  endDate date
  created_at timestamp
  updated_at timestamp
}

Table SpotImages {
  id integer [primary key]
  spotId integer
  url varchar
  preview boolean
  created_at timestamp
  updated_at timestamp
}

Table ReviewImages {
  id integer [primary key]
  reviewId integer
  url varchar
  created_at timestamp
  updated_at timestamp
}

Ref: Spots.ownerId > Users.id


Ref: "Users"."id" < "Bookings"."userId"

Ref: "Users"."id" < "Reviews"."userId"

Ref: "Spots"."id" < "SpotImages"."id"

Ref: "Spots"."id" < "Bookings"."spotId"

Ref: "Spots"."id" < "Reviews"."spotId"

Ref: "Reviews"."id" < "ReviewImages"."reviewId"
```