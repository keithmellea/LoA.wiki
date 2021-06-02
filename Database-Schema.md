Table Players {
  id int [pk, increment]
  name varchar unique
  gender varchar
  bio varchar
  hashed_password varchar
}

Table Scrolls {
id integer
title varchar
author varchar
published date
body varchar

}

Table Logs {
  id int [pk, increment] // auto-increment
  content text
  created_at timestamp
  updated_at timestamp
  author varchar
}



Ref: "Scrolls"."author" < "Players"."name"

Ref: "Logs"."author" < "Players"."name"