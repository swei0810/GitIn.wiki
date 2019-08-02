# Database Schema


## users
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
|        id       |  integer  |   not null, primary key   |
|    first_name   |   string  |          not null         |
|     last_name   |   string  |          not null         |
|      email      |   string  | not null, indexed, unique |
| password_digest |   string  |          not null         |
|  session_token  |   string  | not null, indexed, unique |
|     location    |   string  |          not null         |
|     summary     |   text    |          optional         |
|   github_url    |   string  |          not null         |  //github url that is an actual link 
|     headline    |   string  |          not null         |
|    created_at   |  datatime |          not null         |
|    updated_at   |  datatime |          not null         |


* has_many experiences 
* has_many educations 
* has_many companies  through experience_items
* has_many posts 
* has_many skills 
* has_many interests
* has_many first_connections through connections 
* has_many second_connections through first_connections
* has_many third_connections through second_connections

## connections (join table)
* shows number of shared connections you have with another user 
* shows the degree of connection between you and another person (1st/2nd/3rd)

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null, primary key     |
| requester_id|  integer  | not null, indexed, foreign key |
| requestee_id|  integer  | not null, indexed, foreign key |        
|    status   |   string  |            optional            |
|  created_at |  datatime |            not null            |
|  updated_at |  datatime |            not null            |

* add_index [requester_id, requestee_id]


## experience_items
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null, primary key     |
|   user_id   |  integer  | not null, indexed, foreign key |
|    title    |   string  |            not null            |
|  company_id |  integer  |            not null            |  #####Company has many employees
|   location  |   string  |            not null            |
|  start_date |  integer  |            not null            |
|   end_date  |  integer  |            optional            |
| description |    text   |            optional            |
|  created_at |  datatime |            not null            |
|  updated_at |  datatime |            not null            |

* end_date of null means that is the user's current job 
* belongs_to user 
* belongs_to company


## education_items
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null, primary key     |
|    user_id  |  integer  | not null, indexed, foreign key |
|    school   |   string  |            not null            |
|    degree   |   string  |            optional            |
|    field    |   string  |            optional            |
|   start_yr  |  integer  |            optional            |
|    end_yr   |  integer  |            optional            |
|  activities |    text   |            optional            |
|  created_at |  datatime |            not null            |
|  updated_at |  datatime |            not null            |



## skills (specifically for cs)
|  column name | data type |             details            |
|:------------:|:---------:|:------------------------------:|
|      id      |  integer  |      not null, primary key     |
|    user_id   |  integer  | not null, indexed, foreign key |
|     title    |   string  |            not null            |
|  created_at  |  datatime |            not null            |
|  updated_at  |  datatime |            not null            |

* has_many endorsements 
* has_many endorsers

## endorsements (join table)
* join table between users and skills

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null, primary key     |
|   user_id   |  integer  |      not null, foreign key     |
|   skill_id  |  integer  |      not null, foreign key     |
|  created_at |  datatime |            not null            |
|  updated_at |  datatime |            not null            |

## interests (join table)
* shows the companies a user is following
* join table between companies and users 

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null, primary key     |
|   user_id   |  integer  |      not null, foreign key     |
|  company_id |  integer  |      not null, foreign key     |
|  created_at |  datatime |            not null            |
|  updated_at |  datatime |            not null            |



## posts 
|  column name | data type |             details            |
|:------------:|:---------:|:------------------------------:|
|      id      |  integer  |      not null, primary key     |
|  author_id   |  integer  | not null, indexed, foreign key |  //can be user or a company 
|     body     |    text   |            not null            |
|  created_at  |  datatime |            not null            |
|  updated_at  |  datatime |            not null            |
has_many :likes, :comments 


## comments
| column_name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|   user_id   |  integer  |        not null       |
|   post_id   |  integer  |        not null       |
|     body    |   string  |        not null       |
|  created_at |  datatime |        not null       |
|  updated_at |  datatime |        not null       |


## companies 
| column_name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|     name    |   string  |        not null       |
|    field    |   string  |        not null       |
| description |    text   |        not null       |
| website_url |    text   |        not null       |
|   location  |   string  |        not null       |
|  created_at |  datatime |        not null       |
|  update_at  |  datatime |        not null       |

* has_many post
* has_many employees
* has_many followers (people who have interests)
* employees = users, should be able to see ALL employees regardless of your connection degree 



---------------------------------------------------------------
---------------------------------------------------------------
BONUS

## insights 
foreign key of company id 
* Total employee count  
* Employee distribution and headcount growth by function  
* New hires  
* Notable company alumni
* Total job openings

## honors (&awards)

## likes 
| column_name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|   user_id   |  integer  |        not null       |
|   post_id   |  integer  |        not null       |
|  created_at |  datatime |        not null       |
|  updated_at |  datatime |        not null       |
