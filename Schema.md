## Database Schema

## `users`

| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, **primary key** |
| username | string | not null, indexed|
| email | string | not null, indexed, unique |
| img_url | string | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `notes`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, **primary key** |
| author_id | integer | not null, indexed, **foreign key**|
| title | string | not null |
| body | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on :author_id
* author_id references user

## `labels`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, **primary key** |
| name | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `labellings`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, **primary key** |
| label_id | integer | not null, indexed, **foreign key**|
| note_id | integer | not null, indexed, **foreign key**|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on [:tag_id, :note_id], unique:true
* tag_id references tag
* note_id references note

## `images`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, **primary key** |
| url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `imagings`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, **primary key** |
| image_id | integer | not null, indexed, **foreign key**|
| note_id | integer | not null, indexed, **foreign key**|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on [:image_id, :note_id], unique:true
* tag_id references tag
* note_id references image
