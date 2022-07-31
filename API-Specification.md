# User APIs

## Login
***
Authenticates the user’s credentials against the database, and returns a Sliding JWT token (valid for 24H). Subsequent requests require this token in the header.

### Authentication
N/A

### URL
POST api/login/

### Request Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| username | string | netlink id | required | 
| password | string | netlink account password | required |

### _Example Request_
```
{
    "username": "rlittle",
    "password": "professor123"
}
```

### Response Form Data
| Parameter   | Type | Description | Requirement Type |
| ----------- | ---- | ----------- | ---------------- |
| token | string | JWT token needed to authenticate further requests | required | 

### _Example Response_
```
{
"token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoic2xpZGluZyIsImV4cCI6MTY1OTMzMTMxNSwiaWF0IjoxNjU5MjQ0OTE1LCJqdGkiOiJlMWI1MjdjNmM0MDM0Yjk1YTdhNjg2OGM0Y2Q0NTI5YSIsInJlZnJlc2hfZXhwIjoxNjU5MzMxMzE1LCJ1c2VyX2lkIjo2MywiaXNfc3VwZXJ1c2VyIjp0cnVlLCJ1c2VybmFtZSI6ImFkbWluIiwiZW1haWwiOiJhZG1pbkBleGFtcGxlLmNvbSIsImZpcnN0X25hbWUiOiJBZG1pbiIsImxhc3RfbmFtZSI6IkFkZGVkIn0.ZgK4NHMLXTbMkNynikqlU1VkFodXBqkGGZELERUOYPo"
}
```

## Get /api/users
Get all of the professors in the system.

# Courses APIs

# Preference APIs

# Schedule APIs