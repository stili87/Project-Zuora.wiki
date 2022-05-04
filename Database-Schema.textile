https://dbdiagram.io/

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
comment integer [ref: < comments.id]
}

table users { 
id int [pk, increment]
bio text 
picSrc text 
credentials text
userName text
password text
fullName text 
}

table comments { 
id int [pk, increment] 
content text
userId integer [ref: > users.id]
}

table likes {
  id int [pk, increment] 
  commentId integer [ref: > comments.id]
  questionId integer [ref: > questions.id]
  userId integer [ref: > users.id]
  answerId integer [ref: > answers.id]
}