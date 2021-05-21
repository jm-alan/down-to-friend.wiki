  - `POST/api/users`
    - Creates a new user after verifying user information is sufficiently enumerated and correctly fits database schema

  - `GET/api/users/:id`
    - If :id matches loggedIn user:id, display verbose user information data, including email and join date
    - If :id is not the logged in user:id, give user first name

  - `PATCH/api/users/:id`
    - If :id matches loggedIn user:id, update user profile with new information, else do nothing.

  - `POST/api/messages`
    - Create new message
    - Notify recipient

  - `GET/api/messages`
    - Get all messages where sender or recipient = loggedIn user:id

  - `GET/api/messages/:id`
    - Display message content. Destroy if exists notifications(messageId)

  - `POST/api/events`
    - Create new event after verifying event data is sufficiently enumerated

  - `GET/api/events/:id`
    - Retrieve all event details

  - `PATCH/api/events/:id`
    - If loggedIn user:id matches event ownerId, update event with new information

  - `DELETE/api/notifications/:id`
    - If loggedIn user:id matches notification userId, destroy notification in database

  - `DELETE/api/notifications`
    - Destroy all notifications where userId = loggedIn user:id