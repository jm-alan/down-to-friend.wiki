  - `POST:/api/users/`
    - Creates a new user after verifying user information is sufficiently enumerated and correctly fits database schema

  - `GET:/api/users/:id/`
    - If :id matches loggedIn user:id, display verbose user information data, including email and join date
    - If :id is not the logged in user:id, give user first name

  - `PATCH:/api/users/me/`**::requireAuth**
    - Update user profile with new information.

  - `POST:/api/messages/`**::requireAuth**
    - Create new message
    - Notify recipients

  - `GET:/api/messages/`**::requireAuth**
    - Get all messages where sender or recipient === loggedInIser[id]

  - `GET:/api/messages/:id/`**::requireAuth**
    - Display message content. Destroy if exists notifications[messageId]

  - `DELETE:/api/messages/:id/`**::requireAuth**
    - Destroy message

  - `POST:/api/events/`**::requireAuth**
    - Create new event

  - `GET:/api/events/:id/`
    - Retrieve all event details

  - `PATCH:/api/events/:id/`**::requireAuth**
    - Update event with new information

  - `DELETE:/api/events/:id/`**::requireAuth**
    - Destroy event and notify all attending users of cancellation

  - `DELETE/api/notifications/:id/`**::requireAuth**
    - Destroy notification

  - `DELETE/api/notifications/`**::requireAuth**
    - Destroy all notifications where userId = loggedInUser[id]