### Frontend
  - `/`
    - Displays event listings within a set distance of the logged in user's primary locale, or a search locale if one is provided
    - Displays only search results if the visitor is anonymous

  - `/events/:id`
    - will possibly become a modal bc I hate things that disconnect me from my scrolling experience
    - Displays a detail page for a particular event listing, including time/date, description in full, associated images
    - Displays posts the attendees have made within the event listing

  - `/users/:id`
    - Displays a list of events the user has hosted and attended, and, if the user chooses, their general locale

  - `/login`
  - `/signup`
  - ^ these in a modal instead?