`users`
- `GET /api/users/:user_name` - displays User profile information, including publications list
- `POST /api/users` - sign up
- `DELETE /api/users/:username` - delete account
- `GET /api/users/:id/saves` - shows Stories that a User saved
- `POST /api/users/:id/saves` - Saves a story for a logged in User
- `DELETE /api/users/:user_id/save/:id`  - removes a saved Story from a user's list of saved Stories

`session`
- `GET /api/session` - show login form
- `POST /api/session` - log in
- `DELETE /api/session` - log out

`stories`
- `GET /api/stories` - shows all Stories authored by this user
- `GET /api/stories/:id` - shows story details
- `POST /api/stories/:id` - creates a Story
- `PATCH /api/stories/:id` - edits a Story
- `DELETE /api/stories/:id` - deletes a Story
- `GET /api/stories/topics` - topics index
- `GET /api/stories/topics/:id` - all stories with this topic

`responses`
- `GET /api/stories/:id/responses` - see all Responses to this Story
- `POST /api/stories/:story_id/responses` - creates a Response to a Story
- `DELETE /api/stories/:story_id/responses/:id` - deletes a response to a Story
- `PATCH /api/stories/:story_id/responses/:id` - edit a Response to a Story

`claps`
- `POST /api/stories/:story_id/claps` - "applaud" a Story
- `DELETE /api/stories/:story_id/claps/:id` - Remove Clap from a Story
- `POST /api/stories/:story_id/responses/:id/claps` - "applaud" a Response
- `DELETE /api/stories/:story_id/responses/:resonse_id/claps/:id` - Remove Clap from a Story
