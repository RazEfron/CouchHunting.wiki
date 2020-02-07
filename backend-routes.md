```
HTML

  GET / StaticPagesController#root

API Endpoints

  users
    GET /api/users - for Travelers/hosts search features
    GET /api/users/:userId - a user's show page
    POST /api/users - sign up
  session
    POST /api/session - log in
    DELETE /api/session - log out
  references
    GET /api/references - returns relevant references
    GET /api/references/:id - returns reference
    POST /api/references - creates a reference

  homes
    GET /api/homes/:id - a home show page
    PATCH /api/homes/:id - edit a home

  profiles
    GET /api/profiles/:id - a profile show page
    PATCH /api/profiles/:id - edit a profile

```