## Table of Contents
  * [Authentication Header](#authentication-header)
- [JSON Responses](#json-responses)
  * [User](#user)
  * [Event](#event)
  * [Multiple Events](#multiple-events)
  * [Errors and Status Codes](#errors-and-status-codes)
- [Endpoints](#endpoints)
  * [Login](#login)
  * [Registration](#registration)
  * [Logout User](#logout-user)
  * [Get Current User](#get-current-user)
  * [Get Event Feed](#get-event-feed)
  * [Get Event](#get-event)
  * [Delete Event](#delete-event)
  * [Create an Event](#create-an-event)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Authentication Header
For routes requiring authentication, use the following header:

```
Authorization: Bearer <token>
```

## JSON Responses

Objects returned by API. Check out http://jsonapi.org/format/ for standards on JSON responses

### User
```JSON
{
    "user": {
        "id": 1,
        "username": "TestUser",
        "email": "user@test.ca",
        "created_at": "2018-04-22 08:07:24",
        "updated_at": "2018-04-22 08:07:24",
        "token": "xxx.yyy.zzz"
    }
}
```

### Event
```JSON
{
    "event": {
        "id": 1,
        "title": "Voluptatum ducimus quia nostrum ea nihil qui autem nisi.",
        "time": "2018-05-14 23:10:53",
        "location": "4752 Savannah Curve Apt. 031\nPort Effiemouth, NM 53122",
        "link": "http://www.carroll.info/",
        "body": "Ducimus ut iste deleniti. Nesciunt sunt sapiente et quidem voluptatem reiciendis reprehenderit.",
        "created_at": "2018-04-06 23:10:53",
        "updated_at": "2018-04-06 23:10:53",
        "author": {
            "id": 1,
            "username": "TestUser",
            "email": "test@test.ca"
        }
    }
}
```

### Multiple Events
```JSON
{
    "events": [
        {
            "id": 1,
            "title": "Voluptatum ducimus quia nostrum ea nihil qui autem nisi.",
            "time": "2018-05-14 23:10:53",
            "location": "4752 Savannah Curve Apt. 031\nPort Effiemouth, NM 53122",
            "link": "http://www.carroll.info/",
            "body": "Ducimus ut iste deleniti. Nesciunt sunt sapiente et quidem voluptatem reiciendis reprehenderit.",
            "created_at": "2018-04-06 23:10:53",
            "updated_at": "2018-04-06 23:10:53",
            "author": {
                "id": 1,
                "username": "TestUser",
                "email": "test@test.ca"
            }
        },
        {
            "id": 46,
            "title": "Numquam praesentium rerum perspiciatis placeat pariatur commodi fuga.",
            "time": "2018-05-20 19:31:02",
            "location": "32592 Wuckert Plaza\nHoppehaven, LA 66943-2996",
            "link": "http://www.prosacco.info/",
            "body": "Doloribus ipsa fugiat saepe et dolorem qui ab dolor. Quae quis repellat adipisci qui.",
            "created_at": "2018-03-27 00:31:02",
            "updated_at": "2018-03-27 00:31:02",
            "author": {
                "id": 2,
                "username": "TestUser2",
                "email": "test2@test.com"
            }
        },
    ]
}
```

### Errors and Status Codes

Form of JSON response:
```JSON
{
  "error": "<error_message>"
}
```

**Error status codes:**

| Status Code   | Meaning                                                       |
| ------------- | ------------------------------------------------------------- |
| 401           | Unauthorized - Requires authentication                        |
| 403           | Forbidden - User doesn't have permission                      |
| 404           | Not found - server can't find resource. Usually bad api call. |
| 422           | Validation error - problem with request body                  |

## Endpoints

### Login
`POST /api/user/login`

Example request body:
```JSON
{
  "user":{
    "email": "test@test.ca",
    "password": "mypassword1234"
  }
}
```
Returns a [User](#user)

### Registration
`POST /api/user/register`

Example request body:
```JSON
{
  "user":{
    "username": "TestUser",
    "email": "test@test.ca",
    "password": "mypassword1234"
  }
}
```
Returns a [User](#user)

### Logout
`POST /api/user/logout`

[Authentication](#authentication-header) required, invalidates the token for the current user.

Success Response:
```JSON
{
    "message": "logout_successful"
}
```

### Get Current User
`GET /api/user`

[Authentication](#authentication-header) required, returns current [User](#user)

### Get Event Feed
`GET /api/events`

Returns [Multiple Events](#multiple-events)

### Get Event
`GET /api/events/{id}`

Returns [Event](#event)

### Delete Event
`DELETE /api/events/{id}`

[Authentication](#authentication-header) required.

Success Response:
```JSON
{
    "message": "delete_successful"
}
```

### Create an Event
`POST /api/events`

Example request body:
```JSON
{
    "event": {
        "title": "Test Event",
        "time": "2018-05-25 14:39:49",
        "location": "Erie hall",
        "link": "http://event-url.com/",
        "body": "An event to meet and hang out"
    }
}
```
[Authentication](#authentication-header) required, returns [Event](#event)