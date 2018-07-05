# Database Schema
### Users

| Column Name | Data Type | Details |
| --- | --- | --- |
| Id | Integer | not null, unique |
| Username | String | not null, indexed |
| Email | String | not null, unique |
| Password_Digest | String | not null |
| Session_Token | String | not null, indexed, unique |
| image_url | String | not null |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

### Servers

| Column Name | Data Type | Details |
| --- | --- | --- |
| Id | Integer | not null, unique |
| Servername | String | not null, indexed |
| Server Info | String | --- |
| image_url | String | not null |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

### Channels

| Column Name | Data Type | Details |
| --- | --- | --- |
| Id | Integer | not null, unique |
| Channel Name | String | not null, indexed |
| Channel Info | String | --- |
| server_id | integer | not null, indexed |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

### Messages

| Column Name | Data Type | Details |
| --- | --- | --- |
| Id | Integer | not null, unique |
| user_id | integer | not null, indexed |
| channel_id | integer | not null, indexed|
| message | text | not null |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

### Server Members

| Column Name | Data Type | Details |
| --- | --- | --- |
| Id | Integer | not null, unique |
| user_id | integer | not null, indexed |
| server_id | integer | not null, indexed |
| user_class_id | integer | not null, indexed |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

### Server Heirarchy

| Column Name | Data Type | Details |
| --- | --- | --- |
| Id | Integer | not null, unique |
| class_id | integer | not null, indexed |
| class_name | string | not null, indexed |
| class_rank | integer | not null, indexed |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |

### Friends

| Column Name | Data Type | Details |
| --- | --- | --- |
| Id | Integer | not null, unique |
| user_id | integer | not null, indexed |
| friend_id | integer | not null, indexed |
| created_at | Datetime | not null |
| updated_at | Datetime | not null |