# API DOCS

## Session

### Get the Current User

Returns the information about the current user that is logged in.

* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "name": "John",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      } 
    }
    
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "name": "John",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      } 
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "John",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "John",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "name": "First Name is required",
      }
    }
    ```

### Edit a User

Edits a user, and returns the current
user's information.

* Request
  * Method: PUT
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "John",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "John",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```


## Users

### Get All Users

Returns all users

* Request
  * Method: GET
  * URL: /api/users
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    { 
     "users": [
      {
        "id": 1,
        "username": "demo",
        "email": "demo@aa.io",
        "name": "Demo"
      }
     ]
    }
    
    ```


## Events

### Get All Events

Returns all events for a user

* Request
  * Method: GET
  * URL: /api/events
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    { 
     "events": [
      {
        "id": 1,
        "name": "Payday",
        "estimated_cost": 0,
        "predicted_revenue": 800.00
        "private": false
        "owner_id": 2
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
      }
     ]
    }
    
    ```

### Get Event by Event ID
Grabs a specific event by it's ID

* Request
  * Method: GET
  * URL: /api/events/:eventId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
        "id": 1,
        "name": "Payday",
        "estimated_cost": 0,
        "predicted_revenue": 800.00
        "private": false
        "owner_id": 2
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
        "EventImages": [
           {
             "id": 1,
             "url": "image url"
           }
          ],
        "Owner": {
          "id": 1,
          "username": "demo",
      }

    ```

### Create an Event
Creates an Event

* Request
  * Method: POST
  * URL: /api/events
  * Body:

    ```json 
      {
        "name": "Payday",
        "estimated_cost": 0,
        "predicted_revenue": 800.00
        "private": false
        "owner_id": 2
      }
    
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
        "id": 1,
        "name": "Payday",
        "estimated_cost": 0,
        "predicted_revenue": 800.00
        "private": false
        "owner_id": 2
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
      }
    
    
    ```


### Add an Image to a Event based on the Event's id

Create and return a new image for an Event specified by id.

* Require Authentication: true
* Require proper authorization: Event must belong to the current user
* Request
  * Method: POST
  * URL: /api/events/:eventId/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "url": "image url",
    }
    ```

* Error response: Couldn't find an Event with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found",
      "statusCode": 404
    }
    ```

### Edits an Event
Edits an Event

* Request
  * Method: PUT
  * URL: /api/events/:eventId
  * Body:

    ```json 
      {
        "id": 1,
        "name": "Payday",
        "estimated_cost": 0,
        "predicted_revenue": 800.00
        "private": true
        "owner_id": 2
      }
    
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
        "id": 1,
        "name": "Payday",
        "estimated_cost": 0,
        "predicted_revenue": 800.00
        "private": true
        "owner_id": 2
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
      }
    
    
    ```

### Delete an Event

Deletes an Event.

* Require Authentication: true
* Require proper authorization: Event must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/events/:eventId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find an Event with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found",
      "statusCode": 404
    }
    ```

## Task

### Get All assigned Task

Returns all Tasks assigned to a user

* Request
  * Method: GET
  * URL: /api/session/task/assigned
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    { 
     "tasks": [
      {
        "id": 1,
        "task_name": "Pickup Groceries",
        "details": "Need milk and eggs from store",
        "owner_id": 1,
        "assigned_to": 2,
        "event_id": 1,
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
      }
     ]
    }
    
    ```

### Get All created Task

Returns all Tasks created by a user

* Request
  * Method: GET
  * URL: /api/session/task/assigned
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    { 
     "tasks": [
      {
        "id": 1,
        "task_name": "Pickup Groceries",
        "details": "Need milk and eggs from store",
        "owner_id": 1,
        "assigned_to": 2,
        "event_id": 1,
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
      }
     ]
    }
    
    ```

### Get All Task by Event ID
Grabs a specific event by it's ID

* Request
  * Method: GET
  * URL: /api/events/:eventId/task
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
 * Body:

    ```json
    { 
     "tasks": [
      {
        "id": 1,
        "task_name": "Pickup Groceries",
        "details": "Need milk and eggs from store",
        "owner_id": 1,
        "assigned_to": 2,
        "event_id": 1,
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
      }
     ]
    }
    
    ```

### Get Task by Task ID
Grabs a specific task by it's ID

* Request
  * Method: GET
  * URL: /api/events/:eventsId/tasks/:taskId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
 * Body:

    ```json

      {
        "id": 1,
        "task_name": "Pickup Groceries",
        "details": "Need milk and eggs from store",
        "owner_id": 1,
        "assigned_to": 2,
        "event_id": 1,
        "status": "Pending",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
      }
    
    ```

### Create a Task
Creates a Task

* Request
  * Method: POST
  * URL: /api/events/:eventId/tasks
  * Body:

    ```json 
      {
        "task_name": "Pickup Groceries",
        "details": "Need milk and eggs from store",
        "status": "Pending",
        "owner_id": 2,
        "assigned_to": 2,
        "event_id": 2
      }
    
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
        "id": 1,
        "task_name": "Pickup Groceries",
        "details": "Need milk and eggs from store",
        "owner_id": 1,
        "assigned_to": 2,
        "event_id": 1,
        "status": "Pending",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
      }
    
    
    ```

### Edits a Task
Edits a Task

* Request
  * Method: PUT
  * URL: /api/events/:eventId/tasks/:taskId
  * Body:

    ```json 
      {
        "id": "1",
        "task_name": "Groceries",
        "details": "Just need milk",
        "status": "active",
        "owner_id": 2,
        "assigned_to": 2,
        "event_id": 2
      }
    
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
        "id": 1,
        "name": "Payday",
        "estimated_cost": 0,
        "predicted_revenue": 800.00
        "private": false
        "owner_id": 2
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
      }
    
    
    ```

### Delete a Task

Deletes a Task.

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/events/:eventId/tasks/:taskId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a task with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Task couldn't be found",
      "statusCode": 404
    }
    ```

## Members

### Add Members to an Event
Creates a Member

* Request
  * Method: POST
  * URL: /api/events/:eventId/members
  * Body:

    ```json 
      {
        "user_id": 2,
        "role": "guest",
        "event_id": 2
      }
    
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
        "id": 2,
        "event_id": 1,
        "role": "guest",
        "user_id": 1,
      }
    
    
    ```

### Get All Members for an Event
Gets all Members for an Event

* Request
  * Method: GET
  * URL: /api/events/:eventId/members
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "members":[
      {
        "id": 1,
        "role": "owner",
        "event_id": 1,
        "user_id": 1,
      },
      {
        "id": 2,
        "role": "guest",
        "event_id": 1,
        "user_id": 2,
      }
     ]
    }
    
    
    ```

### Edit Members of an Event
Edits Members

* Request
  * Method: PUT
  * URL: /api/events/:eventId/members/:memberId
  * Body:

    ```json 
      {
        "id": 2,
        "user_id": 2,
        "role": "admin",
        "event_id": 2
      }
    
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
        "id": 3,
        "event_id": 1,
        "role": "admin",
        "user_id": 2,
      }
    
    
    ```

### Delete a Member

Deletes a Member.

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/events/:eventId/members/:memberId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a member with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Member couldn't be found",
      "statusCode": 404
    }
    ```

## Finance

### Get all Current Users Financial Data
Gets all users inputted transaction history

* Request
  * Method: GET
  * URL: /api/finances
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     [
      {
        "id": 1,
        "transaction_type": "Purchase",
        "amount": 18.24,
        "details": "Milk and eggs from store",
        "user_id": 1,
        "date": "06/20/2023",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
      },
     ]
    }    
    
    ```

### Create a Financial Record
Creates a Financial Record

* Request
  * Method: POST
  * URL: /api/finances
  * Body:

    ```json 
      {
        "transaction_type": "Purchase",
        "amount": 18.24,
        "details": "Milk and eggs from store",
        "user_id": 1,
        "date": "06/20/2023",
      }
    
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
        "id": 1,
        "transaction_type": "Purchase",
        "amount": 18.24,
        "details": "Milk and eggs from store",
        "user_id": 1,
        "date": "06/20/2023",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
      },
    
    
    ```

### Edit a Financial Record
Edits a Financial Record

* Request
  * Method: POST
  * URL: /api/finances/:id
  * Body:

    ```json 
      {
        "id": 1,
        "transaction_type": "Purchase",
        "amount": 18.24,
        "details": "Milk and eggs from store",
        "user_id": 1,
        "date": "06/20/2023",
      }
    
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
        "id": 1,
        "transaction_type": "Purchase",
        "amount": 18.24,
        "details": "Milk and eggs from store",
        "user_id": 1,
        "date": "06/20/2023",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
      },
    
    
    ```

### Delete a Finance Record

Deletes a Finance Record.

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/finance/:id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a record with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Finance Record couldn't be found",
      "statusCode": 404
    }
    ```