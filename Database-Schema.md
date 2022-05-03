table questions{
  id int [pk, increment]
  title text
  content text
  tagId integer [ref: > tags.id]
  answerId integer [ref: < answers.id]
  likes integer
  dateCreated timestamp
  media text
}

table tags  {
  id int [pk, increment]
  type string
}

table answers {
  id int [pk, increment]
  streetCred text(50)
  content text
  comment integer [ref: < comments.id]
  like integer
}

table users {
  id int [pk, increment]
  questionsId integer [ref: < questions.id]
  answersId integer [ref: < answers.id]
  bio text
  pic text
  comments integer [ref: < comments.id]
  credentials text
  userName text
  password text
  salt text
  fullName text
}

table comments {
  id int [pk, increment]
  content text
  likes integer
}