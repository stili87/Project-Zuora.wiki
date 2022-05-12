https://dbdiagram.io/

![Zuora Updated Database Schema](https://user-images.githubusercontent.com/59978288/168133913-94bfa25f-68ec-42f7-9558-83a89b359f41.png)

table questions {
id int [pk, increment]
title text
content text
tagId integer [ref: > tags.id]
likes integer
media text 
userId integer [ref: > users.id]
}

table tags {
id int [pk, increment]
type string 
  
}

table answers { 
id int [pk, increment]
questionId integer [ref: > questions.id]
userId integer [ref: > users.id]
streetCred text(100) 
content text 
}

table users { 
id int [pk, increment]
bio text 
picSrc text 
credentials text
userName text
hashedPassword text
fullName text 
}

table comments { 
id int [pk, increment] 
content text
userId integer [ref: > users.id]
}

table likes {
  id int [pk, increment]
  questionId integer [ref: > questions.id]
  userId integer [ref: > users.id]
  answerId integer [ref: > answers.id]
}