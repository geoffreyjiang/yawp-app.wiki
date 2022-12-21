Table users {
  id integer [pk]
  username varchar
  password varchar
  first_name varchar
  last_name varchar
  email varchar
  phone_number varchar
  profile_pic image
  business_owner boolean
}

table businesses {
  id integer [pk]
  user_id integer
  name varchar
  address1 varchar
  address2 varchar
  city varchar
  state varchar
  open_hour timestamp
  closing_hour timestamp
  review_total integer // COUNT review.id from Review
  stars integer // Average of Total Ratings
  
}

Ref: "businesses"."user_id" - "users"."id"

table reviews {
  id integer [pk]
  business_id integer
  user_id integer 
  image image // NULLABLE/null
  stars integer // NOT NULL
  body varchar // TEXT AREA
} 

Ref: "users"."id" > "reviews"."user_id"

Ref: "reviews"."business_id" > "businesses"."id"

table food {
  id integer [pk]
  business_id integer
  name varchar
  price double
  image image
}


table questions {
  id integer [pk]
  user_id integer
  business_id integer
  body varchar
}