![](file:///var/folders/_5/lddg_y_52zb3fvcmddxpgc2w0000gp/T/TemporaryItems/(A%20Document%20Being%20Saved%20By%20screencaptureui)/Screen%20Shot%202021-06-02%20at%2010.18.20%20AM.png)

## `Players`

| Column Name     | Data Type  | Details               |
|-----------------|------------|-----------------------|
| id              | Integer    | Not Null, Primary Key |
| email           | String     | Not Null              |
| name            | String(15) | Not Null, Unique      |
| bio             | String(300)| Not Null              |
| hashed_password | String(15) | Not Null, Unique      |
| created_at      | dateTime   | Not Null              |
| updated_at      | dateTime   | Not Null              |


## `Scrolls`

| Column Name     | Data Type  | Details               |
|-----------------|------------|-----------------------|
| id              | Integer    | Not Null, Primary Key |
| author          | String     | Not Null              |
| title           | String(50) | Not Null, Unique      |
| published       | dateTime.  | Not Null              |
| body            | Text       | Not Null              |
| created_at      | dateTime   | Not Null              |
| updated_at      | dateTime   | Not Null              |

## `chats`

| Column Name      | Data Type | Details             |
|---------------|-----------|------------------------|
| id            | Integer   | Not Null, Primary Key  |
| content       | Text      | Not Null               |
| created_at    | dateTime  | Not Null               |
| updated_at    | dateTime  | Not Null               |